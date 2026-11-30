# Architecture

Design of the v3 homelab. See [`../plan/roadmap.md`](../plan/roadmap.md) for how far along
the build is.

Network facts first verified against the live network on 2026-08-21 (port/DNS/NFS probes + SSH),
and re-synced with the code on 2026-10-17. Where this
doc and [`../../hosts/hosts.yml`](../../hosts/hosts.yml) disagree, the inventory wins.

## Network

| | |
|---|---|
| Subnet | `10.0.2.0/24` |
| Router | `10.0.2.1` — Omada, dual-WAN load share (ACT Fibernet + Airtel Black), unmanaged |
| WAN probes | `10.0.2.19` → WAN1 (ACT), `10.0.2.20` → WAN2 (Airtel) — alias IPs on `gw01`, pinned per-WAN by Omada policy routing so each ISP can be tested independently (`ops/wanwatch`, see [dual-wan-monitoring](../runbooks/dual-wan-monitoring.md)) |
| Controller | `10.0.2.21` — Omada controller, unmanaged |
| Primary DNS (DHCP) | `10.0.2.2` (Blocky on `gw01`) |
| Secondary DNS (DHCP) | `10.0.2.7` (Pi-hole on `dns01`) |
| Base domain | `puhome.net` (Cloudflare-hosted — enables DNS-01 wildcard TLS) |
| Host FQDN scheme | `<name>.host.puhome.net` |
| Service FQDN scheme | `<service>.puhome.net`, reverse-proxied by nginx on `gw01` |
| Remote access | Tailscale; `gw01` is the subnet router advertising `10.0.2.0/24` |

Static IP assignment is done in the Omada controller (DHCP reservation), not on the hosts
(`ctl01` holds `10.0.2.4`, reserved 2026-08-30; `ha01` is the exception — its static IP is set in
Home Assistant's network settings). `ssh.git.puhome.net` resolves to `10.0.2.18`, a macvlan
sidecar on `cmp01` that carries Gitea's portless SSH.

## DNS design

Blocky and Pi-hole have **distinct jobs** — this is deliberate, not redundant:

- **Blocky (`gw01`)** — authoritative for local names. Resolves `*.puhome.net` and
  `*.host.puhome.net` from the inventory, so local services (and Tailscale clients) resolve
  by name. It also carries a **small blocklist subset** (StevenBlack hosts + URLhaus malware),
  so blocking survives a Pi-hole outage.
- **Pi-hole (`dns01`)** — the main ad/tracker blocker, carrying the **large** blocklists.

```
DHCP advertises:  primary 10.0.2.2 (Blocky) · secondary 10.0.2.7 (Pi-hole)

Blocky @gw01
  *.puhome.net            → answered locally (mapping generated from inventory)
  small blocklist subset  → 0.0.0.0 (StevenBlack + URLhaus, refreshed every 24h)
  everything else         → upstream group, strict order:
                              1. Pi-hole (10.0.2.7)       ← large blocklists
                              2. Cloudflare DoH (1.1.1.1) ← fallback, no bootstrap DNS needed
                              3. Quad9 DoH                ← last resort

Pi-hole @dns01
  puhome.net              → conditional-forward to 10.0.2.2 (Blocky)   ← see note
  everything else         → DoH upstream + gravity blocklists
```

Uptime Kuma probes both resolvers (resolving an external name through each) and alerts to
Telegram via ntfy → ntfy-relay → n8n.

Correctness requirements baked into the roles:

1. **Blocky needs fallback upstreams.** Without them, a dead Pi Zero takes down all DNS.
   With Cloudflare and Quad9 DoH as further `strict`-ordered upstreams, a Pi-hole outage
   degrades to "smaller blocklist", not "no internet".
2. **Blocklists can break platform services.** `push.apple.com` was on
   `blocklistproject/ads.txt` and answered `0.0.0.0` network-wide until
   whitelisted (2026-08-31). Worth checking here first whenever push, activation
   or sync misbehaves on the LAN but works on cellular. The shared `dns_allowlist`
   (group_vars/all) is applied to both Blocky and Pi-hole.
3. **Pi-hole needs a conditional forward for `puhome.net → 10.0.2.2`.** Clients pick either
   advertised resolver arbitrarily; without this, local names silently fail for whoever
   lands on the secondary. Managed on `dns01` by `services/network/pihole`
   (see [dns01 runbook](../runbooks/dns01-pihole.md)).
4. **Blocky's list loading is non-blocking** (`strategy: fast`), so an unreachable list
   never stops it from starting or answering.

Tailscale split-DNS maps `puhome.net → 10.0.2.2` so local names resolve remotely.

## Access model

Three distinct planes, deliberately independent so a failure in one never locks out another:

- **End users → services: Single Sign-On via Authentik.** Every user-facing service sits
  behind one identity provider (Authentik on `util01`, `auth.puhome.net`), enforced by nginx
  forward-auth on `gw01`. One login, one credential set, one MFA policy — no per-app logins.
  See [`auth.md`](auth.md).
- **Admin → hosts: the `ansible` service account.** All managed hosts are administered through
  a single `ansible` account (`system/ansible_user`, key `keys/ansible_rsa.private`). SSH is
  key-based and **independent of Authentik** — a broken SSO never locks you out of the fleet
  (break-glass). `uknth` remains a personal admin login on each host, unified onto one public
  key across the fleet (see [`conventions.md`](conventions.md#unified-uknth-login)).
- **Remote access: Tailscale on `gw01` only.** `gw01` is the **sole** Tailscale node, running
  as a subnet router advertising `10.0.2.0/24` with split-DNS `puhome.net → 10.0.2.2`. No other
  host runs Tailscale — the subnet router reaches the whole fleet. `ctl01` (Mac Mini M1) is the
  Ansible **control node**, reached over that subnet route.
  - **Key expiry is disabled** for gw01 directly in the admin console, so the subnet router
    stays permanently connected. (The auth key's own 90-day expiry then only matters for
    *re-registering* a node, never for staying online.) The role also supports advertising an
    ACL tag (`tailscale_tags`) — tagged devices are expiry-exempt too — but that's unused
    since the direct toggle is available.
  - gw01 also advertises itself as an **exit node** (`tailscale_advertise_exit_node: true`),
    so you can route internet traffic through home when remote. Approved in the admin console
    alongside the subnet route.
- **Personal devices:** each gets its own SSH key, registered in
  `hosts/group_vars/all/devices.yml` and deployed by `system/device_keys` (see
  [`conventions.md`](conventions.md#unified-uknth-login)).
- **Onboarding a host:** run `init.yml` (idempotent — creates the `ansible` account, skips when
  already done). See [`conventions.md`](conventions.md#bootstrapping-a-new-host).

## Storage

See [`storage.md`](storage.md) for the full design. Summary:

- **`nas01` (TrueNAS, RAIDZ2)** — primary storage. NFS is live on `10.0.2.6:2049`. Exports a
  single `media` dataset consumed by `cmp01` as one mount at `/mnt/media`.
- **`nas02` (Synology, 4 TiB RAID1)** — backup target. **NFS is disabled**; it runs SMB + SSH.
  Restic writes to it over **SFTP**.
- **Golden rule:** service *state* (SQLite/Postgres) lives on `cmp01`'s local NVMe; only bulk
  *media* lives on NFS. SQLite over NFS corrupts — this is the most common way an arr stack dies.

`nas01` is **semi-managed**: Ansible drives its NFS exports through the TrueNAS REST API but
does not otherwise configure it. `nas02` is unmanaged (Restic targets it as an external repo).

## Topology

```mermaid
flowchart TB
    internet((Internet))
    internet --- edge["router · 10.0.2.1\nOmada dual-WAN · unmanaged"]
    edge --- gw01

    subgraph managed["Managed — Ansible (ansible user)"]
        gw01["gw01 · Pi 5 · 10.0.2.2\nBlocky · nginx · certbot · TS subnet router · wanwatch"]
        cmp01["cmp01 · 10.0.2.5\n8c/16t · 62GB · A4000\narr · jellyfin · music · paperless · gitea\nknowledge base · open webui"]
        util01["util01 · 10.0.2.8\nauthentik · beszel · uptime-kuma · ntfy · diun\nhomepage · portainer · dozzle · n8n · syncthing\ngitops executor"]
        ctl01["ctl01 · M1 · 10.0.2.4\ncontrol node · colima · researchd"]
        ai01["ai01 · M4 Pro · 10.0.2.9\nomlx (MLX, Qwen3-30B-A3B)"]
        dns01["dns01 · Pi Zero · 10.0.2.7\nPi-hole · ad/tracker blocking\n(config only)"]
    end

    subgraph unmanaged["Unmanaged / semi-managed"]
        ha01["ha01 · Pi 5 · 10.0.2.10\nHome Assistant OS (config via API)"]
        nas01["nas01 · TrueNAS · 10.0.2.6\nRAIDZ2 · NFS · semi-managed (API)"]
        nas02["nas02 · Synology · 10.0.2.3\n4TiB RAID1 · restic-over-SFTP target"]
    end

    gw01 -->|reverse proxy| cmp01
    gw01 --> util01
    gw01 -->|upstream fallback| dns01
    cmp01 -->|NFS /mnt/media| nas01
    cmp01 -.restic SFTP.-> nas02
    util01 -.restic SFTP.-> nas02
    ctl01 -.subnet route via gw01.-> gw01
    cmp01 -.LLM.-> ai01
```

## Design principles carried into v3

- **One host, one clear purpose.** `cmp01` = compute/GPU; `util01` = observability/ops/SSO;
  `gw01` = network edge; `ctl01`/`ai01` = the two Macs (control + research agent vs. AI).
- **State local, media remote.** Never put a database on NFS.
- **Everything reverse-proxied through `gw01`.** `<service>.puhome.net` routes through
  nginx; no service is reached directly on a host port for normal use. The one deliberate
  exception is Home Assistant (`ha.puhome.net` is a direct Blocky record to `ha01`, no proxy/SSO).
- **Notify, don't auto-mutate.** Updates and backups notify (Diun, ntfy); containers never
  update themselves — upgrades are applied by `ops/maintenance` (driven by n8n) and changes by
  idempotent Ansible via GitOps. See [`maintenance.md`](maintenance.md) and
  [`../plan/gitops.md`](../plan/gitops.md).
- **Cross-platform system roles.** `roles/system/*` branch on `ansible_system` rather than
  forking per-OS — see [`conventions.md`](conventions.md).
