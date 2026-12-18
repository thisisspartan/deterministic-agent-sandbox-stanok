# stanok — a deterministic Claude Code machine on a local model

**One sentence:** you give stanok a text *ticket*, it runs one autonomous
Claude Code session against your local model inside a locked-down Kubernetes
Job, verifies the result itself, and publishes a machine-readable verdict to
`evidence/<label>/summary.json`.

stanok is **infrastructure only**: it is a pluggable submodule you drop into any
project. The project's own code, tickets and docs live in the parent repo.
Domain payloads produced by the machine are deliberately **not published** here
(policy: *machine domain code is not published* — see
[`docs/history-sanitization.md`](docs/history-sanitization.md)).

---

## How a run works

```mermaid
flowchart LR
    T["📄 ticket.md"] --> L["launch.sh"]
    L --> R["Runner<br/>launcher/"]

    subgraph host["Host machine"]
        L; R
        G["Fail-closed gates<br/>clean tree, zones, labels,<br/>role-leak, hidden files"]
        R --- G
    end

    R -- "tree + ticket<br/>(git archive → ConfigMap)" --> W

    subgraph cluster["k3s cluster (the ONLY runtime)"]
        W["Worker Job<br/>one Claude Code session<br/>TDD loop, local model"]
        F["Fresh-check Job<br/>tests re-run<br/>no network at all"]
        NP["NetworkPolicy<br/>only the model server<br/>and Opik reachable"]
        W -. bounded by .- NP
    end

    W -- "evidence + changes.patch<br/>(one nonce-marked payload)" --> V
    V["Host verdict pipeline<br/>contract recompute + fresh check"] -- "clean" --> P["📦 evidence/&lt;label&gt;/<br/>summary.json"]
    V -- "patch lands on the<br/>live tree only when clean" --> LIVE["your working tree"]
```

### The sequence of one run

```mermaid
sequenceDiagram
    participant O as Operator
    participant H as Host Runner
    participant W as Worker Job (Pod)
    participant V as Verifier (run.sh)
    participant F as Fresh Job (no net)

    O->>H: ./launch.sh run ticket.md label --follow
    H->>H: gates (rc=13/15/16/21/22/24/26/27)<br/>+ cluster preflight
    H->>W: transport: tree copy + ticket
    loop TDD turns (max: local retries)
        W->>W: Claude turn (SDK session)
        W->>V: scripts/run.sh test --all (PostToolUse hook)
        V-->>W: red → next retry turn<br/>green → done
    end
    W-->>H: payload: evidence + changes.patch
    H->>H: contract recompute on a scratch tree<br/>(protected files vs pre-run snapshot)
    H->>F: fresh Job re-runs the suite on the final tree
    F-->>H: green / FAIL
    H->>O: evidence/label/summary.json (host-issued verdict)
    H->>H: patch applied to the live tree<br/>only on a clean verdict
```

### Who decides the verdict

The worker Pod **never judges itself**. The host issues the final verdict from
two independent checks the Pod cannot influence:

```mermaid
flowchart TD
    A["Worker's summary"] --> C{"Contract intact?<br/>protected files == snapshot,<br/>tests/ + src/ contain only<br/>declared new files"}
    C -- "violated" --> CF["CONTRACT-FAIL"]
    C -- "intact" --> B{"Fresh Job green?<br/>(suite re-run, no network)"}
    B -- "no" --> FF["FRESH-FAIL"]
    B -- "yes" --> D["Worker's claim passes through<br/>CLEAN-FIRST / PASS-AFTER-LOCAL-RETRY / ..."]
    CF --> P["priority: CONTRACT-FAIL > FRESH-FAIL > worker's claims"]
    FF --> P
    D --> P
```

**What PASS means (and doesn't):** `verifier=PASS` says the reference test
suite is green on the final tree and the tree matches the ticket's declared
contract. It does **not** certify the implementation is correct — that is the
ticket's acceptance criteria, a human concern.

---

## Quick start

Requirements:

* **k3s + kubectl** — the only runtime (`STANOK_RUNTIME=docker` is refused,
  rc=16). The machine image bakes in Node.js + a pinned patched Claude Code
  CLI; the tree reaches the Pod as a transport copy (no host bind-mounts).
* **A local Anthropic-compatible inference server** (`STANOK_SERVER_URL`,
  e.g. llama-server).
* The parent repo must **not** contain a `CLAUDE.md` above this repo
  (otherwise the machine auto-loads it — role leak, refused rc=24).

```bash
./setup.sh            # .venv + claude-agent-sdk + CLI staging + machine image
bash hooks/doctor.sh  # doctor checks (pytest) — all must pass
```

## Running

```bash
./launch.sh run <ticket.md> <label> [--follow] [--local-retries N]
./launch.sh status <label>             # JSON: running/dead/done/missing
./launch.sh wait <label> [--timeout N] # block until terminal (124 at the 45-min cap)
./launch.sh stop <label>               # interrupt a running run
```

* Tickets resolve against three bases (project root → machine root → as given),
  so from the project root the canonical call is `./stanok/launch.sh tickets/x.md <label>`.
* `--follow` is the only background flag: detach, then block until terminal.
* Exit codes of `run`/`wait`/`--follow`: `0` on **any** terminal state
  (done/dead/missing — including a failed run), `124` at the time cap.
  **Always read the verdict from `evidence/<label>/summary.json`, never from
  the process exit code.**
* The agent does **not** commit. You commit; the dirty-tree gate (rc=22) means
  a run only starts on a clean tree, and the Pod works on a copy — your live
  tree is untouched until a clean verdict applies the patch.

## Exit codes (the `rc` field of summary.json)

| rc | Meaning |
|----|------------------------------------------------------------------|
| 1  | defect: retries exhausted / contract violation |
| 13 | ticket problem: not found, header parse error, protected/zone edit refusal, symlink in a writable zone |
| 15 | invalid label |
| 16 | ENV-FAIL: infrastructure unavailable (cluster preflight, missing test runner, fresh check unavailable) — call the human |
| 17 | background child died before writing its `.running` marker |
| 20 | inference server unavailable / context window too small |
| 21 | lock held by another run of the same repo |
| 22 | dirty machine tree — commit or stash first |
| 24 | role leak: a `CLAUDE.md` above this repo |
| 26 | hidden/temp files inside src/tests/docs/scripts |
| 27 | test-config files under `tests/` |

## Configuration (all via env)

| Variable | Default | What it sets |
|---|---|---|
| `STANOK_SERVER_URL` | `http://127.0.0.1:8080` | inference server (MODEL_IP for the NetworkPolicy is derived from it) |
| `STANOK_MODEL` | `qwen3.8-flash-next-iq3_xxs` | local model |
| `STANOK_CLAUDE_BIN` | `claude` (from PATH) | claude-code binary |
| `STANOK_PY` | `<repo>/.venv/bin/python` | host-side Runner python |
| `STANOK_REPO` | `<repo>/stanok` | machine root override |
| `STANOK_LOG_DIR` | `/tmp/stanok-logs` | session logs + Pod-side evidence staging |
| `STANOK_LOCAL_RETRIES` | `2` | in-session retry turns on verifier FAIL |
| `STANOK_REQUIRED_WINDOW` | env (`$TOK`) | preflight: minimal server `n_ctx` (rc=20 below) |
| `STANOK_SKIP_SERVER_CHECK` | unset | `1` — skip the `/props` preflight |
| `STANOK_RUNTIME` | `k8s` | the only value accepted besides `docker`, which is refused (rc=16) |
| `STANOK_DOCKER_IMAGE` | `stanok-machine:latest` | machine image (resolved by digest via the registry) |
| `STANOK_OPIK_URL` | `http://localhost:8080` | Opik backend (host-side trace-count telemetry) |
| `STANOK_OPIK_HOST_IP` / `STANOK_OPIK_BACKEND_IP` | private-range defaults | rendered into the NetworkPolicy by `launcher/netpol.py` — never hardcoded in the template |

These are **mechanism defaults, not a deployment**: every address is
overridable and nothing pins a concrete cluster.

### Network boundary

The worker Job is bounded by a NetworkPolicy rendered from
`k8s/networkpolicy.yaml.tmpl`: **only the model server and the Opik backend
are reachable** — no internet, no other host services. The fresh-check Job
runs with a deny-all network. The rendered manifest is pinned by harness tests
and probed live by `infra/netpol-smoke.sh`.

## Triage a failed run (in this order)

1. `evidence/<label>/summary.json` — `rc`, `verifier`, `probe_result`,
   `failures`/`errors`.
2. The rc table above; gate order lives in `launcher/cli.py` (`_launch_gates`).
3. `/tmp/stanok-logs/<label>.launch.log` — read it only when `summary.json` is
   missing (an aborted run).

Known environment quirks, not defects: Docker-dependent doctor tests skip when
the host has no Docker; the `jq` stack needs `jq` installed (rc=6 otherwise);
tests requiring the supervisor zone skip in a bare clone.

## Repository layout

```
launch.sh                     — thin shim → launcher/stanok.py (entry shell)
launcher/                     — the Runner: cli/gates/ticket/zones/k8s/netpol/
                                pod_runner/session/verify/summary/opik/config/
                                exitcodes/plan/logs + tests_harness/ (tests
                                including the doctor checks)
k8s/                          — namespace, worker/fresh Job + NetworkPolicy templates
hooks/doctor.sh               — pytest wrapper (all doctor checks)
scripts/run.sh + stacks/      — the test-runner contract + stack registry
.claude/settings.stanok.json  — machine tool permissions (network boundary is
                                the NetworkPolicy, not settings)
CLAUDE.md                     — the machine role (auto-loaded in its session)
Dockerfile, setup.sh, locks   — hermetic machine image + environment deployment
docs/                         — this post-mortem and machine docs
```

## Deeper reading

* **[`ARCHITECTURE.md`](ARCHITECTURE.md)** — the one-page map: the gate chain,
  module ownership, verdict integrity spec (T3), coupling decisions, and the
  "where to change what" guide.
* **[`docs/history-sanitization.md`](docs/history-sanitization.md)** — repo
  post-mortem: how the 694-commit development history was audited, scrubbed of
  host-specific residue and consolidated into the single clean snapshot this
  repo ships.
