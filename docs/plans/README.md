# Plans, findings and future work

This folder tracks what we have learned about the pipeline and what we plan to
do about it. Each document lives in the folder that matches its stage:

```
docs/plans/
  README.md            this file: how it works + the active plans
  <active plans>.md    plans being worked on now
  findings/            what we found (problems, explanations, evidence)
  future-work/         ideas and fixes for later (the backlog)
  completed-plans/     plans that are finished
```

## Contents

- [How documents move](#how-documents-move)
- [Naming](#naming)
- [Moving a document](#moving-a-document)
- [Active plans](#active-plans)
- [Indexes](#indexes)

## How documents move

```
finding (findings/)  ──►  idea for later (future-work/)  ──►  active plan (docs/plans/)  ──►  finished (completed-plans/)
```

1. **Finding:** something we discovered, with the evidence. A finding can lead
   to one or more future-work items.
2. **Future work:** an idea or fix we want to do later.
3. **Active plan:** when work starts on a future-work item, move it up into
   `docs/plans/` and set its status to "In progress".
4. **Completed plan:** when it is done, move it to `completed-plans/` and add a
   short "Completed plan" note at the top saying what was done (commit, date).

Findings stay in `findings/`; update their status (for example "Open" →
"Fixed") and link to the plan that fixed them.

## Naming

| Kind | File name | Example |
| --- | --- | --- |
| Finding | `F-###-short-name.md` | `F-002-dems-in-degrees.md` |
| Future work | `FW-###-short-name.md` | `FW-001-point-selection.md` |
| Active or completed plan | keeps its future-work name if it came from one; otherwise a short descriptive name | `uv-run-2-plan.md` |

- Numbers are never reused, so "F-002" or "FW-001" always means the same
  document, wherever it is.
- Images go in an `images/` folder next to the document; data files in `data/`.
- Every document starts with a small table (status, dates, related documents),
  then a Contents list.

## Moving a document

Use `git mv` so the file's history follows it, then fix links and indexes.
For example, starting work on FW-001:

```powershell
cd C:\Users\clmill00\fork-lhd-screening\lhd-screening
git mv docs\plans\future-work\FW-001-point-selection.md docs\plans\FW-001-point-selection.md
git mv docs\plans\future-work\images\dam_15408_wsp_points.jpg docs\plans\images\dam_15408_wsp_points.jpg
git mv docs\plans\future-work\images\dam_5012_wsp_points.jpg docs\plans\images\dam_5012_wsp_points.jpg
```

Then:

- update relative links in the moved file (`../findings/...` becomes
  `findings/...`) and in documents that link to it;
- remove its row from the old folder's `README.md` and add it to the new one
  (for an active plan, the [Active plans](#active-plans) table below);
- add a line to its revision history.

## Active plans

| Plan | Status | Started | Notes |
| --- | --- | --- | --- |
| [uv-run-2-plan.md](uv-run-2-plan.md) | Draft 4, not yet approved | November 2026 | Retries for NLDI/TNM failures and a reset of the 5,806 affected dams. Its section 3 (a UTF-8 CSV helper) is superseded by the Parquet switch. |
| [dam-geometry-improvement-plan.md](dam-geometry-improvement-plan.md) | Draft, not yet approved | 2026-12-01 | Trusted test set, then fixes to point selection, units, crest length and fallbacks, then the rerun; covers [FW-001](future-work/FW-001-point-selection.md). |
| [uv-vs-conda-full-run-validation.md](uv-vs-conda-full-run-validation.md) | Paused until phase 4 of the dam-geometry plan | 2026-12-01 | Compare the full uv run with `D:\lhd-nwm` and explain every difference; follows [F-004](findings/F-004-uv-vs-conda-inputs-030300.md). |
| [lhd-dem-storage-plan.md](lhd-dem-storage-plan.md) | Not yet sorted | | To be filed by Caleb. |

## Indexes

- [Findings](findings/README.md)
- [Future work](future-work/README.md)
- [Completed plans](completed-plans/README.md)
