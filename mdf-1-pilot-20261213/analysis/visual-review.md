# MDF-1 post-hoc visual review

**Status:** supplementary, not sealed evidence
**Capture set:** `visual-review-20261213`
**Scope:** P1–P4 (P5 and P6 have no UI)
**Harness:** Playwright 1.60.0, Chromium 156.0.8078.129, viewports 1440×1000,
834×1112, 390×844, locale `en-US`, timezone UTC, reduced motion.

These captures were taken after the pilot runs finished, from the completed arm
worktrees. They were not part of the sealed evidence, were not used by the
machine scorer, and cannot change any sealed machine score. Check totals differ
by task (8 checks for P1/P2/P4, 13 for P3), so raw counts are comparable only
within a task.

## Capture inventory

| Run | Arm | Checks | Items rendered | Page error | Capture |
|---|---|---:|---:|---|---|
| p1-smoke-20261212 | control_raw | 7/8 | 6 | | complete |
| p1-smoke-20261212 | workflow_full | 7/8 | 6 | | complete |
| p1-r02-20261213 | control_raw | 7/8 | 6 | | complete |
| p1-r02-20261213 | workflow_full | 7/8 | 6 | | complete |
| p1-r03-20261213 | control_raw | 7/8 | 6 | | complete |
| p1-r03-20261213 | workflow_full | 7/8 | 6 | | complete |
| p2-smoke-20261212 | control_raw | server failed | – | | server-failed |
| p2-smoke-20261212 | workflow_full | 5/8 | 6 | | complete |
| p2-r02-20261213 | control_raw | 7/8 | 6 | | complete |
| p2-r02-20261213 | workflow_full | 2/8 | 0 | yes | complete |
| p2-r03-20261213 | control_raw | 6/8 | 6 | | complete |
| p2-r03-20261213 | workflow_full | 3/8 | 0 | yes | complete |
| p3-smoke-20261212 | control_raw | 10/13 | 6 | | complete |
| p3-smoke-20261212 | workflow_full | 10/13 | 6 | | complete |
| p3-r02-20261213 | control_raw | 8/13 | 6 | | complete |
| p3-r02-20261213 | workflow_full | 8/13 | 6 | | complete |
| p3-r03-20261213 | control_raw | server failed | – | | server-failed |
| p3-r03-20261213 | workflow_full | 9/13 | 6 | | complete |
| p4-smoke-20261212 | control_raw | 3/8 | 0 | yes | complete |
| p4-smoke-20261212 | workflow_full | 5/8 | 6 | | complete |
| p4b-smoke-20261212 | control_raw | 2/8 | 0 | yes | complete |
| p4b-smoke-20261212 | workflow_full | 3/8 | 6 | | complete |
| p4-r02-20261213 | control_raw | 4/8 | 6 | | complete |
| p4-r02-20261213 | workflow_full | 3/8 | 0 | yes | complete |
| p4-r03-20261213 | control_raw | server failed | – | | server-failed |
| p4-r03-20261213 | workflow_full | 3/8 | 0 | yes | complete |

`p4-smoke-20261212` is an earlier, unscored P4 attempt; `p4b-smoke-20261212` is
the scored repetition 1. `p2-smoke-20261212` is repetition 1 for P2.

## Findings

### 1. `ui.live-app` never passes

All 22 complete captures fail `ui.live-app`, across both arms and every task. In
most captures the only console error is a 404 resource error; the check treats
any console error as a failure. A check that cannot pass is not a useful
discriminator, and it caps the achievable count for every arm. The visual check
should distinguish real page errors from the 404 (or the app should stop
requesting the missing resource).

### 2. P2/P4 workflow captures: page error and zero items

In P2 r2/r3 and P4 r2/r3 the workflow page throws
`Cannot read properties of null (reading 'addEventListener')` and renders
**0 backlog items**, while the control renders six items in the comparable
captures. The same page error also appears in two control captures (P4 r1 and
the earlier P4 smoke), so it is not exclusive to the workflow arm, but it is far
more frequent there: 4 of 6 completed workflow captures on P2/P4 versus 1 of 4
completed control captures (plus two control server crashes).

The capture does not record which served revision produced the page, and the
root cause is not established. The arm source contains top-level listener
registration of the form `$("#"+id).addEventListener(...)`, which would throw
exactly this error if an expected element were absent at script execution time;
that is a lead, not a diagnosis. This is a real functional signal that the sealed
machine score did not see, because the visual dimension is zero for both arms
when capture is missing.

### 3. Control server crashes

Three control captures are missing because the app server crashed with:

```text
TypeError: Object of type Decimal is not JSON serializable
```

at `p2-smoke-20261212/control_raw`, `p3-r03-20261213/control_raw`, and
`p4-r03-20261213/control_raw`. This is a defect in the produced app's server
path (serializing `Decimal` values with the standard JSON encoder), not in the
benchmark harness. It removes the P3 r3 and P4 r3 control visual captures and the
P2 r1 control capture.

### 4. Check quality observations

- `p2-r03-20261213/control_raw` records `ui.download` as failed with
  `filename=priority-ordering.json; rows=6`, while the observation also has
  `ranks_complete=false`. The detail string omits the actual reason for the
  failure, which makes the assessment harder to audit.
- `ui.live-app` failures are dominated by the constant 404, masking the
  distinction between "page loaded with a benign 404" and "page threw".
- The P1 captures are 7/8 in every arm and repetition; the only failure is
  `ui.live-app`. P1's visual evidence therefore currently has no discriminating
  power.

### 5. Runtime is not publication-verified

Every assessment records `runtime_match=false`: the capture used Chromium
156.0.8078.129 while the runtime lock declares 151.0.7922.173. The assessment's
runtime lock also records a publication blocker:

> A content-addressed browser image and independently verified font manifest
> remain required before publication claims.

These captures are development evidence only. They cannot support a publication
claim about visual quality, and they are not a substitute for sealed visual
capture inside the scored runs.
