---
name: speeeeeed-coding
description: "Wall-clock speed first principles and deterministic IF-then rules across L0-L5 (Exploratory PDCA and Stabilization modes). Use when optimizing AI coding lead time, prototyping fast slices, diagnosing bottlenecks, breaking retry loops, or running deterministic gates."
---

# speeeeeed-coding

Prioritize **wall-clock time and minimal rework** over token savings. Delegate search, formatting, syntax/type checks, and exit-code gates to deterministic CLIs instead of LLM generation.

## Mode Selection (Pick One at Start)
- **Default**: **Stabilization** (for existing codebases and standard tasks). Switch to **Exploratory PDCA** only when explicitly asked to prototype, spike, or experiment with an open spec.
- **IF** Exploratory PDCA -> build minimal working slice + 10s smoke check -> keep, fix, or discard fast.
- **IF** Stabilization -> scope impact tightly and pass L5 mechanical gates before review.

## Execution Rules (L0 -> L5, Apply Top-Down)

### L0: Lock Scope & Context
- **IF** Exploratory PDCA -> lock only 3 items (`verification scope`, `10s smoke check`, `discard criteria`) and start coding.
- **IF** Stabilization -> clarify only design branches, breaking changes, and done criteria; state assumptions for low-risk details and proceed.
- **IF** skipping Red-phase TDD or dispatching parallel Impl/Test -> lock the **exact public contract** (file paths, signatures/types, concrete vs interface return types, test constructor/helpers, return/error shapes, edge-case assertions) before L2.
- **NEVER**: stall on low-risk details, compare multiple plans serially before acting, or drop constraints/changed paths/error lines.

### L1: Code Investigation
1. **Fixed Search Priority**: `rg` -> `git grep` -> OS native search.
   - **MUST (`rg`)**: ALWAYS pass an explicit search path (e.g. `rg -n "<pattern>" .`) to avoid non-TTY stdin hangs.
   - **IF** `rg` missing -> fall back immediately without blocking; recommend installing `rg` (ripgrep) during setup or after the task.
2. **Read Rules**:
   - **IF** file path is already known AND <200 lines -> read directly without search overhead.
   - **IF** >=200 lines or cross-repo -> search first, then read only needed line ranges.
   - **IF** multiple independent searches/reads -> batch in one parallel turn.
   - **IF** parallel subagents available and areas independent -> dispatch in parallel; collect locations and conclusions only.
- **NEVER**: edit unread code by guessing, or use text search to prove exhaustive type/reference safety (delegate to L3-L5).

### L2: Implementation
- **IF** local change -> run autofix/codemod CLI if applicable; else apply minimal diff.
- **IF** Exploratory PDCA branch and areas are isolated -> run parallel spikes; keep first slice passing the 10s check and discard others.
- **IF** Stabilization AND spec/contract is locked (not a bug repro) AND small/medium scope -> **write/patch implementation and tests in the same turn** (batch parallel edits; skip Red-phase test run) and verify in one L4/L5 pass.
- **IF** Stabilization AND contract + file boundaries are locked (verified via 1-shot `rg` for exact test constructors/helpers and concrete vs interface types—never guessed) AND large/critical logic (or heavy test suite) -> **dispatch Impl and Test subagents in parallel** (Test agent sees locked spec/contract only, never implementation; zero shared file edits), then integrate in L5.
- **IF** bug fix -> keep Red-first (confirm failing repro test before patching) unless root cause is trivial and deterministic.
- **IF** shared interfaces or implicit contracts -> implement serially in one session (`compat add -> migrate -> remove old` for cross-cutting edits).
- **NEVER**: run parallel edits on shared boundaries, hand-write automated formatting/bulk renames, mock the unit under test to pass vacuously, or skip root-cause analysis.

### L3: Build & Prep
- Keep existing incremental commands and warm caches.
- **IF** syntax/type/lint checks decouple from full build -> run lightweight checks during iteration; defer full builds to L5.
- **NEVER**: wipe caches or run clean rebuilds without isolating the cause.

### L4: Test & Observation
- **IF** full test suite takes <=10s -> run full suite even in L4 to avoid blind spots.
- **IF** full suite takes >10s -> run only affected unit/contract tests (or one fixed 10s smoke test in PDCA).
- **IF** test is flaky -> make it deterministic or quarantine with tracking record and expiry.
- **NEVER**: wait on slow full/E2E suites per edit, or skip/delete failing tests without tracking.

### L5: Integration & Mechanical Gates
- **Auto-Fix-First & Stop-on-Zero**: Never run check-only formatters first only to burn turns fixing diffs. Chain `format-fix (if available, changed files only) -> build -> lint/vet -> affected+related tests -> git status --short` into **one fail-fast command**; once that single pass exits 0, **stop immediately and report** without extra verification turns.
- **Concise Handoff**: Keep the agent's final response to <=6 short lines (changed files + passed gate commands only; no prose narration).
- **IF** Exploratory PDCA -> decide keep/fix/discard from the 10s smoke check.
- **IF** Stabilization -> pass required/CI gates via the single chained pass above; include brief intent and impact only in PR/commit descriptions.
- **NEVER**: add unrequested heavy linters, format-check untouched files, repeat identical passing gates, or submit giant mixed diffs.

## Circuit Breaker (Stop Loops Early)
Stop the current approach immediately on ANY threshold: **(1) same error 3x consecutive, (2) identical no-change result 4x consecutive, (3) 2-way oscillation 3 round-trips (6 moves), (4) error regression 2x consecutive**.
Drop raw logs, keep only 5 items (`confirmed constraints / changed paths / tried hypotheses / rejected approaches / next distinct probe`), and switch probe/strategy.

## Reference Loading (Only When Triggered, Parallel with L1 Search)
- **IF** read files >3x edited files, same error 2x consecutive, diff >400 net lines or >=10 files, or adapting to non-standard runtimes/language types -> [Diagnostics & Environment Tactics](references/diagnostics-and-tactics.md)
