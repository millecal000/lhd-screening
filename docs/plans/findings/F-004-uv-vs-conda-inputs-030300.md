# F-004: uv and conda inputs differ slightly; the large result changes come from flowlines

| | |
| --- | --- |
| **Status** | Explained for watershed 030300; not yet checked on the full run |
| **Found** | 2026-12-01, comparing the uv smoke test of 030300 with the conda archive |
| **Affects** | Whether uv results can replace the conda-era results (DEMs, flowlines, ΔWSE, height) |
| **Data** | [data/F-004-uv-vs-conda-inputs-030300.csv](data/F-004-uv-vs-conda-inputs-030300.csv) (55 dams) |
| **Related** | [F-002 DEMs in degrees](F-002-dems-in-degrees.md), [F-003 Kenny's CSV vs the archive](F-003-kenny-csv-vs-conda-archive.md), [FW-001 point selection](../future-work/FW-001-point-selection.md), [uv vs conda full-run validation](../uv-vs-conda-full-run-validation.md) |

## Contents

- [The question](#the-question)
- [What was compared](#what-was-compared)
- [Result](#result)
- [Cause](#cause)
- [What this does not show](#what-this-does-not-show)
- [Next steps](#next-steps)

## The question

Did switching from conda to uv (which also changed how DEMs are built:
rasterio instead of `gdal.Warp`) or compressing the DEMs change the results
much? [F-003](F-003-kenny-csv-vs-conda-archive.md) showed that Kenny's CSV
differs from the conda archive because the code changed. This finding holds
the code fixed and looks only at the inputs.

## What was compared

The 55 dams of watershed 030300 that have a height in Kenny's CSV:

| | uv run | conda archive |
| --- | --- | --- |
| Folder | `C:\Users\clmill00\fork-lhd-screening\lhd-staging\parquet-smoke\huc6_030300` | `D:\lhd-nwm\huc6_030300` (copied to `C:\Users\clmill00\fork-lhd-screening\huc6_030300`) |
| Built | November 2026, uv, rasterio DEM mosaic | June–July 2026, conda, `gdal.Warp` |
| Code that picked the points | Branch `fix/uv-dem-mosaic` | Same picker (2026-07-01, `562834df`) |

For each dam: the DEM files (CRS, grid, type, compression, elevations cell by
cell where the grids match), the flowline files (segments, reaches, distance
between lines), and the results (`wsp_result.json`: status, ΔWSE, height).

The data file was produced by a local analysis script kept outside the repo,
`C:\Users\clmill00\fork-lhd-screening\lhd-staging\investigations\f004_uv_vs_conda_inputs.py`.

## Result

**DEM format:** all 55 DEMs are float32 with zstd compression in both runs,
and the CRS is the same in both (48 in EPSG:4269, 7 in EPSG:26917).
zstd is lossless, so compression does not change elevations.

**Inputs and their effect on ΔWSE** (today's code; change in ΔWSE between
the two runs):

| Category | How the inputs differ | Dams | Median change | Largest change |
| --- | --- | --- | --- | --- |
| A | Same DEM grid; elevations differ by up to 4 cm (median 3 mm) | 36 | 0.000 m | 0.18 m (dam 17567) |
| B | Same DEM grid; elevations differ by 9–65 cm across almost the whole DEM | 6 | 0.008 m | 0.19 m (dam 6325) |
| C | DEM grid shifted by a fraction of a cell (pixel size e.g. 0.999861 vs 0.999863 m); same flowline | 5 | 0.002 m | **2.04 m (dam 3694)** |
| D | Archive flowline has one reach; uv has 2–11 (7 of 8 include the upstream reach). DEM extent differs to match | 8 | 1.87 m | 3.26 m (dam 5448) |

**Overall,** for the 47 dams `ok` in both runs:

| | within 1 cm / 0.01 ft | within 10 cm / 0.1 ft | within 1 ft |
| --- | --- | --- | --- |
| ΔWSE | 37 | 38 | 42 |
| Height | 36 | 38 | 42 |

The five dams that change by more than 1 ft:

| Dam | Category | Height, archive | Height, uv |
| --- | --- | --- | --- |
| 3601 | D | 15.98 ft | 9.83 ft |
| 5009 | D | 0.82 ft | 9.92 ft |
| 5448 | D | 15.98 ft | 5.29 ft |
| 5472 | D | 14.88 ft | 18.74 ft |
| 3694 | C | 23.24 ft | 16.53 ft |

Three dams changed status: 3602 and 3616 (category D) go from
`negative_delta_wse` to `ok` under uv; 3614 (category B, elevations up to
0.65 m different) goes from `ok` to `negative_delta_wse`.

## Cause

- **Category A (millimetres):** the two DEM builds (rasterio mosaic vs
  `gdal.Warp`) resample the same source tiles slightly differently. Today's
  picker is almost unaffected.
- **Category B (decimetres across the whole DEM):** probably different source
  tiles or a different tile order where tiles overlap. Not confirmed. Only
  dam 3614's status is affected.
- **Category C (dam 3694):** the grid moved by a fraction of a cell, and
  today's downstream picker (best match to the NHD reach slope) chose a
  different point. This is a sensitivity of the picker
  ([FW-001](../future-work/FW-001-point-selection.md)), not bad data, but it is
  a change caused by the new DEM build.
- **Category D (flowlines):** the archive's flowline file holds only the dam's
  own reach, so the DEM was cut to that smaller area and the profile has no
  upstream reach. The most likely reason is the fallback when NLDI navigation
  fails (the seed-only flowlines listed in `CLAUDE.md`), but this is not
  confirmed for the archive run. The uv inputs are the more complete ones here.

The same input differences move the June 18 code much more (category A up to
0.98 m), because it took the lowest cell along the whole reach. That is why
Kenny's values cannot all be reproduced exactly (see
[F-003](F-003-kenny-csv-vs-conda-archive.md#not-yet-explained)).

## What this does not show

- It covers one watershed. 48 of its 55 DEMs are in degrees
  ([F-002](F-002-dems-in-degrees.md)), which may not be typical.
- The full uv run on the second computer may have its own flowline or DEM
  fallbacks (NLDI outages, TNM errors) that this smoke test did not hit.

## Next steps

1. Repeat the comparison on the full run against `D:\lhd-nwm`:
   [uv-vs-conda-full-run-validation.md](../uv-vs-conda-full-run-validation.md).

## Revision history

| Date | Change |
| --- | --- |
| 2026-12-01 | Written. |
