# Maintenance

Keeping the fleet patched, containers current, and data recoverable — the recurring pain
point v3 is meant to solve. Four independent layers, all reporting into a single ntfy sink.

## 1. OS security patches — automatic

Role `system/unattended_upgrades` (applied from `playbooks/bootstrap/linux.yml`) on every Linux host:

- `unattended-upgrades` enabled, **security pocket only**.
- Auto-install, **no automatic reboot** (reboots are layer 2's job).
- Applies to `gw01`, `cmp01`, `util01`.

## 2. Full OS upgrades — deliberate

A tagged play, run on demand:

```bash
ansible-playbook site.yml --tags patch      # or: ansible-playbook playbooks/ops/patch.yml --tags patch
```

`playbooks/ops/patch.yml` is tagged `never`, so it only runs when `patch` is asked for.

- `apt update && apt full-upgrade` (+ autoremove/autoclean) across the Linux fleet.
- Checks `/var/run/reboot-required`; reboots hosts **serially** (`serial: 1`) so DNS/proxy and
  compute never go down together.
- `gw01` is a separate play: it upgrades and reboots last and alone.
- macOS hosts (`ctl01`, `ai01`) are not covered by this play.

## 3. Container updates — Diun detects, n8n applies, ntfy reports

**Changed 2026-08-30 (user directive).** This section previously read "never
auto-update; Diun only notifies." Stateless services are now upgraded
automatically. `maintenance.sh` reports to `homelab-updates`; the n8n workflow reports the
outcome to `homelab-jobs`. The data-loss concern that motivated the original rule is
preserved as a **hold list** rather than a blanket prohibition.

```
Diun (one per docker host — gw01, cmp01, util01 — watches the local socket; every 6h)
   │ new digest
   ├──▶ ntfy  homelab-updates          (unchanged — you still see every detection)
   └──▶ n8n webhook /webhook/diun-update
            │
            ├─ status != "update" ──▶ ntfy, no action
            └─ status == "update"
                   │
                   ▼
            ssh (forced command) ──▶ ops/maintenance : maintenance.sh --image <ref>
                   │
                   ├─ project in hold list ──▶ ntfy: held, apply manually
                   └─ otherwise ──▶ docker compose pull + up -d ──▶ ntfy: updated
                   │
                   ▼
            n8n branches on exit code ──▶ ntfy homelab-jobs (pass or fail)
```

### Hold list — never upgraded automatically

`maintenance_hold_projects` in `roles/ops/maintenance/defaults/main.yml`:

| Project | Why |
|---|---|
| `paperless` | Postgres 17 + Redis. An unattended major bump can leave an unreadable data directory |
| `authentik` | Postgres 16 + Redis, and it gates every other service |
| `n8n` | Recreating it would kill the workflow performing the upgrade |

A held project still produces a priority-4 ntfy naming the exact command to run:
`ansible-playbook site.yml --tags <project>`.

### Version-locked projects — pinned tag, deliberate bump

A *held* project is one Diun may detect but n8n may not apply. A **version-locked**
project goes one step further: its tag is pinned in Ansible, so `pull` has nothing
newer to fetch and the auto-upgrade path cannot move it at all.

| Project | Pin | Why |
|---|---|---|
| `beszel` | `beszel_version` in `hosts/group_vars/all/vars.yml` | The hub image and the agent binary on every host are one release pair, and nothing in this pipeline compares them. On `:latest` the hub walked itself to 0.20.0 while every agent sat on 0.18.8 — found 2026-09-21, invisible until someone looked. |

Pinning would otherwise make the project go silent, since Diun's default watch is the
digest of the running tag and a released version tag never changes. So the beszel
container carries `diun.watch_repo=true` plus a semver `diun.include_tags`: a real
release still lands on `homelab-updates`. Applying it is a reviewed PR, not an
auto-upgrade:

1. Diun reports a `new` event for `henrygd/beszel:<tag>`; `homelab-diun-update`
   forwards it to `homelab-beszel-bump` (a webhook self-call).
2. `homelab-beszel-bump` opens a Gitea PR on branch `bump/beszel-<tag>` changing
   `beszel_version`, but only if `<tag>` is strictly newer than the value on
   `master`. A stale or duplicate notice is ignored; an existing branch means the
   PR is already open (low-priority ntfy, no second PR).
3. A human reviews and merges it; CI then deploys the hub and every managed agent in
   one run. Nothing is auto-merged.

The workflow is gated on `vault_gitea_write_token` (absent = not imported). The
hand-deployed NAS agents (`nas01`, `nas02`) are not covered by the deploy and must be
bumped to the same version by hand
([`beszel-nas-agents`](../runbooks/beszel-nas-agents.md)). The follow-on
`No running container uses henrygd/beszel:<new> — nothing to do` from `maintenance.sh`
is the expected outcome, not a failure.

### Discovery, not configuration

Neither the host list nor the project list is hand-maintained. Hosts come from
the `docker_hosts` inventory group; projects are discovered from
`/opt/homelab/*/compose/docker-compose.yml` on each host; the image→project
mapping is resolved at run time from `docker ps`. A new service is covered the
moment it is deployed.

### How change is detected (and a trap)

`upgrade_project` compares `docker compose ps -q` (container ids) before and
after `pull` + `up -d`. It deliberately does **not** compare
`docker compose images -q`: that reports the images of *running containers*, so
it reads identically before and after a pull and every project looks "already
current". The pulled image then sits unreferenced until `--prune` deletes it,
leaving containers permanently stale while the job reports success. This bit
`bazarr` and `radarr` on 2026-08-30 before it was fixed.

`up -d` runs unconditionally because it is idempotent — it recreates only the
services whose image actually changed.

Likewise the image→project lookup asks each project `docker compose config
--images` rather than reading `docker ps --format '{{.Image}}'`. Once a tag has
moved (which happens after any pull+prune cycle) `docker ps` reports a bare
image id, and matching on it silently stops finding anything.

### Access model

n8n reaches the script over SSH with a key restricted by a **forced command** in
the `ansible` user's `authorized_keys` — that key can invoke nothing but
`maintenance.sh`, and the script whitelists its own flags. Verified: presenting
the key with `cat /etc/shadow` returns the script's usage text.

### Modes

| Command | Effect |
|---|---|
| `--image <ref>` | Upgrade whichever project runs that image (the Diun path) |
| `--upgrade-all` | Every project not held |
| `--prune` | Reclaim images + build cache, remove containers exited >30 days |
| `--all` | `--upgrade-all` then `--prune` — the weekly job |

### Schedule

`homelab-weekly-maintenance` in n8n runs `--all` on **Sundays 04:00**
(`n8n_maintenance_weekday: 0`, `n8n_maintenance_hour: 4`), after the nightly restic window.
It and `homelab-diun-update` (and the other n8n workflows — beszel-bump, vault-ingest, …)
are defined as JSON under `roles/services/productivity/n8n/templates/` and imported with
the n8n CLI, so they live in git rather than only in n8n's database.

### Still true

Manual application remains available and is the only path for held projects.
Watchtower is still not used — the upgrade decision is made by Ansible-managed
config, and every action is reported.

## 4. Backups — Restic → nas02 over SFTP

Role `ops/restic` (`playbooks/ops/backups.yml`, tag `backup`) on the `backup_clients` group
(`cmp01`, `util01`), on a systemd timer (nightly 02:30 + up to 15 min jitter).

**Scope is deliberately selective** (originally just two data sets, user directive
2026-08-22; extended since). Only *original* data — no upstream, not reproducible — or
config that isn't codified is backed up. Everything else on `/opt/homelab` is reproducible
from this Ansible repo, so it is rebuilt by re-running the role, not restored. Each host
declares its own `restic_paths` / `restic_pre_commands` / `restic_excludes` in host_vars; a
host with no paths self-skips. Authoritative list: `hosts/host_vars/<host>/vars.yml`.

| Host | Data set | Pre-hook |
|---|---|---|
| `cmp01` | `paperless/export` | `docker exec paperless document_exporter … --delete` (engine-independent export) |
| `cmp01` | `jellyfin`, `arr` (un-codified settings, SSO plugin, arr wiring) | — |
| `cmp01` | `pad_data_dir` (scratchpad notes) | — |
| `cmp01` | `research_tree_dir` (research agent output — the only copy) | — |
| `cmp01` | `gitea_data_dir` (SQLite, app.ini) and `gitea_repos_dir` (NFS repos + LFS) | — |
| `util01` | `/opt/homelab/syncthing/data` | — |

`cmp01` excludes `**/cache`, `**/transcodes`, `**/MediaCover`, `**/log(s)`, `gluetun`,
`**/.flatnotes`. Derived knowledge-base artefacts (mirror, merged tree, index, built site)
are deliberately **not** backed up — see [`knowledge.md`](knowledge.md#backups).

- **Repo:** `sftp:backup@10.0.2.3:/restic/<host>` (Synology `nas02`; NFS off, SFTP on; the
  path is relative to the SFTP chroot), reached with a dedicated
  `keys/restic_backup_ed25519` key by the root-run job.
- **Excluded:** bulk media (`/mnt/media`) — TrueNAS snapshots handle that.
- **Retention:** `--keep-daily 7 --keep-weekly 4 --keep-monthly 6`, `restic forget --prune`.
- **Verification:** weekly `restic check --read-data-subset=5%` (Sundays); every run pings a
  dedicated **Uptime Kuma** push monitor on success (`restic_kuma_push_url`) and POSTs to
  **ntfy** `homelab-backup` on failure, so a *silent* backup failure surfaces as a red dot.

**Manual prerequisites (one-time, on the Synology `nas02`):** enable SSH; create a `backup`
user with a home dir; add `keys/restic_backup_ed25519.pub` to its `~/.ssh/authorized_keys`;
create a `restic` shared folder it can write. Add `vault_restic_password` to the vault.
Then `ansible-playbook site.yml --tags backup`.

Secrets: `vault_restic_password`, plus an SSH key for the `backup` user on `nas02`.

## Notification sink

Everything above publishes to **ntfy** on `util01` (`ntfy.puhome.net`, port 8091; one topic
per concern):

| Source | ntfy topic | Trigger |
|---|---|---|
| Diun, `ops/maintenance` | `homelab-updates` | new image available (one Diun per docker host); update applied / held |
| n8n jobs | `homelab-jobs` | every n8n run, pass or fail (a log, not an alert) |
| `ops/restic` | `homelab-backup` | backup failed (success is signalled by the Kuma push monitor) |
| Uptime Kuma, Beszel | `homelab-alerts` | monitor down (incl. missed backup ping); host health |
| `ops/gitops_executor` | `homelab-deploy` | deploy started / succeeded / failed |

Individual workflows use further topics (e.g. `homelab-wan`, `homelab-gluetun`,
`homelab-nzbget`, `homelab-vault`, `homelab-gitea`) — see the n8n and role defaults.

**Phone delivery** is not the ntfy iOS app (its push never worked here). A sidecar
(`ntfy-relay`) subscribes to `homelab-alerts` and `homelab-updates` and forwards each
message to n8n, which sends it to Telegram; `homelab-jobs` is deliberately not relayed. See
[`../runbooks/notifications.md`](../runbooks/notifications.md).

## Alerting

Two layers, both pushing to the ntfy topic **`homelab-alerts`**:

- **Uptime Kuma → ntfy** (`uptime_kuma_config`): an `ntfy-alerts` notification (priority 5,
  default + applied to all monitors), so any DOWN service (`*.puhome.net`) or a silent
  **Backups** push monitor alerts. Covers service availability and, indirectly, host-down.
  WAN link health is probed by `ops/wanwatch` (see
  [`../runbooks/dual-wan-monitoring.md`](../runbooks/dual-wan-monitoring.md)).
- **Beszel → ntfy** (`beszel_hub`): a shoutrrr `ntfy://` webhook in the user's settings +
  per-system alerts (`beszel_alert_specs`: Status down 10 min, CPU/Memory/Disk ≥ 90% for
  15 min) on every registered system (`linux` + `macos` hosts + `nas01`/`nas02`). Covers
  host health — a node down, disk filling (relevant for nas01's degraded pool), sustained
  high CPU/memory. Beszel has no sendmail, so email alerts don't work — the ntfy webhook is
  the channel.

Existing per-source notifications remain: restic (`homelab-backup` + Kuma push), Diun
(`homelab-updates`), GitOps deploy (`homelab-deploy`).
