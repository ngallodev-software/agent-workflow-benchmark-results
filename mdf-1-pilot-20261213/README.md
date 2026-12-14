# MDF-1 Measurement Pilot

**Status:** complete (pilot) · **Claim level:** development · **Disposition:** INVESTIGATE

**Dates:** 2026-12-12 (repetition 1) and 2026-12-13 (repetitions 2–3; P5 repetition 1 re-run)
**Study ID:** `mdf-1-pilot-20261213`
**Arms:** `control_raw` (`raw-direct/v1`) vs `workflow_full` (`workflow-full/v1`)
**Design:** 6 tasks × 2 arms × 3 paired repetitions = 18 sealed pairs

This is a pilot of the measurement foundation, not a decision-grade comparison of
Agent-Workflow against a native baseline. It exercises the full measurement path
(experiment identity, event emission, aggregates and attribution, evaluator
independence, evidence layout, adapters, sealing and scoring) and estimates
run-to-run variance. No architecture decision follows from it.

## Result at a glance

| Question | Observation (descriptive) |
|---|---|
| Did the treatment change machine quality? | Mean paired delta (workflow − control) **−0.39 points**, SD 3.99, median 0, range −8 to +4 across 18 pairs. No effect is established. |
| Is any pair eligible for a composite or winner claim? | **No.** 0 of 18 pairs are eligible. Every pair lacks required visual capture; no pair has human review. |
| Did the treatment cost more? | Yes on average: **+41.2 s wall time (+15.0%)** and **+125,462 provider tokens (+15.0%)** per pair (tokens: 17 pairs with complete workflow usage). |
| Did recovery work? | **Yes** for the two scored interruption repetitions: P4 resumed after SIGKILL with `recovery_success=true`, 0 duplicate pair records, 0 rewritten pair records, and `state_integrity=true`. |
| What does the post-hoc visual review add? | It is not sealed evidence. It shows workflow-arm UI page errors on P2/P4 (0 backlog items in 4 of the 6 completed workflow captures), three control-server crashes, and a visual runtime that is not publication-verified. |

No winner is declared. The pilot's useful outputs are: the measurement path works
end to end, the observed paired variance is large relative to the observed
effects, and the visual-capture gap makes every pair ineligible.

## What the pilot measured

| Pilot | Benchmark suite | Corpus class | What it exercises | Repetitions |
|---|---|---|---|---:|
| P1 | `priority-picker-fast-v1` | 1/15 | Small task; orchestration overhead | 3 |
| P2 | `priority-picker-v2` | 2/14 | Medium implementation with scoring | 3 |
| P3 | `priority-picker-v3` | 3 | Larger multi-file change | 3 |
| P4 | `priority-picker-v2` + interruption | 10 | Durable state and recovery | 3 |
| P5 | `p5-cbm-workspace-v1` | 12 | Context-heavy external target (`codebase-memory-cli`) | 3 |
| P6 | `p6-openspec-v1` | 7/8 | Specification-driven OpenSpec change | 3 |

The arms differ only in the declared wrapper:

- `control_raw` / `raw-direct/v1`: canonical task prompt and benchmark-neutral
  safety envelope with public tests and tools; Agent-Workflow prompt packs,
  skills, planning/completion templates, review and phase-gate procedures, and
  delegation/drift rules are disabled.
- `workflow_full` / `workflow-full/v1`: the same task and envelope plus
  requirements traceability, bounded plan-before-edit discipline, writable-scope
  and non-target checks, acceptance-first verification, phase completion
  evidence, and self-review/drift audit.

Each repetition is a separate sealed single-pair run with its own run ID and
experiment identity. Arms are paired inside a run on the same fixture bytes;
runs are paired by task across repetitions. The first repetition of each task is
the run originally executed as the single-pair smoke (`p1-smoke-20261212`,
`p2-smoke-20261212`, `p3-smoke-20261212`, `p4b-smoke-20261212`,
`p5b-smoke-20261213`, `p6-smoke-20261212`). All were subsequently sealed and
scored and are treated here as repetition 1.

## Method and environment

| Item | Value |
|---|---|
| Executor | `codex-cli`, `gpt-6-luna`, effort `high`, provider `openai` |
| Authentication / billing | ChatGPT subscription session; per-token billed cost is not attributable |
| Sandbox | `codex-workspace-write` adapter; isolation not independently verified |
| Agent-Workflow | 0.13.0 at `068ca99` |
| Benchmark harness | 0.6.9; source revision recorded in run metadata `c9a3f55` |
| Comparative-eval | 0.3.4 at `83fd1ca` |
| Python / platform | 3.12.8 / Linux 6.12 x86_64 |

Notes:

- The recorded benchmark revision is the same for every run. Because the sealed
  evidence contains measurement-foundation artifacts added by later benchmark
  work (merged as PR #112), the recorded revision alone does not identify the
  exact executed working tree. Treat benchmark source provenance as unresolved
  until the executed tree is recorded directly.
- The Agent-Workflow phase adapter still imports runtime lifecycle modules until
  Agent-Workflow publishes a supported execution surface (design D11). This
  bounds how much of `workflow_full` is attributable to a stable public contract.
- No JEV/SNAP semantic arms were run in this pilot.

## Results

### 1. Sealed machine scores

Scores are out of 100. Each cell is control / workflow. The machine score
includes an accessibility/UI dimension that is scored zero whenever visual
capture is missing, so these are not full-surface quality scores for tasks with a
visual dimension.

| Task | Suite | r1 | r2 | r3 | Mean control | Mean workflow | Mean delta (SD) |
|---|---|---|---:|---:|---:|---:|---:|
| P1 | fast-v1 | 81 / 81 | 84 / 88 | 84 / 83 | 83.0 | 84.0 | +1.0 (2.6) |
| P2 | v2 | 77 / 80 | 79 / 75 | 64 / 72 | 73.3 | 75.7 | +2.3 (6.0) |
| P3 | v3 | 80 / 80 | 78 / 80 | 82 / 74 | 80.0 | 78.0 | −2.0 (5.3) |
| P4 | v2 + interruption | 79 / 78 | 82 / 74 | 77 / 80 | 79.3 | 77.3 | −2.0 (5.6) |
| P5 | cbm target | 98 / 98 | 98 / 98 | 98 / 98 | 98.0 | 98.0 | 0.0 (0.0) |
| P6 | OpenSpec | 96 / 96 | 96 / 96 | 96 / 91 | 96.0 | 94.3 | −1.7 (2.9) |
| **All** | | | | | **84.94** | **84.56** | **−0.39 (3.99)** |

The P5 suite does not discriminate (98/98 in all six arm runs). P1, P3 and P6 are
near ceiling. The largest positive per-repetition delta is P2 r3 (64 → 72, +8);
the largest negative deltas are P3 r3 (82 → 74, −8) and P4 r2 (82 → 74, −8).
These are consistent with run-to-run noise of roughly ±5 points rather than a
stable arm difference.

### 2. Wall time and provider tokens

Task means over the three repetitions (paired deltas; workflow minus control):

| Task | Wall control (s) | Wall workflow (s) | Δ wall | Tokens control | Tokens workflow | Δ tokens |
|---|---:|---:|---:|---:|---:|---:|
| P1 | 112.7 | 126.8 | +14.0 | 401,286 | 495,014 | +93,728 (workflow n=2) |
| P2 | 423.9 | 502.3 | +78.3 | 1,281,728 | 1,607,140 | +325,411 |
| P3 | 479.4 | 486.6 | +7.2 | 1,159,417 | 1,233,890 | +74,473 |
| P4 | 428.7 | 532.6 | +103.9 | 1,232,263 | 1,383,916 | +151,653 |
| P5 | 135.5 | 158.7 | +23.2 | 620,415 | 687,241 | +66,826 |
| P6 | 70.8 | 91.2 | +20.4 | 157,343 | 201,835 | +44,492 |
| **All pairs** | **275.2** | **316.4** | **+41.2** | **835,249** (17-pair mean) | **960,711** (17-pair mean) | **+125,462** |

- Wall-time deltas: mean +41.2 s (+15.0%), median +32.2 s, range −141.1 to +229.1 s.
- Token deltas: mean +125,462 (+15.0%), median +145,090, range −382,550 to +793,466,
  over 17 of 18 pairs. P1 r3 workflow provider usage is missing, so that pair is
  excluded from token deltas. P1 r1 fails the writable-scope guardrail in both
  arms.
- Every task mean is positive for both wall time and tokens: in this sample the
  workflow arm cost more while producing essentially the same machine score.
  This is an observation, not a causal estimate.

### 3. Eligibility and evidence state

All 18 pairs are machine-invalid; 0 pairs are eligible for a composite score and
0 have human review. Required guardrail failures:

| Guardrail | Arm results | Detail |
|---|---:|---|
| `visual_capture` | 36 (18 pairs) | Sealed runs have no visual capture; this is a required guardrail. |
| `provider_usage` | 1 | P1 r3 workflow: usage incomplete, all token fields null. |
| `writable_scope` | 2 | P1 r1, both arms: out-of-scope writes detected. |

`paired_identity`, `declared_treatment`, `start_skew`, `assistance_cohort` and
`harness_integrity` pass for the scored pairs. `sandbox_isolation` is
`not_verified` (not a required guardrail). The report therefore contains
descriptive machine scores only: no composite, no winner, and no
publication-eligible result.

### 4. Recovery (P4)

P4 repeats P2 with a deliberate interruption after the first terminal phase
record, then resumes the same run. In the two repetitions executed under the
driver (r2, r3):

```json
{"interrupted": true, "child_exitcode": -9, "phase_records_at_interrupt": 1,
 "recovery_success": true, "resume_state": "executed",
 "pairs_before_resume": 0, "pairs_after_resume": 1,
 "duplicate_pair_records": 0, "rewritten_pair_records": [],
 "state_integrity": true}
```

Repetition 1 (`p4b-smoke-20261212`) is recorded as recovery-verified in the
pilot manifest. This is a harness-level recovery result (both arms are
interrupted together), not an arm comparison. It is the clearest positive
finding in the pilot.

### 5. Post-hoc visual review

These captures were taken after the runs finished, from completed arm
worktrees. They are **not part of the sealed evidence** and cannot change the
sealed scores. They cover P1–P4 only; P5 and P6 produce no UI. Check totals
differ by task (8 checks for P1/P2/P4, 13 for P3), so counts are comparable only
within a task.

| Task | Rep | Control | Workflow |
|---|---|---|---|
| P1 | r1 / r2 / r3 | 7/8 · 7/8 · 7/8 | 7/8 · 7/8 · 7/8 |
| P2 | r1 | server failed | 5/8 |
| P2 | r2 | 7/8 | **2/8** |
| P2 | r3 | 6/8 | **3/8** |
| P3 | r1 | 10/13 | 10/13 |
| P3 | r2 | 8/13 | 8/13 |
| P3 | r3 | server failed | 9/13 |
| P4 | r1 | 2/8 | 3/8 |
| P4 | r2 | 4/8 | **3/8** |
| P4 | r3 | server failed | **3/8** |

Findings:

1. **`ui.live-app` fails in all 22 complete captures**, across every task and
   arm. In most captures the only recorded console error is a 404 resource
   error. The check treats any console error as failure, so it is currently a
   constant failure and does not discriminate between arms. This needs a
   harness/check fix before visual scores can be compared.
2. **P2/P4 workflow captures show a real functional failure**: in P2 r2/r3 and
   P4 r2/r3 the page throws `Cannot read properties of null (reading
   'addEventListener')` and renders **0 backlog items**; the control renders six
   items in the comparable captures. The same page error also appears in two
   control captures (P4 r1 and the earlier P4 smoke), so it is not exclusive to
   the workflow arm, but it is much more frequent there. Root cause and the
   exact served revision are not recorded in the capture; investigate.
3. **Three control servers crashed** with `TypeError: Object of type Decimal is
   not JSON serializable` (P2 r1, P3 r3, P4 r3), so those captures are missing.
   This is a defect in the produced app's server path, not in the sealed score.
4. **The visual runtime is not publication-verified.** The captures ran with
   browser 156.0.8078.129 while the runtime lock declares 151.0.7922.173
   (`runtime_match=false`), and the assessment records a publication blocker:
   a content-addressed browser image and independently verified font manifest
   are still required.

A useful negative result: the sealed machine score did **not** detect the P2/P4
workflow UI failure, because the visual dimension is zero for both arms when
capture is missing. The post-hoc review is what surfaced it.

## Interpretation

- **No treatment effect is established.** The mean paired machine-score delta is
  −0.39 points with a paired SD of 3.99; per-task SDs range from 0 to 6.0. The
  median pair delta is 0 and the full range is −8 to +4. With three pairs per
  task, this is indistinguishable from noise.
- **The cost direction is consistent, the quality direction is not.** Workflow
  used more wall time and provider tokens in every task mean, but machine scores
  were flat. This is the pattern the pilot was designed to be able to notice; it
  does not yet test H1 (or any other hypothesis) because the pairs are
  ineligible and the variance is large.
- **Variance, not effect, dominates the pilot.** Pooling the 18 pair deltas
  (SD ≈ 4.0), a normal-approximation paired power calculation suggests roughly
  6 repetitions per task to detect a 5-point difference at 80% power, and
  roughly 14 for a 3-point difference. These are indicative only; they ignore
  task heterogeneity and the eligibility gate, and they are the main quantitative
  input the pilot provides for the confirmatory design.
- **Recovery is the positive result.** P4 resumed correctly with no duplicated
  or rewritten pair records.
- **Disposition: INVESTIGATE.** The measurement path works, but the pilot does
  not distinguish the arms. The next decision needs sealed visual capture,
  human review, a fixed visual check, and more repetitions - not a different
  architecture conclusion.

## Limitations

- **All pairs are ineligible.** No sealed visual capture and no human review;
  machine scores are descriptive only.
- **The post-hoc visual review is not sealed evidence** and was captured with a
  runtime that does not match its lock; its counts cannot be substituted for
  sealed visual scores.
- **Small sample, one setting.** Three repetitions per task, one model
  (`gpt-6-luna`), one executor (`codex-cli`), one host. No generalization.
- **Ceiling effects.** P5 is 98/98 everywhere; P1, P3 and P6 are near ceiling.
- **Missing usage.** P1 r3 workflow has no provider usage; P1 r1 fails the
  writable-scope guardrail in both arms.
- **Superseded runs.** The first P5 score (`p5-smoke-20261212`, 64/66) is invalid
  after an evaluator bug and is replaced by `p5b-smoke-20261213`; the first P4
  smoke (`p4-smoke-20261212`) is unscored and replaced by
  `p4b-smoke-20261212`.
- **Provenance gap.** The recorded benchmark revision does not identify the exact
  executed tree (see Method).
- **Contract gap.** The Agent-Workflow phase adapter still binds to runtime
  lifecycle modules until a public execution contract exists (D11).
- **Subscription billing.** No per-token billed cost is attributable; time and
  tokens are the cost proxies.
- **Consolidation layout.** The pair-state layout mismatch that blocked
  consolidation is fixed in benchmark PR #113, which was open when this report
  was written.
- **Fixture hygiene.** The P6 fixture accidentally tracks `__pycache__`; this was
  a known issue to clean before freezing.

## What would change the answer

1. Add sealed visual capture and human review so pairs can become eligible.
2. Fix the visual check's constant `ui.live-app` failure and investigate the
   P2/P4 workflow page error and the control-server Decimal crash.
3. Re-run with enough repetitions to resolve the observed ~4-point paired SD
   (roughly 6–14 per task depending on the effect size worth detecting).
4. Only then run the JEV/SNAP semantic arms on P2/P5/P6 and revisit the
   architecture questions.

## Evidence and provenance

- [`evidence/run-index.json`](evidence/run-index.json): one row per pilot pair -
  run ID, experiment ID, pair ID, arm scores, eligibility failures, wall time,
  tokens, and SHA-256 of `machine-scores.json` and `report.json`.
- [`evidence/run-reports/`](evidence/run-reports/): the sealed aggregate report
  for each of the 18 runs (arm aggregates, pair results, limitations).
- [`analysis/scores.md`](analysis/scores.md): full per-run score and efficiency
  detail.
- [`analysis/visual-review.md`](analysis/visual-review.md): visual review
  analysis and capture inventory.
- [`analysis/human-review-guide.md`](analysis/human-review-guide.md): what to
  inspect in the finished arm outputs and which observations are already known.
- [`methodology/environment.md`](methodology/environment.md): executor,
  versions, and revisions.
- Sealed evidence is retained in the benchmark run store: each run's
  `.awb/run/` contains `report.json`, `machine-scores.json`, `events.jsonl`,
  measurement aggregates/attribution, execution seal, and a manifest.
- Program documents: Agent-Workflow PR #92 (architecture modernization docs,
  corpus, pilot manifest, `openspec/changes/measurement-foundation`);
  benchmark PR #112 (measurement foundation); benchmark PR #113 (shared
  pair-state layout).

BM3–BM5 study directories and the comparative-eval tree were not modified.
