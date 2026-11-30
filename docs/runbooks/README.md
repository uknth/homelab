# Runbooks

Operational how-tos for things that need a human. Design lives in [`../spec/`](../spec/),
build order in [`../plan/`](../plan/).

| Runbook | What it covers |
|---|---|
| [`notifications.md`](notifications.md) | ntfy bus → ntfy-relay → n8n → Telegram; topics; why not the iOS app |
| [`dns01-pihole.md`](dns01-pihole.md) | Pi-hole on dns01 (managed settings/lists), Blocky fallback chain, DNS probes, rebuild |
| [`dual-wan-monitoring.md`](dual-wan-monitoring.md) | `ops/wanwatch` per-ISP probing of the Omada dual-WAN edge, Omada setup, dashboard |
| [`vpn-autoheal.md`](vpn-autoheal.md) | n8n workflow that reconnects gluetun when nzbget crawls; Usenet login alerts |
| [`beszel-version-bump.md`](beszel-version-bump.md) | One `beszel_version` pin, the auto-opened bump PR, NAS follow-up |
| [`beszel-nas-agents.md`](beszel-nas-agents.md) | Hand-deployed Beszel agents on nas01/nas02, extra filesystems, SMART, "tile is down" debugging |
| [`knowledge-base.md`](knowledge-base.md) | Obsidian vault mirror → merged wiki (Quartz), search and ask |
| [`music-stack.md`](music-stack.md) | Lidarr/Soularr/slskd, Navidrome, and Lyrion (WiiM) on cmp01 |
| [`pad.md`](pad.md) | flatnotes scratchpad at pad.puhome.net: rules, API, restore |
