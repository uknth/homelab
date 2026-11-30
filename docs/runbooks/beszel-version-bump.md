# Beszel version bump

Beszel hub and agents must be one release pair. They are pinned together by a single
variable, `beszel_version` in `hosts/group_vars/all/vars.yml` (currently `"0.21.0"`), read
by `roles/services/monitoring/beszel_hub` (image `henrygd/beszel:<version>`) and
`roles/system/beszel_agent` (`beszel_agent_version`). Rationale:
[`../spec/maintenance.md`](../spec/maintenance.md).

## How a bump normally happens

1. Diun (watching the hub container with `diun.watch_repo=true` and a semver
   `diun.include_tags`) reports a `new` event for `henrygd/beszel:<tag>` on
   `homelab-updates`.
2. n8n `homelab-diun-update` forwards it to `homelab-beszel-bump`
   (`roles/services/productivity/n8n/templates/workflow-beszel-bump.json.j2`).
3. If `<tag>` is strictly newer than `beszel_version` on `master`, it creates branch
   `bump/beszel-<tag>`, edits the variable and opens a Gitea PR
   (`chore(beszel): bump to <tag>`). Stale/duplicate notices are ignored. Nothing is
   auto-merged.
4. You read the [release notes](https://github.com/henrygd/beszel/releases), then merge.
   CI deploys the hub (util01) and every managed agent in one run.
5. **By hand: bump nas01 and nas02 agents to the same version**
   ([`beszel-nas-agents.md`](beszel-nas-agents.md)) — the deploy does not reach them.
   Update the image tag in nas01's TrueNAS Custom App; nas02 via Package Center.

The follow-on "No running container uses henrygd/beszel:<new> — nothing to do" from
`maintenance.sh` is expected, not a failure.

## Requirements

- `vault_gitea_write_token` set in the Ansible vault (`n8n_beszelbump_gitea_token`);
  without it the credential and workflow are not imported at all.
- Settings (`n8n` role defaults): `n8n_beszelbump_repo` (`uknth/homelab`),
  `n8n_beszelbump_base_branch` (`master`), `n8n_beszelbump_gitea_url` (Gitea on cmp01,
  `:8102`).

## Doing it manually

Edit `beszel_version` in `hosts/group_vars/all/vars.yml`, open a PR, merge, then bump the
NAS agents. Never use `:latest` for the hub or agents: it let the hub drift to 0.20.0 while
agents stayed on 0.18.8.

## Checking

Hub REST `systems` collection → `info.v` per system is the agent version (see "Verifying
from the hub" in [`beszel-nas-agents.md`](beszel-nas-agents.md)). All should equal
`beszel_version`.
