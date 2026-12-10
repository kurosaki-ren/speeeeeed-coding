# Diagnostics & Environment Tactics

Read ONLY when diagnosing bottlenecks, setting team baselines/review caps, or adapting to non-standard environments.

## 1. Metrics & Stall Signals

Measure from requirement receipt to mechanical-gate/approval pass; tune baselines per repo.

| Kind | Metric | How to Measure | Stall / Degradation Signal |
|---|---|---|---|
| Primary | Total lead time | Wall-clock start to verified completion | >1.5x median of recent similar tasks |
| Primary | Iteration latency | Edit-to-result wait per cycle | >10s breaks focus; >2-3m triggers task switch |
| Primary | Rework / failure rate | Share of changes needing post-submit fix | Rises above project median |
| AI Aux | Critical-path turns | Serial turns (ref: token spend) | Read files >3x edited files, or slow deliberation; prefer fast parallel spikes and start light (escalate model only on failure) |
| AI Aux | Retry round-trips | Repair attempts per single issue | Consecutive non-advancing failures |
| AI Aux | Context health | Context usage % and raw-log bloat | Dropped constraints, self-contradictions, repeated re-reads |

## 2. Single-Bottleneck Diagnosis (L0-L5)

Invest ONLY in the single stage with the largest elapsed share (tie-break: highest rework count), then re-measure.

| Stage | Bottleneck Signal | Measure | Highest-Leverage Fix |
|---|---|---|---|
| L0 | Mid-task scope churn or clarifications | Time share, spec rework, Q&A turns | Lock branches + done criteria upfront; prune stale history |
| L1 | Long pre-edit sweeps and excess reads | Time share, searches, read/edit ratio | Search first (`rg ... .`); read only needed line ranges in parallel |
| L2 | Patch failures or merge conflicts | Time share, patch fail rate, conflict time | Match diff size to change; keep shared boundaries serial |
| L3 | Env setup, deps fetch, full rebuild waits | Time share, prep seconds, cache misses | Pin lockfiles, preserve warm caches, separate lightweight checks |
| L4 | >10s test waits or flaky debugging | Time share, test seconds, flake count | Scope unit/contract tests; defer full suite to L5; quarantine flakes |
| L5 | Review stalls or oversized PR rework | Time share, review wait, reject rate | Pass mechanical gates first; keep diff <=400 net lines and <10 files |

## 3. L5 Review Size Cap

Keep each review unit **<=400 net changed lines (~200 recommended) and <10 files** excluding lockfiles/generated code (for binary assets, <10 files and one logical unit). Split larger cross-cutting edits via `compat add -> phased migrate -> remove old`, and attach intent, impact scope, and check results.

## 4. Non-Standard Adaptation & Fallbacks

| Axis | Condition | Priority Adaptation / Fallback |
|---|---|---|
| **Static typed / compiled** | Dynamic config or reflection misses type graph | Supplement def/ref search with text search + full module tests; use module incremental build if checks cannot decouple |
| **Dynamic / interpreted** | Runtime imports or config edits alter behavior | Pin lockfiles + lightweight syntax check; run full related directory tests (full suite if ambiguous) |
| **Config / declarative** | No compiler; schema or dry-run may be missing | Trace schema/ref links, run L3 dry-run/schema check first; if missing, validate with prod-like dummy/minimal staging input and list manual checks |
| **No parallel subagents** | Single-session runtime | Keep scope tight and serial; summarize 5-item state (`constraints / edits / hypotheses / rejected / next probe`) at session milestones |
| **No range-read / patch** | Whole-file or paste-only editing tools | Extract only target functions/blocks to limit blast radius |
| **Volatile / read-only** | No persistent scratch workspace | Re-state current status, changed paths, and remaining tasks briefly at turn end |
