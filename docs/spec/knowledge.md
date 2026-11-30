# Knowledge Base — Obsidian vaults, wiki, and search

Three Obsidian vaults are the user's primary written record. This spec makes them
**readable and searchable from anywhere on the LAN** without changing how they are
written: Obsidian on the Mac stays the only writer, and everything here is a
derived, disposable read model.

| Vault | Contents | Notes | Words |
|---|---|---|---|
| `Pikachu` | Work notes | 196 | ~122k |
| `Snorlax` | Knowledge base — material collected from the internet | 163 | ~193k |
| `Psyduck` | Personal notes, homelab, personal projects | 87 | ~44k |

**~446 notes / ~359k words total** at design time (2026-09-01) — that number drives most of
the decisions below. The merged corpus has since grown (the grounding threshold was measured
on 583 notes, which includes the research agent's output).

## The target: ONE wiki, not three

**Corrected 2026-09-01.** The first pass built three separate Quartz sites, one
per vault, on the reasoning that wikilinks do not resolve across vault
boundaries. That reasoning was backwards: the boundaries are the problem the
wiki exists to remove. The intent is a **single home wiki** that merges all
three vaults into one body of knowledge — the one place to look up how the
homelab works, what the finances are, or anything from work.

Four capabilities, in dependency order (phase numbers as in
[`../plan/roadmap.md`](../plan/roadmap.md)):

1. **Mirror** — pull the vaults read-only. *(9a, done)*
2. **Merge** — dissolve the vaults into one topic-organised tree, resolving the
   name collisions and rewriting links so they still resolve. *(9b, done)*
3. **Index** — hybrid search over the merged corpus, which doubles as the engine
   for cross-vault "related" links that Obsidian cannot produce. *(9c, done —
   search live at `search.puhome.net`)*
4. **Enrich** — a local LLM adds summaries. *(9d — code built and deployed by
   `services/knowledge/vaultindex`; whether summaries are live/scheduled is not recorded
   <!-- TODO verify 9d deployed + summaries visible in the wiki -->)*

   Note that "related links" and "topic normalisation" are **embedding** jobs,
   not LLM jobs: they fall out of stage 3 and need no model at all.

A fifth source joins the merge outside the vaults: the research agent's published
output (`researchpull` → `vaultmerge`), see [`research.md`](research.md).

Every stage emits **markdown**, so the renderer is a swappable last step.
Replacing Quartz later costs one role, not a redesign.

## Access model

**User decision (2026-09-01): one site, one gate, everything in it.** No
audience-scoped builds and no per-page ACL. The wiki is reachable only on the
home LAN (or Tailscale) and only after Authentik, and the few people with
network access are trusted with all of it — work, finances, and credentials
alike.

This is recorded because it is a deliberate simplification, not an oversight:
an earlier proposal split the wiki into family/personal/work sites, and it was
rejected as unnecessary for a closed network. If the audience ever widens, the
build already produces a single tree and splitting it by topic is mechanical.

## Golden rule: one writer, many readers

Obsidian Sync is the **single source of truth**, authored from the Macs. The mirror, the index, and the
wiki are all **derived and rebuildable** — losing any of them costs a rebuild, not data.

This is why the wiki is a static publish and not Docmost or DokuWiki. Both of those
store pages in their own backing store with their own editor, which makes them a
*second writer*: the moment a page is edited in the wiki, vault and wiki have diverged
with no non-manual reconciliation. DokuWiki additionally uses its own markup rather
than Markdown. A read-only publish has no such failure mode.

## Why not Milvus

~359k words chunks to roughly **1,500–2,500 vectors**. Milvus standalone is etcd +
MinIO + separate query/index/data components — several GB of RAM for a system designed
around 10^8 vectors. That is four orders of magnitude past this corpus, and it
contradicts the pattern the rest of the fleet follows (config-driven, no extra servers).

**Chosen (as built): SQLite FTS5 (BM25) + brute-force cosine over per-note vectors, in the
search service itself.** `vaultask` uses Node 22's built-in `node:sqlite` (FTS5 included) —
**no `sqlite-vec` and no native modules**; at ~500 vectors a brute-force cosine takes
microseconds. The vectors come from the `vaultindex` enrichment sidecar
(`/opt/homelab/vaultindex/data/enrichment.json`). Hybrid retrieval fuses the two rankings with
Reciprocal Rank Fusion (`vaultask_rrf_k: 60`). At this corpus size hybrid materially beats
pure vector search, which is weak on proper nouns, code identifiers, and rare terms —
exactly what technical notes are full of.

Backup: the index is **not** backed up. It rebuilds from the merged tree in minutes.

## Retrieval: whole notes, ranked hybrid

Chunk-level RAG is the wrong shape for a corpus this small. Average note length is
~800 words; several complete notes are ~15k tokens, which the answering model holds
comfortably.

So the pipeline, as built:

1. `vaultindex` embeds each merged note with bge-small (512-token hard limit, so a note is
   split into ≤480-token windows — at most 10 — embedded separately and mean-pooled into one
   **note-level** vector). Vectors are cached by content hash.
2. `vaultask` runs FTS5/BM25 over notes and cosine over the note vectors, fused with RRF,
   and returns the top `vaultask_results` (20) notes with highlighted excerpts.
3. For Q&A, the top `vaultask_answer_notes` (6) notes are fed **whole** (each truncated to
   `vaultask_note_chars`, 4000) to the model, with a numbered-citation instruction.
4. If the best cosine is below `vaultask_ground_threshold` (0.70, measured: on-topic
   0.82–0.86, nonsense 0.54–0.60) the service answers **"nothing in the wiki covers this"**
   and lists the closest notes — it never falls back to general knowledge.

The model therefore always reasons over complete notes with their full context, not
fragments — the main quality failure of naive RAG, and avoidable entirely at this scale.

## Placement

Everything except the answering model runs on **`cmp01`**, colocated with the A4000 so
embedding never crosses a host boundary.

```
  Obsidian Sync (vaults authored on the Macs — single writer)
       |  obsidian-headless in a container, mode=mirror-remote, scheduled hourly by n8n
       v
  cmp01:/opt/homelab/vaultsync/vaults/{pikachu,snorlax,psyduck}   read-only mirror
       |                          research tree (researchpull, from ctl01) -+
       v                                                                    |
  vaultmerge   topic-organised merge (vaults dissolved) <------------------+
       |        -> /opt/homelab/vaultmerge/merged
       +--> vaultindex   embed (bge-small, CUDA) + summarise (Gemma 3 12B, on demand)
       |        -> sidecar enrichment.json (never written into the merged tree)
       |        both llama-servers on an `internal: true` network, no published port
       |
       +--> quartz       static build (+ enrichment injected) -> wiki.puhome.net
       +--> vaultask     FTS5 + vectors, grounded Q&A       -> search.puhome.net
                              |
                              +-- answers: omlx on ai01 over LAN
```

### Roles

All are applied from `playbooks/hosts/cmp01.yml`, in pipeline order.

| Role | Host | Purpose |
|---|---|---|
| `services/knowledge/vaultsync` | cmp01 | `obsidian-headless` client (container) + per-vault sync config (mirror-remote) + `vault-ingest.sh` entry point |
| `services/knowledge/researchpull` | cmp01 | pulls the research agent's published bundle from ctl01 (`:8110`) into `research_tree_dir` |
| `services/knowledge/vaultmerge` | cmp01 | dissolves the vaults (+ research tree) into one topic tree |
| `services/knowledge/vaultindex` | cmp01 | embedding llama-server (always up), summary llama-server (on demand), enrichment worker → sidecar JSON |
| `services/knowledge/quartz` | cmp01 | Quartz static build, served by a small nginx container |
| `services/knowledge/vaultask` | cmp01 | hybrid search API + UI + wiki-grounded Q&A |
| `services/ai/omlx` | ai01 | resident MLX answer/agent endpoint (see [`research.md`](research.md)) |

### Ports (cmp01)

| Port | Service |
|---|---|
| 8100 | vaultask API + UI |
| 8101 | quartz static site |
| — | embedding / summary llama-servers (`vaultindex_ai`, `internal: true`): no published port |

### Domains

- `wiki.puhome.net` -> cmp01:8101 (Quartz)
- `search.puhome.net` -> cmp01:8100 (wiki search + wiki-grounded Q&A, behind Authentik).
  Renamed from `ask.puhome.net` on 2026-09-08: `ask.puhome.net` is now a **separate**
  service (Open WebUI) with no wiki data at all. This one holds the notes — including
  `Secrets/` and `Finances/` — talks only to omlx on ai01, and never answers from
  general knowledge when retrieval misses. See [`services.md`](services.md)

Both Tier-2 forward-auth (`sso: true` in `hosts/host_vars/gw01/vars.yml`; see
[`auth.md`](auth.md)). Neither is exposed off-LAN beyond Tailscale.

## Transport: `obsidian-headless` on cmp01 (role `vaultsync`)

The vaults already live in **Obsidian Sync**, and Obsidian ships an official **headless Sync
client** for exactly this case (CI pipelines, agents, automation):
<https://obsidian.md/help/sync/headless>.

`obsidian-headless` (Node >= 22, pinned **v0.0.14**) is installed with npm inside a
`node:22-slim` container (`vaultsync`), because Debian ships an older Node. npm's global
prefix and `HOME` are volumes, so the install and the `ob login` session survive container
replacement. It authenticates with `ob login` against the existing Sync subscription and
runs on **cmp01** — no intermediate Mac, no Electron GUI daemon, no rsync hop, and **no
second sync mechanism** alongside Obsidian Sync.

Per vault, one `ob sync-setup` + `ob sync-config`:

| Option | Value | Why |
|---|---|---|
| `--mode` | `mirror-remote` | "Only download, revert local changes." This is the golden rule as a **mechanism**: a stray local write is not merely ignored, it is reverted. Stronger than a receive-only Syncthing folder. |
| `--excluded-folders` | *(empty, per vault `excluded_folders`)* | `Secrets/` and `Finances/` are **included** by the 2026-09-01 decision (see [Scope](#scope-everything-is-indexed)); the option stays available to exclude content before it is ever transferred. |
| `--file-types` | `image,pdf` | Skips `audio,video,unsupported` — most of the 92M/48M vault bulk is attachments the wiki does not need and the index never reads. |
| `--configs` | *(empty)* | Do not sync `app`/`appearance`/`plugin` config categories; `.obsidian` state is machinery, not content. |
| `--device-name` | `cmp01-knowledge` | Identifies this consumer in Sync version history. |

**Upstream caveat:** the docs warn *"Do not use both the desktop app Sync and Headless Sync on
the same device."* cmp01 is a distinct device from the Macs, so this does not apply — but it
does mean cmp01 must never also run the desktop app.

**Version pinning:** `0.0.14` is early software. The role installs
`obsidian-headless@<vaultsync_headless_version>`, pinned in `defaults/main.yml` and
bumped deliberately. Diun does not watch npm, so this pin has no auto-update path and is only
ever moved by hand.

**Manual one-time step:** `ob login` is interactive and needs the Sync credentials plus the E2E
encryption password. Ansible installs and configures everything else; the login itself is done
by hand once on cmp01 (`vault-ingest.sh --setup` then links each vault; per-vault E2E
passwords come from `vault_obsidian_e2e_<vault>`) and recorded in
[the runbook](../runbooks/knowledge-base.md), alongside the other documented manual steps
(Tailscale subnet approval, Pi-hole conditional-forward, Omada policy rules).

### Scheduling — n8n owns it

n8n runs the `vault-ingest.sh --all` entry point on cmp01 over a forced-command SSH key
(`vault-ingest.sh` whitelists its own flags: `--setup`, `--sync`, `--all`,
`--research <job_id>`, `--status`). `--all` runs `ob sync` one-shot per vault, then — only if
something changed — merge, `vaultindex` reindex/enrich, and the Quartz rebuild. This is one
chained n8n workflow, `homelab-vault-ingest`; a second, `homelab-agent-research`, calls
`--research` to publish a finished research job through the same chain.

**Cadence: hourly** (`n8n_vault_interval_hours: 1`). Per user direction the wiki is updated
*periodically, not in real time*. Hourly is affordable because every stage is incremental:
`ob sync` transfers only changed files, enrichment re-embeds/re-summarises only notes whose
content hash moved (and starts the summary model only when something needs summarising), and
downstream stages are skipped when nothing moved. A quiet hour costs one SSH round-trip and
no GPU work. This is the established fleet pattern (`ops/wanwatch`, `ops/maintenance`):
**n8n schedules and reports, the host does the work.** Each run reports to ntfy topic
`homelab-jobs`.

`ob sync --continuous` (a watching daemon) is deliberately *not* used — it would put the sync
schedule outside n8n and outside the notification path.

> **n8n is a trigger, not a transformer.** Chunking, embedding, and the Quartz build never run
> as n8n nodes; they are CLI entrypoints on cmp01 that n8n invokes.

## Scope: everything is indexed

**User decision (2026-09-01): `Secrets/` and `Finances/` are included** — in the mirror, the
index, the wiki, and the answer path. The reasoning is that all three surfaces are LAN-only
and Authentik-gated, so the vault's own privacy partition adds nothing here.

Recorded because it is deliberate and looks like an oversight otherwise: this creates
plaintext copies of credentials and 2FA recovery codes **outside** the E2E-encrypted vault —
in `vaultindex.db` and in the generated static HTML — and those notes will appear in search
results for unrelated queries. If that becomes noisy, a vault's `excluded_folders` (in `vaultsync_vaults`) keeps content
out of the mirror entirely, and a note can opt out of the whole pipeline with `wiki: false`
frontmatter (`vaultmerge_optout_key`, dropped at the merge so the wiki, the index and
search all lose it).

> This does **not** relax the separate rule that agents never *write* into `Secrets/` or
> `Resources/Finances/`. Reading them for the index and writing to them are different
> operations; only the former is authorised here.

Still excluded, as machinery rather than content:

| Pattern | Reason |
|---|---|
| `**/.obsidian/**`, `**/.trash/**`, `**/.smart-env/**`, `**/.smtcmp_*` | Plugin state and vault machinery |
| `**/.git/**`, `**/.claude/**`, `**/.claudian/**` | Tooling state |

These need no `--excluded-folders` entry: `ob sync-config --configs` is empty, so the config
directory never transfers at all. `vaultmerge` re-asserts the exclusions (`vaultmerge_exclude_dirs`,
plus `*.excalidraw*`, `AGENTS.md`, `CLAUDE.md` and the `Utils` template folder) as a second
line of defence, so none of it reaches the wiki or the index.

Attachments sync as `image,pdf` only and are served by the wiki but never indexed; no OCR or
image understanding in scope.

## Answering model — local only

Per user direction, **no vault content leaves the LAN.** Pikachu is work material, and the
same boundary is applied uniformly to all three vaults rather than being enforced per-vault.
The answering endpoint is **`omlx` on `ai01`** (`services/ai/omlx`, Qwen3-30B-A3B 4-bit,
`vaultask_llm_base_url` derived from `omlx_host`/`omlx_port`, API key from the vault) — the
Phase 8b decision, now done; see
[`research.md`](research.md#inference--ai01-runs-omlx-and-only-omlx).

- ai01 runs **one** resident model, native via Homebrew + launchd (Metal; Docker on macOS
  gets no GPU), shared by vault Q&A and the research agent. ai01 is a Mac Mini M4 Pro with
  **24 GB unified memory**, so there is budget for exactly one substantial model.
- Embeddings do **not** run on ai01. A small embedding model (bge-small) runs in a CUDA
  llama-server on cmp01 (`vaultindex-embed`), on an `internal: true` network with no
  published port and no route to the LAN or internet — the same containment pattern as the
  Paperless tagging model. `vaultask` joins that network to embed queries, and reaches omlx
  over its default bridge network.
- Open WebUI at `ask.puhome.net` also uses omlx but has **no** wiki data; see
  [`services.md`](services.md).

`/api/search` is pure retrieval (no LLM) and keeps working if omlx is down.

## Wiki: one merged Quartz site

**Quartz v5** (pinned `quartz_version`, git checkout), chosen because it is Obsidian-native: it resolves `[[wikilinks]]`,
renders transclusions and callouts, and generates backlinks, an explorer, a
graph and client-side search without conversion.

It builds **one site** from the merged tree — not one per vault. The build runs
from a writable staging copy of the merged content, never from the mirror.

### Organisation: by topic, vaults dissolved

Top-level structure is **topic**, derived by rule from each note's source path
and frontmatter tags — not by vault. Provenance is preserved in frontmatter
(`merged_from: pikachu|snorlax|psyduck` plus `merged_topic:`), not in the folder
hierarchy. The keys are namespaced because notes already use `source:` for their
own citation metadata, and a duplicate YAML key fails the whole build.

The mapping lives in role variables (`vaultmerge_path_topics`, `vaultmerge_tag_topics`) so
the taxonomy is reviewable and declarative, and unmapped notes land in a catch-all
(`Inbox`) rather than vanishing. The research agent's output maps to the `Agent-Research`
section.

### Collisions

35 of 499 notes share a filename across vaults (`Interview.md`, `Home.md`,
`MOC.md`, `Projects.md`, …) — mostly the career material that exists in both
Pikachu and Psyduck, which is precisely why merging is worth doing. Colliding
notes are disambiguated by a source-derived sub-path, deterministically, so the
same input always produces the same output path.

### Links

Merging moves every file, so wikilinks must be rewritten to their new paths.
A link is resolved **within its source vault first** — `[[Interview]]` in a
Pikachu note means Pikachu's Interview — so the merge never silently
re-points an existing link at another vault's note. Genuinely new cross-vault
links come from the embeddings (`vaultindex_related_count: 5`, cosine floor
`vaultindex_related_min_score: 0.62`) and are injected at Quartz build time as a clearly
marked "related" layer rather than written into the prose.

## AI enrichment — placement and constraints

**Corrected 2026-09-01: enrichment runs on cmp01, not ai01, and is not blocked
on Phase 8b.** Note summarisation is *short-context, high-volume* work, which is precisely
what the A4000 is for (it already runs the Paperless tagging model). The summary model is
Gemma 3 12B Q4_K_M (~6.8 GiB), started **on demand** under a compose profile and stopped
after each run so Jellyfin transcodes and Paperless keep their GPU headroom. `ai01` is
reserved for the long-context answer/agent model; it has nothing to do with enriching the
wiki.

The LLM produces **summaries** (skipped for notes under 800 chars); **related links** come
from the embeddings (notes under 300 chars get a folder listing instead). Two hard rules:

- **It never rewrites note bodies.** Source text is reproduced verbatim;
  generated material sits alongside it (the sidecar JSON, injected by Quartz at build time)
  and is visibly marked as generated. This wiki is the place someone looks up a credential or
  a financial figure, and a plausible hallucinated number is worse than no wiki at all.
- **Output is cached by note content-hash** (`/opt/homelab/vaultindex/data/cache.json`).
  Running a local model over every note hourly is slow, and non-deterministic output would
  make the site churn on every build even when nothing changed. Enrichment is computed once
  per note version and reused until that note changes.

The second rule changes one property: the wiki remains *derived*, but is no
longer cheap to rebuild from nothing. The cache is small, though, and is **not** currently
backed up (see [Backups](#backups)).

## Backups

`cmp01` is a `backup_client` (see [`maintenance.md`](maintenance.md#4-backups--restic--nas02-over-sftp)),
but the knowledge-base artefacts are deliberately **excluded** from Restic: the mirror, the
merged tree, the index, the enrichment cache and the built site are all derived and
rebuildable. `hosts/host_vars/cmp01/vars.yml` says so explicitly, so a later reader does not
"fix" it.

The **one exception is not a vault artefact**: the research agent's published tree
(`research_tree_dir`) is original data with no upstream, and *is* in `cmp01`'s `restic_paths`.

The enrichment cache is the most expensive derived artefact (regenerating it means re-running
a local LLM over every note); it is small, so adding it to `restic_paths` is cheap if that
cost ever matters <!-- TODO decide: back up vaultindex/data/cache.json? -->.

## Out of scope

- Writing to vaults from the web. Read-only, both interfaces, permanently.
- OCR / image / PDF understanding of attachments.
- Cross-vault link resolution.
- Any cloud LLM in the answer path (`ask.puhome.net` is a separate service with no wiki data).
