# 24 — Installation

Status: built and released in heals-dev/app v0.1.0 (14 Dec 2026): the
signed release images and chart, `heals init`, `heals doctor`, the Compose
setup (`deploy/compose`) and the Helm chart (`deploy/helm/heals`), each run
end to end from the published release. The air-gapped bundle is built
(`deploy/airgap`, from the next release on). The packages and the Ansible
role are design only.
The roadmap's release section ([06](06-roadmap.md)) set the shape. The
principle is [ADR-0015](adr/0015-signed-releases.md): nothing is released
unless it is signed and verifiable.

## Shape

One page, with one recommended way to try heals, then one path per kind of
setup. The same three steps run through every path:

1. **Verify** what you are about to run: `cosign verify` on the image, or the
   bundle's signature offline. Then run it by digest, never by tag.
2. **`heals init`** writes the whole configuration into one folder: a CA,
   certificates, the step-signing key, the intent log key, ingest tokens,
   approvers and the healer's environment. Every path consumes that folder
   unchanged.
3. **`heals doctor`** checks the running healer. Every path ends with it, and
   an install isn't done until every line is `pass` (or a `skip` that says
   why).

A path only decides where the healer and its Postgres run, and how the
folder from step 2 reaches them.

| Path | For | Status |
|---|---|---|
| [Try it](#try-it) | A first look on a laptop | Built: `playground.sh` in heals-dev/cookbooks |
| [Single host](#single-host-docker-compose) | A small team, one VM | Released: `deploy/compose` |
| [Kubernetes](#kubernetes-helm) | Clusters | Released: `deploy/helm/heals` |
| [Air-gapped](#air-gapped-bundle) | No internet | Built: `deploy/airgap` |
| [Packages](#later-packages-and-ansible) | VMs without containers | Later |
| [Ansible](#later-packages-and-ansible) | Fleets | Later |

## What `heals init` writes

`heals init --out heals` writes one folder. Every subfolder is 0700, and
every file that holds a secret is 0600, created owner-only before it is
renamed into place. `--plan` prints what it would create, keep and update
without writing anything; `--plan --json` prints the same for agents and
review. A second run in the same folder adds patients, senders and approvers,
and never overwrites a key. It writes a file only when its content changes.
A run with nothing new leaves the CA copies, `approvers.json`, `healer.env`
and `operator.env` as they are, with the same bytes and mtime. So a running
container that bind-mounts them (Docker Desktop) keeps seeing them. An
approver keeps its salt and hash in `approvers.json` while they still match
its token, name and roles.

| Path | Goes to |
|---|---|
| `ca/` | Nowhere. The CA key and the policy key stay with the operator, for later runs of `heals init` and `heals policy sign`. |
| `healer/` | The healer, read-only at `/etc/heals`: its certificate, `ca.crt`, the ML-DSA-87 step-signing key, `approvers.json` (hashed tokens), and the healing policy: `policy.json`, its signature and the policy public key ([ADR-0016](adr/0016-signed-policy.md)) |
| `healer.env` | The healer's environment: listeners with TLS, the intent log key, ingest tokens, `HEALS_APPROVERS_FILE`, `DATABASE_URL` and `HEALS_DB_CA` |
| `probes/` | The probes: a certificate per patient, heal-k8s's, `ca.crt`, and `healer.pub.json`, the healer's public key that probes pin |
| `tokens/` | The people and senders they name: one ingest token per sender, one personal token per approver |
| `operator.env` | The `heals` CLI on the operator's machine: `HEALS_URL`, `HEALS_CA` and `HEALS_TOKEN_FILE` |
| `heals-init.json` | Stays in the folder: what was asked for, so the next run can extend it |

The healer imports the approvers in `approvers.json` at each start, but only
those it doesn't have yet. An approver it already has is left as it is, so a
token revoked since never comes back.

## Verify before you run

Release tags exist only on digests that were signed, attested and verified
in the release workflow (ADR-0015). To check one yourself:

```sh
tag=v0.1.0
id="https://github.com/heals-dev/app/.github/workflows/release-images.yml@refs/tags/$tag"
issuer=https://token.actions.githubusercontent.com
cosign verify docker.io/milsiz/heals-healer:$tag \
  --certificate-identity "$id" --certificate-oidc-issuer "$issuer"
cosign verify-attestation --type spdxjson docker.io/milsiz/heals-healer:$tag \
  --certificate-identity "$id" --certificate-oidc-issuer "$issuer"
cosign verify-attestation --type slsaprovenance1 docker.io/milsiz/heals-healer:$tag \
  --certificate-identity "$id" --certificate-oidc-issuer "$issuer"
```

`milsiz/heals-k8s` is checked the same way. The first command prints the
digest; run that digest (`docker.io/milsiz/heals-healer@sha256:...`), not
the tag. To accept any release rather than one tag, use
`--certificate-identity-regexp` on `refs/tags/v`.

On Kubernetes, the cluster can enforce the same check at admission: a
Kyverno `ImageValidatingPolicy`, or the Sigstore policy-controller, that
admits `milsiz/heals-*` only with a signature from that workflow identity.
The chart doesn't install either; the install page shows the policy.
Air-gapped installs verify a key-based signature instead (below).

## Try it

The polyglot shop on kind or k3s ([20](20-playground.md)), with a healer,
all from heals-dev/cookbooks:

```sh
./playground.sh up            # build, cluster, healer, deploy; waits until orders flow
recipes/bad-deploy/run.sh     # break something, watch heals fix it
./playground.sh down
```

The playground makes its own development certificates and runs the healer
from source. It is for looking, not for production. Today it ends with the
recipe's own checks. Once the images are published, it will run the
released images and end with `heals doctor --rpc ... --smoke` like the
other paths.

## Single host (Docker Compose)

`deploy/compose` holds the healer and Postgres 17, both pinned by digest.

- **Database.** The healer runs in Postgres' network namespace. Postgres
  listens on 127.0.0.1 only, so the healer reaches it over loopback: the
  healer refuses plaintext to any other host, and nothing else can reach
  the database. No database certificate is needed.
- **Configuration.** `healer.env` is the `env_file`, and `healer/` is
  mounted read-only at `/etc/heals`. Nothing else from the folder is
  mounted.
- **Hardening.** Both containers run as non-root users (10001 and 70), with
  a read-only root filesystem, no capabilities and `no-new-privileges`.
  Each has a healthcheck: the healer's is the image's own,
  `bin/healer rpc 'Healer.Release.health()'`.
- **Ports.** Only the probe link (7443) and HTTP ingest (7480) are
  published. The approvals API (7490) is published on 127.0.0.1 only, and
  only with `compose.operator.yaml`, for the CLI on the host.

```sh
umask 077; mkdir -p heals && openssl rand -hex 32 > heals/db.password
heals init --out heals --yes --name healer.example.com --name localhost \
  --patient checkout --sender alertmanager:checkout --approver alice \
  --database-url "ecto://heals:$(cat heals/db.password)@127.0.0.1:5432/heals"
sudo chown -R 10001:10001 heals/healer && sudo chown 70:70 heals/db.password   # Linux
echo HEALS_HEALER_IMAGE=docker.io/milsiz/heals-healer@sha256:... > .env
docker compose -f compose.yaml -f compose.operator.yaml up -d
set -a; . heals/operator.env; set +a; export HEALS_URL=https://localhost:7490
heals doctor --rpc 'docker compose exec -T healer /app/bin/healer rpc' --smoke --patient checkout
```

On Linux, the mounted files keep their modes, and only their owner changes
to the container's user. Docker Desktop maps ownership itself. Upgrades,
backups, adding a patient and uninstalling are in `deploy/compose/README.md`.

## Kubernetes (Helm)

`deploy/helm/heals` deploys the following:

- **The healer.** A StatefulSet with one replica. Its database is an
  external Postgres over verified TLS, or, for trials, a bundled one: a
  native sidecar on loopback with a volume.
- **heal-k8s.** One Deployment, with the rules of
  `probes/heal_k8s/deploy/rbac.yaml` as two ClusterRoles. Each patient
  namespace listed in `healK8s.patients` gets RoleBindings; there is never
  a ClusterRoleBinding. `remedies: false` binds only the watch role.
- **Secrets by name.** The chart never makes a Secret and never takes one
  in values. The operator loads `heals init`'s folder with
  `kubectl create secret`: the healer's TLS, its keys (signing key and
  `approvers.json`), `healer.env` as an env Secret, and heal-k8s's TLS.
  `healer.pub.json` goes into a ConfigMap. The chart lays them out at the
  paths `healer.env` expects, and sets every path and listen address
  itself. Optionally, cert-manager makes the two certificates; the
  signing key, tokens and approvers still come from `heals init`.
- **Hardening.** NetworkPolicies deny by default: ingest and the approvals
  API admit no one until values name peers, and heal-k8s may reach only
  DNS, the healer and the API server. Every container runs as non-root
  with a read-only root filesystem, no capabilities and RuntimeDefault
  seccomp; resources are set; the healer mounts no service account token.

The healer's certificate must name its Service, so `heals init` gets
`--name heals-healer.<ns>.svc` (cert-manager adds those names itself).
heal-k8s is told exactly which patients it speaks for, through
`HEALS_MULTI_PATIENT_PROBES=k8s:<patients>` rather than `k8s:*`.

```sh
helm install heals deploy/helm/heals -n heals -f values.yaml
kubectl -n heals port-forward svc/heals-healer 7490:7490 &
heals doctor --rpc 'kubectl -n heals exec -i heals-healer-0 -c healer -- /app/bin/healer rpc' --smoke --patient checkout
```

The chart itself is released under ADR-0015 as an OCI artifact
(`oci://docker.io/milsiz/heals-chart`), signed and verified before it is
tagged. High availability (more than one healer) comes later.

## Air-gapped bundle

There is one tarball per release and CPU architecture,
`heals-<version>-airgap-<arch>.tar` (amd64, arm64), attached to the GitHub
release with its signature (`.sigstore.json`). One per architecture keeps it
near 220 MB: the official Postgres index alone spans many platforms. It
holds:

- each image for that architecture as an OCI layout (`images/`): the healer
  (with the `heals` CLI), heal-k8s, patient_zero, and the Postgres image the
  Compose file and the chart pin;
- the multi-arch index each came from, byte for byte (`index/`), so the
  platform image can be traced to the digest that was signed (for Postgres,
  to the pinned digest);
- the heals images' signed SBOMs and provenance (`attestations/`);
- the Helm chart, the Compose files, `DIGESTS` and `SHA256SUMS`.

**Signed keyless, decided 14 Dec.** The bundle is signed like everything
else: keyless, by the release workflow's identity on the tag, with no
long-lived key to keep or rotate (this replaces the earlier key-based
plan). The workflow builds it only from images, attestations and a chart
that verify, signs the tarball, verifies the signature, and only then
attaches it. The operator verifies on the connected side, before carrying
it across, then checks every file inside:

```sh
cosign verify-blob heals-$v-airgap-amd64.tar --bundle heals-$v-airgap-amd64.tar.sigstore.json \
  --certificate-identity https://github.com/heals-dev/app/.github/workflows/release-images.yml@refs/tags/$v \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
tar -xf heals-$v-airgap-amd64.tar && cd heals-$v-airgap-amd64 && sha256sum -c SHA256SUMS
while read -r name src index platform tag; do
  skopeo copy --preserve-digests "oci:images/$name:$tag" "docker://registry.internal/heals/$name:$tag"
done < DIGESTS
```

Inside, `cosign verify-blob --offline` works too, with a Sigstore trust
root the operator fetched on the connected side, never one from the bundle.
Then the Compose path (`HEALS_HEALER_IMAGE`, `HEALS_POSTGRES_IMAGE`) or the
Helm path (`images.*.repository` and `images.*.digest`, `imagePullSecrets`)
runs from the internal registry, by digest, and ends with `heals doctor`.
`deploy/airgap/README.md` has the steps; `tools/release/airgap-bundle.sh`
builds it. To sign a local registry's copy with your own key,
`tools/release/sign-and-sbom.sh` still does that.

Remedy packs and vulnerability data will ship as signed update bundles the
same way ([08](08-licensing-and-distribution.md)).

## Later: packages and Ansible

- **Packages.** deb and rpm packages for the current Ubuntu LTS, Debian and
  RHEL 9 clones, plus a signed tarball for everything else. Each contains
  the release under `/opt/heals`, a `heals` system user and a systemd unit:
  - the unit reads `/etc/heals/healer.env` (`heals init --out` there; its
    `healer.env` is already an `EnvironmentFile`);
  - it runs with `ProtectSystem=strict`, `NoNewPrivileges` and an empty
    `CapabilityBoundingSet`.

  Packages are signed (repository metadata and the files themselves), and
  their checksums are in the release's signed `SHA256SUMS`. Postgres comes
  from the distribution.
- **Ansible.** An idempotent role that installs the package or the Compose
  setup, runs `heals init --plan --json` to show the change, then
  `heals init --yes`, starts the healer and fails the play unless
  `heals doctor --json` has no `fail`. Other tools follow if design partners
  ask for them.

Both end with `heals doctor`, like every other path.

## `heals doctor`

doctor's first checks go through the approvals API, using `operator.env`:

- `/healthz` on the API and on ingest;
- the healer's certificate: its chain against `HEALS_CA`, its name, the
  identity `spiffe://heals.dev/healer`, and its expiry;
- the token signs in, which also shows the database answers;
- the state of the kill switch.

With `--rpc`, doctor also asks the healer itself through its release
(`docker compose exec`, `kubectl exec`, or `bin/healer rpc` on the host).
Distributed Erlang listens only on loopback inside the container, so this
works only from where the healer runs. These checks cover:

- the intent log's chain, and its head, which you keep elsewhere as
  `HEALS_INTENT_LOG_ANCHOR`;
- whether the signing key is loaded;
- the linked probes;
- each listener's TLS.

`--smoke` makes one read-only round trip through a linked probe; nothing
changes. Any `fail` exits non-zero, and `--json` gives the same lines to
agents.

## Agents use the same tools

The `heals-deploy` skill in heals-dev/skills installs heals the way a person
does, with the same commands and no side channel:

1. It asks where heals should run and which path fits.
2. It runs `heals init --plan --json` and shows the plan. Nothing is written
   until the person approves.
3. It runs `heals init --yes` with the approved flags. Secrets stay in files
   at 0600: the skill reads paths, never token values, and never prints a
   token.
4. It verifies the images with `cosign verify` and uses the digest it
   printed. It stops if verification fails.
5. It follows the chosen path: the Compose README or the chart's.
6. It runs `heals doctor --json` and reports each line. A `fail` stops the
   skill, which explains the failure rather than working around it.

`heals-verify` then breaks something on purpose and checks that heals fixed
it, on the playground or on a patient the person names. Agent and person
use the same verification, the same plan and the same doctor, so there is
nothing an agent can install that a person couldn't check the same way.
Until the paths here are released, the skill follows the app README.

## Decided (13 Dec 2026)

- **The CLI ships inside the healer image:** `docker run milsiz/heals-healer
  heals init|doctor`, nothing else to install. A Homebrew formula may follow.
- **`heals init` makes the database password** (`db/password`, 0600, and the
  matching `DATABASE_URL`) for the bundled database; `--database-url` and
  `--db-ca` select an external one.
- **`heals init --k8s-namespace <ns>` writes the Kubernetes Secrets and
  ConfigMap** the Helm chart expects into `k8s/`, and adds the in-cluster
  names to the healer's certificate: `kubectl apply -f heals/k8s/`.
- **Compose needs no `chown`:** files are Compose secrets with the right owner
  inside the containers; the healer runs with a read-only root filesystem.
- **The Helm chart** is published as `oci://docker.io/milsiz/heals-chart`,
  under the same gate as the images (ADR-0015).
- **`heals doctor --smoke`** runs a real, harmless heal end to end (a no-op
  remedy only `doctor` can trigger, at most once per patient every 10
  minutes) once a probe that offers it is linked.

## Open questions

- **Certificate reload.** Today rotated certificates need a restart (the
  chart's `healer.restartToken`); reloading them live is later work.
