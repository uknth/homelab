# Ops agent (`opsagent`)

Status: 🔵 net-new — **DRAFT, awaiting sign-off.** Nothing here is built (checked
2026-10-17: no `opsro`/`opsagent` role or playbook exists). Build order: [`../plan/ops-agent.md`](../plan/ops-agent.md); roadmap
entry: Phase 12 in [`../plan/roadmap.md`](../plan/roadmap.md).

A resident agent that knows the homelab, reachable from a phone over Telegram, that
can diagnose faults and fix them — without the laptop being open.

Unlike `researchd` ([research.md](research.md)), this agent **does choose its own
actions**. That is the whole point of it, and it is why the security section comes
first.

## The security argument first

`researchd` is safe because the model never picks an action. `opsagent` cannot claim
that. Its inputs include container logs, alert text and file contents — all
attacker-influenceable (a hostile string in a log line is a prompt injection). So the
defence is **what the agent is able to do, not what it is told**:

1. **Weak identity.** The agent holds no vault password, no `ansible_rsa.private`, no
   Gitea admin token, no `master` push right. A fully hijacked agent still cannot
   deploy, read secrets, or change production directly.
2. **Mutation only through a human gate.** Two paths change anything:
   - *Propose* — open a Gitea PR. CI dry-runs it; **the human merges**; the existing
     deploy pipeline applies it (consistent with "deploy via Gitea, not directly").
   - *Act* — a one-off command (e.g. restart a container) runs only after the human taps
     **Approve** in Telegram. The approval prompt is rendered by the bridge from the
     literal command, never from model prose, so injected text cannot disguise it.
3. **Narrow reads.** Observation goes through a read-only ops account with a forced
   command allowlist, not a shell.
4. **Only one human can talk to it.** Telegram messages are accepted solely from the
   configured numeric user ID. Everything else is dropped silently.
5. **Egress allowlist.** The container may reach `api.anthropic.com`/claude.ai, Telegram,
   Gitea, and the specific LAN endpoints it needs. No general web access; no
   `WebFetch`/`WebSearch` tools.
6. **Audit.** Every prompt, tool call, approval and result is logged to a file the agent
   cannot edit, and mirrored to ntfy `homelab-agent`.

Accepted residual risk: the agent can read anything the read-only allowlist exposes
(container logs, configs) and can leak it to the human's Telegram only. It has no path
to exfiltrate elsewhere (egress rule 5).

## Goals / non-goals

Goals: ask "why is Jellyfin down?" from a phone and get a diagnosis; say "fix it" and get
either a PR or an approval prompt; have the agent react to alerts; keep working when
the laptop is shut.

Non-goals (v1): autonomous unattended changes; broad SSH/sudo; web browsing; managing
`nas01`/`nas02`/`ha01`; replacing Ansible/GitOps; a custom web UI.

## Architecture

```
phone ── Telegram ──► opsagent-bridge ──► claude -p (pinned CLI, OAuth token)
                         │  ▲                 │  tools:
  n8n/ntfy alert ──POST──┘  │                 ├─ ops-ro  (SSH, forced-command allowlist)
                            │ approve/deny    ├─ gitea   (opsagent user → PRs only)
                    approver MCP ◄────────────┤  (--permission-prompt-tool)
                                              ├─ wiki    (vaultask search, read)
                                              └─ Read/Grep on /workspace (repo clone, ro)
```

| Component | What it is |
|---|---|
| **opsagent-bridge** | Small service (Python). Long-polls Telegram (outbound only — no inbound port, no webhook). One run at a time; others queue. Maps chat → Claude session ID for `--resume`. Exposes `POST /alert` (LAN, bearer token) for n8n. |
| **approver MCP** | Stdio MCP server spawned by `claude`, wired via `--permission-prompt-tool`. Forwards the exact tool call to the bridge, which sends an Approve/Deny inline-button message and returns the verdict. Timeout ⇒ deny. |
| **claude CLI** | Pinned version (must be past the sandbox-bypass fixes; see plan 12a). Auth: `CLAUDE_CODE_OAUTH_TOKEN` from `claude setup-token`. Run with `--output-format json`, `--max-turns`, an explicit `--allowedTools`/`--disallowedTools`, native sandbox on. |
| **workspace** | Read-only clone of the homelab repo (pulled on a timer), so `AGENTS.md` and `docs/` load as context; a persistent `state/` volume for session IDs, audit log, agent scratch notes. |
| **ops-ro** | New `opsro` account on managed hosts, shell replaced by a forced-command wrapper that allows a fixed verb list (`docker ps/logs/inspect/stats`, `systemctl status`, `journalctl -u`, `df`, `free`, `uptime`, `ss -ltn`, `zpool status` via nas where applicable). No sudo, no arbitrary args beyond validated container/unit names. |
| **gitea user** | `opsagent`, collaborator on the homelab repo with write to non-protected branches only. `master` protected (PR + human review). |

The brain is **Claude on the subscription via the `claude` CLI**, not the Agent SDK
(the SDK packages reportedly accept API-key auth only). Qwen on omlx (ai01) is optional
later for alert pre-triage; it is not on the critical path (Qwen3-30B-A3B is too weak
for multi-step infra repair).

### Where it runs: cmp01 (recommended)

| Host | For | Against |
|---|---|---|
| **cmp01** | 62 GB RAM, native Docker, Gitea on-box, runner has no fleet creds | media host; blast radius if container escapes (mitigated: unprivileged, no docker socket) |
| ctl01 | researchd pattern, Colima egress already built | 8 GB RAM / 4 GB VM; holds vault password + ansible key — wrong neighbour for an agent |
| util01 | n8n/ntfy adjacent | is the GitOps executor with vault + ansible key — worst neighbour |
| ai01 | next to omlx | macOS, no Docker, not a services host |

cmp01, as an unprivileged container with **no docker socket**, no host mounts except
the read-only workspace and its own `state/` volume.

## Interfaces

**Telegram (primary).** A *second bot* (own token), allowlisted by user ID. Messages are
free text; a few commands: `/status` (fleet summary), `/new` (fresh session), `/cancel`
(kill the running turn), `/who` (show tier & version). Replies are chunked; long output
is attached as a file.

**Alerts.** n8n's existing flow gains a branch: selected ntfy alerts (`homelab-alerts`)
`POST /alert`. The agent investigates read-only and replies with a diagnosis and an
offer ("open PR?" / "restart X?"). Rate-limited (N runs/hour, dedup per alert key) to
protect subscription limits.

**Web / terminal fallback.** v1: Tailscale SSH to the container and run interactive
`claude` in `/workspace`, or `claude remote-control` for a manual phone session
(human-interactive only — not an automation API). A self-built web chat behind
Authentik is deferred (plan 12e).

## Context the agent gets

- `AGENTS.md`, `docs/spec/*`, `docs/runbooks/*` via the workspace clone.
- Wiki: `vaultask` search at `search.puhome.net` (read-only token, via a small
  `wiki-search` helper tool).
- Live state: Beszel and Uptime Kuma read APIs, ntfy history — through `ops-ro` or
  read-only tokens, never write tokens.
- An `OPS.md` in the workspace (written for the agent): host table, tier rules, "never
  restart arr mid-download — check the queue first", "no hand-run ansible; PR only".

## Permission tiers

| Tier | Examples | Gate |
|---|---|---|
| 0 Observe | `ops-ro` verbs, repo/wiki reads, Kuma/Beszel reads | none |
| 1 Propose | edit workspace branch, `git push` to `opsagent/*`, open PR | none (human merges) |
| 2 Act | `docker restart <name>`, `systemctl restart <unit>` via a second forced-command wrapper (`ops-act`), arr-queue-aware | Telegram Approve per call |
| 3 Forbidden | vault, ansible-playbook, `master` push, sudo shell, file writes outside workspace/state, `WebFetch`/`WebSearch` | denied by config |

`ops-act` is a *separate* forced-command account/key from `ops-ro`, held only by the
approver path, so tier-2 power cannot be reached without passing the Telegram gate.

## Registration (per [AGENTS.md](../../AGENTS.md) checklist)

New role `roles/services/ai/opsagent/` (compose under `/opt/homelab/opsagent/`);
vars in `hosts/group_vars/all/vars.yml` (`opsagent_*`); vault entries
`vault_opsagent_telegram_token`, `vault_opsagent_telegram_user_id`,
`vault_opsagent_claude_oauth_token`, `vault_opsagent_gitea_token`,
`vault_opsagent_alert_token`; `playbooks/hosts/cmp01.yml` + `site.yml`; a new `opsro`
(and `opsact`) system role pushing the forced-command wrappers to managed hosts;
Uptime Kuma push/heartbeat monitor; Beszel (already on host); Homepage entry; restic
path for `state/`; egress rules in the role; entries in `services.md` and `roadmap.md`.

## Failure modes

| Failure | Behaviour |
|---|---|
| OAuth token expires (~1 year) | ntfy warning 30 d before; bridge replies "auth expired" |
| Subscription usage limit hit | bridge reports it and pauses alert-triggered runs |
| Bridge/container down | Kuma heartbeat alert via the normal ntfy→Telegram path |
| Agent wedged | `/cancel`; per-run `--max-turns` and wall-clock timeout |
| cmp01 itself down | agent is down with it — break-glass is the laptop / Tailscale SSH |

## Unverified (must be confirmed in the plan's spike)

- `claude -p` on a subscription token is permitted for personal always-on use under
  current Anthropic terms; actual usage-limit headroom.
- Flags: `--permission-prompt-tool` semantics, `--permission-prompts`, any `--sandbox`
  switch, session persistence across `--resume` in a container.
- Native sandbox works inside an unprivileged Linux container (bubblewrap needs user
  namespaces).
- A patched CLI version is available and pinnable.
