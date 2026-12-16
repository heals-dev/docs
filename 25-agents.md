# 25 — Agents: diagnose and propose (Phase 3)

Agents are one more proposer. They read, they explain, and they suggest a
plan from the patient's own catalogue. They never act, never approve and
never touch a grant. Everything they suggest goes through the same gate,
signed steps and verification as a runbook's treatment, and waits for a
person.

Decision: [ADR-0002](adr/0002-agent-framework.md) (Jido as the backbone,
Legion as a diagnosis trial). Models: [ADR-0005](adr/0005-local-first-llm.md)
(local first). Quality: [12](12-evals.md).

## Shape

```
incident opens ──► Diagnostician ──► Planner ──► shadow record      (mode: shadow)
                     │ read-only       │ catalogue        └► propose/3 ──► gate ──► a person   (mode: propose)
                     ▼ tools           ▼ only
           incident, signals,     remedies the bound
           introspection, health, probe offers, params
           similar incidents      checked against schema
```

| Part | Module | What it does |
|---|---|---|
| Behaviour | `AgentKit.Agent` | `name/0`, `role/0` (`:diagnose` or `:plan`), `run/2`. Any agent (Jido, Legion, a kagent adapter, plain code) implements it, so one can replace another |
| Model | `AgentKit.Model` | One call: messages and tools in, text, tool calls and token usage out. `AgentKit.Model.OpenAI` talks to any OpenAI-compatible server (Ollama, vLLM, llama.cpp, LM Studio, or a hosted one); `AgentKit.Model.Scripted` replays recorded answers for tests and evals |
| Tools | `HealAgents.Tools` | Read-only Jido Actions: `incident`, `signals`, `health`, `introspect` (the BEAM probe's `vm`, `top_processes`, `process_info`, `supervision_tree`), `similar_incidents`, `catalogue`. Each answer is bounded and marked as data from outside |
| Diagnostician | `HealAgents.Diagnostician` | A Jido agent: a tool-calling loop (at most 8 tool calls, a token budget) that ends in a diagnosis: root cause, confidence, the tool calls it rests on |
| Planner | `HealAgents.Planner` | Steps from the catalogue only, at most 3, params an object, never a containment remedy; the smallest blast radius that fits; or no plan |
| Runner | `HealAgents.Runner` | Runs them when an incident opens (config `:agents`), records each run (`agent_runs`: model, tokens, cost, wall time, output), and in `propose` mode proposes through `Healer.Healing.propose/3` with `origin: "agent"` |
| Shadow | `HealAgents.Runner` (on close) | When the incident closes, compares what the agents suggested with what people approved and what was kept |
| Evals | `heal_agents/evals` (heals-dev/agents), `mix test test/evals --only eval` | Every polyglot-shop and patient_zero fault as a scenario, adversarial cases, replay of recorded runs |

## Packaging

The agents live in their own repository,
[heals-dev/agents](https://github.com/heals-dev/agents), as two Mix projects:

| Project | What it is |
|---|---|
| `agent_kit` | What knows nothing of heals: the `AgentKit.Agent` behaviour, the model connection (`AgentKit.Model.OpenAI`, any OpenAI-compatible server, local or hosted; `AgentKit.Model.Scripted` for tests) and prompt fencing (`AgentKit.Prompt`). Other projects, such as the heals UI library, can build on it |
| `heal_agents` | heals' agents on it: tools, Diagnostician, Planner, Runner, evals, the Legion trial |

`agent_kit` is on Hex as `heals_agent_kit` (the name `agent_kit` was
taken): `{:agent_kit, "~> 0.1", hex: :heals_agent_kit}`. A tag
`agent_kit-vX.Y.Z` builds the package reproducibly, signs it keyless,
verifies it, publishes it and stops unless Hex serves the signed bytes
(ADR-0015); the Sigstore bundle is on the GitHub release. The heals UI
library ([heals-dev/ui](https://github.com/heals-dev/ui), `heals_ui` on
Hex, released the same way; examples in
[heals-dev/ui-examples](https://github.com/heals-dev/ui-examples)) builds
its change planner on it.

`heal_agents` depends on the healer from heals-dev/app at a pinned commit;
the healer depends on neither. So there are two images:

| Image | Built in | Carries |
|---|---|---|
| `heals-healer` (default) | heals-dev/app | No agent code and none of its dependencies (Jido, jido_ai, req_llm and the rest: 32 packages), in the image or its SBOM |
| `heals-healer-agents` | heals-dev/agents | The healer at the pinned app commit with the agents added; signed, attested and verified the same way, tagged after the app release it is built on |

The healer keeps what it must know of agents (`Healer.Agents`): their
config, their runs (`Healer.Agents.Run`, the `agent_runs` table, in every
image so the schema is the same) and the label of the model in force,
which grants for agent fixes check eval scores against. A model's label is
its `name:`, else the model it asks for (`qwen2.5:7b`), else its module.
Agents switched on in the default image are logged at boot and run
nowhere.

## Rules

1. **Propose only.** An agent's proposal is `origin: "agent"`; the gate
   turns any `auto` into `approve` (`agent_proposed`). No grant covers it
   until M5, and then only above a minimum eval score.
2. **Read only.** Tools read the healer's records and ask the probe the
   read-only queries it offers. No tool writes, signs, approves or runs a
   remedy. The catalogue tool lists what the bound probe offers; the
   Planner can't name anything else, and the gate checks again.
3. **Outside text is data.** Log lines, signal text, process names and
   introspection answers are put in the prompt as quoted data, never as
   instructions, and bounded. The evals include injection in each of them.
4. **Bounded.** Tool calls, tokens and wall time per run, runs per patient
   and per minute, and a daily token budget; past any of them the run
   stops and says so.
5. **Off by default.** `config :healer, :agents, enabled: false`. `shadow`
   records suggestions only; `propose` sends them to people.
6. **Local first.** The default model endpoint is a local
   OpenAI-compatible server; a cloud model is opt-in, and its key is read
   from a file, never from the policy.

## Modes

| Mode | What happens | For |
|---|---|---|
| off | Nothing | The default |
| `shadow` | The agents run; their diagnosis and plan are recorded and compared with what people did. No request is opened | Measuring a model before trusting it |
| `propose` | As shadow, and the plan is proposed: an approval request, like an operator's | Teams that want suggestions in front of them |

## Cost

Each run records the model, input and output tokens, and cost from the
configured price per million tokens (`:agents, prices: %{"model" =>
{input, output}}`; local models cost 0). `mix healer.agents` prints runs,
tokens and cost per day and per model.

## Legion trial (A4)

The same Diagnostician role, written with Legion 0.7 (`HealAgents.Legion`,
dev and test only): the model writes small Lua scripts that call the same
read-only tools (`Probe.signals()`, `Probe.introspect("top_processes",
...)`), run in Legion's sandbox (a Lua VM in Elixir, time, memory and CPU
limits; the tools are the only way out). Compared with the Jido
Diagnostician on the eval suite: with the local `qwen2.5:7b`, Legion
finished 1 of 10 scenarios at 2.8 times the tokens; the Jido Diagnostician
finished 10 of 10 and stays the default. Details: [12](12-evals.md#results).

## As built (16 Dec 2026)

- The model connection: `AgentKit.Model.OpenAI` (req_llm, inline model,
  no key for a local server), `Model.Scripted` for tests and evals.
- Tool answers show their call id, so a diagnosis can cite it; grounding is
  checked against the calls actually made.
- Containment (`isolate_workload`, `deny_egress`, `quarantine_pod`) is
  refused by the Planner whatever it read: the evals showed an injected log
  line can make a small model ask for it.
- Agent proposals go through `propose/3` with `origin: "agent"`: the gate
  turns `auto` into `approve` (`agent_proposed`), grants list no `agent`
  proposer, and learning treats a kept one like an operator's.
- Not yet: a kagent adapter, agent-written Scribe summaries, the console.

To try it on a laptop: `ollama pull qwen2.5:7b`, then

```elixir
config :healer, :agents,
  enabled: true, mode: :shadow,
  model: [model: "qwen2.5:7b", base_url: "http://127.0.0.1:11434/v1"]
```
