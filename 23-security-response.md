# 23 — Security response and resilience tests

Status: partly built. Built on 13 Dec 2026 (app `5fdd0e0`): the security class with a security freeze, evidence before action, and the `quarantine_pod` and `deny_egress` remedies; heal-k8s opens a session for every configured patient at start. Not yet reviewed by a security audit. The rest is design.

## Stance: response, not detection

heals is the responder. Detection is a crowded field with good tools, and
heals takes their signals instead of competing with them. What heals adds
is the response: deterministic, policy-gated, signed, verified against the
health contract, with a person in the loop for anything security-related.
In one line: your detectors detect; heals contains, restores known-good and
leaves proof.

## Detectors heals listens to

| Tool | What it sees | How it reaches heals |
|---|---|---|
| Falco, Tetragon | Runtime events in containers: shells, unexpected processes and outbound calls, writes to read-only paths | Alertmanager or OTLP ingest |
| Cilium with Hubble | Network flows: who talked to whom, new and denied outbound connections | OTLP or Alertmanager |
| AIDE, auditd | File and config changes on hosts | OTLP logs |
| Trivy, cosign | Vulnerable or unsigned images | Alertmanager |
| Kyverno | Policy violations at deploy time | Alertmanager |
| Certificate expiry | Certificates about to expire | Alertmanager (exposure pack) |

Ingest for OTLP and Alertmanager is built; each tool needs only a mapping to
signals.

## Examples

| Detector | Example | heals |
|---|---|---|
| Falco, Tetragon | A shell opens inside the payments pod | Security class: ask for approval, capture evidence, quarantine the pod out of its service |
| Cilium with Hubble | checkout starts calling an address it never called before | Ask for approval, then deny its egress with a CiliumNetworkPolicy; keep the pod for forensics |
| AIDE, auditd | nginx.conf on the edge changes with no change record | Restore the known-good config and verify its hash (drift pack) |
| Trivy, cosign | checkout is running an image digest nobody signed | Refuse to heal onto it; propose rollback to the last signed digest |
| Kyverno | A deployment with privileged: true gets in while the policy is in audit mode | Flag it and propose rolling back to the previous revision |

Each becomes a recipe in the `cookbooks` repository.

## What heals does with them

First, small and in the current design:

1. **Security class by rule.** A signal from a security source is security
   by definition; nothing is guessed. It is never healed without approval,
   security is notified, and auto-heal on that patient freezes (freezes and
   approvals are built; each freeze and lift reaches the approval webhooks,
   chat included, and a person with the `lift_freeze` role lifts it with
   `heals lift <patient> --reason "..."`: 18-approvals-and-heal-modes.md). The treatment budget (3 treatments per patient and
   executor in 10 minutes) never drops a security treatment. Past it, the
   treatment waits for a person with the reason `budget`, which the
   treatment and its `proposed` intent log entry show. The approval is not
   held back by the budget either. Other treatments past the budget are
   still denied.
2. **Known-good means signed.** heals records each deployment's last good
   image digest and checks its signature (cosign) before any rollback or
   restart. It never heals onto an image it can't vouch for.
3. **Evidence before action.** For security events heals captures the pod
   spec, image digest and network state into the record before it changes
   anything. Container logs are included only with heal-k8s
   `--evidence-logs` (off by default), and then pass a best-effort redaction
   of obvious secrets, since reports are kept for good.

Next:

4. **Containment remedies:** quarantine a pod out of its service while it
   keeps running for forensics; deny its egress; scale to zero after evidence;
   rotate a leaked secret. NetworkPolicy isolation is built; with Cilium it can
   be a CiliumNetworkPolicy, including egress only to named domains.
5. **Deploy correlation:** tie an incident to the latest rollout, so a fault
   that starts right after a deploy leads to a rollback proposal.

Later:

6. **Restore data:** Velero or Postgres point-in-time recovery as restore
   remedies, verified against the health contract.
7. **Proof, published:** the resilience lab runs after each change, and its
   reports go on heals.dev.

## Resilience tests

A sandbox lab (the "heals resilience lab" page) deploys a small business
stack with deliberately weak training apps (OWASP Juice Shop, DVWA), the
polyglot shop as the order flow, the detectors above, and an attacker
machine. Stage 1 is three VMs with the apps on single-node k3s, so
heal-k8s can act; later stages split data, build and hosts out.

Each run is marked:

- **Tests today:** load (scale), poison message (quarantine at the root),
  abusing heals (deny and the kill switch stay reachable).
- **Partly today:** a web attack and movement inside, where heals can
  restart and isolate but the security class isn't built.
- **Measures a gap:** config tampering (drift pack), ransomware-style
  damage (restore remedies), a poisoned dependency and a tampered image
  (signed known-good, deploy correlation), an AI red-team agent (security
  class and correlation).

Gap runs still run: they show what is missing and turn green as the work
above lands. Every run, passed or failed, produces a standalone report with
its raw data (metrics, logs, the heals event stream, the attacker's log).
