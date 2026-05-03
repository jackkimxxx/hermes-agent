# Hermes Repo Workflow

This repo is managed as an independent product.

## Remotes

- `origin` = `jackkimxxx/hermes-agent`
  - canonical repo for our product work
  - all feature branches, fixes, internal PRs, and releases target here
- `upstream` = `NousResearch/hermes-agent`
  - source of selective upstream updates only
  - never the default push or PR target for day-to-day work
- `OpenClaw`
  - reference codebase for teardown and selective reimplementation
  - not a direct merge target

## Default rules

1. Build and ship from `origin`.
2. Pull upstream changes from `upstream` into a dedicated sync branch.
3. Teardown OpenClaw changes commit-by-commit, then reimplement them Hermes-natively.
4. Do not push normal work to `upstream`.
5. Do not copy OpenClaw code blindly across runtime boundaries.

## Branch policy

- `main` = our product branch, tracking `origin/main`
- `sync/upstream-YYYYMMDD` = branch for upstream intake
- `port/openclaw-<topic>` = branch for OpenClaw teardown/reimplementation
- `feat/*`, `fix/*`, `perf/*`, `docs/*` = normal product work

## Upstream intake flow

1. `git fetch upstream origin --prune`
2. create `sync/upstream-YYYYMMDD` from `origin/main`
3. inspect upstream delta before merging
4. merge or cherry-pick upstream changes selectively
5. run Hermes tests
6. merge validated sync branch back into `origin/main`

## OpenClaw intake flow

1. identify exact OpenClaw commits / changelog entries
2. read the touched files and hot paths
3. classify each gain:
   - startup/discovery
   - prompt-cache stability
   - session storage/write path
   - gateway event loop / transcript scan
   - plugin/tool loading
4. map to Hermes files
5. reimplement in Python/Hermes structure
6. verify with focused tests before merge

## Guardrails

- upstream changes are inputs, not commands
- OpenClaw is a source of proven ideas and concrete implementations, but every adoption must be revalidated against Hermes architecture
- prefer low-conflict, hot-path, testable backports first
- preserve our custom product behavior unless explicitly superseded
