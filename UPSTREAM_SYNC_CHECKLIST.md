# Upstream sync checklist

Canonical product repo: `origin` (`jackkimxxx/hermes-agent`)
Upstream source: `upstream` (`NousResearch/hermes-agent`)

## Branch rule

Never sync directly on `main`.
Use:
- `sync/upstream-YYYYMMDD` for upstream intake review
- `perf/openclaw-*` for OpenClaw-driven performance ports
- feature/fix branches for product work

## Required sync flow

1. fetch
   - `git fetch origin --prune`
   - `git fetch upstream --prune`
2. base branch
   - `git switch sync/upstream-YYYYMMDD`
3. inspect divergence
   - `git rev-list --left-right --count origin/main...upstream/main`
   - `git log --oneline --right-only origin/main...upstream/main | head -n 50`
4. narrow to overlapping hot paths
   - `gateway/run.py`
   - `gateway/session.py`
   - `hermes_cli/plugins.py`
   - `hermes_state.py`
   - `model_tools.py`
   - `tools/registry.py`
5. choose intake mode per change
   - direct cherry-pick only if low-risk and structurally aligned
   - manual port if the same idea exists but architecture differs
   - reject if it fights product-specific behavior
6. verify
   - targeted tests first
   - wider regression sweep second
7. land into product branch
   - merge or port back into a product-owned branch on `origin`

## Decision rule

Take upstream code only when one of these is true:
- exact bugfix with same abstraction boundary
- security/reliability fix with low coupling
- performance fix whose hot path matches Hermes structure

Do not take upstream code when:
- the same behavior is already solved differently in Hermes
- it assumes OpenClaw/OpenRouter-specific storage or gateway architecture
- it would weaken product-owned conventions

## OpenClaw interaction rule

OpenClaw is not an upstream.
Use it only for:
- teardown of real recent commits
- extracting hot-path ideas with file/function evidence
- Hermes-native reimplementation

Never vendor or blind-port OpenClaw internals into product branches.
