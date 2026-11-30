# Hosts

Narrative spec for every host. The executable source of truth for IPs/groups is
[`../../hosts/hosts.yml`](../../hosts/hosts.yml); where they conflict, the inventory wins.

Hardware and OS below were verified by direct probe on 2026-08-21; roles/services re-synced
with the code on 2026-10-17. Per-service detail lives in [`services.md`](services.md).

## Managed hosts

Provisioned by Ansible under the `ansible` service account.

### `gw01` — Gateway · `10.0.2.2`

| | |
|---|---|
| Hardware | Raspberry Pi 5 |
| OS | Raspberry Pi OS (Debian 12 bookworm, aarch64) |
| Purpose | Network edge — DNS, reverse proxy, remote access |
| Runs | Blocky (local DNS + small blocklist subset), nginx (`*.puhome.net` reverse proxy, vhosts from `nginx_sites` in `hosts/host_vars/gw01/vars.yml`), certbot (Cloudflare DNS-01 wildcard TLS), Tailscale subnet router + exit node (the fleet's only Tailscale node), `ops/wanwatch` (per-ISP probes), Diun, Portainer/Dozzle agents |

The v3 stack is live (Blocky cutover 2026-08-22).

### `cmp01` — Compute · `10.0.2.5`

| | |
|---|---|
| Hardware | 8-core / 16-thread, **62 GiB RAM**, NVIDIA RTX A4000 16 GB, 915 GB NVMe |
| OS | Debian 12 (bookworm, x86_64) |
| Purpose | All heavy self-hosted services; the fleet's only `gpu_nodes` member |
| Runs | arr stack (behind gluetun VPN), Jellyfin + Seerr, Kavita, music stack (Navidrome, Lyrion/LMS, slskd, Soularr), Paperless-ngx (+ paperless-ai, llama.cpp), Gitea + Actions runner, knowledge base (vaultsync/vaultmerge/vaultindex/Quartz/vaultask/researchpull), Open WebUI + LiteLLM, Filebrowser, flatnotes (`pad`), Diun, Portainer/Dozzle agents |

Service *state* lives on the local NVMe; bulk media (and Gitea's repositories) is NFS-mounted
from `nas01` (`system/nfs_mounts`, mounted at `/mnt/media/data`). The A4000 handles Jellyfin
NVENC transcoding, Bazarr/Whisper subtitle generation and the local llama.cpp models
(Ampere has no NVENC session cap). Restic backs up the paths in `hosts/host_vars/cmp01/vars.yml`.

> Photos (Immich) and password management (Vaultwarden) are **explicitly out of scope** for
> v3 — do not re-add them.

### `util01` — Utility / observability · `10.0.2.8`

| | |
|---|---|
| Hardware | Mini PC · 4 cores · 7.6 GiB RAM · 1.8 TB disk |
| OS | **Debian 13 (trixie)**, x86_64 — note: newer than gw01/cmp01 (bookworm) |
| Purpose | SSO, observability, dashboards, ops tooling, the GitOps deploy executor |
| Runs | Authentik (SSO), Beszel hub, Uptime Kuma, ntfy, Diun, Homepage, Portainer, Dozzle, n8n, Syncthing, tickets (family helpdesk), `ops/maintenance`, `ops/gitops_executor` |

The GitOps executor (`ops/gitops_executor`) runs here: Gitea Actions on `cmp01` SSH in with a
forced-command key and ask it to `check`/`apply` — see [`../plan/gitops.md`](../plan/gitops.md).
n8n schedules maintenance, the dual-WAN watch and VPN auto-heal.

> **Mixed Debian releases:** `util01` is trixie, `gw01`/`cmp01` are bookworm. The `system/apt`
> and `system/docker` roles must derive the apt suite/codename from
> `ansible_distribution_release` rather than hardcoding `bookworm`, or the Docker repo won't
> resolve on `util01`.

### `ai01` — AI workloads · `10.0.2.9`

| | |
|---|---|
| Hardware | Mac Mini M4 Pro |
| OS | macOS 15 (`macos` group) |
| Purpose | Local LLM inference |
| Runs | omlx (Apple MLX inference server via Homebrew tap + own launchd plist — **not** Docker; Docker on macOS gets no Metal acceleration) serving Qwen3-30B-A3B 4-bit |

Unified memory holds a larger model than the A4000's 16 GB VRAM, so the long-context agent
model lives here; short-context classification stays on `cmp01`. Ollama was rejected in favour
of omlx (see [`services.md`](services.md#ai01--ai-workloads)). The play (`playbooks/hosts/ai01.yml`)
is not currently imported by `site.yml`.

### `ctl01` — Admin / control node · `10.0.2.4`

| | |
|---|---|
| Hardware | Mac Mini M1 |
| OS | macOS 15 (`macos` group) |
| Purpose | Ansible control node, jumphost (reached over `gw01`'s Tailscale subnet route; it does not run Tailscale itself), research agent host |
| Runs | Colima (container runtime), `researchd` research agent (`research.puhome.net`) |

Docker Engine can't run natively on macOS, so **Colima** provides the Docker-compatible
socket `researchd` needs; it is built with a single writable mount (`colima_mounts` in
`hosts/host_vars/ctl01/vars.yml`) so the VM never sees the vault password or SSH key. `ai01`
deliberately does **not** run Colima — its only workload (omlx) is native for Metal acceleration.
The dev toolchain (Go/Node/kubectl/Helm/kind/AWS CLI) was dropped (roadmap 8c). The play
(`playbooks/hosts/ctl01.yml`) is not currently imported by `site.yml`.

Holds an Omada DHCP reservation at `10.0.2.4` (assigned 2026-08-30).

### `dns01` — DNS appliance · `10.0.2.7`

| | |
|---|---|
| Hardware | Raspberry Pi Zero (armv6) |
| OS | Debian-based (Raspberry Pi OS), Pi-hole v5 <!-- TODO verify exact release --> |
| Purpose | Large ad/tracker blocklists; Blocky's first upstream and the secondary DHCP resolver |
| Runs | Pi-hole (installed by the official installer, **not** Ansible) |

Managed for its **Pi-hole config only** (`playbooks/hosts/dns01.yml`: `system/hostname`,
`system/device_keys`, `services/network/pihole`). It lives in its own `dns` group — *not*
`linux` — so it never gets the docker/apt bootstrap, and gets no Beszel agent (no armv6
build). See [dns01 runbook](../runbooks/dns01-pihole.md).

## Unmanaged / semi-managed hosts

| Host | IP | Hardware / OS | Status | Purpose |
|---|---|---|---|---|
| `router` | `10.0.2.1` | Omada, dual-WAN | unmanaged | Edge routing (ACT + Airtel load share) |
| `omada` | `10.0.2.21` | Omada controller | unmanaged | Network management UI/API |
| `ha01` | `10.0.2.10` | Raspberry Pi 5 / Home Assistant OS | unmanaged host; **core config managed via API** | Home automation. Plain HTTP on :80; `ha.puhome.net` is a direct Blocky record (no nginx/SSO). `services/home/home_assistant_config` runs on the control node (`connection: local`) |
| `nas01` | `10.0.2.6` | TrueNAS, RAIDZ2 | **semi-managed** | Primary storage; NFS exports driven via TrueNAS API (`services/storage/truenas_nfs`, `connection: local`) |
| `nas02` | `10.0.2.3` | Synology, 4 TiB RAID1 | unmanaged | Backup target (Restic over SFTP; NFS is off) |

## Cross-cutting inventory groups

- `docker_hosts` — `gw01`, `cmp01`, `util01`
- `gpu_nodes` — `cmp01`
- `storage_nodes` — `nas01`, `nas02`
- `backup_clients` — `cmp01`, `util01`
