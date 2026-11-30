# AGENTS.md — Homelab Ansible Repository

This document provides guidance for AI coding agents (Claude, Copilot, etc.) working in this
repository.

---

## Repository Overview

This is an **Ansible-based homelab infrastructure-as-code** repository managing a small home
network of Linux and macOS machines: playbooks, roles, and group variables provision and
configure self-hosted services across the fleet.

**The v3 rebuild is the live codebase on `master`** (the default branch; deploys are
driven by Gitea Actions on merge — see [`docs/plan/gitops.md`](docs/plan/gitops.md)). The
previous implementation lives under `archive/` as a reference only. Most of the
`roles/`/`playbooks/` structure is built; `ctl01` and `ai01` playbooks exist but are not yet
imported by `site.yml`. Before writing any role or playbook here, read
**[`docs/README.md`](docs/README.md)** — it's the source of truth for the target design (spec)
and the build-out order (plan). This file only covers conventions for *how* to work in the
repo; `docs/` covers *what* to build and *why*.

**Infrastructure summary (target state — see [`docs/spec/hosts.md`](docs/spec/hosts.md)):**

| Host | IP | OS | Role |
|---|---|---|---|
| `gw01` | 10.0.2.2 | Debian | Network gateway — Blocky DNS, nginx, certbot, Tailscale subnet router, wanwatch |
| `cmp01` | 10.0.2.5 | Debian | Compute (A4000 GPU) — arr + music stack, Jellyfin, Kavita, Paperless-ngx, Gitea + runner, knowledge base, Open WebUI |
| `util01` | 10.0.2.8 | Debian | Observability/ops — Authentik, Beszel, Uptime Kuma, ntfy, Diun, Homepage, Portainer, Dozzle, n8n, Syncthing, tickets, GitOps executor |
| `ctl01` | 10.0.2.4 | macOS | Ansible control node / jumphost; Colima + research agent (`researchd`) |
| `ai01` | 10.0.2.9 | macOS | AI workloads — omlx (native MLX server, Qwen3-30B-A3B) |
| `dns01` | 10.0.2.7 | Pi-hole (Pi Zero) | Managed for Pi-hole config only (group `dns`, not `linux`) — ad/tracker blocking, Blocky's upstream |
| `ha01` | 10.0.2.10 | HAOS (Pi 5) | Unmanaged host; Home Assistant config applied via API (`services/home`) |
| `nas01` | 10.0.2.6 | TrueNAS | Semi-managed (NFS exports via API) — primary storage |
| `nas02` | 10.0.2.3 | Synology | Unmanaged — Restic backup target (SFTP) |

`router` (10.0.2.1, Omada) and `omada` (10.0.2.21, controller) are also in the inventory as
unmanaged reference entries.

Immich/Vaultwarden are **out of scope** for v3. See [`docs/spec/hosts.md`](docs/spec/hosts.md) for the full spec.

---

## Repository Structure

```
.
├── ansible.cfg                # Ansible config (inventory path, roles_path, vault password file)
├── site.yml                   # Master playbook — imports bootstrap, host and ops playbooks
├── init.yml                   # Idempotent bootstrap of the 'ansible' user on a host
├── requirements.yml           # External Ansible Galaxy roles & collections
├── hosts/hosts.yml            # Inventory: all hosts, groups, IPs
├── hosts/hosts.md             # Quick-reference host/service notes
├── hosts/group_vars/          # MUST live next to the inventory (see conventions.md)
│   ├── all/{vars,vault,devices}.yml  # globals, encrypted secrets, device-key registry
│   ├── linux/vars.yml         #   Linux-only defaults
│   ├── macos/vars.yml         #   macOS-only defaults
│   └── dns/vars.yml           #   dns01 (Pi-hole) defaults
├── hosts/host_vars/<host>/    # per-host vars: nginx_sites (gw01), restic_paths (cmp01, util01),
│                              #   colima_mounts (ctl01), gitops key (util01)
├── keys/                      # SSH private keys (git-ignored, self-ignoring)
├── playbooks/
│   ├── bootstrap/             # linux.yml, macos.yml — per-OS host bootstrap
│   ├── hosts/                 # gw01, cmp01, util01, dns01, ha01, nas01, ctl01, ai01 .yml
│   └── ops/                   # agents.yml, backups.yml, gitops.yml, patch.yml
├── roles/
│   ├── system/                # OS/host-level roles (cross-platform where needed)
│   ├── ops/                   # gitops_executor, maintenance, restic, wanwatch
│   └── services/<domain>/     # ai, auth, dashboard, development, documents, home, knowledge,
│                              #   media, monitoring, network, productivity, storage
├── .gitea/workflows/          # ci.yml, pr-dryrun.yml, deploy.yml, mirror.yml
├── docs/                      # Spec + plan + runbooks — see docs/README.md
└── archive/                   # Retired v2 roles/playbooks — reference only, do not restore
                               # without going through docs/plan/migration.md first
```

> `roles/dev/` (ctl01 dev toolchain) was dropped (roadmap phase 8c) and does not exist.

---

## Documentation

Full design and build-out plan lives under **`docs/`**:

- [`docs/spec/architecture.md`](docs/spec/architecture.md) — network, domains, storage, access model
- [`docs/spec/hosts.md`](docs/spec/hosts.md) — per-host spec
- [`docs/spec/services.md`](docs/spec/services.md) — full service catalog, incl. which v2
  role in `archive/` each new role should be ported from
- [`docs/spec/conventions.md`](docs/spec/conventions.md) — role/variable/tag conventions
  (superseded here only where this file gives repo-wide agent guidance not specific to role
  design)
- [`docs/plan/roadmap.md`](docs/plan/roadmap.md) — build-out phases and current status
- [`docs/plan/migration.md`](docs/plan/migration.md) — archive → v3 mapping mechanics

**Before adding a new role or service, check `docs/spec/services.md` first.** If it's not in
the catalog, add it there (and a phase in `docs/plan/roadmap.md`) before writing code — don't
let the implementation get ahead of the design.

---

## Variables and Secrets

- All **non-secret variables** live in `hosts/group_vars/all/vars.yml`, plus
  `hosts/group_vars/linux/vars.yml` / `hosts/group_vars/macos/vars.yml` for OS-specific defaults. This is
  the first place to look for port numbers, directory paths, usernames, and configuration
  values.
- All **secrets** are referenced as `{{ vault_* }}` Jinja2 variables and stored encrypted in
  `hosts/group_vars/all/vault.yml`. **Never write secrets in plaintext.** Use
  `ansible-vault edit hosts/group_vars/all/vault.yml` to update secrets.
- `defaults/main.yml` in each role holds role-level default values (safe placeholders).
  `group_vars/` overrides these with real values.
- Prefix service-specific variables with a short service prefix (e.g. `arr_` for the arr stack,
  `gitea_` for Gitea).

---

## Role Conventions

See [`docs/spec/conventions.md`](docs/spec/conventions.md) for the full writeup. Summary:

```
roles/<category>/<name>/
├── defaults/main.yml    # safe placeholder values
├── handlers/main.yml    # e.g. "Restart <service>"
├── tasks/
│   ├── main.yml         # entry point; dispatches on ansible_system if cross-platform
│   ├── linux.yml
│   └── macos.yml
└── templates/
    ├── docker-compose.yml.j2   # for services/ roles
    └── env.j2 (optional)
```

**Task pattern for `services/` (Docker) roles:**
1. Create required directories.
2. Template `docker-compose.yml.j2` (and any config files) into the service directory.
3. Deploy with `community.docker.docker_compose_v2`.

**Check mode (`--check`) and handlers:** every `docker_compose_v2` restart handler
must be guarded, because `.gitea/workflows/pr-dryrun.yml` runs the whole fleet in
check mode on every PR:

```yaml
- name: Restart <service>
  when: not ansible_check_mode                       # plain form
  # or, where the role registers a "has this deployed before" stat:
  when: not ansible_check_mode or _<svc>_deployed.stat.exists
```

Without it a dry run fails on any role deploying for the **first** time: task 1
creates the compose dir, but check mode makes that a no-op, so the handler dies
with `"…/compose" is not a directory`. Guarding the deploy *task* is not enough —
the templates still report `changed` under check mode, which notifies the handler
anyway. **A notified handler needs the same guard as the task that notifies it.**

The same trap applies to any task depending on an earlier task's side effect: the
nginx `sites-enabled` symlink needs `force: "{{ ansible_check_mode }}"` because the
vhost it points at has not been templated yet. These only ever surface on a
first-ever deploy, which is exactly when nobody is looking for them.

**Cross-platform roles** (currently everything under `system/`) use one role with
OS-specific task files (`tasks/linux.yml`, `tasks/macos.yml`) dispatched from `tasks/main.yml`
via `when: ansible_system == "Linux"` / `"Darwin"` — don't fork into separate
`<name>_linux`/`<name>_macos` roles.

---

## Tags

```
tags: ["<service-or-host>", "<category>"]
```

Examples: `[jellyfin, media]`, `[bootstrap, linux]`, `[cmp01, compute]`.

```bash
ansible-playbook site.yml --tags "bootstrap,linux"
ansible-playbook site.yml --tags "cmp01"
ansible-playbook site.yml --tags "arr,jellyfin"
```

---

## Running Playbooks

```bash
# Install external roles/collections first (one-time or after requirements.yml changes)
ansible-galaxy install -r requirements.yml

# Bootstrap the ansible user on a fresh host (existing admin account; idempotent)
ansible-playbook init.yml --tags "ansible-user" \
  -e "ansible_host=<ip>" -e "ansible_user=<admin_user>" \
  --ask-pass --ask-become-pass --ask-vault-pass

# Normally you don't: merging to master runs .gitea/workflows/deploy.yml, which triggers
# the GitOps executor on util01 (PRs get a --check dry-run via pr-dryrun.yml).
# Manual full run (only stages not commented out in site.yml execute)
ansible-playbook site.yml

# Run only a specific host's playbook
ansible-playbook playbooks/hosts/cmp01.yml

# Opt-in OS patching (tagged `never`)
ansible-playbook site.yml --tags patch

# Dry-run
ansible-playbook site.yml --check
```

SSH keys must be present in `keys/` (`keys/ansible_rsa.private`).

`site.yml` imports each bootstrap/host/ops playbook; `ctl01` and `ai01` are still commented
out — uncomment a line only once that phase's roles are ready (see
[`docs/plan/roadmap.md`](docs/plan/roadmap.md) for current status).

---

## Adding a New Role

1. Check it's in [`docs/spec/services.md`](docs/spec/services.md) (or the system/dev tables
   there); add it if missing, and give it a phase in
   [`docs/plan/roadmap.md`](docs/plan/roadmap.md).
2. Create `roles/<category>/<name>/` per the layout above.
3. If a v2 implementation exists in `archive/` (check `docs/spec/services.md`'s "v2
   reference" column), port it rather than starting from scratch — see
   [`docs/plan/migration.md`](docs/plan/migration.md).
4. Register real values in `hosts/group_vars/all/vars.yml` (and `vault.yml` for secrets), prefixed
   with the service's short name.
5. Add the role to the appropriate `playbooks/hosts/<name>.yml` (or `playbooks/bootstrap/*`)
   with tags.
6. Make sure the playbook is imported from `site.yml` (uncomment the line if it is one of the
   still-disabled ones, e.g. `ctl01`/`ai01`). Merging to `master` then deploys it via GitOps.

---

## Inventory & Host Groups

- `managed` — hosts Ansible provisions
  - `linux` — `gw01`, `cmp01`, `util01`
  - `macos` — `ai01`, `ctl01`
  - `dns` — `dns01` (Pi-hole config only; deliberately not in `linux`)
- `unmanaged` — `router`, `nas02`, `nas01`, `omada`, `ha01`. No bootstrap runs against these;
  `nas01` (TrueNAS NFS API) and `ha01` (Home Assistant API) are driven by `connection: local`
  plays from the control node
- `docker_hosts` — `gw01`, `cmp01`, `util01`
- `gpu_nodes` — hosts with a GPU (`cmp01`)
- `storage_nodes` — NAS hosts (`nas01`, `nas02`)
- `backup_clients` — hosts restic backs up to nas02 (`cmp01`, `util01`)

---

## Key Ansible Collections & External Roles

See `requirements.yml` for the current list and `collections:` (`community.docker`,
`community.general`, `vladgh.samba`, `kubernetes.core`).

---

## What Lives in `archive/`

The `archive/` directory contains **retired v2 roles and playbooks** — a working reference
implementation predating the v3 rebuild. Do **not** restore or reference these directly
without going through [`docs/plan/migration.md`](docs/plan/migration.md) first: most services
in `archive/` map onto a planned v3 role, but the structure, file extensions, and host names
have all changed. A few archived roles (old status pages, note-taking apps, the k8s media
stack) are retired for good — see the "Retired in v2, not planned for v3" section of
[`docs/spec/services.md`](docs/spec/services.md).

---

## Security Notes

- **SSH keys** in `keys/` are git-ignored. Never commit them.
- **Vault file** (`hosts/group_vars/all/vault.yml`) is encrypted with `ansible-vault`. Never commit
  decrypted secrets.
- All `vault_*` variables must resolve from the vault file before playbooks can run. Provide
  the vault password via `--ask-vault-pass` or a vault password file.
- The `ansible` user is the standard remote service account for all managed hosts, created by
  `roles/system/ansible_user`.
