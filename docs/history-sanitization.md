# Repo Post-Mortem & History Sanitization — 2026-12-18

Repository: `deterministic-agent-sandbox-stanok` — the **stanok machine** (a Claude Code
agent harness on a local model, k8s-Job-bounded). This file is the post-mortem of how
its git history was sanitized and consolidated for publication.

## Why

The working history had grown to **694 commits**: development waves, accept-fixtures,
internal verdict notes, chore noise and domain-code payloads. Reviewing ~700 commits for
leaks one by one is not feasible — so instead of auditing every commit, the entire
history was **consolidated into a single clean snapshot commit** after a full-history audit.

## Audit results (full history, all 694 commits, all blobs)

| Check | Result |
|---|---|
| Private keys (`BEGIN * PRIVATE KEY`) in any blob | **none** |
| API keys / tokens / passwords | **none** (`ANTHROPIC_API_KEY: ""`, `ANTHROPIC_AUTH_TOKEN: "local-dummy"` — placeholders) |
| Personal e-mails | **none** (synthetic author only) |
| local-host home paths (`/home/<operator>/...`, blobs + commit messages) | found in ~25 commits → **scrubbed** (`git filter-repo --replace-text` + `git filter-branch --msg-filter`); residual count after scrub: **0** |
| Domain-code payload commits (unpushed fireline wave CC-319..325, 15 commits) | **dropped** from `main` per the standing policy: *machine domain code is not published* |
| LAN defaults (`192.168.*`) in `launcher/config.py` / netpol templates | kept — private-range infra defaults, overridable via `STANOK_*` env, not secrets |

## Consolidation

```mermaid
flowchart LR
    A["694 commits<br/>(waves, fixtures, chore noise,<br/>domain payloads)"] --> B["Audit:<br/>keys / tokens / emails /<br/>personal paths"]
    B --> C["Scrub: /home/... paths<br/>filter-repo + filter-branch"]
    C --> D["Drop 15 unpublished<br/>domain-payload commits"]
    D --> E["Squash: 1 snapshot commit<br/>(git orphan branch)"]
    E --> F["Force-push to<br/>GitHub + Gitea"]
    D -. "preserved locally" .-> G["backup branches/tags<br/>lab/fireline-raw,<br/>backup/pre-squash-20261218"]
```

After consolidation `main` is **exactly one commit**: the full clean infrastructure
snapshot (`launcher/`, `k8s/`, `hooks/`, harness tests, docs) with no development
chatter and no host-specific residue.

## Verification

```bash
git rev-list --count main          # 1
git log -p main | grep -c "/home/[a-z]"    # 0 (no home-dir paths anywhere in history)
git status -sb                     # clean, main == github/main == origin/main
.venv/bin/python -m pytest launcher/tests_harness -q   # harness stays green
```

## Rollback

Pre-consolidation history is preserved locally (not published):

* branch `backup/pre-squash-20261218` — full 694-commit scrubbed history
* branch `lab/fireline-raw`, tag `backup/fireline-raw-20261218` — the raw fireline wave

To restore: `git reset --hard backup/pre-squash-20261218` + force-push (operator decision).
