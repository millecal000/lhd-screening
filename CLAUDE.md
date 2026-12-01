# LHD Screening — Claude Code instructions

## Working with Caleb (read first)
- Say what you are about to do before each step, and why.
- **Never launch a pipeline run** (`run_wsp_pipeline.py`, staging, rebuilds).
  Give the commands instead, with full real paths and what each part does;
  Caleb runs them after review.
- Caleb does all `git commit` / `git push`. Give the commands; don't run them.
- Don't add sections or content to documents unless asked.
- Be specific: name exact files and paths (e.g. `data\full_lhd_website.parquet`),
  never "the table" or "the file".
- Python changes need enough comments to follow the logic.
- Documentation lives in `docs/plans/` (see `docs/plans/README.md`):
  `findings/` (F-###), `future-work/` (FW-###, the backlog), active plans directly
  in `docs/plans/`, finished ones in `completed-plans/`. Move files with `git mv`
  and update the folder `README.md` indexes and links.
- One-off analysis/investigation scripts are **not committed**: keep them in
  `C:\Users\clmill00\fork-lhd-screening\lhd-staging\investigations\` (outside
  the repo; see its `README.md`). Findings and their data CSVs go in the repo.

## Environment (uv)
- Python **3.10** (`.python-version`), packages locked in **`uv.lock`** (committed).
- Install: `uv sync --frozen` · Run: `uv run --frozen python ...`
- In PowerShell set `$env:PYTHONUTF8 = "1"` first (the pipeline prints `→`).
- `environment.yml` (conda/micromamba, env `lhd-environment`) is the older
  setup: it is missing pyarrow, scipy, scikit-learn and matplotlib and builds
  DEMs with `gdal.Warp` instead of rasterio. Use uv unless asked otherwise.

## Git
- Active branch: `fix/uv-dem-mosaic` (Parquet switch `b09a2f50`, `uv.lock` `e256b60d`).
- Don't push to `main`; the website (GitHub Pages) deploys from `main`.

## Dam table (Parquet)
- Master table: `data/full_lhd_website.parquet` (18,804 dams × 93 columns,
  41 non-ASCII characters). The old `data/full_lhd_website.csv` is kept only
  until it is removed; never read it as latin-1.
- Always read/write through `backend/lhd_processor/dam_table.py`
  (`read_dam_table`, `write_dam_table`): pyarrow, atomic replace, CSV-era
  column types (HUC codes stored as numbers, `Reach_ID` as float).
- Pipeline flag `--dams-table` (old `--dams-csv` still accepted); each run uses
  its own copy, e.g. `lhd-staging\<run>\dams.parquet`. Don't copy a run's
  table into `data\` without review.
- Website (`frontend/mapping-logic.js`) reads the Parquet with hyparquet 1.32.0.
- Details: `docs/plans/completed-plans/parquet-switch-README.md`.

## Where things are
| What | Where |
| --- | --- |
| Index of plans, findings and future work | `docs/plans/README.md` |
| Active plan: NLDI/TNM failures and resetting affected dams | `docs/plans/uv-run-2-plan.md` |
| Active plan: check the full uv run against `D:\lhd-nwm` | `docs/plans/uv-vs-conda-full-run-validation.md` |
| Findings (F-001 CSV blow-up, F-002 DEMs in degrees, F-003 Kenny CSV vs archive, F-004 uv vs conda inputs) | `docs/plans/findings/` |
| Future work (FW-001 point selection, FW-002 deferred fixes) | `docs/plans/future-work/` |
| How the full rebuild was run | `docs/plans/completed-plans/full-rebuild-windows-runbook.md` |
| Nov 2026 uv full rebuild (PC) | `C:\Users\clmill00\fork-lhd-screening\lhd-staging\full-rebuild` (its `dams.csv` is the corrupted 48.9 GB file: don't use) |
| uv smoke test, watershed 030300 | `...\lhd-staging\parquet-smoke` (49 of 67 dams ok) |
| Conda-era results (July 2026) | `D:\lhd-nwm` (external drive); compare against its `wsp_result.json` files. Copy of watershed 030300: `C:\Users\clmill00\fork-lhd-screening\huc6_030300` |
| Older heights (June 2026, picker code of commits `1d310d2a`/`1c3c5f29`) | `data/full_lhd_website.archivedkenney.csv` (not like-for-like with uv; see F-003) |
| Local analysis scripts (F-003, F-004) and their outputs | `C:\Users\clmill00\fork-lhd-screening\lhd-staging\investigations\` (not in git) |

## Current state (Dec 2026)
- A full Parquet run finished on the second computer
  (`$HOME\lhd-staging\full-rebuild-2`) with errors not yet reviewed. Goals:
  no encoding growth (table ~2 MB, 41 special characters), one
  `wsp_result.json` for each of the 15,692 processed dams (835 are
  `no_comid`), and non-error results matching `D:\lhd-nwm`.
- Expected/known problems, not yet fixed in code:
  1. NLDI outages accepted as final → seed-only flowlines (6,238 dams last time).
  2. TNM HTTP 500s → `no_dem` (160) or coarser DEM (88); `dam_failures.json`
     makes those permanent.
  3. DEMs in EPSG:4269 (degrees): `screening/wsp.py` treats degrees as metres,
     so the downstream point falls on the dam cell (dam 5012: 0.26 ft vs NID 11 ft; F-002).
  4. 835 dams without `Reach_ID`; aggregate/danger-range failures only print `WARN`.
- What we know about uv vs conda (watershed 030300 only):
  - Kenny's CSV differs from `D:\lhd-nwm` only in ΔWSE, because his June
    batches used older picker code (F-003).
  - With the code held fixed, uv matches the conda archive's ΔWSE within 1 cm
    for 37 of 47 dams. The large changes come from single-reach flowlines in
    the archive and one DEM-grid shift (dam 3694); DEM compression (zstd) is
    lossless (F-004).
  - Next: the full-run comparison in `docs/plans/uv-vs-conda-full-run-validation.md`.
- Normal statuses (not bugs): `negative_delta_wse`, `insufficient_dem_coverage`,
  `no_comid`, `no_flowline`.

## Height method (for reference)
P = (ΔWSE + y_T) − H. ΔWSE from the DEM at the upstream/downstream points
(`backend/screening/wsp.py`), y_T from the rating curve at median NWM flow,
H from the weir equation with crest length L = `owp_tw_bf` (Lynker).
