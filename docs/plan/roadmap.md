# Roadmap

Build-out phases for v3, in dependency order. Status reflects what's actually wired into
`site.yml` and present under `roles/`. Update this doc as phases complete.
*Last audited against the code: 2026-10-17 (master @ `1933dfa`).*

> **Resuming?** Start with [`../HANDOFF.md`](../HANDOFF.md) — the latest context dump
> (tag `v3.0.0`, last rewritten 2026-09-09). It **predates phases 8–11 and the October
> work** (its "Phase 8 next" is stale): where the two disagree, this roadmap wins.
> The runbook index is [`../runbooks/README.md`](../runbooks/README.md).

## Prerequisites (not phases, but blockers)

- [x] **Fleet bootstrap (`init.yml`)** — DONE 2026-08-22. The `ansible` user exists on all
      five managed hosts with NOPASSWD sudo and the `keys/ansible_rsa.private` key installed;
      `ansible managed -m ping` is green and sudo resolves to root everywhere. Vault password
      file (`~/.config/homelab/.vault_pass`) and vault keys (`vault_public_key`,
      `vault_sudo_password`, `vault_truenas_api_key`) all in place.
- [x] **TrueNAS API** — `vault_truenas_api_key` verified against `https://10.0.2.6/api/v2.0/` (SCALE 25.10); NFS export managed via `services/storage/truenas_nfs` (phase 3).
- [x] **Mixed Debian releases** — `util01` is Debian 13 (trixie); `gw01`/`cmp01` are Debian 12
      (bookworm). `system/apt` and `system/docker` resolve the codename dynamically (verified on
      both in phase 1).
- [x] **ctl01 IP** — DONE 2026-08-30. Reserved `10.0.2.4` in Omada; inventory updated and
      reachable as `ansible@10.0.2.4`.
- [x] **Git remote** — `origin` is now **Gitea** on cmp01 (`git@ssh.git.puhome.net:uknth/homelab.git`). `git.sr.ht` and GitHub are push-mirrors only, driven by `.gitea/workflows/mirror.yml` on every push to master (see [gitops](gitops.md#mirroring)).

## Phases

| Phase | Scope | Status |
|---|---|---|
| 0 | Spec & plan rewritten to real hardware; `hosts/hosts.yml` corrected; `user`/`media_gid` defined; Immich/Vaultwarden dropped | 🟢 done (this pass) |
| 1 | `system/` bootstrap (all Linux): ansible_user, hostname, apt, ntp, docker, **unattended_upgrades**, beszel_agent. (Tailscale is NOT here — it's gw01-only, phase 2.) | 🟢 built + run on gw01/cmp01/util01 (2026-08-22). All roles graduated out of `archive/`. NTP is native timesyncd; Docker codename-dynamic (verified on bookworm + trixie); beszel_agent guarded on hub key (activates phase 4). Idempotent, live gw01 DNS undisturbed. |
| 2 | `gw01`: **Tailscale subnet router** (10.0.2.0/24, the only TS node), Blocky (local + fallback, blocking off), nginx + `*.puhome.net` wildcard + **Authentik forward-auth snippet**, certbot (Cloudflare DNS-01); Pi-hole conditional-forward | 🟢 deployed 2026-08-22 — Blocky live; Tailscale up + advertising 10.0.2.0/24; wildcard `*.puhome.net` cert issued (auto-renew timer active); nginx native serving TLS (default-deny, vhosts added per-service in phases 4–5). **Manual follow-ups:** approve subnet route + disable key expiry for gw01 in Tailscale admin console; add Pi-hole conditional-forward on dns01. |
| 3 | **Storage**: NFS export managed via TrueNAS API (`services/storage/truenas_nfs`, restricted to cmp01); `system/nfs_mounts` mounts it at /mnt/media/data on cmp01 | 🟢 done 2026-08-22 — mount live (rw, fstab), uid/gid aligned to existing owner 1001 (not 1500); export idempotent + drift-corrected |
| 4 | `util01`: Authentik (SSO), Beszel hub (+agents fleet-wide), ntfy, Diun, Uptime Kuma, Glance, Portainer, Dozzle, n8n | 🟢 done 2026-08-22 — all 9 live (each own compose project). **SSO enforced**: domain-level forward-auth via `authentik_config` role (idempotent, covers all *.puhome.net); admin UIs redirect to Authentik login. |
| 5a | `cmp01`: arr stack (whole stack behind VPN) | 🟢 done 2026-08-22 — gluetun PIA **OpenVPN** (WireGuard recorded as unsupported for PIA at the time; not re-verified since), port-fwd active. **Revised 2026-09-27:** the whole stack moved into gluetun's netns so Usenet/indexer traffic never uses the bare IP. The earlier VPN-scoping property (arr apps stayed up while gluetun was down) is deliberately given up — see `docs/spec/services.md` |
| 5b | `cmp01`: Jellyfin + Jellyseerr (NVENC), Kavita | 🟢 done 2026-08-22 — Jellyfin+Jellyseerr live, A4000/NVENC verified in-container. **Jellyseerr was replaced by Seerr v3 on 2026-10-10** (Jellyfin 12 auth; the role's `jellyseerr_*` var names survive). Kavita was parked at first (upstream first-boot migration bug); it is now deployed from `playbooks/hosts/cmp01.yml`, **pinned to 0.8.2** per [`../spec/services.md`](../spec/services.md). Added `system/nvidia_docker`. Fixed a fleet-wide issue: Blocky now filters AAAA (IPv4-only net) — containers no longer hang on IPv6. |
| 5c | `cmp01`: Paperless-ngx | 🟢 done 2026-08-22 — migrated existing DB+docs (182) from TrueNAS to local disk; postgres:17 glibc; collation refreshed |
| 6 | **Maintenance**: `ops/restic` → nas02 (SFTP) — scoped to **Paperless + Syncthing**; `--tags patch` play; Uptime Kuma verification | 🟢 done 2026-08-22 — backups **live**: repos init'd, nightly timers armed, first snapshots verified (Paperless 1.45 GiB, Syncthing). Repo path is `/restic/<host>` (Synology SFTP chroot). `uptime_kuma_config` role added: HTTP monitor per service (all green) + **Backups** push monitor restic pings. Also this pass: **Syncthing** (util01), **Filebrowser** (cmp01, media mgmt), **Portainer/Dozzle agents** (fleet-wide), **Beszel** agents on macOS+nas01. |
| 7 | **GitOps**: Gitea Actions CI + on-LAN executor (see [gitops](gitops.md)) | 🟢 done 2026-08-23 — CI live (builds.sr.ht runs on push). Executor on util01: full-fleet `--check` dry-run **verified clean (0 failures across all 7 hosts)**; poll timer **enabled in dry-run mode** (`gitops_auto_apply` off — flip to enable auto-apply). Hardened ~6 roles to be check-mode-safe (read-only API/`networksetup` lookups run under `--check`). Executor secrets on util01: vault-pass + `ansible_rsa.private` + `restic_backup_ed25519`. **Superseded 2026-09-07:** sr.ht/builds.sr.ht and the poll trigger were replaced by Gitea + Gitea Actions; `gitops_auto_apply` is now on and the human gate is the PR merge. First real PR-driven deploys landed 2026-09-08 (PRs #1–#5). |
| 8 | **8a** `cmp01`: paperless-ai + llama.cpp (Gemma 3 4B) · **8b** `ai01`: resident LLM · **8c** `ctl01`: Colima + dev toolchain | 🟢 done — 8c was **dropped**, not deferred, so nothing is outstanding. **8a done 2026-08-31**. **8b done 2026-09-04**: `omlx` (Apple MLX) serving **Qwen3-30B-A3B 4-bit**, not Ollama and not llama.cpp. Built, deployed and **verified serving** — auth enforced (401 without key), bound to `10.0.2.9:8000` + loopback only, survives reboot. The memory guard needed an **explicit** ceiling (`--memory-guard-gb 21`): both named tiers sized below the 16.80 GB of weights, so `safe` never loaded the model and `balanced` loaded it but rejected every request. `system/brew` was built alongside to make Homebrew usable by the `ansible` user (closes a standing HANDOFF item). **Note:** `playbooks/hosts/ai01.yml` (and `ctl01.yml`) exist but their `import_playbook` lines in `site.yml` are still commented out, so the GitOps executor does not currently reach the macOS hosts <!-- TODO verify how ai01/ctl01 are applied today -->. **8c dropped 2026-09-04 (user decision)**: the dev toolchain (`dev/go`, `dev/node`, `dev/kubectl`, `dev/helm`, `dev/kind`, `dev/awscli`) is not wanted and will not be built. Those six role entries are commented out of `playbooks/hosts/ctl01.yml`, which had been failing at parse time because they never existed. **`system/colima` survives 8c** — it was already pulled forward as a Phase 10 prerequisite (researchd needs a container runtime on ctl01) and is built there, not here. The Hermes-vs-OpenClaw question is **closed — neither**, see [`../spec/research.md`](../spec/research.md#why-not-an-agent-framework) |
| 9 | **Knowledge base** — one merged home wiki over all three Obsidian vaults. **9a** mirror via `obsidian-headless` (mirror-remote) + per-vault Quartz render · **9b** merge into a single topic-organised tree (vaults dissolved, collisions resolved, links rewritten) · **9c** hybrid index (sqlite-vec + FTS5) powering search *and* cross-vault related links · **9d** local-LLM enrichment (summaries, links, tags) | 🟡 in progress — **only 9d is outstanding.** 9a/9b done + live; **9c done 2026-09-08** (hybrid search live at `search.puhome.net`, split out of `ask.puhome.net`). 9d (LLM summaries on cmp01): the enrichment code exists (`services/knowledge/vaultindex/templates/enrich.mjs.j2`, summaries + related notes, content-hash keyed) but its live status isn't recorded anywhere <!-- TODO verify 9d deployed/scheduled; HANDOFF still says "unstarted" --> . Was: **9a done + live** (`wiki.puhome.net`, hourly `homelab-vault-ingest`). 9a rendered three separate sites; **9b supersedes that with one merged wiki** — see [`../spec/knowledge.md`](../spec/knowledge.md). **9c** (index → search + cross-vault related links) and **9d** (LLM summaries on cmp01's A4000) both have **no ai01 dependency** — corrected 2026-09-01, enrichment was wrongly placed on ai01 |
| 10 | **Research agent** — a topic/link goes in, a cited body of notes lands in the wiki under `Agent-Research/`. `services/ai/omlx` (ai01, the model) · `system/colima` + `services/ai/researchd` (ctl01, the pipeline, with SearXNG inside its compose project) · `services/knowledge/researchpull` + a fourth `vaultmerge` source (cmp01) · n8n `homelab-agent-research` | 🟢 done 2026-09-08 — `researchd` is built, deployed and publishing to the wiki (GPT Researcher engine; STORM dropped). Was: spec written 2026-09-03, [`../spec/research.md`](../spec/research.md). **8b is done** (the model is live). `system/colima` is built inside this phase, 8c having been dropped. Wiki wiring (fourth `vaultmerge` source + `research.puhome.net` + dashboard tile + restic scope) landed 2026-09-04; `researchd` itself in build. First thing in the fleet that *writes* knowledge and reads the open internet, so the containment model is the design, not an afterthought |
| 11 | **Home Assistant** (`ha01`, Pi 5, HAOS — unmanaged host). **11a** register: inventory, Blocky `ha.puhome.net`, Homepage link, Uptime Kuma probe, docs · **11b** `home_assistant_config`: idempotent API config (time zone, units, country, elevation; hostname + lat/long opt-in) with `vault_ha_token` · **11c** Zigbee (USB dongle: ZHA vs Zigbee2MQTT) | 🟡 in progress — **11a + 11b merged 2026-10-12 (PR #30)**; `site.yml` imports `playbooks/hosts/ha01.yml` (runs on the control node, `connection: local`) <!-- TODO verify HA's time zone/units were actually applied after the deploy -->; 11c needs the dongle model. Gladys Assistant was evaluated and dropped (far fewer integrations). No proxy / no SSO by design |

| 12 | **Ops agent** (`opsagent`) — resident Claude-based agent reachable over Telegram: read-only diagnosis, PR proposals, human-approved actions. See [`../spec/ops-agent.md`](../spec/ops-agent.md) and [`ops-agent.md`](ops-agent.md) (sub-phases 12a spike → 12e optional) | 🔵 **draft, awaiting sign-off — nothing built.** No `opsro`/`opsagent` role or playbook exists in `roles/`, `playbooks/` or `site.yml`. Phase number is provisional |

## Post-Phase-7 enhancements (2026-08-29, tag v3.0.0)

Within phases 5–6, layered on after GitOps:
- **Music stack** (cmp01): Navidrome + LMS/Lyrion (WiiM) + slskd/Soularr (Soulseek);
  Mixarr dropped. NZB prioritised over torrents (arr delay profiles).
- **Dashboard**: Homarr trialled then reverted (not config-driven); Homepage reworked
  into 2 tabs (Home/System) with a links block + two-pane widgets block, restyled.
- **Dual-WAN watch** (`ops/wanwatch`, gw01): per-ISP probing for the load-shared
  Omada edge — alias IPs pinned to each WAN by Omada policy routing, run by n8n,
  verdict held by Uptime Kuma push monitors, tile on Homepage. Needs two manual
  Omada rules before it is live — see [`../runbooks/dual-wan-monitoring.md`](../runbooks/dual-wan-monitoring.md).

## Later enhancements (September–October 2026, merged to master)

From `git log` (PR numbers are Gitea's):
- **Ticket service** (`services/productivity/tickets`, 2026-09-07) and **Open WebUI + LiteLLM**
  (`services/ai/openwebui`, 2026-09-02/08) — both deployed from the cmp01/util01 playbooks.
- **Device key registry** (`system/device_keys`; PRs #19–#25, 2026-10-04): per-device
  `uknth` login + Gitea keys, fleet-key rotation. Also applied to dns01.
- **Pad** (`services/productivity/flatnotes`, #26, 2026-10-04) — see [`../runbooks/pad.md`](../runbooks/pad.md).
- **VPN auto-heal** (arr + n8n, #29/#33, 2026-10-11/17): reconnect gluetun when nzbget
  crawls, alert on a rejected Usenet login; PIA region moved to Malaysia/Singapore (#28).
- **Beszel version pin** — single `beszel_version` for hub and agents; n8n opens a bump PR
  when Diun sees a new release (#31, 2026-10-12).
- **DNS hardening** (#32, 2026-10-13): Blocky fallback + blocklist subset, DNS probes, and
  **dns01 (Pi-hole) is now managed** via `playbooks/hosts/dns01.yml` — see
  [`../runbooks/dns01-pihole.md`](../runbooks/dns01-pihole.md).
- **CI**: runner capacity 4; executor lock waits 45 min (#22).

Full detail + open items in [`../HANDOFF.md`](../HANDOFF.md) (which stops at 2026-09-09
<!-- TODO verify whether HANDOFF should be refreshed for October work -->).

## Why this order

1. **Prerequisites first** — nothing runs against a host we can't authenticate to.
2. **Bootstrap (1)** — every later phase assumes the `ansible` user, docker, and base packages.
3. **Gateway (2) before services** — DNS + reverse proxy + wildcard cert are what make every
   `<name>.puhome.net` resolve and get TLS. Standing up cmp01/util01 first means testing without
   working domains.
4. **Storage (3) before compute** — the arr stack and Jellyfin can't be deployed correctly
   until the single `/mnt/media` NFS mount and the pinned `media` GID exist. This is a distinct
   phase precisely because getting it wrong (SQLite on NFS, split mounts, UID drift) is the
   top failure mode — see [storage](../spec/storage.md).
5. **Observability + SSO (4) before the heavy stack** — Beszel/Uptime Kuma/ntfy/Diun in place
   before cmp01 carries the bulk of services, so we're not flying blind through the biggest
   phase. **Authentik deploys first within this phase**: it's the single sign-on every later
   service sits behind, so it (plus the gw01 forward-auth snippet from phase 2) must exist
   before the apps in phase 5 — see [auth](../spec/auth.md).
6. **Compute (5a/b/c)** — split so arr (with its VPN scoping) lands and stabilises before
   Jellyfin/Kavita (share the phase-3 mount) and Paperless (independent).
7. **Maintenance (6) after there's something worth maintaining** — patching, updates, and
   especially backups only matter once real services and data exist.
8. **GitOps (7)** — automate deploys once the manual `ansible-playbook` path is proven.
9. **AI + dev (8)** — personal-use machines; nothing else depends on them.
10. **Knowledge base (9) last** — it is the first thing that *consumes* the AI host rather
    than just standing it up, so it wants 8b settled. Only the enrichment stage (9d) needs a
    model: the mirror, the merge, and the whole retrieval layer are deliberately built to
    work without one, so 9a–9c need not wait.
11. **Research agent (10) after the wiki exists** — it publishes *into* the merged wiki, so
    the merge, index and Quartz build must already work. It is also the only phase that
    grants a service outbound internet access and feeds untrusted text to a model, so it
    deliberately goes last, once every other moving part is stable and observable.

## Bringing a phase online

Implement roles per [`../spec/conventions.md`](../spec/conventions.md) (write fresh; read
`archive/` only for insight), then uncomment that phase's `import_playbook` line in `site.yml`
and flip its status here.

Currently imported in `site.yml`: bootstrap (linux, macos), gw01, dns01, nas01, ha01, cmp01,
util01, `ops/agents`, `ops/backups`, and `ops/patch` (opt-in, `--tags patch`). **Not
imported:** `hosts/ctl01.yml`, `hosts/ai01.yml`, and `ops/gitops.yml` (the executor can't
deploy itself — it is a documented bootstrap run, see [gitops](gitops.md#the-rule)).

## Onboarding a new host later

The pipeline is designed so adding a machine is three manual steps + one idempotent playbook:

1. On the new host, create a `uknth` admin user, add the **unified `uknth` public key** (the
   `id_rsa` key, see [conventions](../spec/conventions.md#unified-uknth-login)), and grant it
   passwordless sudo.
2. Add the host to `hosts/hosts.yml` in the right group.
3. Run `ansible-playbook init.yml -l <newhost>` — it creates the `ansible` service account and
   installs its key. `init.yml` is **idempotent**: on hosts already done, every task skips, so
   it's safe to run against the whole fleet anytime.
4. Run `ansible-playbook site.yml -l <newhost>` for the rest.
