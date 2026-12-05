# Plan: test three fixes for sample points that land on land

| | |
| --- | --- |
| **Status** | Draft, not yet approved |
| **Started** | 2026-12-05 |
| **Goal** | Find out whether `negative_delta_wse` failures and impossible heights come from flowlines that miss the water, and which of three fixes helps most, changing one thing at a time |
| **Builds on** | [FW-001](future-work/FW-001-point-selection.md) (point selection), [F-002](findings/F-002-dems-in-degrees.md) (DEMs in degrees), [dam-geometry-improvement-plan.md](dam-geometry-improvement-plan.md) phase 2c |
| **Code under test** | `backend/screening/wsp.py` (`sample_dem_along_flowlines`, `pick_upstream_node`, `pick_downstream_node`), `backend/run_wsp_pipeline.py` (`_process_dam`) |

## Contents

- [Why](#why)
- [The three fixes](#the-three-fixes)
- [Rules for all three tests](#rules-for-all-three-tests)
- [Step 1: the test sample](#step-1-the-test-sample)
- [Step 2: baseline and imagery check](#step-2-baseline-and-imagery-check)
- [Test A: NHDPlus HR flowlines](#test-a-nhdplus-hr-flowlines)
- [Test B: snap each sample to the lowest cell across the channel](#test-b-snap-each-sample-to-the-lowest-cell-across-the-channel)
- [Test C: water mask](#test-c-water-mask)
- [Scoring (same for every test)](#scoring-same-for-every-test)
- [Scripts and commands](#scripts-and-commands)
- [After the tests](#after-the-tests)
- [Decisions needed](#decisions-needed)
- [Open questions](#open-questions)
- [Revision history](#revision-history)

## Why

The second full run (`full-rebuild-2`, Paige's computer) marked 2,572 dams
`negative_delta_wse`: the upstream point came out lower than the downstream
point, so the dam gets no height. Another 95 `ok` dams are over 100 ft.

**Idea being tested:** the NHDPlus V2 flowline (mapped at 1:100,000) often sits
tens of metres off the river, especially on bends (dam 15408 in FW-001). The
profile then samples banks and bars instead of the water surface:

| Point that lands on the bank | Effect on ΔWSE | Result |
| --- | --- | --- |
| Downstream point | Downstream elevation too high | ΔWSE ≤ 0 → `negative_delta_wse` |
| Upstream point | Upstream elevation too high | ΔWSE too large → heights far too high |

**Why a finer DEM is not one of the fixes:** in `run.log` of `full-rebuild-2`,
13,611 of the 14,158 dams that reached the WSP step (`ok` or negative) already
use 1 m DEMs, the finest 3DEP product, and 17.8 % of those are still negative
(3 m: 19.4 %, 10 m: 31.4 %; the 3 m and 10 m DEMs are also in degrees, F-002).
On a 1 m DEM a flowline that misses the channel samples the full bank height,
so finer cells can make this problem worse, not better.

**Other causes to keep apart** (the tests should show how big each is):

1. **Dam location error.** The upstream window is only 50 m
   (`DEFAULT_SEARCH_M_UP`). If the dam point is 30–50 m off along the river,
   "upstream" and "downstream" can both fall below the crest.
2. **A real near-zero drop.** Dams drowned out at median flow, or gated
   lock-and-dam structures.
3. **DEMs in degrees (F-002).** Kept out of these tests by using only DEMs in
   metres (see [Step 1](#step-1-the-test-sample)).

## The three fixes

| Test | What changes | What stays the same |
| --- | --- | --- |
| **A. NHDPlus HR flowlines** | The line the profile is sampled along: NHDPlus High Resolution (1:24,000) instead of NHDPlus V2 | Sampling method, pickers, DEM, dam point, COMID-based inputs (flow, slope, crest length, tailwater) |
| **B. Cross-channel snap** | How each profile cell gets its elevation: the lowest DEM cell on a short line across the channel instead of the cell under the flowline | Flowline (V2), pickers, DEM, dam point, COMID-based inputs |
| **C. Water mask** | Which profile cells the pickers may use: cells outside mapped water are dropped | Flowline (V2), cell elevations, pickers, DEM, dam point, COMID-based inputs |

## Rules for all three tests

1. **One change per test.** Each test is scored against the same baseline, never
   against another test. Combinations come later
   ([After the tests](#after-the-tests)).
2. **Frozen inputs.** DEMs, NHDPlus V2 flowline files and dam coordinates are
   read from the first full rebuild on this PC,
   `C:\Users\clmill00\fork-lhd-screening\lhd-staging\full-rebuild\` (regions 01–10:
   185 watersheds, 6,454 `ok` and 1,690 failed dams). That folder is only read,
   never written. Its `dams.csv` is the corrupted file and is not used.
3. **Extra data downloaded once.** HR flowlines (test A) and water polygons
   (test C) are downloaded once, before any scoring, into
   `lhd-staging\flowline-fix-tests\inputs\`, so an outage cannot change a score.
4. **The pipeline's own code.** The test script calls the same functions as
   `_process_dam` (`sample_dem_along_flowlines`, `pick_upstream_node`,
   `pick_downstream_node`, `solve_weir_geom`, and the same flow, slope, crest
   length and tailwater lookups). Only the one changed piece is swapped in.
   Flow, crest length and tailwater have to be computed, not copied from the
   old `wsp_result.json`: for negative dams `_process_dam` returns before
   computing them.
5. **Nothing in the repo or the website changes.** All output goes to
   `lhd-staging\flowline-fix-tests\<variant>\`. The scripts live in
   `lhd-staging\investigations\` (not committed), like the F-003 and F-004 scripts.

## Step 1: the test sample

About 100 dams from `lhd-staging\full-rebuild` (regions 01–10), all with:

- a DEM in metres (projected coordinate system, 1 m cells), read from the DEM
  file itself, so F-002 does not affect the result;
- a flowline file that has the upstream reach (not seed-only), so a missing
  reach does not look like a bad point;
- the dam's COMID in the flowline file.

| Group | Run-1 status | Number | Why |
| --- | --- | --- | --- |
| **N** negative | `negative_delta_wse` | 40, random | The failures the fixes are meant to recover |
| **R** reference | `ok`, NID "Dam Height (Ft)" > 0 | 40, random, plus every dam from Kenny's control set (`paper_stats_per_dam.csv`, matched by `Weir_Length`) that is in regions 01–10 | Measures accuracy; catches fixes that break good dams |
| **T** too tall | `ok`, height > 100 ft | up to 10 | Upstream point on the bank? |
| **Z** zero | `ok`, height 0 ft | 10 | Points on the dam or a flat profile? |

- Draw with a fixed random seed. Save the list as
  `lhd-staging\flowline-fix-tests\sample-v1.csv` (OBJECTID, huc6, group,
  bankfull width, NID Dam Height, Kenny control yes/no).
- Split it once, at random within each group, into a **tuning half** and a
  **check half**. Settings (for example the snap width in test B) are chosen on
  the tuning half. The check half is scored once, at the end.
- Note each dam's bankfull width (`owp_tw_bf`). The USGS lidar specification
  hydro-flattens (flattens the water surface of) rivers about 30 m (100 ft)
  wide and wider, so results are reported for narrower and wider rivers
  separately.
- If the trusted test set from the dam-geometry plan (phase 1) exists by then,
  add its dams that are in regions 01–10.

## Step 2: baseline and imagery check

1. **Baseline run.** Run today's code on the sample through the test script
   (variant `baseline`). Check that it reproduces run 1: every `ok` dam's ΔWSE
   within 1 mm of its `wsp_result.json`, and the same status for every dam. If
   not, fix the script before going on.
2. **Imagery check of the baseline points.** Export the dam point and the U and
   D points of every sample dam to one KML file (like
   `lhd-staging\wsp-points\wsp_points_15408_5012.kml`) and review them in
   Google Earth. For each dam record:

   | Column | Values |
   | --- | --- |
   | `us_on_water`, `ds_on_water` | yes / no / unsure |
   | `flowline_off_channel` | yes / no (does the blue line leave the river?) |
   | `dam_point_ok` | yes / off by about N m / no |
   | `cause` | land point / dam location / real near-zero drop / other |

3. **Go / no-go.** If "land point" explains fewer than about a third of the
   group N dams, the idea is wrong for most failures. Stop, write a finding
   with the causes found, and rethink before running A, B and C.

## Test A: NHDPlus HR flowlines

**Change:** the dam reach and upstream reach geometry handed to
`sample_dem_along_flowlines` come from NHDPlus HR instead of the V2 flowline file.

**How:**

1. For each sample dam, download the HR flowlines within about 1 km of the V2
   dam reach and upstream reach (one file per dam,
   `inputs\hr_flowlines\<OBJECTID>.gpkg`).
2. Build one HR line through the dam point: start from the HR flowline nearest
   the dam point and follow the HR network upstream and downstream (same
   river: stream order or GNIS name).
3. Trim it to the same stretch as the V2 profile: from the point nearest the
   upstream end of the V2 upstream reach to the point nearest the downstream
   end of the V2 dam reach. Then split it at the dam point into "dam reach" and
   "upstream reach" so `sample_dem_along_flowlines` gets the same two inputs.
4. Keep the V2 COMID for everything else (flow, reach slope, crest length,
   tailwater), so only the line moves.

**Extra things to record:**

- `hr_found`: whether an HR line was found;
- distance from the dam point to the V2 line and to the HR line;
- mean distance between the two lines.

**Watch out for:**

- HR and V2 do not share IDs, so step 2 can pick the wrong channel at
  confluences or braids. Those dams get flagged in the imagery check.
- Check first which service still serves HR flowlines. USGS has been moving
  from NHD to the 3D Hydrography Program (3DHP); `pynhd` has clients for both.
  Whichever is used, write the source and download date into `sample-v1.csv`.

## Test B: snap each sample to the lowest cell across the channel

**Change:** inside a copy of `sample_dem_along_flowlines`, each profile cell's
elevation becomes the lowest valid DEM cell on a line through it,
perpendicular to the flowline, ±W metres long. The cell's distance `x_m` along
the flowline does not change.

**How:**

1. Use the flowline direction at each cell (from neighbouring vertices) to
   build the perpendicular line.
2. Sample the DEM along that line at cell spacing and take the minimum. Record
   how far it moved (`snap_offset_m`) and on which side.
3. Try three widths on the tuning half only: **W = 10 m**, **W = 25 m**, and
   **W = half the bankfull width** (`owp_tw_bf / 2`, at least 10 m, at most
   50 m). Keep the best one for the check half.

**Why it can work:** on a hydro-flattened 1 m DEM the river surface is the
lowest, flattest ground nearby, so the minimum across a short line is usually
the water.

**Watch out for:**

- side channels, mill races and tailraces (common at mill dams), or a ditch
  lower than the river. Large `snap_offset_m` values get checked on imagery;
- rivers under about 30 m wide, which are often not hydro-flattened, so the
  water surface is less clear. Report those separately;
- if W is too wide, the line can reach a different river or the tailwater
  beside the dam.

## Test C: water mask

**Change:** profile cells that fall outside mapped water are set to NaN before
`pick_upstream_node` and `pick_downstream_node` run, so the pickers can choose
only water cells.

**How:**

1. For each sample dam, download water polygons within about 1 km into
   `inputs\water_mask\<OBJECTID>.gpkg`, keeping a `source` column on every
   polygon. Which sources to use is described in
   [Choosing the water-polygon source](#choosing-the-water-polygon-source)
   ([decision 1](#decisions-needed)).
2. Rasterise the polygons onto the dam's DEM grid. Before picking, drop profile
   cells whose centre is outside water.
3. Use a new status `no_water_cells` if the upstream or downstream window has no
   water cells left. Don't fall back to land cells: that would undo the test.

**Extra things to record:**

- `mask_coverage`: share of profile cells within 100 m of the dam that are inside a water polygon;
- `mask_source`: which source covered the dam.

**Watch out for:**

- Narrow rivers often have no polygon at all: NHD draws them as lines only and
  OSM coverage varies. Dams with no polygon near the dam are counted as
  "not applicable", not as failures of the fix.
- Unlike A and B, this fix can only remove bad points, not find good ones. If
  the flowline misses the river entirely, the result is `no_water_cells`.
  That is useful: it marks the dam as unreliable instead of giving a wrong
  height.

### Choosing the water-polygon source

The mask only helps if it lines up with the river on the 1 m DEM. A mask that
is offset from the river repeats the problem test C is meant to catch.

| Source | Strengths | Weaknesses |
| --- | --- | --- |
| **OpenStreetMap** (`natural=water`, `waterway=riverbank`) | Usually traced from recent aerial imagery, so it tends to line up well with the river. Free and quick to download per dam. | Coverage varies a lot: big rivers and towns are usually mapped, small rural rivers often are not. |
| **NHD area and waterbody polygons** (NHDArea, NHDWaterbody) | Official and consistent across the U.S. Comes from the same service as the HR flowlines (test A). | Mapped at about 1:24,000, so polygons can be offset by 10 m or more, the same problem being tested. Narrow rivers are drawn only as lines, so they have no polygon. |
| **NAIP water index** (from the near-infrared band) | About 1 m resolution and recent. Shows where water actually is, even on small rivers. | The most work: download the imagery, compute the index, choose a threshold. Shadows, muddy water and plants over the water cause errors. |
| **Flat areas in the DEM** (hydro-flattened water) | Lines up exactly with the DEM, since it comes from the DEM itself. | Only rivers about 30 m wide and wider are flattened. Close to what test B does, so not an independent test. |
| **Satellite water maps** (JRC Global Surface Water, ESA WorldCover) | Cover the whole country. | 10–30 m cells are too coarse for rivers that are often 20–60 m wide. |

**Suggested order:** OpenStreetMap first, because it is the most likely to
line up with the DEM. NHD polygons fill the gaps OpenStreetMap leaves.
NAIP is only a backup, if those two miss too many dams. The DEM-flat and
satellite options are not used.

**Deciding with data:**

1. **Coverage check.** After the sample is built (step 1), count for each
   source how many sample dams have a polygon within 100 m of the dam point.
   This takes minutes and needs no imagery review.
2. **Score each source.** Run test C three ways on the tuning half:
   OpenStreetMap only, NHD only, and both together. Keep the best one for the
   check half. This is still one change (the mask); the source is a setting,
   like the snap width in test B.
3. **NAIP only if needed.** If OpenStreetMap and NHD together cover fewer than
   about half of the sample dams, add the NAIP water index as a fourth setting,
   or report that test C only applies to the rivers that have polygons.

The coverage check also tells us something about test A: if NHD polygons are
offset from the river at many dams, the HR flowlines probably are too.

## Scoring (same for every test)

One table per test, each column compared with the baseline, reported for the
tuning half while choosing settings and for the check half once at the end:

| # | Measure | Groups |
| --- | --- | --- |
| 1 | Share of U and D points on water (imagery check of the points that moved by more than one cell) | all |
| 2 | Negative dams recovered: ΔWSE > 0, and height between 0 and 50 ft | N |
| 3 | Of the recovered dams with an NID Dam Height: share within 2 ft and within 25 % | N |
| 4 | Accuracy against NID "Dam Height (Ft)": median absolute error (ft), share within 2 ft and within 25 %, median ratio, bias | R (Kenny's controls also reported alone) |
| 5 | Regressions: `ok` dams that become negative or fail; height changes over 2 ft; new heights over 100 ft or of 0 ft | R, T, Z |
| 6 | Too-tall and zero dams fixed (height now between 0 and 50 ft and closer to NID) | T, Z |
| 7 | Coverage: dams the fix could be applied to (`hr_found`, `mask_coverage` > 0) | all |
| 8 | Cost: run time and extra downloads per dam | all |

All measures are reported separately for bankfull width under 30 m and 30 m or wider.

**Reference heights:** use only the NID "Dam Height (Ft)" field, which is
the one closest to the weir height P and the one Kenny's controls use. NID
heights are whole feet and measured to the original streambed, so a
difference of up to about 1 ft is within the reference's own error.

**When a fix counts as helping** (proposed, to confirm after the baseline):
on the check half it recovers a clear share of group N (measure 2), keeps or
improves accuracy on group R (measure 4), and causes no more than a couple of
regressions (measure 5).

## Scripts and commands

Four scripts, written in `C:\Users\clmill00\fork-lhd-screening\lhd-staging\investigations\`
(not committed, with comments explaining each step) and listed in that
folder's `README.md`:

| Script | What it does | Writes |
| --- | --- | --- |
| `fixtest_build_sample.py` | Picks the sample (step 1), checks DEM units and flowline reaches, splits tuning/check | `flowline-fix-tests\sample-v1.csv` |
| `fixtest_fetch_inputs.py` | Downloads HR flowlines and water polygons once for the sample dams, and counts water-polygon coverage per source | `flowline-fix-tests\inputs\`, `inputs\water_mask_coverage.csv` |
| `fixtest_run_variant.py` | Reruns the WSP step on the sample with one variant: `baseline`, `hr`, `xs_snap` (with `--snap-width`), `water_mask` (with `--mask-source osm`, `nhd` or `both`) | `flowline-fix-tests\<variant>\results.csv`, `points.kml` |
| `fixtest_score.py` | Builds the scoring tables for one variant against the baseline | `flowline-fix-tests\<variant>\score.csv` |

Caleb runs them. Example, from the repo folder so `uv` uses the locked packages:

```powershell
cd C:\Users\clmill00\fork-lhd-screening\lhd-screening
$env:PYTHONUTF8 = "1"
uv run --frozen python ..\lhd-staging\investigations\fixtest_run_variant.py --variant baseline
```

- `cd ...\lhd-screening` moves into the repo, where `pyproject.toml` and
  `uv.lock` are, so `uv` finds the project environment.
- `$env:PYTHONUTF8 = "1"` lets Python print characters such as `Δ` in
  PowerShell.
- `uv run --frozen python` runs Python in the project environment with the exact
  package versions in `uv.lock`, without changing them.
- `..\lhd-staging\investigations\fixtest_run_variant.py` is the script, one
  folder up from the repo.
- `--variant baseline` picks which version of the profile step to run.

## After the tests

1. Write the results up as a finding (next free F-number), with the scores and
   the imagery-check table as its data CSV.
2. If more than one fix helps, test the best combination (for example A + B) as
   its own step, against the same baseline.
3. Carry the winning fix into the dam-geometry plan, phase 2c (it replaces or
   extends item 5, "sample across the channel"). Make the code change in
   `backend/screening/wsp.py` with comments, and add a quality field saying
   which flowline and sampling method each result used (phase 2a).
4. If the picker changes in phase 2c (items 1–4) land first, rerun the
   baseline and the chosen fix with the new pickers before keeping it.

## Decisions needed

| # | Decision | Options | Suggested |
| --- | --- | --- | --- |
| 1 | Water polygon source for test C | See [Choosing the water-polygon source](#choosing-the-water-polygon-source) | OpenStreetMap first, NHD to fill gaps, NAIP only if coverage is under about half; final choice from the coverage check and tuning-half scores |
| 2 | Size of the sample | about 60, about 100, or about 150 dams | About 100 (imagery review takes about 1–2 minutes per dam) |
| 3 | Who reviews the imagery | Caleb, another team member, or split | Two people on the first 20 dams to check they agree |
| 4 | Pass rule for "helps" | See [Scoring](#scoring-same-for-every-test) | Set numbers after the baseline |

## Open questions

1. Is NHDPlus HR still downloadable through `pynhd`, or does test A need to use
   3DHP?
2. Should dams on DEMs in degrees be added once F-002 is fixed, as a second
   round?
3. Kenny's control dams were matched to our table by crest length
   (`Weir_Length`). Should the 2 that disagree with the NID (dams 63 and 96 in
   his file) and the 1 that could not be matched (dam 58) be left out of
   group R?

## Revision history

| Date | Change |
| --- | --- |
| 2026-12-05 | Draft written. |
| 2026-12-05 | Test C: added the water-polygon source options with their strengths and weaknesses, a suggested order, and a coverage check. |
