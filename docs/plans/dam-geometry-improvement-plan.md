# Plan: improve dam height and width, then rerun

| | |
| --- | --- |
| **Status** | Draft, not yet approved |
| **Started** | 2026-12-01 |
| **Goal** | Get dam heights and crest lengths we can trust, measure that with a fixed set of checked dams, and only then rerun and compare the full pipeline |
| **Builds on** | [F-002](findings/F-002-dems-in-degrees.md), [F-003](findings/F-003-kenny-csv-vs-conda-archive.md), [F-004](findings/F-004-uv-vs-conda-inputs-030300.md), [FW-001](future-work/FW-001-point-selection.md), [FW-002](future-work/FW-002-deferred-fixes-after-parquet.md), [uv-run-2-plan.md](uv-run-2-plan.md) |
| **Replaces for now** | [uv-vs-conda-full-run-validation.md](uv-vs-conda-full-run-validation.md) (paused until phase 4, see [Phase 4](#phase-4-compare-with-the-archive-and-kennys-results)) |

## Contents

- [Why](#why)
- [Overview](#overview)
- [Phase 1: a trusted test set](#phase-1-a-trusted-test-set)
- [Phase 2: fix the method](#phase-2-fix-the-method)
- [Phase 3: reliability fixes and the rerun](#phase-3-reliability-fixes-and-the-rerun)
- [Phase 4: compare with the archive and Kenny's results](#phase-4-compare-with-the-archive-and-kennys-results)
- [Pass criteria (to agree)](#pass-criteria-to-agree)
- [Decisions needed](#decisions-needed)
- [Open questions](#open-questions)
- [Revision history](#revision-history)

## Why

The second full uv run (Paige's computer, 2026-11-20/21, `full-rebuild-2`)
finished cleanly and confirmed the Parquet fix (F-001): `dams.parquet` is
2.2 MB with 41 non-ASCII characters. But the results themselves show that the
method still has known problems:

| What the run shows | Count | Cause |
| --- | --- | --- |
| Heights over 100 ft (not plausible for a low-head dam) | 95 of 11,586 `ok` dams; worst 2,052 ft (dam 4781, NID 32 ft) | Mostly DEMs in degrees ([F-002](findings/F-002-dems-in-degrees.md)): 30 of the 402 `ok` dams on 3 m / 10 m DEMs are over 100 ft |
| Heights of 0.00 ft but status `ok` | 233 | Not yet checked; probably the downstream point beside the dam or a flat profile ([FW-001](future-work/FW-001-point-selection.md)) |
| Crest length from 21 ft to 4,048 ft (median 71 ft) | all `ok` dams | Crest length is the modelled bankfull width of the river, not a width measured at the dam (see [2d](#2d-crest-length-width)) |
| Flow exactly 1.0 m³/s | 2,005 `ok` dams | Default used when the dam's reach has no NWM flow; not recorded as a fallback |
| Seed-only flowlines (only the dam's own reach) | 11,572 dams (74 %), run 1 had 6,214 | NLDI navigation failing for the whole run ([FW-002 1.1](future-work/FW-002-deferred-fixes-after-parquet.md#1-service-failures-during-the-full-rebuild-uv-run-2-fixes-24)) |
| 0 `ok` in 10 California watersheds (180300–180902) | 389 dams (326 were `ok` in run 1) | TNM answered "no tiles" during an outage; cached as permanent `no_dem` |

Comparing full runs now (with the conda archive or with Kenny's CSV) would
mostly measure these problems: two flawed point pickers, outage-dependent
flowlines, and a width that is not measured at the dam. The comparison would
not tell us which number is right. So the order is:

1. decide what "right" looks like for a small set of dams,
2. fix the method and measure each fix on that set,
3. rerun with the reliability fixes,
4. then compare full runs, to explain what changed.

## Overview

```
Phase 1  Trusted test set ──► baseline score of today's code
              │
Phase 2  Method fixes, one at a time, each scored on the test set
         2a quality fields  2b metres not degrees  2c upstream/downstream points
         2d crest length    2e flow and tailwater fallbacks
              │
Phase 3  Reliability fixes (uv-run-2-plan) ──► rerun 030300 + test set ──► full rerun
              │
Phase 4  Compare the new run with D:\lhd-nwm and Kenny's CSV; write findings
```

Phases 1 and 3a (the reliability code in `uv-run-2-plan.md`) do not depend on
each other and can be worked on at the same time.

## Phase 1: a trusted test set

A small, fixed set of dams with heights and crest lengths we believe, so every
change can be scored in minutes instead of rerunning 15,700 dams.

### 1.1 Where reference values can come from

| Source | Dams in the table (all / `ok` in run 2) | Strength | Caution |
| --- | --- | --- | --- |
| Quintana & Hotchkiss (ASDSO 2026) 72-dam cohort | 72 | Already used to validate the width and height methods (`screening/width.py`, `height.py` docstrings) | Need the list and values from Kenny |
| `Weir_Length` column | 278 / 213 | Looks like a measured crest length | Units and source to confirm |
| NID heights (`NID_Height_Ft`, `Hydraulic_Height_Ft`, `Structural_Height_Ft`, `Dam_Height_Ft`) | 3,048 / 1,857 (`NID_Height_Ft`) | Official | NID height is often the whole structure, not the overflow drop; NID-matched dams may be taller than typical LHDs |
| NID `Spillway_Width_Ft`, `Dam_Length_Ft` | 1,496 / 873 and 2,947 / 1,793 | Official | `Dam_Length_Ft` includes embankments, so it overstates crest length |
| Our own imagery review (Google Earth / NAIP, like the dam 15408 and 5012 maps) | any | We choose the dams; checks the dam location too | Width is measurable on imagery; height usually is not |
| Site visits or published reports (for example fatality sites) | a few | Best quality | Rare |

### 1.2 How to pick the dams

Aim for **40–60 dams**, covering the cases that break the method:

| Group | Why | Suggested number |
| --- | --- | --- |
| DEM in metres (1 m UTM) | The common case (about 96 % of dams) | 20–30 |
| DEM in degrees (3 m and 10 m) | F-002 | 10 |
| Seed-only flowline in run 2 | Category D in F-004 | 5–10 (overlaps the groups above) |
| Small, medium and large rivers (by bankfull width or flow) | Width and flow behave differently | spread across all groups |
| Several regions (at least 5 HUC2s) | Different DEM sources and terrain | spread across all groups |
| Known problem dams: 15408, 5012, 3694, 4781, plus a few of the 0 ft and > 100 ft heights | Regression checks | 6–10 |

Split the set once, at random, into a **tuning half** (used while changing the
method) and a **check half** (scored only at the end of phase 2), so the
method is not tuned to the exact dams it is judged on.

### 1.3 What to record

One CSV, `docs/plans/data/test-set-v1.csv`, one row per dam:

| Column | Meaning |
| --- | --- |
| `OBJECTID`, `huc6` | Dam id and watershed |
| `ref_height_ft`, `ref_height_source`, `ref_height_confidence` | Reference height, where it came from, high / medium / low |
| `ref_length_ft`, `ref_length_source`, `ref_length_confidence` | Reference crest length, same |
| `location_ok` | Is the dam point on the dam? (yes / moved / no) |
| `group` | Which group(s) from 1.2 |
| `split` | tuning / check |
| `notes` | Anything odd (bridge, braided channel, two dams close together) |

Once agreed, the file is frozen as v1. Changes make a v2, so scores stay
comparable.

### 1.4 A local copy of the test dams' inputs

Stage the test dams once (flowlines and DEMs) into their own run folder, for
example `lhd-staging\test-set-v1\`, and check by eye that every flowline has
the upstream and downstream reaches (no seed-only files). After that, every
method change can be rerun on the test set without NLDI or TNM, so outages
cannot affect the scores.

### 1.5 Baseline score

Run today's code on the test set and record the score
(see [Pass criteria](#pass-criteria-to-agree)). Every fix in phase 2 is judged
against this baseline. `backend/analyze_wsp_predictions.py` already compares
WSP height and length with NID values and can be adapted to read the test-set
CSV.

## Phase 2: fix the method

One change per step, each scored on the tuning half. Keep a change only if it
improves the score (or makes a fallback visible without hurting it). Each step
is its own commit on the branch, so any step can be undone.

### 2a. Quality fields (do first)

Add to every `wsp_result.json` (and, where useful, to the dam table):

| Field | Meaning |
| --- | --- |
| `dem_crs`, `dem_res` | DEM coordinate system and cell size |
| `flowline_reaches`, `seed_only` | Reaches in the flowline file; whether it was the seed-only fallback |
| `us_flat_found` | Whether the flat-pool rule was met or the flattest cell was taken |
| `ds_fallback` | Whether the downstream point fell back (cell beside the dam, or fixed distance) |
| `q_source`, `yT_source` | `nwm_ep50` / `default_1.0`, `src` / `ahg` / `fallback_10pct` |
| `tw_source` (exists) | Which reach's bankfull width was used |

This changes no heights. It lets the baseline and every later run count how
many results rest on fallbacks, and lets the website flag weak results.

### 2b. Distances in metres, not degrees (F-002)

Two ways to do it:

| Option | How | For | Against |
| --- | --- | --- | --- |
| A. In `wsp.py` (recommended) | Project the flowline and the sampled cell centres to the local UTM zone and measure distances and slopes in metres there | No DEM rebuild or re-download; small change | Cell spacing still differs slightly north–south vs east–west |
| B. In `build_trimmed_dems.py` | Reproject geographic DEMs to UTM when building them | Every later step sees metres | Rebuilds about 600 DEMs; adds a resampling step |

Either way: stop with a clear error if a profile is still in degrees.
Expected effect: the about 400 `ok` dams on 3 m / 10 m DEMs change, most of
the > 100 ft heights go away.

### 2c. Upstream and downstream points (FW-001)

From [FW-001 Ideas for improvement](future-work/FW-001-point-selection.md#ideas-for-improvement),
in this order (smallest first):

1. **No silent fallback beside the dam.** If the downstream window has no
   cells, mark the dam `no_downstream_point` instead of using the cell next to
   the crest.
2. **Smooth the profile** (moving median over a few cells) before computing
   slopes; use the median elevation of a short stretch, not one cell.
3. **Skip the drawdown and the jump:** search for the pool beyond a minimum
   distance upstream, and for the tailwater beyond the hydraulic jump (a
   multiple of the expected height or the channel width).
4. **Snap the dam to the flowline** and record the snap distance; flag dams
   far from the line.
5. **Sample across the channel** (lowest cell of a short cross-section) where
   the flowline does not follow the channel (dam 15408).

Re-check dams 15408 and 5012 on imagery after each step with the point-export
script (add it to the repo as `scripts/export_wsp_points.py`, FW-001 next
step 3).

### 2d. Crest length (width)

**How it works now** (`run_wsp_pipeline.py`, `_process_dam`): crest length is
`owp_tw_bf`, the modelled bankfull top width of the upstream reach (or the
dam's reach) from the Lynker RiverML parquet. It is a regional estimate for the
whole reach, not a width measured at the dam. The weir equation uses it to get
the head H, so it also moves the height and the danger range.

**Steps:**

1. Write a finding (next free F-number) with the evidence: crest lengths
   against `Weir_Length` and NID `Spillway_Width_Ft` on the test set, and the
   spread of crest lengths in run 2 (21–4,048 ft).
2. Try a width measured from the DEM at the pool: the wetted cross-section
   width at the upstream point (the "Method 2" flat-zone width in
   `screening/width.py`, reported in the Quintana & Hotchkiss cohort as a
   median ratio of 1.02). It was written for ARC outputs, so it needs porting
   to the WSP profile.
3. Decide the order of sources, for example: measured reference
   (`Weir_Length`) → DEM-measured width → bankfull width, and record which was
   used (`tw_source`).
4. Add plausibility limits (for example flag a width more than a few times
   the bankfull width) instead of accepting any value.

### 2e. Flow and tailwater fallbacks

- **Flow:** 2,005 `ok` dams have Q of exactly 1.0 m³/s, the default when the
  reach has no NWM flow (`_ep50` returns nothing). Decide whether these dams
  should get a height at all, or be marked `no_flow`.
- **Tailwater depth:** if neither the rating curve nor the AHG coefficients
  give y<sub>T</sub>, the code uses 10 % of ΔWSE (at least 0.1 m). Count how
  often this happens (2a) and decide the same way.

### 2f. Score the check half

When the steps above are done, score the check half once. If it is much worse
than the tuning half, the changes were tuned too closely to those dams.

## Phase 3: reliability fixes and the rerun

### 3a. Reliability code (can start alongside phase 1)

The fixes already designed in [uv-run-2-plan.md](uv-run-2-plan.md) sections
4–7: NLDI navigation with retries (an empty answer is a failure, not
"seed-only"), TNM retries and no permanent `no_dem` from an outage, loud
`PIPELINE ERROR:` messages, and the small corrections. Add one more: treat a
whole watershed returning "no tiles" for every dam as an outage, not as real
"no data" (the California case in run 2).

### 3b. Rerun in stages

1. **030300 and the test set.** Check the quality fields: no seed-only
   flowlines, no degree-based profiles, fallbacks counted.
2. **Full run.** Because the method changes every height, every
   `wsp_result.json` must be recomputed (`_process_dam` reuses an existing
   result file, so the old ones have to be cleared, for example with
   `backend/reset_wsp_cache.py`). Downloads can be reused only for dams whose
   flowline is complete and whose DEM came from a successful TNM answer;
   seed-only and outage dams are re-staged (uv-run-2-plan section 8).
3. **Checks after the run:** seed-only rate, `no_dem` by watershed (no
   watershed with 0 `ok` that had results before), counts of each fallback,
   heights over 50 ft and 0 ft listed for review.

## Phase 4: compare with the archive and Kenny's results

With a method we trust, the earlier comparisons become useful for explaining
changes rather than judging correctness:

| Comparison | Question it answers |
| --- | --- |
| New run vs `D:\lhd-nwm` (inputs: DEM grid, flowline reaches) | Did uv and the reliability fixes change the inputs? (F-004 at full scale) |
| New run vs `D:\lhd-nwm` and Kenny's CSV (heights, widths) | How much did the published numbers change, and for which dams? Needed to explain changes on the website |
| New run vs the test set | Final score |

The archive results can be collected into one CSV with a small read-only
script run on the computer that has `D:` (or with the archive part of
`lhd-staging\full-rebuild-analysis\summarize_full_rebuild.py`). The
paused [uv-vs-conda-full-run-validation.md](uv-vs-conda-full-run-validation.md)
should then be revised to compare inputs only, since the heights are expected
to differ.

## Pass criteria (to agree)

Proposed, for Caleb to confirm or change. Scored on the test set:

1. **Height:** better than the baseline on median ratio (computed / reference)
   and on the share within 2 ft and within 25 %; no dam in the test set over
   50 ft unless its reference says so.
2. **Width:** median ratio to the reference crest length between 0.8 and 1.25.
3. **No silent fallbacks:** every result says which flow, tailwater, width and
   point rules it used.
4. **No degree-based profiles** anywhere in the full run.
5. **Full run:** seed-only flowlines and outage `no_dem` dams close to zero.

Fixed numbers for 1 and 2 are easier to set after the baseline score.

## Decisions needed

| # | Decision | Options | Suggested |
| --- | --- | --- | --- |
| 1 | Where to fix the units (2b) | `wsp.py` or DEM rebuild | `wsp.py` (option A) |
| 2 | What a dam with no reliable downstream point, flow or width gets | A height with a flag, or no height | No height, with a clear status |
| 3 | Which reference wins when sources disagree (1.1) | | Site/report → cohort → `Weir_Length` → NID |
| 4 | Which website values to show until the rerun | Current table, Kenny's values, or none for flagged dams | To discuss with the team |

## Open questions

1. Can Kenny share the 72-dam cohort (dam ids, measured heights and widths)?
2. What is `Weir_Length` (units, who measured it, how)?
3. Who on the team can review dams on imagery for the test set, and how many?
4. Which width problems have already been noticed (too wide, too narrow, wrong
   place)? Those dams should go in the test set.
5. Should the run happen on Paige's computer again or on this PC (where
   `D:\lhd-nwm` is)?

## Revision history

| Date | Change |
| --- | --- |
| 2026-12-01 | Draft written after reviewing `full-rebuild-2` (Paige's computer). |
