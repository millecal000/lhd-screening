# UV RUN 2: Fixing UTF-8 Encoding, NLDI Flowline and TNM DEM Errors

Status: **plan, draft 4 (after three adversarial reviews), not yet approved.** Branch `fix/uv-dem-mosaic`, starting from commit `ac32c1d9`.
Nothing here has been run. Claude makes the code changes only after you approve this plan, and you run every command yourself.

## 1. Goal

Rerun the pipeline under uv so that it:

1. finishes with **no errors**: no out-of-memory, no swallowed failures, no silent service failures;
2. reprocesses **only the dams hurt by the first full run** (2026-11-07 to 11-09): **5,806 dams** identified from the log, plus "half flowline" candidates found from the files (section 8). The other ~9,000 dams keep their results;
3. comes as close as possible to the conda-era archive (`D:\lhd-nwm`), with every remaining difference explained.

**Done means:**

- `full-rebuild\dams.csv` is about 9 MB, valid UTF-8, with every `ok` dam's results and danger ranges.
- Every affected dam has been retried.
- Any dam still failing has a specific recorded reason.
- `--status` shows all 306 watersheds `ready_to_archive`.

## 2. Problems being fixed

Evidence: `full-rebuild\run.log`, `wsp_ledger.json`, the code at `ac32c1d9`, and pynhd's cache file `lhd-screening\cache\aiohttp_cache.sqlite`.

| # | Problem | Dams | Root cause |
| --- | --- | --- | --- |
| 1 | `full-rebuild\dams.csv` grew to 48.9 GB; no results or danger ranges written | all (file only) | The dam CSVs are UTF-8, but 10 scripts read them as latin-1 (commit `1f0bb517`, 2026-07-01) and write UTF-8, so 41 special characters double on every save. The 292 + 293 failures were only printed as WARN lines, so the run still "finished". |
| 2 | Only the dam's own reach saved as the flowline ("seed-only") | 6,238 dams (4,108 reaches, 73 watersheds) | `download_nhd_flowline` asks NLDI once per direction and accepts "Service returned no features" as final. It happened in time windows (e.g. 04:54–06:17 UTC Nov 7). The cache holds 23,739 navigation answers, none empty, so these were service errors, not real empty answers. |
| 2b | Flowline missing one side | about 102 (25 upstream, 77 downstream) | Same cause, one direction only; the log can't say which dams |
| 3 | No DEM after TNM server errors | 160 | `query_dem_tiles` makes one request per dataset. HTTP 500s are skipped, and the dam is cached as permanent `no_dem`. |
| 3b | No DEM; TNM answered "no tiles" during an outage | 48 (watersheds `031401`, `031402`, `110701`, all 0 ok) | TNM returned empty answers even for 1/3 arc-second data, which covers the whole lower 48 |
| 4 | Coarser DEM than available | 88 (62 at 10 m, 26 at 3 m) | A failed 1 m request is treated as "no 1 m data" |
| 5 | No flowline | 121 | **All 121 have no `Reach_ID` in the dam table**, so they're not a service problem (see section 6) |

Not fixable by a rerun (reported, not reset):

- **835 dams in the run have no `Reach_ID`**, so they always end `no_comid` or `no_flowline`, including the 121. They need COMIDs assigned (`assign_nhd_comid.py`), which is a separate task.
- **6 `comid_not_in_gpkg` dams:** the dam table's `Reach_ID` differs from the reach NLDI snaps to (e.g. dam 415: 24495140 vs 24491720). This is a data issue.

## 3. Fix 1: one encoding everywhere (UTF-8)

**Rule:** every CSV is read with `encoding="utf-8-sig"` (UTF-8, also accepting the marker Excel's "CSV UTF-8" adds) and written with `encoding="utf-8"`. Checked: `data\full_lhd_website.csv`, `data\full_lhd_website.archivedkenney.csv` and `frontend\data\nid_nation.csv` are all valid UTF-8.

**3a. New helper `backend/lhd_processor/csv_io.py`:**

- `read_csv_utf8(path, **kw)`: on a decode error, stops with a message naming the file and "re-save it as CSV UTF-8 (Comma delimited)". There's no latin-1 fallback.
- `write_csv_utf8(df, path)`: writes `<path>.tmp`, then `os.replace` onto `path`, retrying 5 times over about 10 s. On Windows the replace fails while the file is open in Excel or briefly locked by antivirus. If it still fails, it raises a clear "close dams.csv" error.

**3b. Switch every read and write of a dam or per-watershed CSV to the helper.**

Pipeline (must change):

- `run_wsp_pipeline.py`: reads 714, 906, 941; writes 570, 613 (latin-1 today; with `’` and `—` in the table, a UTF-8 read plus latin-1 write would crash), 930.
- `stage_nhd_dem.py`: read 465.
- `compute_wsp_danger_range.py`: read 94; writes 158, 162.

Also, for uniformity:

- `assign_huc8.py` 100/138, `assign_nhd_comid.py` 244/285, `build_synthetic_rating_curves.py` 195, `analyze_wsp_predictions.py` 101, `diagnose_wsp_failures.py` 212–213, `scripts/enrich_nid_height.py` 67/94/190, `scripts/merge_flat_into_huc.py` 34.
- Plain `open()` with no encoding (cp1252 on Windows): `fetch_lhd_review_metadata.py` 90/126/141, `scripts/osm_rename_dams.py` 92/204.
- Default-UTF-8 reads that don't accept Excel's marker: `build_nwm_fdc.py` 134, `estimate_dam_height_lite.py` 1031, `validate_dam_height_lite.py` 46.

**3c. Failures must be loud.** `_update_csv` currently catches every error and prints WARN (`run_wsp_pipeline.py` 689–698), which is how 585 failures went unnoticed. Change: a failure prints `ERROR`, is counted, and the run ends with a non-zero exit and an `ERRORS: n` summary line.

**3d. Danger-range side write:** write `frontend\data\full_lhd_website.csv` only when `--csv` is the repository's `data\full_lhd_website.csv`. That file doesn't exist on this PC, so this is a safeguard.

**3e. Guard test `tests\check_csv_encoding.py`:**

- Round-trips a copy of `data\full_lhd_website.csv` through the helper 30 times.
- Runs it through `_cmd_aggregate` and the danger range 3 times.
- From the second pass on, asserts identical bytes and the exact bytes of all 41 special characters. The first pass legitimately adds and drops columns.
- Asserts a Windows-1252 file is rejected with the clear message.

## 4. Fix 2: NLDI flowlines (`download_geospatial_data.py`, `stage_nhd_dem.py`, `run_wsp_pipeline.py`)

- **Navigation sent directly** with `requests` (the same way `_lookup_comid_direct` already works), not through pynhd. This makes the HTTP status code and `Retry-After` visible and logged, and keeps pynhd's 7-day cache out of the picture. The cache was checked: none of its 23,739 navigation answers are empty. The VAA table still loads through pynhd from its local file, unchanged. The navigation window stays 1.0 km upstream and 1.5 km downstream (`stage_nhd_dem.py` 61).
- **An empty direction is never accepted as an answer.** Navigation always returns at least the starting reach, so an empty answer, in either direction, means the service failed.
  - Each direction gets up to 3 tries (waits 10 s, 30 s), honouring `Retry-After`.
  - If a direction is still empty, the dam is `api_fail`. **No flowline `.gpkg` is written and no DEM is built**; only `STRM\<id>\flowline_source.json` (`api_fail`, attempt count, HTTP status) is saved.
  - Because no `.gpkg` exists, the next run's staging can't reuse a cached flowline and re-navigates. This also covers the ~102 half-flowline cases, which draft 2 missed.
- **Health check with both services:**
  - **Navigation:** `api.water.usgs.gov/nldi`, reference reach COMID 8869396, which must return segments both ways.
  - **COMID lookup:** `labs-beta.waterdata.usgs.gov`, dam 3602's position (35.82627, -79.77476), which must return a COMID.
  - Runs before each watershed and inside the circuit breaker.
- **Circuit breaker:** after 5 `api_fail` dams in a row, staging pauses and runs the health check every 5 minutes.
  - When the check passes, the dams that failed during the outage are **re-queued in the same run** before moving on.
  - After 2 hours the run stops cleanly with ledger status `paused_service` (not `errored`; it's retried because it isn't in `_SKIP_STATUSES`).
- **Attempts count only when the service was healthy:** a dam's attempt counter goes up only if the health check passed both before and after its attempt. Outage failures never use up a dam's attempts.
- **Limits so a pause can't loop:** at most 3 pause-and-re-queue cycles per watershed and 2 hours of pauses per run in total; after that the run stops cleanly as `paused_service`.
- **Never count a failed attempt:** an attempt that ended in HTTP 429 or 5xx doesn't count toward a dam's limit, even if the health check passed.
- **Fail fast on a 404:** a navigation 404 for a COMID the lookup host returned is recorded at once as a permanent `nav_404`. Retrying can't fix a reach the navigation host doesn't know.
- **Flowline files identical to before:** the direct requests must rebuild exactly what pynhd made, or results drift from the first run and the conda archive. Checked in the cached answers:
  - Same URLs: `/linked-data/comid/<COMID>/navigation/UT/flowlines?distance=1.0` and `/DM/flowlines?distance=1.5`, with no extra parameters.
  - Answers read as EPSG:4269 and converted to EPSG:4326, as pynhd did.
  - The `nhdplus_comid` field renamed to `nhdplusid`, the VAA columns (`hydroseq`, `dnhydroseq`) merged in, and duplicates dropped.
  - A test rebuilds dam 3601's flowline (3 rows) and dam 10217's (1 row) and compares them with the `rebuild-test-uv2` files.
- **Record how each flowline was made** in `flowline_source.json` (`navigated` / `api_fail` / `nav_404` / `no_comid`), and copy it into `wsp_result.json`.

## 5. Fix 3: TNM DEM search (`query_dem_tiles`, `stage_nhd_dem.py`, `build_trimmed_dems.py`)

- **Retries:** up to 3 per dataset (10 s, 30 s), honouring `Retry-After`, with status codes logged.
- **Fall back to a coarser dataset only after a successful request that returned no tiles.** A dataset that still errors raises `TnmUnavailable`, caught inside staging's `_process_dam`; otherwise it would wipe the dam's COMID from the manifest (`stage_nhd_dem.py` 286).
- **Empty 1/3 arc-second answer = unavailable.** An empty answer at 1/3 arc-second for a point inside the lower 48 counts as `TnmUnavailable`, since that dataset covers the whole lower 48 (problem 3b). Dam 2364, in Manitoba, is exempt.
- **Circuit breaker for TNM,** like NLDI's: after 5 `TnmUnavailable` dams in a row, pause and check TNM every 5 minutes. The check asks for 1 m tiles at dam 3601's flowline box, which must return at least one tile. Dams that failed during the pause are re-queued.
- **Not permanent:**
  - The dam gets `DEM\<id>\tnm_unavailable.json` (with an attempt counter) and no tile list.
  - The WSP step checks the marker only when the DEM is missing, returns `api_fail` and caches no result. The marker is deleted when staging succeeds.
- **`build_trimmed_dems.py` change (explicit):**
  - Before building, skip any dam that has `tnm_unavailable.json` or an `api_fail` `flowline_source.json`, and **never write those dams to `dam_failures.json`**. Today every status other than `ok`/`cached` is written there (`build_trimmed_dems.py` 623-633), and listed dams are skipped forever (577-580, `stage_nhd_dem.py` 546).
  - The reset also removes affected dams from `dam_failures.json`.

## 6. Fix 4: dams with no flowline

All 121 have no `Reach_ID`, so this becomes reporting only:

- `_lookup_comid_direct` returns its reason (`404/none`, `HTTP <code>`, `timeout`).
- Staging records it in `flowline_source.json`.
- Timeouts and 5xx are retried, like `api_fail`.
- The list of dams with no `Reach_ID` is written to `no_reach_id.csv` for a separate COMID-assignment task.

## 7. Small corrections found in review

- **`run_wsp_pipeline.py` 616–617:** when a watershed has no pending dams it restages every dam and re-downloads every tile. Change to `stage_csv = None`.
- **`save_manifest` (`stage_nhd_dem.py` 313–329)** rewrites `tile_manifest.json` with only the dams just staged. Change it to merge: keep entries for dams not in this batch, and replace the staged dams' entries. The download filter still uses only the staged dams.
- **Halts:** the health-check halt goes through a clean path, not the FATAL/`errored` path.
- **VAA table must load:** today a failed `load_vaa_df()` is only a warning (`run_wsp_pipeline.py` 779-782), and every dam is then cached as a permanent `exception:` result. Change: retry the load 3 times (1 minute apart); if it still fails, stop with `PIPELINE ERROR: VAA table failed to load`. pynhd may contact hydroshare even when the local copy exists, so a hydroshare outage could stop a run at startup. That stop is loud and harmless: just rerun later.
- **A unique error marker:** every real failure prints `PIPELINE ERROR:` so the log check can't be confused by `NLDI Navigation Error` or PowerShell's own `NativeCommandError` lines.
- **Finishing up:** a new flag, `--finalize`, processes nothing. It:
  - labels dams still `api_fail` after their 3 healthy-service attempts as `nldi_unavailable` or `tnm_unavailable`, cached with **no height** (a height is never computed from a seed-only flowline);
  - promotes the watersheds to `ready_to_archive`;
  - runs the final aggregate and danger-range step;
  - lists any dam it left as `api_fail` because it has fewer than 3 healthy attempts, so you know another run is worthwhile.

## 8. Resetting only the affected dams (`backend/reset_affected_dams.py`, dry run by default)

**Which dams:**

- (a) The 6,238 seed-only dams. The log names their reaches, mapped to dams through the `huc6_X\STRM\<dam>\nhd_flowline_<COMID>.gpkg` paths, also in the log.
- (b) The 248 dams with a TNM error.
- (c) All 208 dams logged with "No DEM tiles found" (includes the 48).
- (d) **Half-flowline candidates:** only inside the 73 outage watersheds, any dam whose flowline file is missing its upstream side (no row whose `dnhydroseq` equals the seed reach's `hydroseq`, skipped when the VAA table says `uphydroseq` = 0, a true headwater) or its downstream side (no row whose `hydroseq` equals the seed reach's `dnhydroseq`, skipped when that is 0).
  - This **over-includes** dams on long reaches, which correctly return only themselves. Checked: dams 10217 and 17567 navigated normally but have one-row files.
  - Over-inclusion only costs rerun time; the dry run reports the count.
- **Excluded:** dams with no `Reach_ID` (684 of the union), reported separately.

From the log, (a)–(c) give **5,806 dams after exclusions**, checked independently by the reviewer and by Claude.

**Reading the log:** `run.log` is UTF-16 (PowerShell 5.1 `Tee-Object`), and `→`/`—` appear as `ΓåÆ`/`ΓÇö`. The script detects the byte-order mark and matches only ASCII text. `--apply` refuses to run unless the counts match the expected ones (248 TNM, 208 no-tile, 6,238 seed-only dams).

**Per dam:**

- **Move** `WSP_RESULTS\<id>`, `DEM\<id>`, `STRM\<id>` and `LAND\<id>` to `lhd-staging\uvrun2-reset-backup\huc6_X\...`.
  - The script refuses a backup path inside the run folder: `--aggregate` searches the whole run folder for `wsp_result.json`.
  - It uses `os.rename` only (same drive, no copy fallback), then verifies none of the folders remain. If one does (a locked file), it stops and names it, so a stale DEM can't be silently reused.

**Per watershed (originals backed up first):**

- Remove the dams' entries from `tile_manifest.json`, so TNM is re-queried instead of reusing cached coarse or empty lists.
- Remove them from `dam_failures.json`.
- Set `wsp_ledger.json` status to `partial`.

**Output:** `reset_report.csv` (dam, watershed, reasons, what was moved).

**Undo:** `--restore` moves everything back and restores the three files. It refuses once any rerun has started (any destination folder exists again, or `wsp_ledger.json` changed since the reset).

## 9. Commands (you run them, after review)

All in PowerShell from `C:\Users\clmill00\fork-lhd-screening\lhd-screening`.

**Step 0, get the reviewed code and environment:**

```powershell
git switch fix/uv-dem-mosaic
git pull
git log -1 --format="%h %s"
uv sync --frozen
```

`git log -1` should show the UV RUN 2 commit named in the review. `uv sync --frozen` installs exactly what your local `uv.lock` says, without updating it; `uv.lock` isn't tracked in git, so this keeps versions fixed between runs.

**Step 1, session settings** (each new PowerShell window). `uv run --frozen` is used in every command below, so uv never re-locks package versions mid-run.

```powershell
$env:PYTHONUTF8 = "1"
powercfg /change standby-timeout-ac 0
```

**Step 2, tests:**

```powershell
uv run --frozen python tests\check_csv_encoding.py
uv run --frozen python tests\check_service_retries.py
```

- `check_csv_encoding.py`: 30 round trips through the helper, plus 3 through aggregation and the danger range, with identical bytes from pass 2 on. A Windows-1252 file must be rejected with the clear message.
- `check_service_retries.py`, with the network faked:
  - (a) a 500 followed by success still uses 1 m tiles;
  - (b) 500s on 1 m never fall back to 3 m or 10 m;
  - (c) an empty direction is retried, then saved as `api_fail` with no `.gpkg`;
  - (d) `api_fail` and TNM-marker dams are never written to `dam_failures.json` and are restaged next run;
  - (e) a pause re-queues at most 3 times;
  - (f) dams 3601 and 10217's flowlines rebuild identically to the `rebuild-test-uv2` files (needs the internet; skipped if offline).

**Step 3, one-watershed smoke test** in its own folder (it doesn't touch `full-rebuild`). Watershed `010600`: 144 dams, every one seed-only in the full run.

```powershell
New-Item -ItemType Directory -Force C:\Users\clmill00\fork-lhd-screening\lhd-staging\uvrun2-test-010600
Copy-Item C:\Users\clmill00\fork-lhd-screening\lhd-screening\data\full_lhd_website.csv C:\Users\clmill00\fork-lhd-screening\lhd-staging\uvrun2-test-010600\dams.csv
uv run --frozen python backend\run_wsp_pipeline.py --local-staging-root C:\Users\clmill00\fork-lhd-screening\lhd-staging\uvrun2-test-010600 --dams-csv C:\Users\clmill00\fork-lhd-screening\lhd-staging\uvrun2-test-010600\dams.csv --huc 010600 --min-free-gb 100 --workers 8 2>&1 | Tee-Object -FilePath C:\Users\clmill00\fork-lhd-screening\lhd-staging\uvrun2-test-010600\run.log
```

Then share the folder and Claude checks it: no seed-only flowlines, statuses, no `PIPELINE ERROR:`, `dams.csv` about 9 MB, and flowline files with the same rows and columns as before.

**Step 4, reset (dry run, then apply):**

```powershell
uv run --frozen python backend\reset_affected_dams.py --run-root C:\Users\clmill00\fork-lhd-screening\lhd-staging\full-rebuild --log C:\Users\clmill00\fork-lhd-screening\lhd-staging\full-rebuild\run.log --backup-dir C:\Users\clmill00\fork-lhd-screening\lhd-staging\uvrun2-reset-backup
uv run --frozen python backend\reset_affected_dams.py --run-root C:\Users\clmill00\fork-lhd-screening\lhd-staging\full-rebuild --log C:\Users\clmill00\fork-lhd-screening\lhd-staging\full-rebuild\run.log --backup-dir C:\Users\clmill00\fork-lhd-screening\lhd-staging\uvrun2-reset-backup --apply
```

**Step 5, a fresh `dams.csv`.** Delete the corrupt 48.9 GB file and copy the clean one.

```powershell
Remove-Item C:\Users\clmill00\fork-lhd-screening\lhd-staging\full-rebuild\dams.csv
Copy-Item C:\Users\clmill00\fork-lhd-screening\lhd-screening\data\full_lhd_website.csv C:\Users\clmill00\fork-lhd-screening\lhd-staging\full-rebuild\dams.csv
```

**Step 6, rerun.** Only `partial` watersheds are processed, and the log goes to a new file. Don't open `full-rebuild\dams.csv` while this runs; open a copy if needed.

```powershell
uv run --frozen python backend\run_wsp_pipeline.py --local-staging-root C:\Users\clmill00\fork-lhd-screening\lhd-staging\full-rebuild --dams-csv C:\Users\clmill00\fork-lhd-screening\lhd-staging\full-rebuild\dams.csv --min-free-gb 100 --workers 8 2>&1 | Tee-Object -FilePath C:\Users\clmill00\fork-lhd-screening\lhd-staging\full-rebuild\run_uvrun2_1.log
$rc = $LASTEXITCODE; "Run exit code: $rc"
```

Run the `$rc` line **immediately** after the run: `$LASTEXITCODE` is replaced by the next command. `Run exit code: 0` means the run finished without a pipeline error. Then check the log (this should print nothing) and the status:

```powershell
Select-String -Path C:\Users\clmill00\fork-lhd-screening\lhd-staging\full-rebuild\run_uvrun2_1.log -Pattern "PIPELINE ERROR:" -CaseSensitive
uv run --frozen python backend\run_wsp_pipeline.py --local-staging-root C:\Users\clmill00\fork-lhd-screening\lhd-staging\full-rebuild --dams-csv C:\Users\clmill00\fork-lhd-screening\lhd-staging\full-rebuild\dams.csv --status
```

**Repeat rule:** while `--status` shows any `partial` or `paused_service` watershed, run step 6 again with the next log name (`run_uvrun2_2.log`, and so on). Each run retries only the dams still marked `api_fail`. When a run leaves only dams that have used their 3 healthy-service attempts, finish with:

```powershell
uv run --frozen python backend\run_wsp_pipeline.py --local-staging-root C:\Users\clmill00\fork-lhd-screening\lhd-staging\full-rebuild --dams-csv C:\Users\clmill00\fork-lhd-screening\lhd-staging\full-rebuild\dams.csv --finalize
$rc = $LASTEXITCODE; "Finalize exit code: $rc"
```

**Step 7, analysis:** copy `summarize_full_rebuild.py` into `lhd-staging\full-rebuild-analysis` (already there), plug in drive D:, and run:

```powershell
uv run --frozen python C:\Users\clmill00\fork-lhd-screening\lhd-staging\full-rebuild-analysis\summarize_full_rebuild.py
```

## 10. Checks after the rerun

**`run_uvrun2_*.log`:**

- 0 `out of memory`, 0 `PIPELINE ERROR:` (case-sensitive), 0 `FATAL`, 0 `CRS mismatch`; `$LASTEXITCODE` = 0.
- Every health-check pause reported with its HTTP status.

**`full-rebuild\dams.csv`:**

- About 9 MB, valid UTF-8, the same 41 special characters.
- Heights for every `ok` dam, and danger ranges filled.

**`--status`:** 306 of 306 `ready_to_archive`.

**Counts:**

- Seed-only, `tnm_unavailable` and coarser-than-1 m dams, each listed with its reason.
- Seed-only flowlines: 0 (no longer accepted); dams still `nldi_unavailable` or `tnm_unavailable` after `--finalize` are listed with HTTP status and attempt history.

**Comparison with the conda-era archive and `full_lhd_website.archivedkenney.csv`:**

- Status agreement.
- Heights compared **only where the flowline segment count and DEM resolution match the archive's**. That is a like-for-like test, and within 1 cm is the target there.
- Elsewhere, each difference is assigned a cause: new flowline, different DEM resolution, or sub-pixel grid shift.
- The archive isn't ground truth: it may contain its own seed-only or coarse-DEM cases.

## 11. Adversarial review

An independent reviewer agent checked draft 1, then draft 2, against the code, the log and the ledger. Claude verified each main claim before changing the plan.

**Review 1 (draft 1):**

| Finding | Severity | Verified? | Resolution |
| --- | --- | --- | --- |
| pynhd's 7-day cache could replay empty answers, making retries and the health check useless | High | **Partly.** The cache exists (148 MB) and expires Nov 14–16, but none of its 23,739 navigation answers are empty, so the outages weren't cached. | Navigation and health checks sent directly with `requests`, bypassing pynhd's cache; the VAA table still loads from its local file |
| `dam_failures.json` blocks "retry next run" | High | Yes (`build_trimmed_dems.py` 486–493, 577–580; `stage_nhd_dem.py` 546) | `api_fail` dams never written there; reset removes them |
| Still-seed-only dams cached as final; one health check per watershed too coarse | High | Yes (outages began mid-watershed) | Circuit breaker; not cached for up to 3 runs |
| About 150 affected dams missed (48 no-tile outage, about 102 half flowlines) | High | Yes for the 48 (3 watersheds, 0 ok); the 102 is arithmetic from the log | All 208 no-tile dams included; half-flowline candidates added |
| Detect seed-only from the files via hydroseq | (suggested fix) | **Rejected as exact:** long reaches return one row legitimately (dams 10217, 17567) | Log used for seed-only; file check used only as an over-inclusive check inside the 73 outage watersheds |
| WARN-only aggregate failures | Medium-High | Yes (689–698) | Loud errors, non-zero exit |
| Manifest rewrite loses entries | Medium | Yes (302–305, 322–329) | Merge inside `save_manifest` |
| Missing repeat rule, `git pull`, `--frozen`, second NLDI host, clean halt | Medium | Yes (`uv.lock` untracked; `labs-beta` host at line 23) | Added to steps 0, 6 and section 4 |
| UTF-16 log, mangled arrows | Medium | Yes | Byte-order-mark detection, ASCII patterns, expected counts |
| Locked files could leave a stale DEM | Medium | Plausible on Windows | `os.rename` only, verify, stop |
| 835 dams without `Reach_ID` | Medium | Yes (835 in run; all 121 no-flowline dams among them) | Excluded from the reset, reported separately |
| No retry cap; 429s unknown | Medium | Yes (pynhd hides status) | Status logged, `Retry-After` honoured, permanent after 3 runs |
| Restage-all at 616–617 | Low | Yes | `stage_csv = None` |
| Encoding inventory gaps | Low | Yes | Added to 3b |
| Guard test first pass changes size | Low | Yes | Compare from pass 2 |
| Frontend side write moot | Low | Yes | Kept as a safeguard |
| Comparison standard | Low | Agreed | Like-for-like comparison |
| `TnmUnavailable` escaping the worker | Low | Yes (286) | Caught in `_process_dam` |

**Review 2 (draft 2):**

| Finding | Severity | Verified? | Resolution (draft 3) |
| --- | --- | --- | --- |
| An `api_fail` dam still gets its seed-only `.gpkg`, so the next run reuses it and never re-navigates; one empty direction still accepted | High | Yes (`download_geospatial_data.py` 186-231 writes the seed file; staging reuses any `.gpkg`) | No `.gpkg` or DEM for an `api_fail` dam; one empty direction = `api_fail` |
| 3-run cap counts outage attempts; repeat rule can't promise completion; TNM has no breaker | Medium-High | Agreed (design) | Attempts count only when the health check passed before and after; re-queue after a pause; TNM breaker; `--finalize` with no height |
| `build_trimmed_dems.py` change to keep `api_fail` dams out of `dam_failures.json` not named | Medium | Yes (623-633) | Named explicitly in section 5 |
| A failed VAA load silently ruins every dam | Medium | Yes (779-782) | Run stops with `PIPELINE ERROR:` |
| pynhd hides status codes and `Retry-After` for navigation | Medium-Low | Agreed | Navigation sent directly with `requests` |
| "0 ERROR" check gives false hits | Low | Yes (`Select-String` ignores case; `NativeCommandError` lines in the old log) | Unique `PIPELINE ERROR:` token, `-CaseSensitive`, `$LASTEXITCODE` |
| `--restore` after a rerun would collide | Low | Agreed | Restore refuses once a rerun started |
| `uv run` could re-lock; navigation window is 1.0/1.5 km; headwater candidates; dam 2364 outside the lower 48 | Low | Yes (`stage_nhd_dem.py` 61) | `uv run --frozen` everywhere; text corrected; `uphydroseq` filter; dam 2364 exempt |

**Review 3 (draft 3):** verdict "ready to implement once the first two are fixed".

| Finding | Severity | Verified? | Resolution (draft 4) |
| --- | --- | --- | --- |
| Exit-code check read `--status`'s code, not the rerun's | High | Yes (the draft 3 command order) | `$rc = $LASTEXITCODE` on the line right after the run, and after `--finalize` |
| Same-run re-queue could loop (one reference reach passes while bulk requests fail) | Medium | Agreed (design) | At most 3 cycles per watershed and 2 h of pauses per run; 429/5xx attempts never count; navigation 404 fails fast |
| Direct navigation must rebuild identical flowline files | Medium | Yes: all 11,817 cached answers use `?distance=1.0`/`1.5` URLs and the `nhdplus_comid` field | Same URLs, EPSG:4269 to 4326, renaming, VAA merge; test (f) compares dams 3601 and 10217 |
| VAA load may still contact hydroshare | Low | Not verifiable here | 3 retries; a stop is loud and harmless |
| Step 3 wording; what `--finalize` does | Low | Yes | Wording fixed; `--finalize` defined |
| Any empty direction = `api_fail` safe? | (question) | **Yes:** all 11,817 cached answers include the starting reach, and 8,453 contain only it | Rule kept |

## 12. Open questions

1. **Retry limit:** 3 attempts while the service is healthy before `--finalize` gives up on a dam. Acceptable, or do you want more?
2. **Half-flowline candidates:** the dry run reports how many dams the over-inclusive check adds. If it's very large, you choose whether to include them.
3. **No `Reach_ID` (835 dams):** fix these in a separate task (`assign_nhd_comid.py`), or fold that into UV RUN 2 before the rerun?
4. **Next step:** on your approval, Claude writes the code changes on `fix/uv-dem-mosaic` and runs the tests here where it can. You get the diff and the commit commands to review. Nothing runs on your PC until you start it.
