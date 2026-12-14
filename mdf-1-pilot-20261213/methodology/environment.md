# MDF-1 environment and treatment definition

## Executor

| Field | Value |
|---|---|
| Executor | `codex-cli` |
| Model | `gpt-6-luna` |
| Provider | `openai` |
| Effort | `high` |
| Executor version | runtime-detected (not pinned) |
| Authentication | ChatGPT subscription session |
| Billing | subscription; provider-billed cost not attributable |
| Sandbox adapter | `codex-workspace-write` |
| Sandbox isolation verified | no |
| Network policy | provider CLI policy |

## Tool and source versions

| Component | Version | Revision |
|---|---|---|
| Agent-Workflow | 0.13.0 | `068ca99e765c9ea9f8eb9befd7fabec35ca4f37b` |
| Agent-Workflow benchmark | 0.6.9 | `c9a3f5577e7833ba28c74d7904cce6ad06915f85` recorded in run metadata |
| Comparative-eval | 0.3.4 | `83fd1ca92a82742d43561eb203acd1b3c26b1ae1` |
| TypeSafe SDK | 0.6.0 | installed; no semantic arm in this pilot |
| Python | 3.12.8 | |
| Platform | Linux 6.12.111+deb13-amd64 x86_64, glibc 2.41 | |
| Git | 2.47.3 | |

The benchmark revision recorded by the runs is the same for all runs. The
measurement-foundation work that produced the sealed evidence was merged later
(benchmark PR #112), so the recorded revision does not by itself identify the
executed working tree. Benchmark source provenance is therefore unresolved; the
executed tree should be recorded directly in future runs.

## Treatments

| Arm | Treatment ID | Profile |
|---|---|---|
| `control_raw` | `raw-direct/v1` | `control-raw/v1` |
| `workflow_full` | `workflow-full/v1` | `workflow-full/v1` |

Both arms receive the same canonical task prompt, fixture bytes, tools, and
evaluator. The wrapper is the only declared difference:

- `control_raw` disables Agent-Workflow prompt-pack protocol, skills, planning and
  completion templates, review/phase-gate procedures, and delegation/drift
  rules.
- `workflow_full` enables requirements traceability, bounded plan-before-edit
  discipline, writable-scope and non-target checks, acceptance-first
  verification, phase completion evidence, and self-review/drift audit.

The Agent-Workflow phase adapter imports runtime lifecycle modules until
Agent-Workflow publishes a supported execution/evidence surface (design D11).

## Pilot corpus

Fixture digests are the `materialized_sha256` values recorded in the pilot
manifest in `agent-workflow` (`docs/architecture-modernization/pilot-manifest.json`).

| Pilot | Source | Fixture digest |
|---|---|---|
| P1 | `priority-picker-fast-v1` | `a5e1f196fbe7fc0c09e977544c57a53e6c096ef7db080d507967bdf757437a6f` |
| P2 | `priority-picker-v2` | `659a34f3f1e0aa2b3896a93924ccd206a4d8d308c6029171a4fc39df169a23bd` |
| P3 | `priority-picker-v3` | `3a0f592f2d76f9fa648b287f365d04493583c784f9f9ef0ff201e473af8cbb10` |
| P4 | `priority-picker-v2` + interruption | `659a34f3f1e0aa2b3896a93924ccd206a4d8d308c6029171a4fc39df169a23bd` |
| P5 | `codebase-memory-cli` external target | suite `20a08a48616b7e49d6348cac686a9e6532dcae472a6669e5963c8602d363cdad`; target manifest `codebase-memory-cli-v20260906` (`9ba7651ff922a85f53fafa305433a7cf6f74f625fce93c86988f15442baed147`) |
| P6 | `p6-openspec` authored fixture | `d395d57df3e8ed55a81a00c9f69a765f59e3f3ebfa193aece3fef82dcf3ae813` |

## Run schedule

- 2026-12-12: repetition 1 for P1–P4 and P6 (the original single-pair smokes).
- 2026-12-13: repetition 1 for P5 re-run (`p5b-smoke-20261213`) after an
  evaluator bug invalidated `p5-smoke-20261212`.
- 2026-12-13: repetitions 2 and 3 for all six tasks (`p*-r02`, `p*-r03`).

Each repetition is a separate sealed single-pair run; there is no single run
directory containing all three repetitions.
