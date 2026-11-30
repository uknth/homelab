# VPN auto-heal (gluetun + nzbget)

On cmp01 the arr stack shares gluetun's network namespace (PIA over OpenVPN, regions
`arr_vpn_regions` = `Malaysia,Singapore`; `roles/services/media/arr`). gluetun picks a
random server on every (re)connect, and a bad PIA server makes nzbget crawl. The n8n
workflow **`homelab-vpn-autoheal`** (`roles/services/productivity/n8n/templates/workflow-vpn-autoheal.json.j2`,
tags `n8n`) notices and makes gluetun reconnect via its control API (stop → start VPN),
which re-picks a server without recreating containers.

## What a run does (every `n8n_vpnheal_interval_minutes` = 20)

1. Sample nzbget (status + listgroups), through a **restricted read-only account**.
   Only continues if nzbget is really trying to download: not paused, no speed limit,
   queue non-empty, a group `DOWNLOADING`. An idle queue is not "slow".
2. Wait `n8n_vpnheal_window_minutes` (15), sample again; slow = sustained rate below
   `n8n_vpnheal_min_rate_mbs` (1 MB/s).
3. If slow: **ISP gate** — ranged download (25 MB) from outside the VPN; below
   `n8n_vpnheal_isp_min_mbps` (10) the ISP is the problem, so it alerts
   ("ISP slow, not reconnecting") and does **not** cycle the VPN.
4. **Rate limit** — counts `vpn-reconnect`-tagged posts in ntfy history; at
   `n8n_vpnheal_max_per_hour` (2) it alerts "limit reached, NOT reconnecting".
5. Otherwise: gluetun stop VPN, wait 5s, start VPN, wait 60s, read status, post
   "reconnected gluetun".
6. Separately it reads nzbget's log: ≥ `n8n_vpnheal_auth_min_failures` (3) rejected
   Usenet logins in `n8n_vpnheal_auth_window_minutes` (10) means the provider is refusing
   credentials, **not** a VPN issue → alert "Usenet login rejected (not a VPN problem)"
   (priority 4, at most one per `n8n_vpnheal_auth_alert_hours` = 6, tag `nzbget-auth`).

The workflow is stateless (n8n static data does not persist here): rate limiting and
alert de-duplication are derived from ntfy history. All notices go to `homelab-jobs`
(`n8n_jobs_ntfy_topic`), which is **not** relayed to Telegram — see
[`notifications.md`](notifications.md). <!-- TODO verify: whether the limit-reached / auth alerts are meant to reach the phone; they post to the jobs topic per the template -->

## Secrets / prerequisites

All three must be in the vault, else the workflow is not imported:
`vault_gluetun_control_apikey`, `vault_nzbget_restricted_username`,
`vault_nzbget_restricted_password`. The `arr` role publishes gluetun's control API on
`arr_gluetun_control_port` (8009) with a key limited to reading/setting VPN status, and
creates the restricted nzbget account. Deploy: `--tags arr` (cmp01) then `--tags n8n`
(util01).

## Troubleshooting

- **Rejected Usenet logins** (nzbget log: `Authorization ... failed`): fix the provider
  account/credentials (`arr_nzbget_*`, both providers run at Level 0). Cycling the VPN
  will not help — this once ran for two days while the heal reconnected every 20–60 min.
- **Alert "limit reached"**: reconnects aren't fixing it; check the PIA regions and the
  ISP, then reconnect manually via the gluetun control API on `cmp01:8009`.
- **Tune regions**: `arr_vpn_regions` (moved off Netherlands after packet loss there).
