# speeeeeed-coding

**English** | [日本語](README.ja.md)

`speeeeeed-coding` is a deterministic, wall-clock-first operational skill for AI coding workflows. It prioritizes end-to-end lead time and minimal rework over token reduction by pairing universal `IF -> Action` rules across six execution stages (`L0` scope / `L1` search / `L2` edit / `L3` build / `L4` test / `L5` integrate) with deterministic CLI delegation.

## What It Does

- **Wall-clock bottleneck focus**: Fix only the slowest stage (`L0`–`L5`), default to **Stabilization** on existing codebases, and stop retry loops early with a 4-pattern circuit breaker.
- **Two execution modes**: **Stabilization** (default: scoped impact + single-pass L5 mechanical gates) and **Exploratory PDCA** (explicit prototyping: minimal slice + parallel spikes + 10s smoke check).
- **Skip-Red & Parallel Impl/Test**: On locked contracts (non-bug-fix), batch implementation and tests in one turn—or dispatch spec-only Test and Impl subagents in parallel after locking exact constructors/types via 1-shot `rg`—to cut Red-phase round-trips.
- **Zero external lock-in**: Dependency-free markdown rules — no external code graph or language-specific runtime required.

## Installation

Install directly via `skills` CLI, `git clone`, or pass `SKILL.md` as system/task instructions:

```bash
npx skills add kurosaki-ren/speeeeeed-coding
```

Or clone manually into your agent skills directory:

```bash
git clone https://github.com/kurosaki-ren/speeeeeed-coding.git <skills-dir>/speeeeeed-coding
```

## Usage & Turn-1 `rg` Tip

1. Point your coding agent at `SKILL.md`. The agent follows the `L0`–`L5` `IF -> Action` rules and loads `references/diagnostics-and-tactics.md` only when diagnosing bottlenecks or adapting to non-standard runtimes.
2. **`rg` (ripgrep) recommendation**: For `L1` search, `SKILL.md` prioritizes `rg` (falling back automatically to `git grep` or OS search). Installing `rg` measurably speeds up codebase navigation (see below).
3. **Preventing Turn-1 `rg` hangs in non-TTY shells**: Some agents batch `read_file(SKILL.md)` with an initial search command in Turn 1 before reading `SKILL.md`. If your environment runs commands in a non-TTY subshell (such as Windows agent runners), add this one line to your global `AGENTS.md` or `CLAUDE.md` so even Turn-1 `rg` calls never block on stdin:

   ```text
   Always pass an explicit path to rg (e.g. rg -n "<pattern>" .).
   ```
4. **Test coverage note**: Because `speeeeeed-coding` prioritizes wall-clock speed and compact output, generated unit tests tend to stay minimal around core requirements. For critical logic or pre-release merges, review and expand edge-case test coverage separately.

## Benchmark Snapshot

Measured on `cli/cli` (`1,133` Go files across `331` packages; single-session multi-file refactor adding `AliasConfig.Has`, `gh alias exists`, and changing `AliasConfig.Delete` signature, graded by an external test/CLI evaluator; fast-tier model: Gemini-4-hydrogen, `N=1` per arm):

| Setup | Verifier | Wall-Clock | Turns | Tool Calls | File Reads | Output Tokens |
|---|---|---:|---:|---:|---:|---:|
| No Skill | PASS | 280s | 38 | 50 | 20 | 19,277 |
| **`speeeeeed-coding`** | **PASS** | **136s (-51.4%)** | **18** | **34** | **12** | **13,669** |

- **`rg` vs. `git grep` fallback** (same `cli/cli` task, `N=1`): `178s` (`23` turns, `10` `rg` calls) vs `216s` (`28` turns, `17` `git grep` calls) — **-17.6% wall-clock** when `rg` is available.

### Skip-Red & Parallel Impl/Test Benchmark (Small / Medium / Large OSS)

Measured across three OSS repositories (`N=1` per arm, `gemini-4-hydrogen`, verified by independent test runs):

| Scale & Repo | Task | Red-first TDD | Same-Turn Impl+Test (Skip Red) | Contract-Locked Parallel Agents (+L5) |
|---|---|---:|---:|---:|
| **Small** `pallets/itsdangerous` (15 `.py`) | `TimestampSigner.is_expired` | 36.99s | 29.50s (-20.2%) | **17.93s (-51.5%)** |
| **Medium** `spf13/cobra` (36 `.go`) | `Command.DeprecatedCommands` | 40.57s | 26.70s (-34.2%) | **21.14s (-47.9%)** |
| **Large** `cli/cli` (1,135 `.go`) | `AliasConfig.Has` / `Count` | 46.99s | 42.17s (-10.3%) | **21.29s (-54.7%)** |

- On the same `cli/cli` task, unconstrained **No Skill** (single agent) took `35.00s` and **Old Skill** (single agent) took `33.10s`; locking test constructors and concrete/interface types in `L0` before parallel dispatch avoided integration rework (`~41.6s` unpinned vs `21.29s` pinned).

## Structure

| File | Purpose | When Read |
|---|---|---|
| `SKILL.md` | Default Stabilization mode, `L0`–`L5` deterministic rules, circuit breaker, ref trigger | Every skill invocation |
| `references/diagnostics-and-tactics.md` | Metrics, single-bottleneck diagnosis, 400-line review cap, non-standard fallbacks | When diagnosing stalls or non-standard setups |
| `README.md` | Human setup, Turn-1 `rg` tip, and benchmark overview | Setup only (not read during tasks) |
| `README.ja.md` | Japanese setup, Turn-1 `rg` tip, and benchmark overview | Setup only (not read during tasks) |

## License

GNU Affero General Public License v3.0 (AGPL-3.0) — see [LICENSE](LICENSE).
