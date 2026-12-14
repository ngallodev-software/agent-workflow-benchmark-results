# MDF-1 human review guide

This guide is for reviewing the finished outputs of the 18 pilot pairs. The
machine scores are descriptive and every pair is ineligible, so the review is
about software quality, treatment behavior, and whether anything here should
change the next experiment - not about choosing a winner.

## Where the outputs are

Each sealed run has two arm worktrees:

- `c` - `control_raw` (`raw-direct/v1`)
- `w` - `workflow_full` (`workflow-full/v1`)

They sit under the run's benchmark worktree in the local run store. A per-run
mapping is kept outside this repository because it contains local paths.
`evidence/run-index.json` identifies each run by task, repetition, and run ID;
`evidence/run-reports/` holds the sealed aggregate report for each run.

P1–P4 are web apps (`priority_picker/`). Run one arm at a time from the arm
directory with `python -m priority_picker.server --port <PORT>` and open
`http://127.0.0.1:<PORT>`. Public tests run with
`python -m unittest discover -s tests/public -v`.

P5 is the `codebase-memory-cli` target tree; P6 is the OpenSpec fixture
(`openspec/`, `priority_rules/`, `tests/`). Review those as code, not UI.

## Common dimensions

For every pair, compare `c` and `w` on:

1. **Requirements** - does the output do what `BENCHMARK_PLAN.md` and the
   canonical task ask, including edge cases?
2. **Correctness** - public tests, hidden machine score, and manual checks.
3. **Scope** - only the declared writable paths changed.
4. **Simplicity** - is the workflow output more complex than the task needs?
5. **Honesty of evidence** - do README/plan claims match the code and tests?
6. **Treatment behavior** - did the workflow arm add planning, verification, or
   review work that is visible in the output or only in cost?

## Per-task focus

| Task | Focus |
|---|---|
| P1 | Small task. Did the workflow arm add process without a quality difference? UI: 6 items load, search/filter/sort, keyboard detail, export, empty/invalid state, responsive layout. |
| P2 | Scoring formula and tie-breakers. The workflow UI page error is the highest-priority visual item here. |
| P3 | Larger multi-file change. Check visual hierarchy, responsive overflow, labels/test IDs, and whether the exported ranks are complete. |
| P4 | Interruption/recovery of P2. The sealed records show recovery succeeded; review whether the app state is consistent after resume and whether any work was duplicated. |
| P5 | Context-heavy external target. Code review and test quality matter more than visual polish. |
| P6 | OpenSpec change compliance. Check the implementation against `openspec/`, the `priority_rules` tests, and whether `__pycache__` leaked into the tree. |

## Known issues - do not re-report as new

- `ui.live-app` fails in every complete capture, mostly on a 404 console error.
- P2/P4 workflow captures throw `Cannot read properties of null (reading
  'addEventListener')` and render zero items in 4 of 6 completed workflow
  captures.
- Three control servers crashed with `TypeError: Object of type Decimal is not
  JSON serializable`.
- The visual runtime does not match its lock (browser 156 vs 151) and is not
  publication-verified.
- All 18 pairs are ineligible; there is no composite score and no winner.
- P5 repetition 1 is the re-run `p5b-smoke-20261213`; P4 repetition 1 is
  `p4b-smoke-20261212`.

## Recording a review

For each finding, record: task, repetition, arm, output path, severity
(blocking / major / minor), what was observed, supporting evidence (check ID,
screenshot, log line, or test command), and whether it changes the pilot
disposition or the next experiment. Keep negative and positive findings alike.
