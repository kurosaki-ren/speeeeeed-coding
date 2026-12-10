# speeeeeed-coding

`speeeeeed-coding` is a deterministic, wall-clock-first operational skill for AI coding workflows. It prioritizes end-to-end lead time and minimal rework over token reduction by pairing universal `IF -> Action` rules across six execution stages (`L0`–`L5`) with deterministic CLI delegation.

## What It Does

- **Wall-clock bottleneck focus**: Measure elapsed share per stage (`L0`–`L5`), fix only the slowest layer, and stop retry loops early with a 4-pattern circuit breaker.
- **Two execution modes**: Switch cleanly between **Exploratory PDCA** (minimal slice + parallel spikes + 10s smoke check) and **Stabilization** (scoped impact + deterministic pre-merge gates).
- **Zero lock-in, universal rules**: Agent-agnostic and language-agnostic markdown instructions with no external code-graph or language-runtime dependency.

## Installation

Works with any Agent Skills compatible tool or by passing `SKILL.md` directly as system/task instructions:

```bash
git clone https://github.com/kurosaki-ren/speeeeeed-coding.git <skills-dir>/speeeeeed-coding
```

## Usage

1. Measure your current bottleneck stage using [references/measurement-and-gates.md](references/measurement-and-gates.md) and break any >10s verification step into fast scoped slices.
2. Point your coding agent at `SKILL.md` so it follows `L0`–`L5` rules and loads `references/` in parallel only when triggered.
3. For fast `L1` investigation, `SKILL.md` prioritizes **`rg` (ripgrep)** with explicit search paths (e.g. `rg -n "<pattern>" .` to prevent non-TTY stdin hangs) and falls back automatically to `git grep` or OS search. No external code-graph setup is required, though installing `rg` improves search speed across repositories of any size.

## Structure

| File | Purpose | When Read |
|---|---|---|
| `SKILL.md` | Mode switch, deterministic `L0`–`L5` rules, circuit breaker, ref triggers | On every skill invocation |
| `references/measurement-and-gates.md` | Metrics, single-bottleneck diagnosis, breaker thresholds, 400-line review cap | On baseline setup, stalls, or pre-review checks |
| `references/environment-tactics.md` | Tactics by phase, language type, agent capability, and 10s repo scale | On phase switches or environment/scale adaptation |
| `README.md` | Human setup and overview | Setup only (not read by agents during tasks) |

## License

MIT License
