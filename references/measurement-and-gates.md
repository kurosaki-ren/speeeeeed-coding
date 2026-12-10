# Measurement, Circuit Breakers & Gate Criteria

Measure from requirement receipt to mechanical-gate/approval pass. Tune numeric thresholds to each repo's normal baseline.

## Primary & AI Auxiliary Metrics

| Kind | Metric | How to Measure | Stall / Degradation Signal |
|---|---|---|---|
| Primary | Total lead time | Wall-clock start to verified completion | >1.5x median of recent similar tasks |
| Primary | Iteration latency | Edit-to-result feedback wait per cycle | >10s breaks focus; >2-3m triggers context switch |
| Primary | Rework / failure rate | Share of tasks needing rework after submit | Rises above project median baseline |
| AI Aux | Critical-path turns | Serial turn count (ref: token spend) | Read files >3x edited files, or slow deliberation; when optimizing wall-clock, prefer fast parallel spikes and start light (escalate model/thinking only on failure) |
| AI Aux | Retry round-trips | Repair attempts per single issue | Consecutive non-advancing failures |
| AI Aux | Context health | Context usage % and error-log growth | Dropping constraints, self-contradictions, repeated re-reads |

## Single-Bottleneck Diagnosis (L0-L5)

Invest ONLY in the single stage with the largest elapsed share (tie-break: highest rework count), then re-measure.

| Stage | Typical Bottleneck Signal | Measure | Highest-Leverage Fix |
|---|---|---|---|
| L0 | Mid-task scope churn or repeated clarifications | Time share, spec rework, Q&A turns | Lock branches + done criteria upfront; prune stale history |
| L1 | Long pre-edit file sweeps and excess reads | Time share, searches, read/edit ratio | Search first (`rg .`); read only needed line ranges in parallel |
| L2 | Patch failures or merge conflicts | Time share, patch fail rate, conflict time | Match diff granularity to edit size; keep shared boundaries serial |
| L3 | Env setup, dependency fetch, full rebuild waits | Time share, prep seconds, cache miss rate | Pin lockfiles, preserve caches, isolate lightweight checks |
| L4 | >10s test waits or flaky debugging per edit | Time share, test seconds, flake count | Scope unit/contract tests; separate full suite to L5; quarantine flakes |
| L5 | Review queue stalls or oversized PR rework | Time share, review wait, reject rate | Pass mechanical gates first; keep diff <=400 net lines and <10 files |

## Circuit-Breaker Thresholds & Reset Protocol

| Pattern | Trigger Threshold | Immediate Action |
|---|---|---|
| Same error | Same command/location/type **3x consecutive** | Stop patching -> summarize cause in 2 lines -> reset to L0 assumptions or L1/L4 probe |
| Identical no-op | Same action + same output **4x consecutive** | Discard hypothesis -> run distinct diagnostic command or minimal repro |
| Ping-pong edits | Two approaches alternating **3 round-trips (6 moves)** | Stop local edits -> re-verify design spec and module boundary |
| Regression loop | Error count/types rise **2x consecutive** | Roll back to last passing state and split into smaller L2 steps |

**5-Item Reset Summary**: `confirmed constraints / changed paths / tried hypotheses / rejected approaches / next distinct probe` (if context cannot be pruned in-session, hand this summary to a fresh session).

## L5 Mechanical Gate & Review Size Cap

- **Stabilization**: validate syntax/type/lint, scoped or full tests, and required build via exit codes; never submit LLM self-assessment alone.
- **Diff Cap**: keep **<=400 net changed lines (~200 recommended) and <10 files** excluding lockfiles/generated code (for binary assets, <10 files and one logical unit). Split larger changes via `compat add -> phased migrate -> remove old` with intent, impact, and check results attached.
