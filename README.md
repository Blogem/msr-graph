> **Archived:** POC clean up
>
> This repository is archived and no longer maintained. It is kept for reference only.

# MSR Knowledge-Graph POC

A proof-of-concept knowledge graph for molten-salt reactor (MSR) chemistry: a
seed ontology and SKOS vocabulary load into a local GraphDB store, and all
instance data (salts, measurements, documents, mentions) is written only by
the real-data pipeline — the NIST loader and the extraction pipeline — never
by a hand-curated seed. GraphDB sits alongside a SQLite value store, both
accessed through the shared `internal/graph` core-dataset client. See
[`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) for the full design.

## Prerequisites

- Docker + Docker Compose
- Go 1.26

## One-time setup: GraphDB license

Since GraphDB 11.0, even the Free edition requires a requested license file —
the license-less "built-in free license" was removed upstream. Before running
anything:

1. Request a free GraphDB license from the GraphDB product page:
   [https://www.ontotext.com/products/graphdb/](https://www.ontotext.com/products/graphdb/)
   (look for the GraphDB Free / "Request license" download call-to-action; see
   also the official
   [license setup instructions](https://graphdb.ontotext.com/documentation/11.3/set-up-your-license.html)).
   The license is emailed to you as a `.license` file.
2. Place the file at `graphdb.license` in the repo root.

**This file is gitignored and must never be committed** — it is issued
per-registrant. `make up` preflights its existence and fails fast with a
pointer back to this section if it is missing.

## Bootstrap order

Run these in order on a fresh clone:

```bash
make up         # preflight the license, bring up GraphDB + the server scaffold,
                # build the extraction and sandbox base images, wait for GraphDB
                # to be healthy, and ensure the `msr` repository exists
                # (inference disabled, SHACL validation enabled — see
                # "SHACL validation" below) with the shape catalogue loaded

make load-seed  # initialize the SQLite measurement_value schema and load the
                # two seed graphs (graph-replace, idempotent):
                #   ontology/msr.ttl          -> urn:msr:ontology
                #   ontology/vocab.ttl        -> urn:msr:vocab
                # and ensure urn:msr:staging exists. There is no seed A-Box —
                # urn:msr:data starts empty and is populated exclusively by
                # `make load-nist` below and the extraction pipeline
                # (`make ingest` + `make link` + `make extract`). Because this
                # PUTs only the TBox/vocab graphs and never touches
                # urn:msr:data, it is safe to re-run at any point after data
                # has been loaded — that is how a `msr.ttl` TBox edit gets
                # applied to a live store.

make load-nist  # ingest the 4 vendored NIST SRD 27 fluoride CSVs: coefficient
                # rows -> SQLite measurement_value (source='nist'); MoltenSalt /
                # Constituent / PropertyMeasurement catalog triples -> urn:msr:data
                # via additive SPARQL INSERT (idempotent). Chains after
                # load-seed — must run after seed so the ontology/vocab graphs
                # exist before data lands (the mention T-Box the linker needs
                # lives in ontology/msr.ttl).

make ingest     # one-shot Compose run of the extraction container: acquire ->
                # manifest -> normalize/segment -> documents. Acquires the
                # openmsr/msr-archive corpus (LFS-skip `--depth 1` clone into
                # data/corpus/msr-archive/, PDFs left as LFS pointers),
                # normalizes + segments the curated document set, and writes
                # msr:Document provenance nodes into urn:msr:data. Idempotent:
                # re-running skips the existing clone, and the INSERT DATA
                # writes are set-semantics no-ops. Requires the stack up and
                # seeded (needs GraphDB and the graphdb.license from setup).

make link       # one-shot Compose run of the extraction container: seed the
                # spaCy matcher from the graph -> link segments -> Flash
                # disambiguation for unresolved spans -> write msr:Mention
                # triples + data/corpus/{report#}/mentions.jsonl (see
                # openspec/changes/ner-entity-linking/design.md). Requires
                # `make load-seed` to have run first (the mention T-Box lives
                # in ontology/msr.ttl) as well as `make ingest` (segments.jsonl).

make extract    # one-shot Compose run of the extraction container:
                # LLM-assisted property-relation extraction over each curated
                # document's linked mentions (see
                # openspec/changes/extract-property-relations/design.md).
                # Requires `make link` to have run first (mentions.jsonl and
                # the msr:Mention graph). See "Property-relation extraction
                # (`make extract`)" below for what it writes.
make mine       # one-shot Compose run of the extraction container: enumerate
                # novel candidates -> score -> triage -> write msr:ChangeProposal
                # proposals + auto-accepted instances (see
                # openspec/changes/mine-ontology-candidates/design.md). Requires
                # `make load-seed` to have run first (the ChangeProposal
                # governance T-Box lives in ontology/msr.ttl) as well as
                # `make link` (mentions to mine candidates from).

make test-repo  # resets + creates the disposable, SHACL-enabled `msr-test`
                # GraphDB repository (scripts/ensure-repo.sh
                # REPO_ID=msr-test REPO_RESET=1) and seeds ontology/vocab
                # into it. Runs automatically as a dependency of `make
                # test`; NEVER touches the production `msr` repository.

make test       # depends on `make test-repo`; GRAPHDB_REQUIRED=1
                # SANDBOX_DOCKER_REQUIRED=1 GRAPHDB_TEST_REPO=msr-test
                # go test -p 1 ./...
                # integration tests FAIL (not skip) if the stack isn't up;
                # they run against the throwaway `msr-test` repo, never the
                # live `msr` repo; -p 1 serializes package execution because
                # the checkpoint/proposal integration tests share the
                # `msr-test` repo and would otherwise clobber each other
                # under cross-package parallelism

make checkpoint LABEL=demo  # POST /api/checkpoints against the running
                # server: writes a labelled whole-store checkpoint —
                # full-repo TriG export (all named graphs) + a SQLite
                # `VACUUM INTO` snapshot + a manifest — under
                # data/checkpoints/{label}/. Requires the server up
                # (`make up`); honors SERVER_URL and LABEL (both default as
                # shown).

make restore LABEL=demo    # POST /api/checkpoints/{label}/restore: clears
                # and re-imports the graph and swaps the SQLite file back
                # to the checkpointed copy. Same requirements as
                # `make checkpoint`.
```

The `msr:ChangeProposal` governance T-Box (design.md D4) loads into
`urn:msr:ontology` at bootstrap via `make load-seed`'s graph-replace PUT —
i.e. before `load-nist`, `link`, and `mine` ever run. `load-seed` PUT-replaces
only the T-Box and vocab graphs (`urn:msr:ontology`, `urn:msr:vocab`) and
never touches `urn:msr:data`: all instance data, including salts, mentions,
and `msr:autoAccepted` proposal instances, is written additively via SPARQL
`INSERT DATA` by the real writers, never `PUT`. Re-running `load-seed` is
therefore harmless to already-mined candidates and accepted instances.

A bare `go test ./...` (without `GRAPHDB_REQUIRED=1` and without the stack
running) stays green by **skipping** the integration tests.

Integration tests target `GRAPHDB_TEST_REPO` (default `msr-test`) — the
disposable repository `make test-repo` provisions — never `GRAPHDB_REPO`/
`msr`. Do not point `GRAPHDB_TEST_REPO` at `msr`: `scripts/ensure-repo.sh`
hard-refuses `REPO_ID=msr` combined with `REPO_RESET=1` (exits non-zero
rather than dropping the production repo), so `make test-repo` can never
reset `msr` even if misconfigured.

To tear the stack down (e.g. to reset for a clean re-bootstrap), use
`make down` (`docker compose down -v`).

### Building the demo graph

There is no seed A-Box, so the graph has no salts, measurements, documents,
or mentions until the real pipeline has run. To reproduce the density demo
end to end on a fresh stack:

```bash
make up && make load-nist && make ingest && make link && make extract && make demo-density
```

`make link`'s Flash disambiguation layer may need `DEEPSEEK_API_KEY` set in
the environment (the deterministic composed-salt match itself needs no LLM).
`make extract`'s LLM-assisted relation extraction likewise needs
`DEEPSEEK_API_KEY` set. `make demo-density` depends on that full build having
populated `urn:msr:data` — it is not a standalone fixture.

## SHACL validation (write-time enforcement)

The `msr` GraphDB repository has native SHACL validation (RDF4J `ShaclSail`)
enabled — **every transaction is validated against the installed shapes on
commit**, not just documented as an ontology convention. The shape catalogue
lives in [`deploy/graphdb/msr-shapes.ttl`](deploy/graphdb/msr-shapes.ttl)
(provenance/completeness shapes for `msr:PropertyMeasurement`, `msr:Mention`,
and the catalog individuals `msr:MoltenSalt`/`msr:Constituent`/
`msr:ChemicalCompound`; data-quality shapes for the unit allowlist,
valid-temperature-range ordering, and `msr:linksTo` target-kind) plus the
generated companion fragment
[`deploy/graphdb/msr-shapes-units.ttl`](deploy/graphdb/msr-shapes-units.ttl)
(the `msr:hasUnit` QUDT allowlist, regenerated from `ontology/qudt-units.json`
by `cmd/gen-unit-shape` so the shape and the loader's allowlist never drift
apart). `scripts/ensure-repo.sh` loads both into the reserved RDF4J shapes
graph (`http://rdf4j.org/schema/rdf4j#SHACLShapeGraph`) as part of `make up`,
so a fresh stack enforces shapes with no manual step. See
[`openspec/changes/shacl-validation/design.md`](openspec/changes/shacl-validation/design.md)
for the full design.

**Reading a rejection.** A write that would leave the store in violation of a
shape is rejected atomically (none of that transaction's triples persist). At
the `internal/graph` write boundary (`Client.Update`, `Client.PutGraph`) a
rejection is returned as a `*graph.ValidationError` (see
[`internal/graph/errors.go`](internal/graph/errors.go)), not a generic
transport error — callers distinguish it with `errors.As(err, &ve)`. Its
`Error()` names each violation's failing constraint (`sourceConstraintComponent`,
e.g. `sh:MinCountConstraintComponent`), the offending `focusNode`, and, where
present, the `resultPath` and `resultMessage` — so a rejection reads as "which
record failed which rule," not an opaque HTTP 500. `cmd/loader` prints a
`ValidationError` distinctly from other write failures rather than folding it
into a generic error log line.

**Upgrading an existing (pre-SHACL) volume.** SHACL is a repository capability
fixed at creation time in GraphDB — it cannot be enabled on a repository that
already exists. `scripts/ensure-repo.sh` therefore fails loudly, instead of
silently no-op'ing, when it finds an already-present `msr` repository that
predates this change (no `ShaclSail` wrapper in its config). If you hit that
error, drop the GraphDB data volume and let `make up` recreate the repository
from the SHACL-enabled config, then replay the seed/NIST/extraction loads:

```bash
docker compose down -v   # or: make down
make up                  # recreates `msr` from the SHACL-enabled repo config
                          # and loads the shape catalogue
```

POC data is disposable and fully replayable (`make load-seed`, `make
load-nist`, `make ingest`, `make link`), so this volume drop is expected and
safe — there is no migration path for existing data, only recreation.

## Corpus ingest

`make ingest` runs the `extraction` container's `acquire -> manifest ->
normalize/segment -> documents` pipeline (see
[`openspec/changes/ingest-archive-documents/design.md`](openspec/changes/ingest-archive-documents/design.md)
for the full design):

- **Two scopes** — the full openmsr/msr-archive corpus (637 OCR-sidecar
  documents) is acquired and staged on disk for later corpus-frequency
  statistics only. Normalization, segmentation, and `Document` node writing
  run on a curated subset of that corpus (~12 documents) alone.
- **`data/corpus/msr-archive/`** — the raw checkout: an LFS-skip
  (`GIT_LFS_SKIP_SMUDGE=1 git clone --depth 1`) clone of openmsr/msr-archive,
  so PDFs land as LFS pointers while their paired OCR `.txt` sidecars
  (under `ocr/`) and the repo's own `README.md` manifest are pulled in full.
  Re-running `make ingest` skips the clone if this checkout already exists.
- **`data/corpus/{report#}/`** — per-curated-document processed output:
  `normalized.txt` (OCR-cleaned text) and `segments.jsonl` (one JSON object
  per sentence, with absolute character offsets into `normalized.txt`).
- `data/corpus/` is a gitignored subtree of `data/` (see below).

## Entity linking (`make link`)

`make link` runs the `extraction` container's NER linking pipeline (see
[`openspec/changes/ner-entity-linking/design.md`](openspec/changes/ner-entity-linking/design.md)
for the full design): it rebuilds a spaCy matcher from the graph's current
vocab/ontology/salt catalog, links spans in each curated document's
`segments.jsonl`, falls back to a DeepSeek V4 Flash disambiguation layer for
spans the lexical layers can't settle, and writes the results both as
`msr:Mention` triples in `urn:msr:data` and as a JSONL artifact:

- **`data/corpus/{report#}/mentions.jsonl`** — one JSON object per recognized
  span, with fields:
  - `report` — the report number the mention belongs to.
  - `seg_index` — index into that report's `segments.jsonl`.
  - `char_start` / `char_end` — absolute character offsets into
    `normalized.txt`, matching the segment's own offsets.
  - `surface_form` — the matched text.
  - `status` — `"linked"` (resolved to a known entity) or `"novel"`
    (recorded for chunk 8's novelty mining, never written to the graph).
  - `target_iri` / `target_kind` — the resolved concept/class/individual IRI
    and its kind, when `status` is `"linked"`.
  - `layer` — which matching layer resolved the span (expanded exact,
    formula normalizer, bounded fuzzy match, or Flash disambiguation).
  - `score` — the resolving layer's confidence/match score.

  The file is regenerated wholesale on each `make link` run, so it is
  idempotent like the graph writes.

## Property-relation extraction (`make extract`)

`make extract` runs the `extraction` container's LLM-assisted
property-relation extraction pipeline (see
[`openspec/changes/extract-property-relations/design.md`](openspec/changes/extract-property-relations/design.md)
for the full design): for each curated document, it prompts the configured
LLM with the document's linked mentions and text, proposes
property/value/unit relations, validates proposed units against the QUDT
allowlist (`ontology/qudt-units.json`) and filters by
`MSR_EXTRACT_CONFIDENCE_THRESHOLD` (default 0.5, precision-biased), and
writes the accepted relations as:

- **`measurement_value` rows** (`source='document'`) in the SQLite store at
  `MSR_DB_PATH`, alongside the NIST loader's `source='nist'` rows.
- **`msr:PropertyMeasurement`** nodes in `urn:msr:data`, each carrying
  `msr:extractionConfidence`, `msr:extractionRationale`, and `msr:citedIn`
  back to the source `msr:Document`.
- Minted **`msr:MoltenSaltReactor`** individuals and `msr:hasRole` /
  `msr:usedIn` edges where the text supports them, each reified as an
  `rdf:Statement` so the edge itself can carry the same provenance
  properties.
- Per-run lineage in `urn:msr:provenance` (the same run-Activity pattern used
  by `make ingest`/`make link`; see `provenance.py`).
- **`data/corpus/{report#}/relations.jsonl`** — one JSON object per proposed
  relation (accepted or rejected), regenerated wholesale on each run like
  `mentions.jsonl`, for inspection/debugging of the extraction pass.

## Safety-source ingest (chunk 11, `ingest-iaea-safety`)

A second NER genre — real IAEA/GIF/ORNL safety documentation, feeding a `Safety`
ontology branch grown through the same evolution loop as the chemistry branch — is
finalized in [`docs/DATA_SCOPE.md` §4](docs/DATA_SCOPE.md#4-iaeagifornl-safety-sources-chunk-11-ingest-iaea-safety)
and proved end to end by [`docs/SAFETY_THREAD_SPIKE.md`](docs/SAFETY_THREAD_SPIKE.md)
(see `openspec/changes/ingest-iaea-safety/design.md` for the full design).

- **`scripts/fetch-safety-sources.sh`** downloads the four cached sources (IAEA SRS-123
  / PUB2027, GIF Holcomb MSR safety analysis, ORNL/TM-2006/12, ORNL MSR technical &
  safety considerations) into the gitignored `data/safety/` cache, skipping any file
  already present. The four sources' attribution (publisher, rights, `dcterms:source`
  URL, date) and their ingested section/page scope are the tracked, structured manifest
  in `extraction/src/msr_extraction/safety_manifest.py`.
- **`data/safety/` layout:**
  - `data/safety/{pdf_filename}` — the cached PDF as fetched (filename per source, from
    the manifest — e.g. `PUB2027_SRS-123.pdf`), gitignored.
  - `data/safety/{id}.txt` — pypdf-extracted raw text, honoring the manifest's declared
    page scope (`msr_extraction.safety_acquire.extract_pdf_text`).
  - `data/safety/{id}/normalized.txt` + `data/safety/{id}/segments.jsonl` — the
    extracted text run through the unchanged chunk-5 normalizer/segmenter
    (`msr_extraction.safety_acquire.normalize_and_segment`), landing in the identical
    format `make link`/`make extract` already consume for the corpus genre.
  - `data/safety/{id}/mentions.jsonl` / `data/safety/{id}/relations.jsonl` — reserved
    paths (`Config.safety_mentions_path`/`safety_relations_path`) for the shared
    linking/relation-extraction stages once they run over the safety genre.
- **Attribution & licensing rule:** IAEA SRS-123 is © all rights reserved; the GIF and
  ORNL sources are public. No PDF or full extracted text for any of the four sources is
  ever committed — only the fetch script and the attributed manifest are tracked, and
  every safety `msr:Document` node written to the graph carries
  `dcterms:publisher`/`dcterms:rights`/`dcterms:source` so any evidence quote the agent
  surfaces stays attributable. Re-running `scripts/fetch-safety-sources.sh` reproduces
  the cache from scratch.
- **Current status:** the full pipeline (acquisition/extraction/normalization/
  document-writing/linking/relation-extraction/mining) is implemented and covered by
  `extraction/tests/test_safety_*.py`, and is wired up end to end: `make ingest-safety`
  (mirroring `make ingest`) runs `docker compose run --rm extraction safety ingest`;
  the individual stages are available via `python -m msr_extraction safety
  fetch|extract|documents|ingest` (mirroring the chemistry-genre `fetch`/`extract`/
  `documents` subcommands).

## `data/` bind-mount ownership

`./data` is a host bind mount shared into containers, which all run as a
fixed non-root UID **10001**.

- **macOS (Docker Desktop):** file ownership is handled transparently — no
  action needed.
- **Linux / CI:** ensure `./data` is writable by UID 10001. If you hit
  permission errors, either create the directory group-writable ahead of time
  or run `chown -R 10001 ./data`.

`data/` is gitignored except `data/nist/` (the vendored NIST thesaurus).

## Sandboxed Python execution (`internal/sandbox`)

The grounded-analysis agent runs every computation as model-authored Python
rather than doing arithmetic itself or pushing it into SQL, so the script and
its output appear verbatim in the chat trace. That code is untrusted, so it
runs in a warm pool of throwaway, hardened Docker containers managed by
`internal/sandbox`.

The pool's public surface is `Run(ctx, script) (stdout, stderr []byte,
exitCode int, err error)`: the script is fed to `python -` on stdin, and
stdout/stderr/exit code come back verbatim and unparsed. A non-zero exit
code is a normal result (surfaced in the trace), not an error; `err` is
reserved for infrastructure failures, including a distinguishable timeout
error when a script exceeds its wall-clock limit. A container serves
exactly **one** script run, is then always force-removed, and is replaced
in the background — no state ever survives from one run to the next.

Every sandbox is hardened: no network (`--network none`), a read-only root
filesystem with a `noexec` tmpfs `/tmp` for scratch space, non-root user
(UID 10001), dropped Linux capabilities and no-new-privileges, CPU/memory
(no swap)/pids limits, and a wall-clock timeout enforced by force-removing
the container. The shared SQLite data directory is bind-mounted read-only
at `/data` (the DB lives at `/data/msr.db`) — scripts can query it but never
write to it.

Configuration is two environment variables on the `server` service, already
wired in `docker-compose.yml`:

- `MSR_DATA_HOST_DIR` — the **host** path of the data directory
  (`${PWD}/data`), because sandboxes are Docker siblings created over the
  mounted `/var/run/docker.sock`: the daemon resolves bind-mount sources
  against the host filesystem, not the server's own container namespace, so
  the host path must be supplied explicitly rather than derived from the
  server's internal `/data`.
- `MSR_SANDBOX_IMAGE` — the sandbox image reference (defaults to the tag
  `make up` builds).

Because a crash, kill, or restart can skip graceful shutdown, every sandbox
carries a distinctive label; pool startup force-removes every pre-existing
labelled container before warming a fresh pool, so a restarted server always
begins clean regardless of how its predecessor died. As a backstop, each
sandbox idles on a bounded TTL well above the run timeout and is
auto-removed by Docker if it's ever abandoned and no server returns to sweep
it.

**Known limitation:** the server holds `/var/run/docker.sock`, which makes
it host-root-equivalent — sandbox hardening protects against the untrusted
*script*, not against a compromised server process. This is an accepted,
documented ceiling for a single-host proof of concept.

## Chat API (`POST /api/chat`)

The `server` binary also exposes a proposal review/disposition API
(`GET /api/proposals`, `GET /api/proposals/{id}`, `PUT /api/proposals/{id}/graph`,
`POST /api/proposals/{id}/approve`, `POST /api/proposals/{id}/reject`) and a
checkpoint API (`GET|POST /api/checkpoints`, `POST /api/checkpoints/{label}/restore`
— see `make checkpoint`/`make restore` above) alongside `/api/chat`; see
[`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) for their request/response shapes.

The grounded-analysis agent (`internal/agent`) is reachable over one HTTP
endpoint, `POST /api/chat`. The endpoint is **stateless**: the request body
carries the full conversation so far, OpenAI-style, and the server holds no
server-side session — every request is answered purely from its own body
plus the read-only stores (GraphDB + SQLite). This request/response shape
is the interface a future browser frontend consumes; until then, exercise
it with the `cmd/chatcli` playground (below).

```json
{
  "messages": [
    { "role": "user", "content": "What is the density of FLiBe at 900 K?" }
  ]
}
```

`role` is `"user"` or `"assistant"`; both `role` and `content` are required
on every message. A malformed body (missing/empty `messages`, or a message
missing `role`/`content`) gets a client error response and no agent turn is
started.

The response is a **Server-Sent Events** stream, not a single JSON payload —
consume it with `fetch` streaming rather than the native `EventSource` API,
since `EventSource` cannot send a POST body. Nothing about a turn is
persisted: the trace is ephemeral and exists only for the lifetime of the
stream, so an interrupted connection needs no server-side recovery — the
client simply re-sends the conversation.

### SSE trace-event contract

Each SSE frame carries one typed event (`event: <type>` / `data: <json>`).
Every trace-event type the agent loop can emit is represented in the
stream:

| `type` | Payload fields | Meaning |
| --- | --- | --- |
| `text` | `text` | Assistant text tokens (commentary or the final answer). |
| `tool_call` | `tool_call.id`, `tool_call.name`, `tool_call.arguments` | The tool name and raw JSON arguments the model requested. |
| `tool_result` | `tool_result.name`, `tool_result.content`, `tool_result.truncated` | A tool's result, inlined for the trace. |
| `script_run` | `script_run.source`, `script_run.stdout`, `script_run.stderr`, `script_run.exit_code`, `script_run.sandbox_id`, `script_run.truncated` | One `run_python` execution: the script that ran, its captured stdout/stderr, exit code, and which sandbox container ran it. |
| `provenance` | `provenance.data_locators`, `provenance.cited_in`, `provenance.dataset_dois`, `provenance.ontology_version` | Grounding provenance for the answer: the measurement's `dataLocator`(s), citing document(s), dataset DOI(s), and the ontology version used. |
| `done` | *(none)* | Marks the end of the turn, successful or not. |
| `error` | `error` | A turn-ending error (e.g. an LLM call failure or the max-iterations guard tripping). |

A terminating `done` event always closes every turn, including error
turns. Large `tool_result` and `script_run` payloads are truncated inline
(their `truncated` field is set) rather than blowing up the stream, but
truncation only ever applies to what is shown in the trace — the full
result is still what was fed back to the model.

### LLM configuration (DeepSeek)

The `server` service talks to DeepSeek V4 Pro through an OpenAI-compatible
client, configured by three environment variables (`docker-compose.yml`):

- `DEEPSEEK_BASE_URL` — the OpenAI-compatible base URL (default
  `https://api.deepseek.com`).
- `LLM_MODEL_ANALYSIS` — the analysis-agent model id (default
  `deepseek-v4-pro`).
- `DEEPSEEK_API_KEY` — the DeepSeek API secret. This is a **runtime
  secret only**: it is sourced from the host environment
  (`DEEPSEEK_API_KEY=... make up`, or your shell's exported env) and has no
  default. It must never be committed to the repo or baked into an image.

### Manual smoke-test checklist

With the stack up and fully built (`make up && make load-nist && make ingest
&& make link`) and `DEEPSEEK_API_KEY` set in the environment, exercise the
agent by hand with `make chat` (an interactive REPL against a running
`/api/chat`) or `make demo-density` (a canonical one-shot question). Confirm,
with the full trace visible for each:

- **Density answer.** "density of FLiBe (LiF-BeF₂ 66-34 mol%) at 900 K"
  resolves to ≈ **1.974 g·cm⁻³**. Grounding resolves the salt through a real
  `msr:Mention` from `ORNL-TM-2316` (`surfaceForm` → `msr:linksTo` →
  `msr:MoltenSalt`, with `msr:inDocument` naming the source), not a
  hand-curated alignment edge, and the trace shows a `script_run` event
  (a `run_python` execution) immediately preceding that number — the
  answer comes from the sandboxed script, not model arithmetic.
- **Out-of-range refusal.** A temperature outside the measurement's valid
  range is refused or explicitly flagged in the response, never silently
  extrapolated into a number presented as valid.
- **Comparative query.** A question like "lowest-viscosity fluoride salt
  at 700 K" is answered by one script that aggregates over the mounted
  database, not by multiple ad hoc lookups.
