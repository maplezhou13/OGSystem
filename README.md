# 🧩 OGSystem — A Contract-Based Runtime for Gated Delivery

**Contract-based, gated delivery for multi-role AI workflows.**

- **Repository:** https://github.com/maplezhou13/OGSystem
- **Package:** `ogs` (`1.0.0`)
- **License:** Apache-2.0

> OGSystem turns “the agent said it is done” into “the repository proves it.”

## 🎯 Why OGSystem?

| Problem in multi-role AI workflows | What OGSystem does |
| :--- | :--- |
| Workflow defects waste model calls | Compiles and validates roles, joins, projections, and loop budgets before execution |
| A role says “done” but tests fail | Publishes only after the declared checks pass |
| A handoff points to an unverified version | Binds handoffs to commits and SHA-256 digests |
| Parallel edits conflict or disappear | Isolates roles in Git Worktrees; joins explicitly |
| Evidence is scattered across agent logs | Records commits, events, checks, and release decisions |
| One platform locks every role in | Binds each role to its own harness under one contract |

## ⚡ Quick Start (zero LLM calls)

```bash
pnpm install --frozen-lockfile
pnpm run verify:all
```

No API key is required. `pnpm install` may download packages on first use; once dependencies are
installed, the verification command runs offline with zero LLM calls. On the recorded environment,
`pnpm run verify:all` takes about 4 minutes (about 230 seconds).

## 🎬 See it run

```bash
pnpm run demo:mock
```

Scripted planner, implementer, and reviewer roles exercise real Git worktrees; approve, reject, and
stale-head scenarios are printed end to end.

## 🧱 Prerequisites

Node.js >= 20 (verified on 22), pnpm 10, and Git (with Git LFS). Python 3 with `pytest` is additionally required **only** to execute the frozen five-task Python oracles (`benchmarks/run-live-pilot.mjs --dry-run`); when `pytest` is not on `PATH`, `--dry-run` validates task manifests and oracle files statically, while live runs fail early rather than recording empty test results. Re-running the live ACP smoke test additionally requires your own DeepSeek Harness ACP (`dsh --profile acp`) and CodeBuddy/WorkBuddy ACP (`codebuddy --acp`) credentials (not needed for `verify:all`, `experiment:c-smoke`, or the deterministic experiment commands).

## ✅ What `verify:all` covers

`pnpm run verify:all` executes the full offline verification pipeline end-to-end:

- SHA-256 manifest audit (`scripts/verify-manifest.mjs`)
- TypeScript build
- 3/3 illustrative workflow static compilation and contract checks
- 238/238 runtime unit tests
- 7/7 deterministic EFSM ablation traces
- 3-arm real-Git protocol sandbox (full-contract arm satisfies 5/5 protocol properties)
- benchmark summary aggregation, and 5/5 frozen task dry-run oracle checks

The scripted roles stand in for model output; the transactional contract itself is the real runtime.
To drive real models, configure ACP endpoints for `deepseek-v4-flash` and `hy4flash-free` in your environment; credentials are not bundled.

## 🧱 Architecture at a glance

OGSystem separates four concerns: workflow rules, per-role execution settings, repository operations, and
audit records. The same contract is enforced regardless of which harness executes a role.

![Four-layer OGSystem architecture](docs/assets/architecture.png)

## 🔁 Workflow semantics: joins and bounded rework

An all-of join waits for every required role; a quorum join proceeds after K distinct roles arrive.
A required skipped role blocks an all-of join, a failed role is sticky, and a rework loop is bounded
by its declared budget.

```mermaid
flowchart LR
  C["Coordinator"] -->|split| A["Reviewer A"]
  C -->|split| B["Reviewer B"]
  A -->|arrived| J{"all_of / quorum(K)"}
  B -->|arrived| J
  J -->|ready| N["Next role"]
```

```mermaid
flowchart LR
  C["Coordinator"] -->|roles| J["Judge"]
  J -->|READY| P["Published"]
  J -->|NEEDS_REWORK| C
  J -->|FAILED / max| W["Withheld"]
```

## 🚦 Release gate

Publication is a guarded transition, not a side effect of process exit. A failure before the project
reference is updated leaves the previous head unchanged; a failure after the update enters explicit
reconciliation rather than silent publication.

```mermaid
stateDiagram-v2
  [*] --> CandidateReady
  CandidateReady --> FilesChecked: prepare files + check digests
  FilesChecked --> ProjectUpdated: expected commit still current
  ProjectUpdated --> Published: record publication
  CandidateReady --> Withheld: invalid candidate / digest fail
  FilesChecked --> Withheld: stale commit (CAS fail)
  ProjectUpdated --> Withheld: reconciliation fails
  Withheld --> [*]
  Published --> [*]
```

## 🧭 End-to-end control/data flow

### Control-Plane Transitions × Git-Transaction Data-Plane

```mermaid
flowchart LR
  Start([Start / Base Commit h0]) --> WT["Isolated Role Worktree(s)"]
  WT --> RC["Immutable Role Commit (c_i)"]
  RC --> WRef["Read-Only WorkspaceRef (commit + path + sha256)"]
  WRef --> Join{"4-Valued Join Gate (all_of / quorum_of)"}
  Join -->|merge conflict| JC["Fail-Closed: join_conflict (h0 unchanged)"]
  Join -->|merged in Merge Worktree| CAS{"Expected-Head CAS (update-ref h0 -> h1)"}
  CAS -->|stale head| SH["Fail-Closed: WORKSPACE_LOCK_STALE_HEAD"]
  CAS -->|CAS ok| Rel["4-Stage Release: prepared -> materialized -> ref_updated -> published"]
  Rel -->|digest mismatch| DM["Fail-Closed: OUTPUT_DIGEST_MISMATCH"]
```

### Illustrative Business Scenarios (`examples/`)

**1. Bounded Architecture Debate (`examples/architecture-debate/system.mmd`)** — `parallel_split`, `all_of` join, `loop.max=2`, compiled Semantic IR:
```mermaid
flowchart LR
  start([Start]) -->|START| mod[debate-moderator]
  mod -->|READY| min[debate-minimalist]
  mod -->|READY| ali[debate-alignmentist]
  min -->|READY| judge[debate-judge]
  ali -->|READY| judge
  judge -->|NEEDS_REWORK| mod
  judge -->|READY| sum[debate-summary]
  sum -->|READY| done([End])
```

**2. Work Handoff Review (`examples/work-handoff-review/system.mmd`)** — explicit `context.map` (`direct.content`, `direct.workspaceRefs`), local role packages:
```mermaid
flowchart LR
  start([Start]) -->|START| planner[planner]
  planner -->|READY| impl[implementer]
  impl -->|READY| rev[reviewer]
  rev -->|READY| done([End])
```

**3. Quorum Review Board (`examples/quorum-review-board/system.mmd`)** — `parallel_split`, `quorum_of, min=2 (2-of-3)`, optional quorum selectors (`source(...).content?`), strict handoff JSON Schema contracts:
```mermaid
flowchart LR
  start([Start]) -->|START| disp[review-dispatch]
  disp -->|READY| alpha[reviewer-alpha]
  disp -->|READY| beta[reviewer-beta]
  disp -->|READY| gamma[reviewer-gamma]
  alpha -->|READY| chief["chief-decision (quorum_of, min=2: 2-of-3)"]
  beta -->|READY| chief
  gamma -->|READY| chief
  chief -->|READY| done([End])
```

## 📦 Repository Layout

| Path | Purpose |
| :-- | :-- |
| `src/runtime`, `src/design` | Workspace / Release / EFSM / Join / Context Projection Map runtime |
| `benchmarks/run-live-pilot.mjs` | Live ACP driver for the C-only ten-unit smoke test (five tasks, two open-model endpoints, seed 1) |
| `benchmarks/live-pilot/tasks/*` | Frozen task repos, visible tests, and post-arm hidden evaluation oracles |
| `benchmarks/run-efsm-ablation.mjs` | Zero-LLM deterministic ablation (7 failure traces) |
| `benchmarks/run-protocol-eval.mjs` | Zero-LLM real-Git sandbox protocol benchmark |
| `benchmarks/run-mock-pipeline.mjs` | Zero-LLM end-to-end demo: scripted planner/implementer/reviewer over real Git (approve, reject, stale-head scenarios) |
| `benchmarks/summarize-c-smoke.mjs` | Rebuilds the ten-unit C-only open-model smoke summary |
| `benchmarks/summarize-gate-fault-matrix.mjs` | Rebuilds the deterministic eight-case gate-fault matrix |
| `benchmarks/results/` | C-only smoke summary, mixed-runtime smoke, gate-fault matrix, EFSM/sandbox evidence, and delivery snapshots |
| `examples/` | 3 plain-text illustrative scenarios (`architecture-debate`, `work-handoff-review`, `quorum-review-board`) |
| `tests/` | Runtime unit tests (40 files, 238 cases) |
| `schemas/` | JSON Schema definitions for runtime contracts and configuration |

## ✅ Verification Summary

All deterministic verification suites and benchmark summaries are directly reproducible offline (zero LLM calls):

- **40 runtime unit test files (238/238 cases passing, 0 failed)** exercising the EFSM, Join, Context Projection Map, Git+LFS Workspace, Expected-Head CAS Lock, backend ACP/tool-overlay readiness, and Release Materialization substrate.
- **3/3 business-named illustrative examples** (`architecture-debate`, `work-handoff-review`, `quorum-review-board`) statically compiled and contract-validated via `pnpm run test:examples`.
- **7/7 deterministic EFSM ablation traces** via `pnpm experiment:ablation`.
- **Real-Git protocol sandbox (3 arms)**: `flat-dir`, `naive worktree`, and `full contract`, driven by the real WorkspaceCoordinator; only the full-contract arm satisfies all 5 protocol properties (provenance, conflict fail-closed, stale-head CAS rejection, sticky failure, audit completeness). Run via `pnpm experiment:protocol-sandbox`.
- **Deterministic gate-fault matrix**: eight deterministic EFSM/protocol cases covering digest mismatch, stale head, merge conflict, failed required role, rework budget, crash/resume duplication, `ref_updated` reconciliation, and illegal transition/path escape; all pass.
- **Ten-unit C-only open-model smoke test**: five tasks with DeepSeek-V4-Flash ACP and five with Hy4 flash ACP; nine of ten units published a release that passed post-snapshot tests with complete audit fields and role attribution. One Hy4 unit stopped at a merge conflict before release and was not published. This is a functional smoke test, not a failure-rate estimate or model comparison.
- **Mixed-runtime smoke**: one C unit bound one role to DeepSeek Harness ACP and the other to Hy4 flash via CodeBuddy ACP; it published, passed the post-snapshot tests, recorded 4/4 audit dimensions, and attributed both backends. This is one smoke, not a benchmark.

## 🛠 Step-by-Step Commands

```bash
pnpm run verify:manifest               # cross-platform SHA-256 integrity check (MANIFEST.sha256)
pnpm install --frozen-lockfile
pnpm build
pnpm run test:examples                 # zero LLM calls (compiles & validates all 3 illustrative examples)
pnpm run demo:mock                     # zero LLM calls (scripted 3-role end-to-end Git transaction demo)
pnpm test                              # 40 runtime unit test files (238 cases)
pnpm experiment:ablation               # zero LLM calls (7 deterministic traces)
pnpm experiment:protocol-sandbox       # zero LLM calls (real-Git sandbox protocol overhead)
pnpm experiment:c-smoke                # rebuild the ten-unit C-only smoke summary
pnpm experiment:fault-matrix           # rebuild the eight-case deterministic fault matrix
pnpm experiment:live-dry-run           # validates all 5 frozen tasks + starter hidden oracles
```

Re-running the ten smoke units additionally needs ACP endpoints for `deepseek-v4-flash` and `hy4flash-free` (not bundled). Recorded reports and summaries are provided so the smoke summary and fault matrix can be re-derived without model access. Earlier exploratory studies are not part of this release.

## 🔐 Integrity & Reproducibility

Recorded benchmark logs normalize machine-specific temporary paths (`<TMPDIR>/`) so reports remain portable across operating systems; all content digests hash file contents rather than paths. Verify repository integrity cross-platform with `pnpm run verify:manifest` (or `shasum -a 256 -c MANIFEST.sha256` on POSIX).
