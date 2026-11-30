# Ops agent — build plan

Spec: [`../spec/ops-agent.md`](../spec/ops-agent.md). Status: 🔵 **DRAFT, awaiting
sign-off — nothing in this plan is built** (checked 2026-10-17: no `opsro`/`opsagent` role,
no playbook, nothing in `site.yml`). Listed in [`roadmap.md`](roadmap.md) as provisional
"Phase 12"; the number is confirmed on approval.

Order is by risk: prove the unknowns, then read-only, then write paths. Each phase ends
with the agent useful and safe at that tier. All deploys via Gitea PR → CI → merge; no
hand-run ansible.

## 12a — Spike (no repo changes)

Goal: retire the unverified items before any role is written.

- On the user's laptop/cmp01 scratch container: `claude setup-token`; run
  `claude -p` with `CLAUDE_CODE_OAUTH_TOKEN` in an unprivileged Linux container.
- Confirm: current terms for personal automated use; `--resume` across runs;
  `--permission-prompt-tool` end-to-end with a toy MCP; real flag names from
  `claude --help`; native sandbox under bubblewrap in the container; pinnable patched
  version; typical subscription cost of a diagnosis session.
- Output: short findings note + go/no-go. **If subscription use is not permitted or
  sandbox cannot run, stop and re-decide (API key, or host-level sandbox).**

## 12b — Foundations & observe tier

- `opsro` system role: forced-command wrapper + verb allowlist + per-host key
  (managed hosts); tests that disallowed verbs and injection-shaped args are refused.
- `opsagent` role on cmp01: container, egress rules, workspace clone timer, `state/`
  volume, second Telegram bot, `opsagent-bridge` (poll, allowlist by user ID, queue,
  `--resume`, `/new /cancel /status /who`, audit log, ntfy mirror).
- `OPS.md` + `--append-system-prompt`; wiki-search helper; Beszel/Kuma read tokens.
- Registration checklist items (Kuma heartbeat, Homepage, restic, docs).

Acceptance: from phone — "why is X unhealthy?" returns a correct diagnosis using only
tier 0; messages from any other Telegram user are ignored; `master` and secrets are
unreachable (negative tests documented).

## 12c — Propose tier (PRs)

- Gitea user `opsagent`, branch protection on `master`, token scoped to repo.
- Agent can edit a branch, push `opsagent/*`, open a PR with a description of the
  diagnosis. CI dry-run (`pr-dryrun.yml`) runs as usual; PR link sent to Telegram.

Acceptance: "fix the nzbget timeout" yields a PR you can merge from the phone; CI
deploys it normally.

## 12d — Act tier (approvals) & alerts

- `ops-act` wrapper (restart container/unit, queue-aware for arr) on a separate key.
- Approver MCP + Telegram inline buttons; timeout ⇒ deny; approval text built from the
  literal command.
- n8n branch → `POST /alert`; dedup + rate limit; "investigate and offer" behaviour.
- Red-team pass: feed injection strings through logs and alert text; verify nothing
  mutates without an Approve and the prompt shows the real command.

Acceptance: an alert arrives, the agent diagnoses, offers a restart, executes only
after Approve; an injected log line cannot trigger an action.

## 12e — Optional / later

- Web chat UI behind Authentik (only if Telegram + terminal prove insufficient).
- Qwen on omlx as alert pre-triage to save subscription usage.
- Token-expiry automation; scheduled "morning homelab check".
- Mirror the finalised docs into the Psyduck vault (`obsidian-vault-docs`) and the
  homelab wiki.

## Delegation (per working agreement)

Spec/design/review by Opus; implementer (Sonnet) per phase, against these written
specs: `opsro` role; `opsagent` role+compose; bridge service + tests; approver MCP;
n8n workflow branch. Scout for host-state checks. Opus reviews every diff and runs the
red-team in 12d.

## Open decisions for the user

1. Host: cmp01 (recommended) vs ctl01.
2. Autonomy for v1: tiers 0–2 as specced, or stop at 0–1 (observe + PRs) first.
3. Second Telegram bot (recommended) vs reusing the alert bot.
4. Go/no-go gate after 12a before any role work.
