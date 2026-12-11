# ADR-0009: The heals name, the heals-dev org, and one repo per part

- Status: Proposed
- Date: 2026-12-10

## Context

The project was called afaik. Its owners bought a domain for it under the name
**heals** and created the GitHub organisation **heals-dev**. They want the docs,
the website, the app and, later, each SDK in their own repositories, while
still working in one local folder.

## Decision

1. **The product is called heals** everywhere: prose, logo, titles, code
   identifiers (the protobuf package is `heals.v1`, signal types
   `heals.signal.*`, the Kubernetes label `heals.dev/patient`), Go module
   paths under `github.com/heals-dev/`. Elixir module names (`HealCore`,
   `HealProbe`, `Healer`) already fit and stay.
2. **One repository per part** under `github.com/heals-dev`:

   | Repo | Holds |
   |------|-------|
   | `app` | The code: `libs/` (heal_core, heal_probe, heal_protocol), `apps/healer`, `patients/`, `protocol/`, `probes/`, `tools/`, CI |
   | `docs` | Design docs, ADRs, the atlas |
   | `homepage` | The website: landing page and docs page |
   | `sdk-go`, `sdk-py`, `sdk-rs` | One per SDK, self-contained (ADR-0011) |

3. **Locally, one workspace folder** holds the repos side by side; it is not
   itself a repository:

   ```
   afaik/            (workspace)
   ├── app/          heals-dev/app
   ├── docs/         heals-dev/docs
   ├── homepage/     heals-dev/homepage
   ├── sdk-go/
   ├── sdk-py/
   └── sdk-rs/
   ```

4. History was kept when splitting: `docs` and `homepage` were extracted with
   `git subtree split`; `app` is the original repository with those two folders
   removed.

## Consequences

- Each part can be versioned, reviewed and released on its own; the website
  and docs can change without touching the code.
- A change that spans repos (a protocol change plus its docs) becomes two
  commits in two repos. Cross-references use repo-relative names
  (`heals-dev/docs: 14-protocol.md`).
- The protocol lives in `app/protocol` for now. When the first SDK repo needs
  it, it may move to its own `heals-dev/protocol` repo so SDKs depend on a
  small module rather than the whole app.
- The Kubernetes label uses `heals.dev`, assuming that domain; it is a single
  constant if the domain differs.
