# Environment-Specific Speed Tactics

In mixed setups, match **agent tactics per runtime** and **language/scale tactics per target module** using the `IF -> Priority Tactic` rules below.

## 1. Development Phase

| IF (Phase) | Priority Tactic | Transition Rule |
|---|---|---|
| **Exploratory PDCA** (open spec/prototyping) | L0: lock scope/check/discard -> L1-L2: minimal slice (or parallel spikes keeping first 10s pass) -> L3-L4: fixed 10s smoke -> L5: keep/discard | Switch to Stabilization once you decide to keep the design |
| **Stabilization** (merging/maintaining) | L0: explicit branches/done criteria -> L1-L2: serial shared boundaries, compat splits -> L3-L4: scoped tests + flake quarantine -> L5: gates + <=400 line diff | Branch off to Exploratory PDCA when spiking isolated experiments |

## 2. Language & Execution Model

| IF (Language Class) | Priority Tactic (L1-L4) | Fallback |
|---|---|---|
| **Static typed / compiled** | Search defs/refs -> keep interface boundaries -> incremental build + type-scoped tests | Use text search + full module tests for dynamic reflection/config; use module incremental build if checks cannot decouple |
| **Dynamic / interpreted** | Search syntax defs/identifiers -> pin lockfiles + lightweight syntax check + ref-based test selection | Run full related directory tests on dynamic imports/config edits (full suite if ambiguous) |
| **Config / declarative** | Trace schema/ref links -> minimal declarative diff -> L3 schema/dry-run first -> small L4 unit/contract check | If no dry-run exists, validate structure with prod-like dummy/minimal staging input and note manual checks |

## 3. Agent Capabilities

| Capability | IF Available | Fallback (Unavailable / Boundary) |
|---|---|---|
| **Parallel subagents** | Parallelize ONLY 3 cases: (1) independent L1 scans, (2) isolated PDCA spikes (keep first 10s pass), (3) smoke/test prep alongside implementation | Stay serial and tightly scoped on shared boundaries or single-session runtimes |
| **Context control** | Avoid reading >200-line files whole; keep concise notes (`constraints / edits / next action`) | Avoid long reads upfront; carry 5-item summary across fresh sessions at milestones |
| **Range reads & minimal edits** | Read only searched line spans; apply minimal diffs or existing formatters | Extract only target function/block if line-range or patch tools are unavailable |
| **Fast text search (`rg`)** | Prefer `rg` (else `git grep`); ALWAYS pass explicit path (`.` etc.) to prevent non-TTY stdin hangs; delegate strict type/ref checks to L3-L5 | If neither `rg` nor `git grep` exists, fall back immediately to OS search without blocking; recommend installing `rg` (ripgrep) at setup or after task |
| **Persistent scratch** | Offload intermediate state, constraints, and open items to scratch files | Re-state current status, changed paths, and remaining tasks briefly at turn end |

## 4. Repository Scale (10s Boundary)

- **IF** prep + full suite finishes in **<=10s** -> keep L1 brief and **run full suite in L4** every time (filter stdout only when logs are huge).
- **IF** >10s -> narrow L1 with search, preserve L3 incremental caches, run scoped unit/contract tests in L4, and defer full suite to pre-merge L5 (fall back to full suite when dependency impact is unclear).
