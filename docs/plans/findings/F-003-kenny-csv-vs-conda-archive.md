# F-003: Kenny's CSV and the conda archive give different dam heights

| | |
| --- | --- |
| **Status** | Partially explained (48 of 55 dams reproduced) |
| **Found** | 2026-11-19 to 2026-12-01, comparing results in watershed 030300 |
| **Affects** | Which conda-era data to use as the baseline when checking the uv results |
| **Data** | [data/F-003-june-picker-vs-kenny-030300.csv](data/F-003-june-picker-vs-kenny-030300.csv) (55 dams) |
| **Related** | [F-002 DEMs in degrees](F-002-dems-in-degrees.md), [F-004 uv vs conda inputs](F-004-uv-vs-conda-inputs-030300.md), [FW-001 point selection](../future-work/FW-001-point-selection.md) |

## Contents

- [The question](#the-question)
- [The two sources](#the-two-sources)
- [What differs](#what-differs)
- [Explanation: Kenny's batches used the June 18 picker code](#explanation-kennys-batches-used-the-june-18-picker-code)
- [Not yet explained](#not-yet-explained)
- [Conclusions](#conclusions)
- [Next steps](#next-steps)

## The question

Two conda-era sets of dam heights exist, and they disagree. Were the
differences caused by different NWM data at the two run times, or by something
else? And which set should the uv results be compared with?

## The two sources

| | `data\full_lhd_website.archivedkenney.csv` | `D:\lhd-nwm` (conda archive) |
| --- | --- | --- |
| What it is | Saved copy of the website's dam table | Run folder with one `wsp_result.json` per dam |
| Produced | June 2026, in small batches with conda/micromamba (Kenny) | Results dated 2026-07-01; flowlines staged 2026-06-19 and 06-26 |
| Fields per dam | Height, length, `WSP_Q_cms`, `WSP_delta_wse_m`, `WSP_upstream_comid`, danger range | Status, height, ΔWSE, flow, crest length, tailwater depth, head, upstream/downstream distances |

## What differs

Watershed 030300: 55 dams have a height in Kenny's CSV; 48 of them are `ok`
in the archive.

| Input | Kenny's CSV vs the archive (48 dams) |
| --- | --- |
| NWM flow Q | identical for all 48 |
| Crest length | identical for all 48 |
| Upstream reach (COMID) | identical for all 48 |
| ΔWSE (water-surface drop from the DEM) | same for only 2; median difference 1.66 m, largest 13.15 m |
| Height | same for only 2 |

Another 7 dams have a height in Kenny's CSV but are `negative_delta_wse` (no
height) in the archive: 3602, 3616, 5034, 5469, 8549, 15021, 17879.

**NWM data is ruled out:** the flow is identical, and ΔWSE does not use NWM
data at all. The heights differ because ΔWSE differs. Up to 0.35 m of some
height differences is not explained by ΔWSE (not yet checked; see
[Not yet explained](#not-yet-explained)).

## Explanation: Kenny's batches used the June 18 picker code

The downstream-point code in `backend/screening/wsp.py` changed several times:

| Date (MDT) | Commit | Downstream point |
| --- | --- | --- |
| 2026-06-18 15:35 | `43d3a073` | WSP pipeline added (replacing ARC) |
| 2026-06-18 16:25 | `e3cd33b5` | Orientation flip, tw_bf fallback, gradient dedup |
| 2026-06-18 17:12 | `1d310d2a` | **Lowest cell between 10 and 500 m below the dam** (also fixes the y_T calculation) |
| 2026-06-18 17:45 | `1c3c5f29` | **Cell nearest 75 m below the dam** |
| 2026-07-01 | `562834df` | Cell whose slope best matches the NHD reach slope (the code used by the archive and by uv today) |

Each June 18 version's `screening/wsp.py` was run on two sets of inputs for the
55 dams: today's uv inputs (`lhd-staging\parquet-smoke\huc6_030300`) and the
archive's own inputs (`D:\lhd-nwm\huc6_030300`, copied to
`C:\Users\clmill00\fork-lhd-screening\huc6_030300`). Number of dams whose
ΔWSE matches Kenny's CSV:

| Code | Inputs | within 1 cm | within 10 cm | within 0.5 m |
| --- | --- | --- | --- | --- |
| `43d3a073`, `e3cd33b5` | uv | 3 | 7 | 17 |
| `43d3a073`, `e3cd33b5` | archive | 1 | 5 | 19 |
| `1d310d2a` | uv | **39** | 39 | 45 |
| `1d310d2a` | archive | 20 | 31 | 43 |
| `1c3c5f29` | uv | 19 | 24 | 31 |
| `1c3c5f29` | archive | 16 | 26 | 33 |
| **`1d310d2a` or `1c3c5f29`, either inputs** | | **48** | | |

Of the 48 matched dams, 24 match only `1d310d2a`, 7 match only `1c3c5f29`
(3616, 3640, 3695, 5012, 5034, 5469, 6325) and 17 match both. So Kenny's
batches most likely ran with `1d310d2a` and, for some dams, `1c3c5f29`, the
two versions committed 33 minutes apart on June 18.

Why these versions give larger drops than today's code: most of these DEMs are
in degrees (48 of 55; see [F-002](F-002-dems-in-degrees.md)), so the "500 m"
and "75 m" distances in the June code covered the whole reach, and the
downstream point landed kilometres below the dam. Today's code instead falls
back to the cell beside the dam. Examples:

| Dam | Kenny's CSV | `1d310d2a` | `1c3c5f29` | Archive (today's code) |
| --- | --- | --- | --- | --- |
| 15408 | 15.058 m | 15.058 m | 15.058 m | 1.908 m |
| 10217 | 8.356 m | 8.356 m | 6.181 m | 4.753 m |
| 5012 | 12.380 m | 13.116 m | 12.377 m | 0.019 m |

## Not yet explained

Seven dams are not reproduced within 1 cm by any version and input set:

| Dam | DEM CRS | Kenny's ΔWSE | Closest result | Gap |
| --- | --- | --- | --- | --- |
| 3601 | EPSG:26917 | 2.658 m | `1c3c5f29`, uv inputs | 0.08 m |
| 3602 | EPSG:4269 | 5.441 m | `1c3c5f29`, archive inputs | 0.05 m |
| 5472 | EPSG:4269 | 5.441 m | `1c3c5f29`, archive inputs | 0.05 m |
| 5009 | EPSG:4269 | 1.883 m | `1c3c5f29`, archive inputs | 0.14 m |
| 3694 | EPSG:26917 | 5.323 m | `1c3c5f29`, uv inputs | 0.19 m |
| 5448 | EPSG:26917 | 2.644 m | `1d310d2a`, archive inputs | 0.36 m |
| 3614 | EPSG:4269 | 6.094 m | `1d310d2a`, archive inputs | 1.34 m |

For six of them the closest match is within 0.4 m, so Kenny's DEM or
flowline for those dams was probably slightly different from both input sets.
Dam 3614 is still 1.34 m off.

Also still open:

- **Height beyond ΔWSE:** up to 0.35 m of some height differences between
  Kenny's CSV and the archive is not explained by ΔWSE. Both June versions
  above already include the y_T fix, so the earlier idea (batches run before
  `1d310d2a`) does not fit. Not yet checked.
- **Which inputs Kenny used:** `1d310d2a` matches 39 dams on today's uv
  inputs but only 20 on the archive's inputs, so for many dams Kenny's DEMs
  or flowlines were closer to today's downloads than to the archive's.

## Conclusions

1. Both sources are conda results. They differ because the downstream-point
   code changed between Kenny's June 18 batches and the July 1 archive, not
   because of the NWM data or the environment.
2. **`D:\lhd-nwm` is the right baseline for "does uv reproduce conda"**: it was
   produced by the same picker code the branch uses today. Against it, the uv
   smoke test of 030300 has identical flow, crest length and COMIDs for all 47
   dams `ok` in both, 27 identical heights, 42 within 1 ft, and 3 dams whose
   status changed.
3. Kenny's CSV is a valid record of the June 18 method (`1d310d2a` /
   `1c3c5f29`), but not a like-for-like comparison for uv.
4. Neither set is validated: for dam 5012 the June method gives 40.92 ft, the
   July method 0.35 ft (0.26 ft under uv), and the National Inventory of Dams
   lists 11 ft.

## Next steps

1. Ask Kenny whether his June batches ran on commits `1d310d2a` and
   `1c3c5f29`, and when he downloaded the DEMs and flowlines.
2. If needed, check the 0.35 m height differences that ΔWSE does not explain.

## Revision history

| Date | Change |
| --- | --- |
| 2026-12-01 | Written. Downstream-picker explanation confirmed for 19 of 55 dams; remainder open. |
| 2026-12-01 | Tested all four June 18 code versions on uv and archive inputs: `1d310d2a` or `1c3c5f29` reproduces Kenny's ΔWSE within 1 cm for 48 of 55 dams. Data file now has a column per version and input set. |
