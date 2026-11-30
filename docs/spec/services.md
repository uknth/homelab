# Service Catalog

Every service in v3: which host, role path, domain, and status (plus, where relevant, the v2
implementation in `archive/` to reference). Per user direction, v3 roles are written
**fresh** — `archive/` is read for insight into how things ran, not copied as a template.

**Status legend:** 🟢 role exists · 🟡 planned, has a v2 reference · 🔵 planned, net-new ·
⚪ retired, not planned · ⚫ rejected.

> **Single Sign-On:** every user-facing service in this catalog sits behind **Authentik**
> (on `util01`), enforced by nginx forward-auth on `gw01`. There is one login for the whole
> homelab — see [`auth.md`](auth.md) for the integration tiers. New services default to
> Tier-2 forward-auth unless they support native OIDC.

## System / bootstrap roles

| Role (target path) | Applies to | Status | v2 reference (insight only) |
|---|---|---|---|
| `system/ansible_user` | all (via `init.yml`) | 🟢 built | — |
| `system/hostname` | linux, macos, dns01 | 🟢 built | — |
| `system/device_keys` | linux, macos, dns01 | 🟢 built | net-new — `uknth` authorized keys from the device registry `hosts/group_vars/all/devices.yml` ([conventions](conventions.md#unified-uknth-login)) |
| `system/network` | macos | 🟢 built | — |
| `system/apt` | linux | 🟢 built | moved from `archive/roles/packages/system/apt` (rewritten) |
| `system/ntp` | linux | 🟢 built | moved from archive; rewritten native (systemd-timesyncd, no galaxy dep) |
| `system/docker` | linux | 🟢 built | moved from `archive/roles/packages/system/docker`; codename-dynamic (bookworm+trixie) |
| `system/unattended_upgrades` | linux | 🟢 built | net-new — maintenance layer 1 (security pocket, no auto-reboot) |
| `system/tailscale` | gw01 only | 🟢 built | native install; the fleet's only Tailscale node (see [architecture](architecture.md#access-model)) |
| `system/beszel_agent` | linux | 🟢 built + **active** | native install; hub key set, agents live fleet-wide |

| `system/nvidia_docker` | cmp01 | 🟢 built | registers NVIDIA runtime with Docker (Jellyfin NVENC) |
| `system/nfs_mounts` | cmp01 | 🟢 built | mounts nas01:/mnt/data-pool/media/data at /mnt/media/data (NFSv4.2, fstab); read/write as uid 1001 |
| `services/storage/truenas_nfs` | nas01 (API) | 🟢 built | manages TrueNAS NFS export defs via REST API (create/update); restricts media export to cmp01 |
| `system/brew` | macos | 🟢 built | makes Homebrew usable by the `ansible` user |
| `system/colima` | ctl01 | 🟢 built | Docker-compatible runtime on macOS, required by `researchd`; `colima_mounts` limited to one directory (see below) |

> **Monitoring coverage:** Beszel agents run on all Linux hosts (systemd) + macOS hosts (launchd); systems auto-registered by `beszel_hub` (`beszel_register_hosts`). Live: **all 7** — gw01, cmp01, util01, ai01, ctl01, nas01, nas02. The two NAS boxes are deployed by hand (nas01: TrueNAS custom app; nas02: Synology Package Center) — see [`../runbooks/beszel-nas-agents.md`](../runbooks/beszel-nas-agents.md). Hub image and agent binary share ONE pin, `beszel_version` in `hosts/group_vars/all/vars.yml` (currently **0.21.0**), so they cannot drift — bump that single line to move both (n8n's `homelab-beszel-bump` opens that PR when Diun sees a release); the two hand-deployed NAS agents must be bumped with it. dns01 excluded (no armv6 agent build).

## `gw01` — Gateway services

| Service | Target role | Domain | Status | Notes |
|---|---|---|---|---|
| Blocky (local DNS) | `services/network/blocky` | `dns.puhome.net` | 🟢 built + **live** | local names; small blocklist subset (StevenBlack + URLhaus); strict-ordered upstreams Pi-hole → Cloudflare DoH → Quad9 DoH; AAAA filtered; shared `dns_allowlist`; cutover done 2026-08-22. See [architecture](architecture.md#dns-design) |
| nginx (reverse proxy) | `services/network/nginx` | — | 🟢 built | native; per-site vhosts from `nginx_sites`; Authentik forward-auth opt-in; **deploy needs the wildcard cert** |
| certbot (wildcard TLS) | `services/network/certbot` | — | 🟢 built | Cloudflare DNS-01, single `*.puhome.net` cert; **needs `vault_cloudflare_dns_token` + `vault_certbot_email`** |
| Tailscale subnet router | `system/tailscale` | — | 🟢 built | native; advertises `10.0.2.0/24`; **needs `vault_tailscale_authkey`** |
| Diun | `services/monitoring/diun` | — | 🟢 built + live | one per docker host (also cmp01, util01) |
| Portainer + Dozzle agents | `services/dashboard/portainer_agent`, `services/monitoring/dozzle_agent` | — | 🟢 built + live | also on cmp01; deployed by `playbooks/ops/agents.yml` (`docker_hosts:!util01`) |
| Dual-WAN watch | `ops/wanwatch` | — | 🟢 built + **live** | per-ISP probe from source IPs pinned to each WAN by Omada policy routing (Only mode); pushes to Uptime Kuma, scheduled by n8n. Omada policy-routing rules created + verified 2026-08-30 (both links report distinct public IPs) — see [dual-wan-monitoring](../runbooks/dual-wan-monitoring.md) |

## `dns01` — DNS appliance

| Service | Target role | Status | Notes |
|---|---|---|---|
| Pi-hole config | `services/network/pihole` | 🟢 built + live | Pi-hole itself is installed by the official installer, not Ansible. The role owns the conditional-forward `puhome.net → 10.0.2.2` (so the secondary resolver answers local names), selected `setupVars`/FTL keys, and adlists/allowlist/regex lists in `gravity.db`. `WEBPASSWORD` is never touched. Play: `playbooks/hosts/dns01.yml` (also `system/hostname`, `system/device_keys`). See [runbook](../runbooks/dns01-pihole.md) |

## `cmp01` — Compute services

| Service | Target role | Domain | Status | v2 reference |
|---|---|---|---|---|
| arr stack (**nzbget (primary Usenet)**, qbittorrent, prowlarr, sonarr, radarr, lidarr, bazarr) | `services/media/arr` | per-app (SSO) | 🟢 built + live | **whole stack behind VPN** (OpenVPN/PIA, port-fwd) since 2026-09-27. gluetun control API published on cmp01 `:8009` (container `:8000`), API-key auth limited to `GET/PUT /v1/vpn/status`, for n8n `homelab-vpn-autoheal` |
| gluetun (VPN, **whole arr stack**) | part of `services/media/arr` | — | 🟢 built + live | PIA OpenVPN (not WireGuard); port-forwarding active; publishes all 7 arr UIs |
| Jellyfin + Seerr (ex-Jellyseerr) | `services/media/jellyfin` | `video.puhome.net`, `seer.puhome.net` | 🟢 built + live | NVENC via A4000 (GPU visible in-container); own auth (native clients) |
| Kavita | `services/media/kavita` | `books.puhome.net` | 🟢 built + live | **pinned to 0.8.2** (0.9.x hangs on MigrateEmailTemplates first-boot) |
| Paperless-ngx | `services/documents/paperless` | `docs.puhome.net` | 🟢 built + live | migrated (182 docs) to local disk; postgres:17 glibc; tika/gotenberg; **Authentik OIDC login** (tier-1) + API tokens |
| paperless-ai | part of `services/documents/paperless` | `docs-ai.puhome.net` | 🟢 built + live | LLM auto-tagging + RAG chat. **Opt-in**: only touches documents tagged `ai-process`. SSO-gated (holds a Paperless superuser token). Upstream unmaintained — excluded from auto-upgrades |
| llama.cpp (`llama-server`) | part of `services/documents/paperless` | — (no published port) | 🟢 built + live | Gemma 3 4B Q4_K_M on the A4000 (~3.3 GB VRAM). On an `internal: true` network — no LAN route, no internet |
| Open WebUI | `services/ai/openwebui` | `ask.puhome.net` | 🟢 built | General LLM chat on cmp01:8104. **No wiki data, no vaultask/vaultindex link** — the deliberate privacy split from `search.puhome.net` (vaultask), which does hold the wiki incl. `Secrets/`/`Finances/`. **No login at all** (`WEBUI_AUTH=false`, vhost `sso: false`) by explicit user instruction, which is precisely why it holds no provider keys and no wiki data. Talks only to LiteLLM |
| LiteLLM | `services/ai/openwebui` (same role) | — (container-internal, cmp01) | 🟢 built | The model gateway in front of Open WebUI, and the **only** holder of `OMLX_API_KEY` and `ANTHROPIC_API_KEY`. Defines exactly `qwen` and `claude-sonnet-5`: Opus and Haiku are not restricted, they are **absent**, so they cannot be routed to regardless of what a picker shows. Automatic failover `qwen → claude-sonnet-5` when omlx is unreachable (verified live 2026-09-08). Deliberately not published to the host |
| flatnotes ("pad") | `services/productivity/flatnotes` | `pad.puhome.net` | 🟢 built | Scratchpad for people and agents on cmp01:8105 — plain `.md` files in `/opt/homelab/pad/data` (restic-backed), no DB. Pinned `dullage/flatnotes:v5.5.5`. **No authentication by design** (`FLATNOTES_AUTH_TYPE=none`, `sso: false`); the gw01 vhost carries a **LAN `10.0.2.0/24` + Tailscale `100.64.0.0/10` allow-list** (new generic `allow:` key on `nginx_sites`), everyone else gets 403. **Never store secrets or work data in it.** See [pad runbook](../runbooks/pad.md) |
| Gitea Actions runner | `services/development/gitea_runner` | — (no published port) | 🟢 built + live | `act_runner`, paired 1:1 with Gitea; runs after it in `playbooks/hosts/cmp01.yml`. **No fleet credentials** (no vault password, no ansible SSH key, no `/opt/homelab` mounts beyond its own state) — the one thing it holds is the Docker socket, which is a privilege boundary (can start containers on cmp01) not a sandbox. Registers via Gitea's own admin API using the admin account the `gitea` role bootstraps. Pinned `gitea/act_runner:0.6.1` |
| Gitea | `services/development/gitea` | `git.puhome.net` | 🟢 built + live | single-user Git host, local development; SQLite; registration disabled; own auth (`sso: false` — forward-auth breaks git-over-HTTPS/API); pinned `gitea/gitea:1.27.3`; HTTP on 8102. SSH is **portless** — `git@ssh.git.puhome.net` with no `:2222`, via a macvlan sidecar on `10.0.2.18`. Repos on NFS from nas01, restic-backed-up to nas02. **This is the fleet's source of truth**; see [gitops](../plan/gitops.md) |
| Filebrowser | `services/productivity/filebrowser` | `files.puhome.net` | 🟢 built + live | web file manager rooted at `/mnt/media/data`; runs as uid 1001 so writes land correctly; `noauth` behind Authentik forward-auth |
| Music: Navidrome | `services/media/navidrome` | `music.puhome.net` | 🟢 built + live | Subsonic API server over the Lidarr library; native auth (`sso: false`) for mobile clients — [music runbook](../runbooks/music-stack.md) |
| Music: Lyrion (LMS) | `services/media/lms` | `lms.puhome.net` | 🟢 built + live | bridges the library to the WiiM's Squeezelite player; host networking; admin UI behind SSO |
| Music: slskd + Soularr | `services/media/slskd`, `services/media/soularr` | `soulseek.puhome.net`, `soularr.puhome.net` | 🟢 built + live | Soulseek daemon + Lidarr→slskd bridge; both SSO-gated |
| Diun | `services/monitoring/diun` | — | 🟢 built + live | per-host image-update notifier (see util01 table) |

`cmp01` also runs the knowledge-base roles (see [Knowledge base](#knowledge-base--obsidian-vaults-cmp01--ai01)) and
the Portainer/Dozzle agents.

**Out of scope for v3 (user directive):** Immich (photos), Vaultwarden (passwords). Removed
from `playbooks/hosts/cmp01.yml`.

**arr VPN scope (revised 2026-09-27):** the **entire** arr stack — nzbget, qbittorrent,
prowlarr, sonarr, radarr, lidarr, bazarr and unpackerr — now shares gluetun's netns, so no
Usenet or indexer traffic leaves on cmp01's bare IP. PIA is the provider (the port-forward
helper is already PIA-shaped).

This deliberately gives up the v2→v3 blast-radius fix: a VPN outage now takes the whole stack
down again, accepted because keeping provider traffic off the bare IP matters more here.
Two consequences worth knowing:

- **Every UI is published by gluetun**, not by the app container, because a container sharing
  another container's netns cannot publish ports of its own. The *host* ports are unchanged, so
  gw01's nginx upstreams (`http://10.0.2.5:8989` and friends) keep working untouched.
- **In-netns peers address each other as `localhost:<internal port>`**, since the apps no longer
  hold DNS aliases on the `arr` network. Containers still on that bridge (soularr, slskd,
  navidrome) must use `gluetun:<internal port>` instead — gluetun is the container that holds
  the address. `tasks/netns_urls.yml` enforces this wiring.

**arr language preference:** Sonarr/Radarr custom formats prefer English/Hindi releases without
ever hard-blocking a foreign-only one — one positive custom format per wanted language, plus a
penalty format for anything else, scored onto every quality profile (`minFormatScore` untouched).
Radarr's profile `language` field moves from Original (hard filter on native audio) to Any, since
the preference now lives in the custom formats; Sonarr v4 dropped language profiles entirely. See
`roles/services/media/arr/tasks/language_prefs.yml`.

## `util01` — Observability / ops services

| Service | Target role | Domain | Status | v2 reference |
|---|---|---|---|---|
| Authentik (SSO) | `services/auth/authentik` | `auth.puhome.net` | 🟢 built + **live** | v2026.8.0; server+worker+PG+Redis on util01; served via nginx+wildcard TLS; akadmin bootstrapped |
| Authentik config (forward-auth) | `services/auth/authentik_config` | — | 🟢 built + **live** | domain-level forward-auth provider via API (idempotent); embedded outpost gates all *.puhome.net |
| Beszel (hub) | `services/monitoring/beszel_hub` | `metrics.puhome.net` | 🟢 built + live | agents active fleet-wide |
| Uptime Kuma | `services/monitoring/uptime_kuma` | `synthetics.puhome.net` | 🟢 built + live | — |
| ntfy | `services/monitoring/ntfy` | `ntfy.puhome.net` | 🟢 built + live | notification sink (open pub/sub; token ACLs = later). `upstream-base-url` set for iOS push; **iOS app never delivers** (upstream verified, app-side fault) so a `ntfy-relay` sidecar forwards to n8n → Telegram — see [notifications](../runbooks/notifications.md) |
| Diun | `services/monitoring/diun` | — | 🟢 built + live | image-update notifier, **one per docker host** (single-endpoint provider). -> ntfy `homelab-updates` + n8n upgrade webhook. `watchByDefault: true` (fixed 2026-08-30 — it was unset, so Diun watched nothing since deployment) |
| Dozzle | `services/monitoring/dozzle` | `logs.puhome.net` | 🟢 built + live | live container logs |
| Homepage | `services/dashboard/homepage` | `dash.puhome.net` | 🟢 built + live | service links + widgets + Docker(util01); replaced Glance. **Nodes tab** (2026-08-30): per-node container inventory, discovered live from the Portainer API |
| Glance | `services/dashboard/glance` | — | ⚪ retired | replaced by Homepage (role dir kept in repo, no longer in any playbook) |
| Portainer | `services/dashboard/portainer` | `docker.puhome.net` | 🟢 built + live | local role (not the ext galaxy one) |
| n8n | `services/productivity/n8n` | `n8n.puhome.net` | 🟢 built + live | also GitOps trigger (phase 7). Owns the workflows (2 maintenance, dual-WAN watch, vault ingest, alerts summary, Telegram bridge, **VPN auto-heal** `homelab-vpn-autoheal` -- stateless; reconnects gluetun via its control API when nzbget crawls and the ISP is fine, capped by ntfy history, **beszel bump PR** `homelab-beszel-bump` -- opens a Gitea PR bumping `beszel_version` on a Diun release notice), defined as JSON in the role and imported via the n8n CLI |
| tickets (family helpdesk) | `services/productivity/tickets` | `help.puhome.net` | 🟢 built | Node front-end over Gitea issues (Gitea is the single source of truth; SQLite holds only token→issue lookup). `sso: false` **by design** — family file/read tickets without a login; acceptable because the fleet's subdomains do not resolve publicly |
| Uptime Kuma config | `services/monitoring/uptime_kuma_config` | — | 🟢 built + live | codifies an HTTP monitor per service, the **Backups** push monitor, DNS probes, and the public `homelab` status page |
| GitOps executor | `ops/gitops_executor` | — | 🟢 built + live | on-LAN deploy executor; see [gitops](../plan/gitops.md). Play: `playbooks/ops/gitops.yml`, run by hand — not imported by `site.yml`
| Syncthing | `services/productivity/syncthing` | `sync.puhome.net` | 🟢 built + live | standalone file sync; GUI behind forward-auth; data under `/opt/homelab/syncthing/data` (Restic-backed) |

## `ai01` — AI workloads

> **Inference is split across two hosts.** Document classification runs on **cmp01**
> (llama.cpp + Gemma 3 4B on the A4000): it is short-context, high-volume, and CUDA
> suits it. `ai01` is reserved for the long-context (64k+) agent model, which will not
> fit alongside anything else in 24 GB of unified memory. This qualifies the original
> "inference lives on ai01, not cmp01" line in [hosts](hosts.md) — that reasoning was
> about VRAM for a *large* model and does not apply to a 2.3 GiB tagging model.


| Service | Target role | Status | Notes |
|---|---|---|---|
| omlx (native) | `services/ai/omlx` | 🟢 built + live (8b, 2026-09-04) | Apple-MLX inference server, Homebrew tap + **own launchd plist**, not Docker (Metal) and not `brew services` (its bundled plist passes no flags). Pinned **0.6.4**. Binds `10.0.2.9,127.0.0.1` — *not* `0.0.0.0` — with `--api-key` from the vault |
| Qwen3-30B-A3B 4-bit (MLX) | part of `services/ai/omlx` | 🟢 built + live | MoE, ~3B active/token. **Pre-placed by Ansible** into `--model-dir`; never pulled on demand, which would be the runtime state that got Ollama rejected. ~16–17 GB of 24 GB — tight, hence `--memory-guard` + SSD paged KV cache |
| ~~Ollama~~ | — | ⚫ **rejected** | Superseded by omlx (2026-09-03): MLX is native on Apple Silicon, has continuous batching, and unlike Ollama supports an API key |
| ~~paperless-ai~~ | — | ⚫ **moved to cmp01** | Deployed 2026-08-31 inside the Paperless compose project with its own llama.cpp, not here — see the cmp01 table above |

## Knowledge base — Obsidian vaults (cmp01 + ai01)

> Three Obsidian vaults (`Pikachu` work, `Snorlax` knowledge base, `Psyduck` personal/homelab)
> pulled read-only onto cmp01 via the official headless Obsidian Sync client and **merged
> into one topic-organised wiki** (vaults dissolved), indexed for hybrid search, and enriched
> by a **local-only** LLM. One site, one Authentik gate, closed network.
> Obsidian Sync stays the single writer;
> everything here is derived and rebuildable. Full design: [`knowledge.md`](knowledge.md).

| Service | Target role | Domain | Status | Notes |
|---|---|---|---|---|
| Vault mirror | `services/knowledge/vaultsync` | — | 🟢 built | **`obsidian-headless`** (official Obsidian Sync CLI) on cmp01, `--mode mirror-remote` (downloads only, reverts local writes). Version-pinned npm install. Scheduled **hourly** by n8n (`homelab-vault-ingest`), not `--continuous`. `Secrets`/`Finances` **included** by user direction — LAN-only + SSO |
| Enrichment (embeddings + summaries) | `services/knowledge/vaultindex` | — | 🟢 built | bge-small + Gemma 3 12B on the A4000; summary model started **on demand** and stopped after each run |
| Search | `services/knowledge/vaultask` | `search.puhome.net` | 🟢 built | FTS5/BM25 + cosine over note embeddings, fused with RRF. `node:sqlite` — no native modules, no `sqlite-vec`. Also serves wiki-**grounded** answers via omlx; the ungrounded fallback was removed 2026-09-08 — below the grounding threshold it says so and lists the closest notes rather than answering from general knowledge. Behind Authentik, because it can reach `Secrets/`/`Finances/`. Feeds the `dash.puhome.net` header search. Moved off `ask.puhome.net` in the privacy split |
| Merge (topic tree) | `services/knowledge/vaultmerge` | — | 🟢 built | Dissolves the three vaults into one topic-organised tree; resolves 35 filename collisions, rewrites wikilinks source-vault-first |
| Research pull | `services/knowledge/researchpull` | — | 🟢 built | pulls the research agent's published bundle from ctl01 into the merge as a fourth source — see [`research.md`](research.md) |
| Wiki (Quartz) | `services/knowledge/quartz` | `wiki.puhome.net` | 🟢 built | Quartz **v5.0.0** (pinned git checkout). Static HTML — Obsidian-native wikilinks/backlinks/graph, per-vault configs generated from upstream defaults. **Read-only**: Docmost/DokuWiki rejected as they become a second writer |
| Answer/agent endpoint | `services/ai/omlx` (ai01) | — | 🟢 built | One shared resident model on ai01 (24 GB unified memory fits exactly one). Serves the research agent first, vault Q&A after. Engine decided 2026-09-03: **omlx**, not llama.cpp — see [`research.md`](research.md#inference--ai01-runs-omlx-and-only-omlx) |

**Not backed up by design** — the mirror's source of truth is the Mac; the index and wiki
build are derived. See [`knowledge.md`](knowledge.md#backups).

## `ctl01` — Control node + research agent

> **ctl01 holds the vault password and `ansible_rsa.private` — fleet-wide root.**
> Anything here that reads untrusted input is a compromise path. `system/colima`
> must therefore be built with **`mounts: []`**: Colima mounts `$HOME` into its VM
> by default, which would put those credentials inside the VM that runs the
> research container. See [`research.md`](research.md#the-security-argument-first).

| Service | Target role | Domain | Status | Notes |
|---|---|---|---|---|
| Colima | `system/colima` | — | 🟢 built | Docker runtime (Linux VM). **Hard prerequisite** for researchd. `mounts: []` |
| Research agent | `services/ai/researchd` | `research.puhome.net` | 🟢 built | Commissioned research → wiki. Purpose-built pipeline, **not** Hermes/OpenClaw. Container with no host mounts, no credentials but the omlx key, and a `DOCKER-USER` egress allowlist. Delivery is a **pull**: cmp01 fetches the bundle |
| SearXNG | part of `services/ai/researchd` | — | 🟢 built | Meta-search backing the agent. Moved off util01 (2026-09-03, already carrying 12 services) and folded into researchd's compose project — same pattern as paperless-ai inside Paperless. No published port, no domain, so researchd keeps exactly **one** allowed LAN destination |

The dev toolchain (`dev/go`, `dev/node`, `dev/kubectl`, `dev/helm`, `dev/kind`, `dev/awscli`) was
**dropped** (roadmap phase 8c, 2026-09-04) and `roles/dev/` does not exist. ⚪

`ctl01` is also the **Ansible control node** (reached over `gw01`'s Tailscale subnet route).
Its play, `playbooks/hosts/ctl01.yml`, is not currently imported by `site.yml`, same as `ai01`.

## `ha01` — Home automation

| Service | Target role | Domain | Status | Notes |
|---|---|---|---|---|
| Home Assistant | — (appliance; host is **unmanaged**) | `ha.puhome.net` → `10.0.2.10` | 🟢 live, registered | Raspberry Pi 5 running **Home Assistant OS** (HAOS), fresh install 2026-10-11, serves **plain HTTP on port 80** (not 8123). Static IP set in HA's network settings. **Deliberate exception to the SSO rule above:** no nginx vhost, no Authentik, no wildcard TLS — HA has its own login, and `ha.puhome.net` is a direct Blocky record (`blocky_extra_mappings`), because the base-domain catch-all would otherwise point it at gw01. Registered in `hosts/hosts.yml` (`unmanaged`), Homepage (Assistant group) and Uptime Kuma (`kuma_extra_http_monitors`). Admin API token and user in the vault (`vault_ha_token`, `vault_ha_username`, `vault_ha_password`). Zigbee (USB dongle) not yet configured. See [HANDOFF](../HANDOFF.md#open-items--todo-carry-forward) |
| Home Assistant config | `services/home/home_assistant_config` | — | 🟢 built | Imported by `site.yml` (merged in PR #30). Runs on the control node (`playbooks/hosts/ha01.yml`, `connection: local`) against HA's WebSocket API with `vault_ha_token`. Idempotent diff-and-update of core config only: time zone (`timezone` = Asia/Kolkata), unit system (metric), country/currency (IN/INR), elevation, `zone.home` radius. Latitude/longitude and OS hostname are **opt-in** (`ha_latitude`/`ha_longitude`, `ha_hostname`) so the address set in onboarding is not overwritten. Skipped under `--check`. Out of scope: Zigbee/integrations, users, dashboards, automations |

## Maintenance / ops (cross-host)

| Concern | Target role / mechanism | Status | Spec |
|---|---|---|---|
| Security patches | `system/unattended_upgrades` | 🟢 built | [maintenance](maintenance.md#1-os-security-patches--automatic) |
| Full OS upgrades | `playbooks/ops/patch.yml` (`--tags patch`, opt-in; gw01 last) | 🟢 built | [maintenance](maintenance.md#2-full-os-upgrades--deliberate) |
| Container updates | Diun notify + `ops/maintenance` (util01) driven by n8n | 🟢 built + live | [maintenance](maintenance.md#3-container-updates--diun-detects-n8n-applies-ntfy-reports) |
| Backups | `ops/restic` → nas02 (SFTP); `backup_clients` = cmp01, util01; per-host `restic_paths` in `host_vars` | 🟢 built + live | [maintenance](maintenance.md#4-backups--restic--nas02-over-sftp) |
| GitOps deploy | Gitea Actions (`ci.yml`, `pr-dryrun.yml`, `deploy.yml`, `mirror.yml`) + `ops/gitops_executor` (util01) | 🟢 built + live | [gitops](../plan/gitops.md) |
| Dual-WAN watch | `ops/wanwatch` (gw01) | 🟢 built + live | [runbook](../runbooks/dual-wan-monitoring.md) |
| Remote container agents | `playbooks/ops/agents.yml` (Portainer + Dozzle agents on cmp01, gw01) | 🟢 built + live | — |

## Retired in v2, not planned for v3

Immich, Vaultwarden, Affine, Joplin, Kener, Miniflux, Seafile, Silverbullet, Statping,
Trillium, Websurfx, Homer, Sourcebot, the k8s media stack, k3s, Samba, Headphones (music),
Fusion, opencloud, webdav. (Syncthing and Navidrome were retired in v2 but have since been
rebuilt — see the util01 and cmp01 tables.) Pull one back only by adding it here and to a
roadmap phase first.

## Notes — Homepage dashboard widgets

> *As of 2026-08-23; verify against `roles/services/dashboard/homepage` before relying on it.*
> `dash.puhome.net` now has live
> widgets. The `homepage` role fetches keys at deploy (arr `config.xml`, bazarr
> `config.yaml`, nzbget.conf, jellyseerr `settings.json` via slurp on cmp01;
> truenas/authentik/qbit from vault; mints a Jellyfin API key idempotently) and
> renders them into the on-host `services.yaml` (never git). **Live widgets:**
> Sonarr, Radarr, Lidarr, Prowlarr, Bazarr, NZBGet, qBittorrent, Jellyseerr,
> Jellyfin, TrueNAS (pools), Authentik, **Portainer** (token minted at deploy),
> **Paperless** (DRF token for uknth), **Uptime Kuma** (public status page `homelab`
> created by uptime_kuma_config). **Tiles only (need creds):** Kavita, Synology, Pi-hole. Top:
> greeting, datetime, util01 resources, Open-Meteo weather (Bengaluru — change in
> defaults), search.