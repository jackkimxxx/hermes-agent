# OpenClaw teardown → Hermes port status (2026-05-03)

## Scope

This is not a vibes-only pattern memo.
It records actual OpenClaw file/function structures inspected and how they map into Hermes.

## Source evidence inspected

### 1) Session-store writer serialization
- OpenClaw: `src/config/sessions/store-writer.ts`
  - `runExclusiveSessionStoreWrite(storePath, fn)`
  - per-`storePath` queue in `WRITER_QUEUES`
  - single drain loop, queued writes, retry on later tasks
- OpenClaw: `src/config/sessions/store.ts`
  - `updateSessionStore()` mutates a validated in-memory store inside the writer queue
  - `saveSessionStoreUnlocked()` skips disk write if serialized JSON is unchanged
  - atomic write retries on Windows

Hermes mapping:
- Already ported conceptually in `gateway/session.py`
  - debounced index writes for hot metadata updates
  - immediate flush on structural changes
  - shutdown best-effort flush
- Not directly copied:
  - Hermes session state is SQLite-first + JSON sidecar compatibility, not OpenClaw `sessions.json` store.
  - So writer-queue concept was translated into debounce/flush policy instead of storePath queue cloning.

### 2) Lightweight `sessions.list`
- OpenClaw: `src/gateway/session-utils.ts`
  - `listGatewaySessionsAsync()`
  - builds `lightweightListRow` rows first
  - transcript-derived fields are capped to first 100 rows via `sessionListTranscriptFieldRows = 100`
  - yields to event loop every batch (`SESSIONS_LIST_YIELD_BATCH_SIZE`)
- OpenClaw: `src/gateway/session-utils.fs.ts`
  - `readSessionTitleFieldsFromTranscriptAsync()`
  - title/preview cache keyed by file path + mtime + size

Hermes mapping:
- Hermes already uses SQL-first listing in `hermes_state.py:list_sessions_rich()`
  - preview and last_active come from correlated SQL subqueries, not transcript scans
  - ordering-by-last-active already uses SQL recursive CTE
- Conclusion:
  - OpenClaw lightweight transcript-list path is mostly *not needed* in Hermes for the main session browser hot path.
  - Direct port would duplicate work already solved in SQLite.

### 3) Non-blocking transcript scans + oversized-line defense
- OpenClaw: `src/gateway/session-utils.fs.ts`
  - `TRANSCRIPT_ASYNC_READ_CHUNK_BYTES = 64 * 1024`
  - `yieldTranscriptScan()` uses `setImmediate()` between chunks
  - oversized line guard: `MAX_TRANSCRIPT_PARSE_LINE_BYTES = 256 * 1024`
  - placeholder insertion for oversized records instead of blowing up the read path

Hermes mapping:
- Main Hermes session UX does not depend on transcript-file scans for listing.
- Remaining relevance is narrow:
  - legacy transcript mirror mode
  - any import/repair/debug tooling that still reads transcript JSONL directly
- Status:
  - not ported yet because ROI is lower than prompt-cache stability and startup-load cuts.
  - candidate only if legacy transcript read paths become a measured bottleneck.

### 4) Prompt-cache shaping / stable prefix discipline
- OpenClaw evidence:
  - changelog mentions prompt cache work and cache-boundary shaping
  - gateway/agent-side system prompt stability is treated as a hot-path concern
- Hermes previous state:
  - gateway `_run_agent()` included per-turn `context_prompt` inside `ephemeral_system_prompt`
  - this meant thread/session metadata could change the cached agent signature and force avoidable agent rebuilds / provider prompt-cache misses

Hermes port implemented now:
- `gateway/run.py`
  - cache-stable system prompt now includes only:
    - channel prompt
    - global configured ephemeral system prompt
  - dynamic per-turn session context now moves to `agent.prefill_messages`
  - cached agent signature now keys off `cacheable_ephemeral`, not per-turn `context_prompt`
- Result:
  - same session can reuse cached agent when only runtime context changes
  - closer to OpenClaw’s stable-prefix/prompt-cache discipline without copying its internals

## Hermes files touched so far

Previously ported:
- `gateway/session.py`
- `hermes_cli/plugins.py`
- `tools/registry.py`
- `model_tools.py`

Ported in this pass:
- `gateway/run.py`
- `tests/gateway/test_discord_channel_prompts.py`
- `tests/gateway/test_fast_command.py`

## Verification

Syntax:
- `python3 -m compileall gateway/run.py tests/gateway/test_discord_channel_prompts.py tests/gateway/test_fast_command.py`

Tests:
- `uv run --python 3.11 --extra dev python -m pytest -q -o addopts='' tests/gateway/test_discord_channel_prompts.py tests/gateway/test_fast_command.py`
  - `15 passed`
- `uv run --python 3.11 --extra dev python -m pytest -q -o addopts='' tests/gateway/test_reasoning_command.py tests/gateway/test_run_progress_interrupt.py`
  - `20 passed`

## Upstream sync reality check

Git state checked:
- `origin/main...upstream/main` = `0 3406`
- targeted overlap exists in:
  - `gateway/run.py`
  - `gateway/session.py`
  - `hermes_cli/plugins.py`
  - `hermes_state.py`
  - `model_tools.py`
  - `tools/registry.py`

Interpretation:
- blind upstream merge is wrong
- targeted selective intake on `sync/upstream-YYYYMMDD` is the only sane path
- OpenClaw should remain a teardown source, not a direct dependency source

## Current decision table

### Keep as-is
- SQLite-first rich session listing in `hermes_state.py`
- lazy builtin tool import in `tools/registry.py` + `model_tools.py`
- lazy plugin discovery in `hermes_cli/plugins.py`

### Ported / done
- session-index write debounce / structural flush
- legacy transcript mirror gating
- cached-agent stable prompt prefix in gateway

### Maybe later if measured
- legacy transcript async chunk scanning
- oversized JSONL placeholder defense for direct transcript readers
- deeper session writer queue semantics beyond current debounce/flush model
