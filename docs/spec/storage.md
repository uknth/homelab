# Storage

How persistent data is laid out across the fleet. This is the single most important spec to
get right — the arr stack and Jellyfin are unusually sensitive to storage topology.

## The golden rule

**Service state on local NVMe; bulk media on NFS.**

- Every application database — Sonarr/Radarr/Prowlarr/Bazarr (SQLite), Jellyfin (SQLite),
  Paperless (Postgres), Kavita (SQLite), Gitea (SQLite) — lives on `cmp01`'s **local disk**.
- Only large media files (movies, shows, music, books, downloads) and Gitea's
  repositories/LFS objects (see [Gitea repositories](#gitea-repositories-on-nfs)) live on
  **NFS from `nas01`**.

SQLite over NFS corrupts under lock contention. This is the most common way a self-hosted
arr/Jellyfin stack dies, and it is silent until the database is already damaged. Never put a
`config/` directory on the NFS mount.

## Layout on `cmp01`

```
/opt/homelab/                     local NVMe (service_root) — service state, rendered config
  <service>/config/               app config + SQLite DBs
  <service>/compose/              docker-compose.yml + .env (rendered by Ansible)
  paperless/{pgdata,redis,export}/  Paperless Postgres + Redis (local); export/ is the Restic source
  gitea/data/                     Gitea app.ini + SQLite db (gitea_data_dir)

/mnt/media/data                   NFS mount from nas01 (see below) — media library + downloads
/mnt/scratch/incomplete           NFS mount from nas01 scratch-pool (see below)
/mnt/gitea                        NFS mount from nas01 — Gitea repositories + LFS
```

`service_root` (`/opt/homelab`), `config_dir` and `data_dir` in
`hosts/group_vars/all/vars.yml` resolve under it. Do not spread service config across the
NFS mounts.

## The single-mount requirement

`nas01` exports **one** media dataset, mounted **once** on `cmp01` at `/mnt/media/data`
(`media_data_dir`; `media_root` is `/mnt/media`).

Hardlinks and atomic (instant, no-copy) moves only work *within a single filesystem*. The arr
apps hardlink a completed download into the library instead of copying it — this only works if
the downloader's `torrents/` dir and the library's `media/` dir are under the same mount.
Splitting media into separate mounts (`/mnt/movies`, `/mnt/tv`, …) breaks hardlinking, doubles
disk usage, and turns imports into slow full copies.

## Permissions — align to the existing owner (uid/gid 1001)

Ownership drift between host and containers is the second-most-common arr failure. The
existing library on the NAS is **already owned by uid/gid 1001** — which is exactly the
`ansible` user on `cmp01` (the export has no `maproot`, so NFS passes the client's uid/gid
straight through). So v3 **aligns to 1001** rather than forcing a new `media` GID and chowning
500+ items:

- `media_uid: 1001` / `media_gid: 1001` in `hosts/group_vars/all/vars.yml`. (Gitea is the
  exception: its container user and its NFS dataset are uid/gid 1000:1000.)
- Every container that touches the media mount runs `PUID`/`PGID` = these, so files it writes
  stay owned consistently and the arr apps can hardlink/move freely.
- These are **pinned constants**, not derived from `ansible_user` at runtime (the v2 mistake —
  it drifts per host). They just happen to equal `cmp01`'s ansible uid today.

(If the fleet ever gains a second media consumer whose ansible uid differs, switch the export
to a `mapall`/`maproot` of 1001 on the TrueNAS side so the client uid no longer has to match.)

## Layout of the export

The NFS export is the single handoff dir — one filesystem, so hardlinks/atomic moves work:

```
/mnt/media/data/            (NFS mount of nas01:/mnt/data-pool/media/data)
  downloads/                completed downloader output (usenet/, torrents/)
  movies/  shows/  music/  books/   libraries (arr-managed)
  whisparr/  yt/
```

## `nas01` — TrueNAS (semi-managed via API)

NFS is live (`10.0.2.6:2049`), TrueNAS SCALE 25.10. The `media` dataset
(`data-pool/media`) and its `data` export **already exist with real data** — Ansible does
**not** create datasets. The `services/storage/truenas_nfs` role manages the *export
definition* through the TrueNAS **REST API** (`ansible.builtin.uri`; no core module exists),
idempotently (create-if-missing, update-if-drifted on `hosts` / `ro` / `enabled`). The
exports it manages (`truenas_nfs_exports`):

| Export path | Variable | Allowed clients |
|---|---|---|
| `/mnt/data-pool/media/data` | `media_nfs_export` | `10.0.2.5` (`cmp01`) |
| `/mnt/data-pool/gitea` | `gitea_nfs_export` | `10.0.2.5` (`cmp01`) |

The `scratch-pool/incomplete` export (below) is **not** in `truenas_nfs_exports` — it is
defined by hand on TrueNAS <!-- TODO verify -->.

The role runs on the **control node** (`connection: local`, `playbooks/hosts/nas01.yml`)
against the API; nas01 has no ansible account. Needs `vault_truenas_api_key`.

`cmp01` mounts the exports via the `system/nfs_mounts` role (`ansible.posix.mount`,
NFS v4.2, `hard,noatime,_netdev`, persisted in fstab) — `nfs_mounts` in the role defaults:

| Export | Mount point on `cmp01` |
|---|---|
| `media_nfs_export` | `/mnt/media/data` (`media_data_dir`) |
| `scratch_nfs_export` (`/mnt/scratch-pool/incomplete`) | `/mnt/scratch/incomplete` (`scratch_incomplete_dir`) |
| `gitea_nfs_export` | `/mnt/gitea` (`gitea_repos_dir`) |

### Gitea repositories on NFS

Gitea (`services/development/gitea`, cmp01) splits its storage: repositories + LFS objects
sit on the `/mnt/gitea` NFS mount (RAIDZ2 — some repos have no upstream remote), while the
SQLite database and `app.ini` stay on **local** disk at `/opt/homelab/gitea/data`, per the
golden rule. The `data-pool/gitea` dataset (owner 1000:1000) must be created by hand on
TrueNAS first; `truenas_nfs` then manages the export. Both halves are Restic'd (below).

## `nas02` — Synology (backup target)

- **NFS is disabled**; the box runs SMB + SSH (verified: ports 22/80/443/445/5000 open, 2049
  closed).
- Restic writes an encrypted, deduplicated repository over **SFTP**
  (`sftp:backup@10.0.2.3:/restic/<host>`; the path is relative to the Synology SFTP chroot).
- Requires SSH enabled on the Synology and a dedicated `backup` user. No NFS/SMB mount needed
  on the clients.

See [`maintenance.md`](maintenance.md) for the Restic policy (schedule, retention, what's
included, verification).

## What is backed up vs. snapshotted

Restic sources are declared per host in `restic_paths` (`hosts/host_vars/<host>/vars.yml`);
hosts in the `backup_clients` group (`cmp01`, `util01`) are backed up to `nas02`.

| Data | Mechanism | Host |
|---|---|---|
| Paperless documents (`/opt/homelab/paperless/export`, written by a `document_exporter` pre-hook) | Restic → `nas02` (SFTP) | `cmp01` |
| Jellyfin + arr config (`/opt/homelab/jellyfin`, `/opt/homelab/arr`) — not codified settings, SSO plugin, arr wiring | Restic → `nas02` | `cmp01` |
| Scratchpad notes (`pad_data_dir`) | Restic → `nas02` | `cmp01` |
| Research agent's published tree (`research_tree_dir`) — original data, no upstream | Restic → `nas02` | `cmp01` |
| Gitea local data (`gitea_data_dir`: app.ini, SQLite) and repositories (`gitea_repos_dir`, NFS) | Restic → `nas02` | `cmp01` |
| Syncthing data (`/opt/homelab/syncthing/data`) | Restic → `nas02` (SFTP) | `util01` |
| Bulk media (`/mnt/media`) | TrueNAS snapshots (not Restic — too large) | `nas01` |

**Backup scope is deliberately selective:** only data that is *original* (no upstream, can't
be regenerated) or whose manual configuration isn't codified is Restic'd — *not* all of
`/opt/homelab`. Everything else (service config, DBs, derived knowledge-base artefacts) is
reproducible from this Ansible repo, so it is rebuilt by re-running the role, not restored.
Scope started as just Paperless + Syncthing (2026-08-22) and has grown since; see
`hosts/host_vars/cmp01/vars.yml` for the authoritative list and its per-entry rationale.

## Scratch pool for in-progress downloads

In-progress/incomplete downloads live on **`scratch-pool`** (a separate, healthy
pool on nas01), not the RAIDZ2 `data-pool` — this keeps download write-churn and
fragmentation off the main pool (and off the degraded array). **Completed**
downloads still land on `data-pool` alongside the library, so hardlinks / atomic
moves are preserved.

- `scratch-pool/incomplete` (NFS) → mounted on cmp01 at `/mnt/scratch/incomplete`
  (`system/nfs_mounts`), mounted into nzbget + qBittorrent as `/scratch`.
- **nzbget:** `InterDir=/scratch/nzbget` (in-progress) → `DestDir=/data/downloads/usenet` (complete).
- **qBittorrent:** `Session\TempPath=/scratch/qbittorrent` (in-progress) → `DefaultSavePath=/data/downloads/torrents` (complete).
- On completion the client does a one-time cross-pool copy scratch→data-pool; the
  *arr then hardlinks data-pool→library (same filesystem). Owned uid/gid 1001
  (scratch dataset chowned to 1001 to match the media convention).

**Codified:** the `arr` role now enforces the client config-file
settings (nzbget Inter/DestDir + optional creds; qbit Temp/DefaultSavePath +
`AuthSubnetWhitelist`) via `tasks/download_config.yml`. LSIO apps rewrite their
conf from memory on shutdown, so the role edits **only while the container is
stopped**, and only when the conf **drifts** (idempotent + non-disruptive; verified
it self-heals a broken path and no-ops when correct). nzbget creds are enforced
only if `vault_nzbget_username`/`vault_nzbget_password` are set (else left as-is).
