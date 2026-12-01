# Plan: check the full uv run against the conda archive

| | |
| --- | --- |
| **Status** | Draft, not yet approved |
| **Started** | 2026-12-01 |
| **Goal** | Show that the uv/Parquet pipeline gives the same results as conda wherever the inputs are the same, and explain every dam where it does not |
| **Builds on** | [F-001](findings/F-001-latin1-utf8-csv-blowup.md) (encoding fix to confirm), [F-003](findings/F-003-kenny-csv-vs-conda-archive.md), [F-004](findings/F-004-uv-vs-conda-inputs-030300.md) (the same check for one watershed) |

## Contents

- [Why](#why)
- [What is compared](#what-is-compared)
- [Steps](#steps)
- [Pass criteria (to agree)](#pass-criteria-to-agree)
- [Open questions](#open-questions)
- [Revision history](#revision-history)

## Why

[F-004](findings/F-004-uv-vs-conda-inputs-030300.md) shows that, in
watershed 030300, uv reproduces conda's ΔWSE within 1 cm for 37 of 47 dams.
The large changes come from different flowline files and one DEM-grid
shift. That is one watershed of 55 dams, mostly with DEMs in degrees. The full
run covers about 15,700 dams and is the real test before uv results replace the
conda-era results.

## What is compared

| | Full uv run | Conda archive |
| --- | --- | --- |
| Where | Second computer: `$HOME\lhd-staging\full-rebuild-2` | External drive: `D:\lhd-nwm` |
| Layout | `huc<level>_<KEY>\WSP_RESULTS\<dam>\wsp_result.json`, plus `DEM\` and `STRM\` | Same |
| Dam table | `full-rebuild-2\dams.parquet` | none (results only) |

Dams are matched by dam id, not by watershed folder, in case the two runs
grouped dams differently.

Fields compared per dam: `status`, `Q_cms`, `crest_length_m`, `y_T_m`,
`delta_wse_m`, `P_height_m`, `comid`, `upstream_comid`.

## Steps

1. **Confirm the run itself (F-001).** Review the errors from the full run.
   Check that the table is about 2 MB with 41 non-ASCII characters, and that
   there is one `wsp_result.json` per processed dam. Count dams per status.
2. **Get both result sets on one computer.** The results-only comparison
   needs just the `wsp_result.json` files (small). Either copy
   `full-rebuild-2\*\WSP_RESULTS` to the PC, or plug `D:` into the second
   computer. Caleb runs any copy; commands to be written when this step starts.
3. **Compare the results** with a local analysis script (kept outside the repo
   in `C:\Users\clmill00\fork-lhd-screening\lhd-staging\investigations\`, like
   the F-003 and F-004 scripts). Output: one row per dam with both runs' fields
   and the differences, plus summary counts.
4. **Explain the differences.** For dams whose height changes by more than
   1 ft, or whose status changes, compare the inputs as in F-004 (DEM grid and
   elevations, flowline reaches). This needs those dams' `DEM\` and `STRM\`
   folders from both runs. Sort them into the F-004 categories (A–D), plus any
   new ones (for example `no_dem` or a coarser DEM after TNM errors, or
   seed-only flowlines in the uv run).
5. **Write up** the result as a new finding (F-005) and decide whether the uv
   results can replace the conda-era results.

## Pass criteria (to agree)

Proposed, for Caleb to confirm or change:

1. One `wsp_result.json` per processed dam; dam table size and special
   characters as expected (F-001 confirmed).
2. For dams `ok` in both runs: Q, crest length, y_T and COMIDs identical.
3. Every dam whose height differs by more than 1 ft, or whose status changes,
   has a known input cause (a category from F-004 or a listed new one).
4. No category of unexplained differences remains.

For reference, 030300 had 42 of 47 dams within 1 ft. Whether a fixed
percentage should be a criterion is an open question.

## Open questions

1. Which computer runs the comparison (where are `D:` and the full run
   together)?
2. Is a fixed share of dams within 1 ft a requirement, or is "every difference
   explained" enough?
3. Should dams where the archive had a single-reach flowline (category D) count
   as improvements rather than differences?

## Revision history

| Date | Change |
| --- | --- |
| 2026-12-01 | Draft written. |
