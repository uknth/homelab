# Migration: archive/ (v2) → roles/ (v3)

Role-by-role mapping for porting a working v2 implementation into the new v3 structure. Use
this alongside [`../spec/services.md`](../spec/services.md) (which says *what's planned and
where*) and [`../spec/conventions.md`](../spec/conventions.md) (which says *what the new
layout looks like*).

## What carries over unchanged

The core Docker-role task pattern from v2 is still correct and should be reused as-is:

1. Create required directories (`ansible.builtin.file` or `mkdir -p`).
2. Template `docker-compose.yml.j2` (and any config files) into the service directory.
3. Deploy with `community.docker.docker_compose_v2`.

Variable-prefix convention (`vw_*`, `arr_*`, etc.) and the `defaults/main.yml` +
`handlers/main.yml` + `tasks/main.yml` + `templates/` role skeleton also carry over
unchanged.

## What changes

| v2 | v3 | Why |
|---|---|---|
| `roles/docker/<category>/<service>/` | `roles/services/<domain>/<service>/` | Renamed category → domain (as built: `ai`, `auth`, `dashboard`, `development`, `documents`, `home`, `knowledge`, `media`, `monitoring`, `network`, `productivity`, `storage` — `photos` was planned but Immich is out of scope for v3) to group by what the service *does* for the user, not by deployment mechanism |
| `roles/packages/<category>/<package>/` | `roles/system/<name>/` (host-level) or `roles/dev/<name>/` (ctl01 toolchain — **never built**: roadmap phase 8c was dropped, so `roles/dev/` does not exist) | Split by *when it runs* (host bootstrap vs. dev workstation setup) rather than a flat `packages` bucket |
| `hosts/group_vars/all/vars` (no extension) | `hosts/group_vars/all/vars.yml` | File extension added |
| `hosts/group_vars/all/vault` (no extension) | `hosts/group_vars/all/vault.yml` | File extension added |
| `pb_managed.yaml`, `pb_host_*.yaml`, `playbook.yaml` (repo root, flat) | `playbooks/bootstrap/*.yml`, `playbooks/hosts/*.yml`, `site.yml` | Bootstrap vs. per-host service plays separated into subdirectories; single `site.yml` entry point |
| Host names `gateway-1`, `control-1`, `nas-2`, `workstation-1` | `gw01`, `util01`, `cmp01`, `ctl01` (+ new `ai01`) | Renamed/restructured — `control-1` (monitoring) split conceptually from `workstation-1` (dev), with AI workloads pulled out into their own host (`ai01`); see [`../spec/hosts.md`](../spec/hosts.md) |
| Linux-only fleet | Linux + macOS (`ctl01`, `ai01`) | v3 adds macOS as a managed OS — new `system/*` roles branch on `ansible_system` where a v2 role has no macOS equivalent to port from |

## Per-service source mapping

For the exact archive path to port each planned service/role from, see the "v2 reference"
column in [`../spec/services.md`](../spec/services.md) — it's kept there rather than
duplicated here so there's one place to update as roles get built.

Two porting nuances worth calling out:

- **Portainer** has no `archive/` role — its v2 implementation lives in the external
  `uknth/ansible-role-portainer` repo (listed in `requirements.yml`). Decide when
  implementing `services/dashboard/portainer` whether to keep consuming it as an external
  Galaxy role or fold it in as a local role for consistency with the rest of `services/`.
- **Beszel** splits across two v2 roles that map to two different v3 hosts: the *hub*
  (`archive/roles/docker2/monitor/beszel`) → `services/monitoring/beszel_hub` on `util01`,
  and the *agent* (`archive/roles/packages/system/beszel-agent`) → `system/beszel_agent`,
  applied to every Linux host in phase 1b so `util01` can monitor the whole fleet.

## What is still in `archive/` (audited 2026-10-17)

Everything ported has been **removed** from `archive/` ("graduated out"), so what remains is
either retired or never planned:

- `roles/docker/` — affine, joplin, kener, miniflux, pi-hole, seafile, silverbullet, statping,
  trillium, websurfx. (pi-hole already has a v3 rebuild; the copy is reference only.)
- `roles/docker2/` — `media/{arr,jellyfin,music}`, `monitor/beszel`, `services/{fusion,glance,
  immich,opencloud,paperless-ngx,vaultwarden}`, `ui/homer`. The arr/jellyfin/music/beszel/
  glance/paperless entries have v3 equivalents already built; the copies are reference only.
  Immich/Vaultwarden are out of scope for v3. <!-- TODO verify: could the already-ported copies be deleted? -->
- `roles/packages/` — `dev/*` (awscli, go, lazygit, node, skaffold, taskfile), `network/{samba,
  syncthing}`, `ops/mount-nas1`, `system/{helm,kind,kubectl}`. The dev toolchain is dropped
  (phase 8c); syncthing has a v3 rebuild.
- `roles/k8s/`, `roles/package/k3s`, `roles/sourcebot/`, `playbooks/homelab-playbook.yml`,
  `old-group_vars-all-vars.yml`.

## Net-new services (no v2 reference)

Kavita, Uptime Kuma, n8n, and the AI/knowledge/ops roles (omlx, researchd, vaultsync/merge/
index/ask, wanwatch, gitops_executor, the ticket service, …) have no v2 implementation to
port — built from upstream documentation/Docker images directly, following the same role
skeleton as everything else. (Ollama and Hermes were planned here originally: Ollama was
replaced by omlx on ai01 and Hermes was closed as "neither" — see
[`roadmap.md`](roadmap.md) phase 8/10.) See [`../spec/services.md`](../spec/services.md) for
the full list. The future ops agent ([`ops-agent.md`](ops-agent.md)) is likewise net-new.

## Retired, not migrating

Roles under `archive/roles/` not listed in any `services.md` table (Affine, Joplin, Kener,
Miniflux, Seafile, Silverbullet, Statping, Trillium, Websurfx, Homer, Sourcebot, the
old `k8s/` media stack, `k3s`, Samba, `lazygit`/`skaffold`/`taskfile`) are staying retired.
(Pi-hole and Syncthing are **no longer** in that list: both were rebuilt fresh as
`services/network/pihole` and `services/productivity/syncthing`; their `archive/` copies remain
only as reference.) See the "Retired in v2, not currently planned for v3" table in
[`../spec/services.md`](../spec/services.md) for the full list and reasoning per item. Don't
port one back without first adding it to the spec and a roadmap phase.
