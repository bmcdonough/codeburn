# POC: Reconstruct an ATIF transcript from `sessions.db` for Devin UI sessions

> Status: **plan / proof-of-concept** (not yet implemented). Captured so it can be
> picked up in a later session.

## Context

codeburn's Devin provider (`src/providers/devin.ts`) bills a session only if a
transcript JSON exists in `~/.local/share/devin/cli/transcripts/`. Devin **UI /
`windsurf`-backed** sessions never write those files — their entire conversation
lives only in the SQLite DB `~/.local/share/devin/cli/sessions.db`. Result: those
sessions are invisible to codeburn. Confirmed on the reporter's machine: the 13
sessions created **2026-07-03** (`cedar-objective`, `fringe-mahogany`, …) have rows
in the DB but **no** transcript file, while ~40 older CLI sessions do.

**Goal:** a standalone proof-of-concept that reads `sessions.db`, reconstructs an
ATIF-v1.7 transcript JSON the existing provider already understands, and lets
codeburn bill the session. POC target: **`cedar-objective`** (2026-07-03, working
dir `.../s3-website`). It is feasible — the DB holds roles, message text, tool
calls, per-message token metrics, cost, model, and timestamps.

Scope: **standalone script only** (no changes to `src/providers/devin.ts`),
targeting **one session** (`cedar-objective`), with the session id parameterizable.

## Key facts that shape the design

- **DB access:** reuse `openDatabase(path)` from `src/sqlite.ts` — read-only,
  synchronous, `db.query<T>(sql, params?)` / `db.close()`. No new dependency
  (`node:sqlite`, Node ≥22.13). DB is ~627 MB — **never `SELECT *`**; scope every
  query by `session_id` (index `idx_message_nodes_session` exists).
- **The provider does NOT validate `schema_version`** (`parseTranscript`,
  `devin.ts:134-144`); it only needs a non-array object with a `steps[]` array.
  It maps tokens from `step.metrics ?? step.metadata?.metrics`, cost from
  `step.metadata.committed_credit_cost` ÷ 10000 (`getCommittedAcuCost`,
  `devin.ts:175-193`), model from `step.metadata.generation_model`
  (`getModelName`), timestamp from `step.metadata.created_at` (`getTimestamp`).
  `costUSD = committedAcuCost × acuUsdRate`; config `~/.config/codeburn/config.json`
  supplies `devin.acuUsdRate` (2.25 on the reporter's machine), so billing works
  out of the box.
- **Filename stem == session id.** `discoverSessions` joins DB metadata by the
  filename stem (`devin.ts:517`) and `getSessionId` prefers the inner
  `session_id`. Write `<session-id>.json` AND set inner `session_id` to the same
  value.
- **⚠️ Correctness driver — the forest double-counts.** `message_nodes` is a tree
  (`parent_node_id`, `main_chain_id`), and abandoned branches hold **duplicate**
  copies of resolved messages with **distinct** `node_id`s. For `cedar-objective`:
  all 396 nodes → 188 assistant nodes / Σ 3600 credits / 455,390 in tokens, but
  the **main chain** (walk from `main_chain_id=395` up via `parent_node_id`) →
  279 nodes / 94 assistant / Σ 1800 credits / 227,695 in tokens, and covers **all
  279 distinct `message_id`s**. The provider's dedup key is
  `devin:<session>:<node_id>` — since duplicates have distinct node_ids it will
  **NOT** catch this. **The converter must dedup at the source by walking the main
  chain.** Using `ORDER BY node_id` would bill **$0.81 instead of the correct
  $0.405**.

## Approach — one new file

Create `scripts/devin-db-to-transcript.ts` (sibling of the existing
`scripts/bundle-litellm.mjs`), run via `tsx` (matches the repo's `dev` script).
ESM, import from `src` with `.js` suffixes, `node:` prefixes for builtins.

**CLI:** `npx tsx scripts/devin-db-to-transcript.ts [session-id] [--out <dir>] [--dry-run] [--force]`
- positional `session-id`, default `cedar-objective`
- `--out <dir>`: default the real transcripts dir `~/.local/share/devin/cli/transcripts`
- `--dry-run`: print JSON to stdout, write nothing
- `--force`: allow overwriting an existing `<id>.json` (otherwise refuse)
- parse `process.argv` by hand (throwaway POC — no commander)

**Algorithm:**
1. `openDatabase(~/.local/share/devin/cli/sessions.db)`.
2. Fetch the session row (explicit columns): `id, working_directory, model, created_at, last_activity_at, main_chain_id, hidden FROM sessions WHERE id = ?`. Error if missing; warn if `hidden`.
3. Fetch the cheap node skeleton: `node_id, parent_node_id FROM message_nodes WHERE session_id = ?`. Build `Map<node_id, parent_node_id>`.
4. **Compute main-chain order in JS:** start at `main_chain_id`, walk `parent_node_id` upward (with a `visited` guard against cycles) to the root, then **reverse** → root-to-leaf order. **Fallback** when `main_chain_id` is null or the walk doesn't reach a root / covers fewer than the distinct `message_id` count: use `ORDER BY node_id` **deduped by `message_id` (first-seen wins)** so we never double-bill a malformed session.
5. Fetch `chat_message` only for the main-chain node-ids (chunked `IN (...)`; ~279 = one query). To avoid the documented `node:sqlite` V8 abort on invalid UTF-8 in TEXT columns (Devin messages embed arbitrary shell output), read as `CAST(chat_message AS BLOB)` and decode with the existing `blobToText()` from `src/sqlite.ts`. Re-order rows to match the computed id list (don't trust SQL row order).
6. Build steps (see mapping), collecting distinct tool-call names.
7. Assemble and write `<session-id>.json`; `db.close()` in `finally`.

**Field mapping (`chat_message` JSON → ATIF step):** an on-disk transcript's
`step.metadata` is byte-for-byte the DB's `chat_message.metadata`, so **copy
`metadata` verbatim** rather than reconstruct metrics/cost/model by hand.

- **Assistant** (`role:"assistant"`) → billable step:
  `{ step_id:<node_id>, source:"agent", message:<content ?? "">, model_name:<metadata.generation_model ?? session.model>, metadata:<chat_message.metadata verbatim>, tool_calls:[…] }`.
  **Tool-call remap is mandatory:** DB uses `{id, name, arguments, index, kind}`
  but the provider reads `call.function_name ?? call.function?.name` — map
  `name → function_name`, `id → tool_call_id`, keep `arguments` **as an object**,
  drop `index`/`kind`. (Empty `content` — 168/188 tool-only turns — passes through
  fine; they still bill on tokens.)
- **User** (`role:"user"`) → `{ step_id:<node_id>, source:"user", message:<content>, timestamp:<metadata.created_at> }`. Required in `steps[]` so assistant steps resolve their nearest-preceding user message (`getFirstUserMessageBeforeStep`); carries no usage so billing skips it.
- **System / tool** → **omit** (non-billable, not needed for user-message resolution; omitting system avoids bloat from 34 large prompt nodes). Optionally include tool steps behind a flag for fidelity later.
- **`agent.tool_definitions`**: build from the distinct tool names seen —
  `[{type:"function", function:{name:<tool>}}]` (this session:
  `update_plan, shell_command, read, ask_user_question, exit_plan_mode`).
- **Top level:** `{ schema_version:"ATIF-v1.7", session_id:<id>, trajectory_id:<id>, agent:{ name:"devin", version:"1.0", model_name:<session.model>, tool_definitions:[…] }, steps:[…] }`.

**Edge cases:** null cache-token fields pass through (`safeNumber(null)→0`);
per-node `JSON.parse` in try/catch (skip + count bad rows, never abort); overwrite
guard via `existsSync` unless `--force`; timestamps are ISO-8601 `Z` — pass through
unchanged (don't reformat); on completion print a summary (role counts, billable
assistant count, Σ credits, Σ in/out tokens, output path).

## Files to reference (only the new script is created)

- `src/providers/devin.ts` — the consumer contract the output must satisfy (step/metrics/cost/tool/timestamp mapping).
- `src/sqlite.ts` — reuse `openDatabase` and `blobToText`.
- `scripts/bundle-litellm.mjs` — existing `scripts/` convention / sibling location.
- `src/main.ts` — `report` command wiring used for verification.
- `src/config.ts` — confirms the `devin.acuUsdRate` path.

## Verification (end-to-end)

1. **Dry-run inspect (no writes):**
   `npx tsx scripts/devin-db-to-transcript.ts cedar-objective --dry-run | python3 -m json.tool | head -60`
   → `session_id:"cedar-objective"`, 5 tool_definitions, `steps[].source=="agent"` count == **94**.
2. **Write + report:**
   `npx tsx scripts/devin-db-to-transcript.ts cedar-objective`  (writes `transcripts/cedar-objective.json`)
   `npx tsx src/cli.ts report --provider devin --format json --period all`  (`--period all` — session predates the default `week` window)
3. **Success criteria (exact, from verified main-chain sums):**
   - project **`s3-website`** appears under the devin provider,
   - **costUSD ≈ 0.405** (`1800/10000 × 2.25`) — seeing **~0.81** means the walk failed and it double-counted,
   - **inputTokens 227,695 / outputTokens 137,845**, cache 0, **94 billable calls**.
4. **Independent DB sanity check** (should print `0.405`):
   ```sh
   sqlite3 ~/.local/share/devin/cli/sessions.db "
   WITH RECURSIVE chain(node_id,parent_node_id) AS (
     SELECT node_id,parent_node_id FROM message_nodes WHERE session_id='cedar-objective' AND node_id=395
     UNION ALL SELECT m.node_id,m.parent_node_id FROM message_nodes m JOIN chain c ON m.node_id=c.parent_node_id WHERE m.session_id='cedar-objective')
   SELECT SUM(COALESCE(json_extract(chat_message,'\$.metadata.committed_credit_cost'),0))/10000.0*2.25
   FROM message_nodes WHERE session_id='cedar-objective' AND node_id IN (SELECT node_id FROM chain)
     AND json_extract(chat_message,'\$.role')='assistant';"
   ```

## Notes / risks

- **Disposable output:** if Devin later writes an official `cedar-objective.json`,
  delete the synthetic one to avoid divergence (the overwrite guard prevents
  accidental clobber).
- **Token totals are sums of per-turn context windows** (each turn's `input_tokens`
  includes accumulated context) — this matches how the provider already bills
  on-disk transcripts, so it's consistent, but 227k is not "unique" prompt tokens.
  Cost is unaffected (derived only from `committed_credit_cost`).
- Before any future bulk conversion, validate the `main_chain_id`-null fallback on a
  second July-3 session — some older sessions may have a null or mid-tree
  `main_chain_id`.
- No reasoning/thinking tokens exist in the DB metrics; provider hardcodes
  `reasoningTokens:0` for devin anyway.
