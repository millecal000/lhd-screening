# UV RUN 2: Fixing UTF-8 Encoding, NLDI Flowline and TNM DEM Errors

Status: **plan, draft 1 (before adversarial review)**. Branch `fix/uv-dem-mosaic`, starting from commit `ac32c1d9`.
Nothing in this plan has been run. Claude makes the code changes only after you approve the plan; you run every command yourself.

## 1. Goal

Rerun the pipeline under uv so that it:

1. finishes with **no errors**: no out-of-memory, no silent service failures;
2. reprocesses **only the dams hurt by the 2026-11-07 to 11-09 run's problems** (about 6,400 dams in 94 of 306 HUC-6 watersheds); the other ~9,300 dams keep their results;
3. produces results as close as possible to the conda-era archive (`D:\lhd-nwm`), with every remaining difference explained.

"Done" means: `full-rebuild\dams.csv` is about 9 MB and valid UTF-8 with all 15,692 dams' results merged in; danger ranges are computed; every affected dam has been retried; any dam still failing has a recorded, specific reason.

## 2. Problems being fixed (evidence: `full-rebuild\run.log`, `wsp_ledger.json`, the code at `ac32c1d9`)

| # | Problem | Dams | Root cause |
| --- | --- | --- | --- |
| 1 | `full-rebuild\dams.csv` grew to 48.9 GB; results never written to it; no danger ranges | all (file only) | The dam CSV files are UTF-8, but 7 scripts read them as latin-1 (commit `1f0bb517`, 2026-07-01) and write them as UTF-8, doubling 41 special characters on every save |
| 2 | Only the dam's own reach saved as the flowline ("seed-only") | 6,214 dam events (4,108 reaches, 73 HUCs) | `download_nhd_flowline` asks NLDI once per direction and accepts "Service returned no features" as real; it happened in bursts tied to time (e.g. 04:54-06:17 UTC Nov 7) |
| 3 | No DEM after TNM server errors | 160 | `query_dem_tiles` makes one request per dataset; an HTTP 500 is skipped, and after three failures the dam gets `no_dem` (cached as permanent) |
| 4 | Coarser DEM than available | 88 (62 at 10 m, 26 at 3 m) | The same loop treats a failed 1 m request as "no 1 m data" and falls back |
| 5 | No flowline | 121 | `_lookup_comid_direct` returns None on any network error, non-200 or empty answer, with no retry and no log of which |

## 3. Fix 1: one encoding everywhere (UTF-8)

**Rule:** every CSV is read with `encoding="utf-8-sig"` (UTF-8, also accepting the invisible marker Excel's "CSV UTF-8" adds) and written with `encoding="utf-8"`. Checked: `data\full_lhd_website.csv`, `data\full_lhd_website.archivedkenney.csv` and `frontend\data\nid_nation.csv` are all valid UTF-8.

**3a. New helper `backend/lhd_processor/csv_io.py`**
- `read_csv_utf8(path, **kwargs)`: `pd.read_csv(path, encoding="utf-8-sig", **kwargs)`. On `UnicodeDecodeError` it stops with a clear message naming the file and saying "re-save it as CSV UTF-8 (Comma delimited)". It never falls back to latin-1, so a bad file fails loudly instead of corrupting silently.
- `write_csv_utf8(df, path)`: writes to `<path>.tmp` with `encoding="utf-8"`, then `os.replace` onto `path`, so a crash mid-write can't leave a half-written dam table.

**3b. Every place that reads or writes a dam CSV switches to the helper.** Pipeline-critical (must change):

| File | Line(s) at `ac32c1d9` | Now |
| --- | --- | --- |
| `backend/run_wsp_pipeline.py` | 714, 906, 941 | read latin-1 |
| `backend/run_wsp_pipeline.py` | 570, 930 | write UTF-8 (default) |
| `backend/run_wsp_pipeline.py` | 613 | write **latin-1** (per-watershed `dams_needs_staging.csv`) |
| `backend/stage_nhd_dem.py` | 465 | read latin-1 |
| `backend/compute_wsp_danger_range.py` | 94 | read latin-1 |
| `backend/compute_wsp_danger_range.py` | 158, 162 | write UTF-8 (default) |

Other scripts that read the dam table as latin-1 (changed too, for uniformity): `assign_huc8.py` 100 (+ write 138), `assign_nhd_comid.py` 244 (+ write 285), `build_synthetic_rating_curves.py` 195, `analyze_wsp_predictions.py` 101, `diagnose_wsp_failures.py` 212-213, `diagnose_failures.py` 451, `scripts/enrich_nid_height.py` 67, 94 (+ write 190), `scripts/merge_flat_into_huc.py` 34.

**3c. Danger-range side write.** `compute_wsp_danger_range.py` also writes `frontend\data\full_lhd_website.csv` whenever that file exists, even when the pipeline was pointed at a run copy. Change: only write it when `--csv` is the repository's `data\full_lhd_website.csv`.

**3d. Guard test `tests/check_csv_encoding.py`** (plain Python, run with `uv run python`): round-trips a copy of `data\full_lhd_website.csv` through the helper 30 times and through `_cmd_aggregate` + danger range 3 times, asserting identical size and the same 41 special characters each time; and asserts a Windows-1252 file is rejected with the clear message.

## 4. Fix 2: NLDI flowlines (`backend/lhd_processor/download_geospatial_data.py`)

- **Retry each navigation** (`upstreamTributaries`, `downstreamMain`) up to 4 times on an error or empty answer, waiting 10 s, 30 s, 90 s.
- **Health check before each watershed** (in `run_wsp_pipeline._process_huc`, before staging): navigate a reference reach that always has rivers both ways (COMID 8869396, which returned 11 segments in the 11-07 test). If it comes back empty, wait 5 minutes and check again, up to 2 hours; if still down, stop the run cleanly (resumable) with "NLDI unavailable".
- **Record how each flowline was made**: write `STRM\<id>\flowline_source.json` with `source` = `navigated` or `seed_only`, the number of attempts and the time. Copy `flowline_source` into `wsp_result.json`, so seed-only dams can be found exactly later instead of from the log.

## 5. Fix 3: TNM DEM search (`query_dem_tiles`, same file)

- **Retry** each dataset request up to 4 times on HTTP errors or timeouts (10 s, 30 s, 90 s).
- **Fall back to a coarser dataset only when a request succeeded and returned no tiles.** A dataset that still errors after retries raises `TnmUnavailable`.
- **Don't make it permanent.** On `TnmUnavailable`, staging writes `DEM\<id>\tnm_unavailable.json` and saves no tile list for the dam. The WSP step returns status `api_fail` for it and does **not** cache a result, so the watershed stays `partial` and the next run retries that dam automatically.

## 6. Fix 4: dams with no flowline

- `_lookup_comid_direct`: retry 3 times on timeouts and 5xx (not on 404 or an empty answer, which mean "no river here"), and return the reason.
- Log the reason per dam (`no COMID at this point`, `NLDI error <code>`, `seed fetch failed`) and record it in `STRM\<id>\flowline_source.json` (`source` = `none`). Network-type failures are treated like `api_fail` (retried next run); "no COMID" stays permanent and is listed for a coordinate check.

## 7. Tests before any rerun

1. `uv run python tests\check_csv_encoding.py`: encoding round trip passes.
2. `uv run python tests\check_service_retries.py`: with the network faked, checks that (a) a 500 then success uses 1 m tiles; (b) 500s on 1 m never fall back to 3 m or 10 m; (c) empty navigations are retried and then flagged `seed_only`; (d) `api_fail` is not cached.
3. **One-watershed smoke test** in a new folder, on `010600` (144 dams; every one was seed-only in the full run): `lhd-staging\uvrun2-test-010600`. Expect few or no seed-only flowlines, no TNM failures left, no out-of-memory, `dams.csv` about 9 MB.

## 8. Resetting only the affected dams

New script `backend/reset_affected_dams.py` (dry run by default):

- **Which dams:** the union of (a) dams with a TNM error in `run.log`, (b) dams with "FAILED (no flowline)", (c) dams whose COMID was seed-only in that watershed (mapped through each watershed's `tile_manifest.json` `dam_comids`, with the flowline file name `nhd_flowline_<COMID>.gpkg` as a fallback).
- **What it does per dam:** moves (never deletes) `WSP_RESULTS\<id>`, `DEM\<id>`, `STRM\<id>` and `LAND\<id>` to a backup folder **outside** the run folder (`lhd-staging\uvrun2-reset-backup`); the script refuses a backup path inside the run folder, because `--aggregate` searches the whole run folder for `wsp_result.json` and would pick up old results.
- **Per watershed:** backs up then edits `tile_manifest.json` (drops the dam's tile list and COMID so staging re-queries TNM instead of reusing the cached coarse list), drops the dam from `dam_failures.json` (otherwise `build_trimmed_dems.py` skips it), and sets the watershed's status in `wsp_ledger.json` from `ready_to_archive` to `partial` (otherwise the run skips the watershed).
- **Report:** `reset_report.csv` (dam, HUC, reasons, files moved).
- **After the rerun:** `--merge-manifests` puts back the saved tile-list entries of dams that were not rerun, because staging rewrites `tile_manifest.json` with only the dams it processed.

## 9. Commands (you run them, after review)

Run in PowerShell from `C:\Users\clmill00\fork-lhd-screening\lhd-screening` on branch `fix/uv-dem-mosaic`, after the code changes are committed.

```powershell
$env:PYTHONUTF8 = "1"
powercfg /change standby-timeout-ac 0
uv sync
uv run python tests\check_csv_encoding.py
uv run python tests\check_service_retries.py
```

Smoke test (one watershed, fresh folder):

```powershell
New-Item -ItemType Directory -Force C:\Users\clmill00\fork-lhd-screening\lhd-staging\uvrun2-test-010600
Copy-Item C:\Users\clmill00\fork-lhd-screening\lhd-screening\data\full_lhd_website.csv C:\Users\clmill00\fork-lhd-screening\lhd-staging\uvrun2-test-010600\dams.csv
uv run python backend\run_wsp_pipeline.py --local-staging-root C:\Users\clmill00\fork-lhd-screening\lhd-staging\uvrun2-test-010600 --dams-csv C:\Users\clmill00\fork-lhd-screening\lhd-staging\uvrun2-test-010600\dams.csv --huc 010600 --min-free-gb 100 --workers 8 2>&1 | Tee-Object -FilePath C:\Users\clmill00\fork-lhd-screening\lhd-staging\uvrun2-test-010600\run.log
```

Reset (dry run first, then for real):

```powershell
uv run python backend\reset_affected_dams.py --run-root C:\Users\clmill00\fork-lhd-screening\lhd-staging\full-rebuild --log C:\Users\clmill00\fork-lhd-screening\lhd-staging\full-rebuild\run.log --backup-dir C:\Users\clmill00\fork-lhd-screening\lhd-staging\uvrun2-reset-backup
uv run python backend\reset_affected_dams.py --run-root C:\Users\clmill00\fork-lhd-screening\lhd-staging\full-rebuild --log C:\Users\clmill00\fork-lhd-screening\lhd-staging\full-rebuild\run.log --backup-dir C:\Users\clmill00\fork-lhd-screening\lhd-staging\uvrun2-reset-backup --apply
```

Replace the 48.9 GB file with a fresh copy, then rerun (only `partial` watersheds are processed; the log goes to a new file):

```powershell
Move-Item C:\Users\clmill00\fork-lhd-screening\lhd-staging\full-rebuild\dams.csv C:\Users\clmill00\fork-lhd-screening\lhd-staging\uvrun2-reset-backup\dams_48GB_corrupt.csv
Copy-Item C:\Users\clmill00\fork-lhd-screening\lhd-screening\data\full_lhd_website.csv C:\Users\clmill00\fork-lhd-screening\lhd-staging\full-rebuild\dams.csv
uv run python backend\run_wsp_pipeline.py --local-staging-root C:\Users\clmill00\fork-lhd-screening\lhd-staging\full-rebuild --dams-csv C:\Users\clmill00\fork-lhd-screening\lhd-staging\full-rebuild\dams.csv --min-free-gb 100 --workers 8 2>&1 | Tee-Object -FilePath C:\Users\clmill00\fork-lhd-screening\lhd-staging\full-rebuild\run_uvrun2.log
uv run python backend\reset_affected_dams.py --run-root C:\Users\clmill00\fork-lhd-screening\lhd-staging\full-rebuild --backup-dir C:\Users\clmill00\fork-lhd-screening\lhd-staging\uvrun2-reset-backup --merge-manifests
```

## 10. Checks after the rerun

- `run_uvrun2.log`: 0 `out of memory`, 0 `CRS mismatch`, 0 unrecovered TNM failures, seed-only only where the health check passed, no `FATAL`.
- `full-rebuild\dams.csv`: about 9 MB, valid UTF-8, 41 special characters, results for every `ok` dam, danger ranges filled.
- `--status`: all 306 watersheds `ready_to_archive`.
- Run `summarize_full_rebuild.py` and compare with the archive (`D:\lhd-nwm`) and with `data\full_lhd_website.archivedkenney.csv`: status agreement, heights within 1 cm, and each difference assigned to a cause (new flowline, DEM resolution, sub-pixel grid shift).

## 11. Adversarial review

(to be filled from the independent review)

## 12. Open questions

(to be filled)
