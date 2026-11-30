# Hosts

Quick reference. The executable source of truth is [`hosts.yml`](hosts.yml); the narrative
spec is [`../docs/spec/hosts.md`](../docs/spec/hosts.md) and the service catalog is
[`../docs/spec/services.md`](../docs/spec/services.md).

## Nodes

| Hostname | IP | Hardware / OS | Management | Purpose |
| -------- | --- | ------------- | ---------- | ------- |
| `gw01`   | 10.0.2.2  | Raspberry Pi 5 · Debian | managed (`linux`) | Gateway — DNS, reverse proxy, remote access |
| `cmp01`  | 10.0.2.5  | custom PC (A4000) · Debian | managed (`linux`) | Compute node |
| `util01` | 10.0.2.8  | mini PC · Debian 13 | managed (`linux`) | Utility node — observability, ops, SSO |
| `ctl01`  | 10.0.2.4  | Mac Mini M1 | managed (`macos`) | Control node, jumphost |
| `ai01`   | 10.0.2.9  | Mac Mini M4 Pro | managed (`macos`) | Local LLM inference |
| `dns01`  | 10.0.2.7  | Raspberry Pi Zero · Pi-hole | managed (`dns`, Pi-hole config only) | DNS node |
| `ha01`   | 10.0.2.10 | Raspberry Pi 5 · Home Assistant OS | unmanaged (config via API) | Home automation |
| `nas01`  | 10.0.2.6  | custom PC · TrueNAS, 24 TB RAIDZ2 | unmanaged (NFS exports via API) | Primary storage |
| `nas02`  | 10.0.2.3  | Synology | unmanaged | Restic backup target |
| `router` | 10.0.2.1  | Omada | unmanaged | Dual-WAN router |
| `omada`  | 10.0.2.21 | Omada controller | unmanaged | Network controller |

## Node to process mapping

### `cmp01` — compute (Debian)

1. arr/downloader stack (nzbget, qBittorrent, Sonarr, Radarr, Lidarr, Bazarr, Prowlarr) behind gluetun VPN
2. Jellyfin + Seerr, Kavita, Navidrome / Lyrion (LMS) / slskd / Soularr (music)
3. Paperless-ngx (+ paperless-ai, llama.cpp)
4. Gitea (`git.puhome.net`) + Actions runner
5. Knowledge base (vault mirror/merge/index, Quartz wiki, vaultask search), Open WebUI + LiteLLM
6. Filebrowser, flatnotes (`pad`)

### `nas01` — TrueNAS

1. Dedicated storage layer (NFS) for the arr stack, Jellyfin, Kavita, Paperless and Gitea repos

### `nas02` — Synology

1. Dedicated backup machine (Restic over SFTP)

### `gw01` — gateway (Debian)

1. Blocky DNS (local names + small blocklist subset)
2. nginx reverse proxy + certbot wildcard TLS
3. Tailscale subnet router / exit node
4. wanwatch (per-ISP probes)

### `dns01` — Pi-hole

1. Large ad/tracker blocklists; conditional-forward of `puhome.net` to Blocky

### `util01` — utility (Debian)

1. Authentik SSO (`auth.puhome.net`)
2. Homepage dashboard (`dash.puhome.net`)
3. Beszel hub (`metrics.puhome.net`)
4. n8n (`n8n.puhome.net`), ntfy, Diun
5. Portainer (`docker.puhome.net`), Dozzle (`logs.puhome.net`)
6. Uptime Kuma (`synthetics.puhome.net`)
7. Syncthing (`sync.puhome.net`), family helpdesk (`help.puhome.net`)
8. GitOps executor + maintenance script

### `ctl01` — admin (macOS)

1. Ansible control node / jumphost (reached over the Tailscale subnet route on `gw01`)
2. Colima + research agent (`researchd`, `research.puhome.net`)

### `ai01` — AI (macOS)

1. omlx (Apple MLX inference server, Qwen3-30B-A3B 4-bit)

### `ha01` — Home Assistant

1. Home Assistant OS (plain HTTP, `ha.puhome.net` → direct Blocky record, no proxy/SSO)
