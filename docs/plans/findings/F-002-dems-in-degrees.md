# F-002: Many DEMs are in degrees, but the WSP code assumes metres

| | |
| --- | --- |
| **Status** | Open (not fixed in code) |
| **Found** | 2026-11-19, examining dams 15408 and 5012 |
| **Affects** | ΔWSE and dam height (`Dam_Height_WSP_Ft`) for every dam whose DEM is in latitude/longitude; also the conda-era results |
| **Code** | `backend/screening/wsp.py`, `backend/screening/reach.py`, `backend/build_trimmed_dems.py` |
| **Related** | [FW-001 point selection](../future-work/FW-001-point-selection.md) (proposed fix), [F-003](F-003-kenny-csv-vs-conda-archive.md) |

## Contents

- [What happens](#what-happens)
- [Why the units are wrong](#why-the-units-are-wrong)
- [Effect on the selected points](#effect-on-the-selected-points)
- [Examples](#examples)
- [How widespread it is](#how-widespread-it-is)
- [Proposed fix](#proposed-fix)

## What happens

The water-surface step uses distances in metres: search 50 m upstream for the
pool, 10–500 m downstream for the tailwater, and a slope threshold of
0.02 m/m. When a dam's DEM is in latitude/longitude (EPSG:4269), the code
measures those distances in **degrees** instead, so the windows and slopes are
meaningless.

## Why the units are wrong

- `sample_dem_along_flowlines` (`backend/screening/wsp.py`) projects the
  flowline into the DEM's own coordinate system and takes the cell size from
  the DEM (`pixel_m = abs(src.transform.a)`). Distances along the profile are
  therefore in whatever units the DEM uses.
- The trimmed DEMs keep the coordinate system of the downloaded tiles. In
  watershed 030300 both kinds occur: about 3 m cells in EPSG:4269 (0.0000309°,
  the 1/9 arc-second product) and 1 m cells in UTM zone 17N (EPSG:26917).
- The constants are written for metres: `DEFAULT_SEARCH_M_UP = 50`,
  `DEFAULT_FLAT_THRESHOLD = 0.02` (`reach.py`), and `_MIN_DN_M = 10`,
  `_DEFAULT_SEARCH_M_DN = 500`, `_DEFAULT_TARGET_M_DN = 75` (`wsp.py`).

## Effect on the selected points

A whole river reach spans only a few hundredths of a degree, so for a DEM in
degrees:

| Rule | Intended | What actually happens |
| --- | --- | --- |
| Upstream window | 0–50 m above the dam | 0–50 degrees: the whole upstream profile |
| Flat-pool rule | slope < 0.02 m/m | slopes come out in metres per degree (hundreds to thousands), so the rule is never met and the flattest cell is taken |
| Downstream point, current code (since 2026-07-01) | 10–500 m below the dam, slope closest to the reach slope | window of 10–500 degrees is empty, so it falls back to **the cell beside the dam** |
| Downstream point, June 2026 code | cell nearest 75 m below the dam | cell nearest 75 degrees, i.e. **the last cell of the reach**, kilometres downstream |

The current code therefore gives heights that are far too **small**, and the
June code gave heights far too **large**.

## Examples

Watershed 030300; both DEMs are EPSG:4269 with about 3 m cells.

| Dam | Downstream point, current code | Height, current code | Downstream point, June code | Height, June code (Kenny's CSV) | NID height |
| --- | --- | --- | --- | --- | --- |
| 15408, Low-Head Dam (23942) | 4 m from the dam | 7.67 ft | 3,529 m from the dam | 50.81 ft | not listed |
| 5012, Hadley Millpond Dam | 3 m from the dam | 0.26 ft | 1,925 m from the dam | 40.92 ft | **11 ft** |

Maps of the points for both dams are in
[FW-001](../future-work/FW-001-point-selection.md#examples-dams-15408-and-5012).
Recomputing with the pipeline's own functions reproduces the stored ΔWSE
exactly (current code) and Kenny's ΔWSE within 1 cm (June code, commit
`1c3c5f29`).

## How widespread it is

- Watershed 030300: of the 55 dams with a height in Kenny's CSV, **48 have DEMs
  in degrees** and 7 in metres (uv smoke-test DEMs).
- For the 7 dams checked in the conda archive (`D:\lhd-nwm`), the archive's DEMs
  have the same coordinate systems as the uv DEMs (4 in degrees, 3 in metres),
  so the problem predates the move to uv.
- Not yet counted for the full rebuild. Reading the DEM headers of every
  `huc6_*\DEM\*\dem_*.tif` would give the number without rerunning anything.

## Proposed fix

Measure distances in metres regardless of the DEM: reproject geographic DEMs to
a projected system (for example the local UTM zone) in
`build_trimmed_dems.py`, or compute distances geodesically in `wsp.py`, and stop
with an error if a DEM is still in degrees. Details and related improvements
are in [FW-001](../future-work/FW-001-point-selection.md#ideas-for-improvement).

## Revision history

| Date | Change |
| --- | --- |
| 2026-12-01 | Written from the dam 15408/5012 analysis (2026-11-19) and the 55-dam comparison in F-003. |
