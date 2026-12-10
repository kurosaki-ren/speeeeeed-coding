# speeeeeed-coding

**English** | [日本語](README.ja.md)

`speeeeeed-coding` is a deterministic, wall-clock-first operational skill for AI coding workflows. It prioritizes end-to-end lead time and minimal rework over token reduction by pairing universal `IF -> Action` rules across six execution stages (`L0`–`L5`) with deterministic CLI delegation.

## What It Does

- **Wall-clock bottleneck focus**: Fix only the slowest stage (`L0`–`L5`), default to **Stabilization** on existing codebases, and stop retry loops early with a 4-pattern circuit breaker.
- **Two execution modes**: **Stabilization** (default: scoped impact + single-pass L5 mechanical gates) and **Exploratory PDCA** (explicit prototyping: minimal slice + parallel spikes + 10s smoke check).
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

1. Point your coding agent at `SKILL.md`. It follows the `L0`–`L5` `IF -> Action` rules and loads `references/diagnostics-and-tactics.md` only when diagnosing bottlenecks or adapting to non-standard runtimes.
2. **`rg` (ripgrep) recommendation**: For `L1` search, `SKILL.md` prioritizes `rg` (falling back automatically to `git grep` or OS search). Installing `rg` measurably speeds up codebase navigation (see below).
3. **Preventing Turn-1 `rg` hangs in non-TTY shells**: Some agents batch `read_file(SKILL.md)` with an initial search command in Turn 1 before reading `SKILL.md`. If your environment runs commands in a non-TTY subshell (such as Windows agent runners), add this one line to your global `AGENTS.md` or `CLAUDE.md` so even Turn-1 `rg` calls never block on stdin:

   ```text
   Always pass an explicit path to rg (e.g. rg -n "<pattern>" .).
   ```
4. **Test coverage note**: Because `speeeeeed-coding` prioritizes wall-clock speed and compact output, generated unit tests tend to stay minimal around core requirements. For critical logic or pre-release merges, review and expand edge-case test coverage separately.

## Benchmark Snapshot

Measured on `cli/cli` (`1,133` Go files across `331` packages; single-session multi-file refactor adding `AliasConfig.Has`, `gh alias exists`, and changing `AliasConfig.Delete` signature, graded by an external test/CLI evaluator; Gemini-4-hydrogen, `N=1` per arm):

| Setup | Verifier | Wall-Clock | Turns | Tool Calls | File Reads | Output Tokens |
|---|---|---:|---:|---:|---:|---:|
| No Skill | PASS | 280s | 38 | 50 | 20 | 19,277 |
| `karpathy-guidelines` (`multica-ai/andrej-karpathy-skills`) | PASS | 279s (-0.4%) | 32 | 50 | 17 | 18,460 |
| **`speeeeeed-coding`** | **PASS** | **136s (-51.4%)** | **18** | **34** | **12** | **13,669** |

- **Speed vs. caution tradeoff**: `karpathy-guidelines` explicitly trades speed for caution (`-0.4%` wall-clock and `-4.2%` output tokens vs. No Skill), whereas `speeeeeed-coding` compresses both investigation and L5 gate round-trips (`38 -> 18` turns, `20 -> 12` reads) and finishes **51.3% faster than `karpathy-guidelines`** (`136s` vs `279s`).
- **`rg` vs. `git grep` fallback** (same `cli/cli` task, `N=1`): `178s` (`23` turns, `10` `rg` calls) vs `216s` (`28` turns, `17` `git grep` calls) — **-17.6% wall-clock** when `rg` is available.
- **Controlled L5 gate optimization** (simultaneous 4-arm ablation on the same `cli/cli` task, `N=1`): adding `Auto-Fix-First & Stop-on-Zero` cut wall-clock time from `305s` (`27` turns, `54` tools, `21,602` out tokens) to **`168s` (`-44.9%`, `19` turns, `33` tools, `14,296` out tokens)** under identical 4-way load.

## Structure

| File | Purpose | When Read |
|---|---|---|
| `SKILL.md` | Default Stabilization mode, `L0`–`L5` deterministic rules, circuit breaker, ref trigger | Every skill invocation |
| `references/diagnostics-and-tactics.md` | Metrics, single-bottleneck diagnosis, 400-line review cap, non-standard fallbacks | When diagnosing stalls or non-standard setups |
| `README.md` | Human setup, Turn-1 `rg` tip, and benchmark overview | Setup only (not read during tasks) |
| `README.ja.md` | Japanese setup, Turn-1 `rg` tip, and benchmark overview | Setup only (not read during tasks) |

## License

MIT License
