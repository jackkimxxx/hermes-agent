# OpenClaw Intake Rules

Use OpenClaw as a real teardown target, not as a vibes-only reference.

## Required standard

When an OpenClaw update looks important:

1. locate the exact changelog entry and commit(s)
2. read the actual files changed
3. identify the hot path that changed
4. explain why latency or reliability improved
5. map the change into Hermes equivalents
6. implement Hermes-native code, not a blind port
7. run targeted tests

## What counts as acceptable absorption

Accept:
- commit/file/function-level teardown
- lock, cache, queue, IO, and event-loop analysis
- explicit Hermes file mapping
- partial adoption when only some sub-pieces fit

Reject:
- "OpenClaw got faster" with no code proof
- copying Node/TypeScript structure directly into Python without redesign
- importing behavior that conflicts with Hermes session, tool, or provider contracts

## Preferred targets inside Hermes

- `gateway/session.py`
  - session write coalescing
  - transcript compatibility modes
  - metadata vs structural write separation
- `model_tools.py`
  - lazy tool/plugin preparation
  - cache-stable schema handling
- `tools/registry.py`
  - static metadata discovery
  - on-demand import/registration
- `hermes_cli/plugins.py`
  - discovery timing
  - hook dispatch cost reduction

## Intake checklist

- source verified from OpenClaw code or changelog
- exact file paths captured
- Hermes target files identified
- already-implemented overlap checked first
- tests added or updated
- performance claim grounded in a specific hot path

## Output format for future backports

For each candidate change, report:

- OpenClaw source:
  - commit
  - file(s)
  - function(s)
- gain type:
  - CPU / IO / startup / prompt cache / event loop / lock contention
- Hermes mapping:
  - file(s)
  - status = already done / partial / missing
- action:
  - ignore / port / redesign / monitor
