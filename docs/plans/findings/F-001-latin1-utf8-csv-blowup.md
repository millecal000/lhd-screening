# F-001: The dam CSV grew to 48.9 GB (latin-1 read, UTF-8 write)

| | |
| --- | --- |
| **Status** | Fixed (Parquet switch, commit `b09a2f50`); final confirmation pending from the full run on the second computer |
| **Found** | 2026-11-09, analysing the November 2026 full rebuild |
| **Affects** | `full-rebuild\dams.csv` and every pipeline step that saved the dam table |
| **Fixed by** | [Parquet switch](../completed-plans/parquet-switch-README.md) |
| **Related** | [FW-002](../future-work/FW-002-deferred-fixes-after-parquet.md) (loud errors, other encoding spots) |

## Contents

- [What happened](#what-happened)
- [Cause](#cause)
- [Why the run still finished](#why-the-run-still-finished)
- [How it was fixed](#how-it-was-fixed)
- [Evidence](#evidence)
- [Still to confirm](#still-to-confirm)

## What happened

During the November 2026 full rebuild (2026-11-07 to 11-09,
`lhd-staging\full-rebuild`), the run's copy of the dam table,
`full-rebuild\dams.csv`, grew from about 9 MB to **48.9 GB**. No heights or
danger ranges were written to it.

## Cause

The dam table is UTF-8 text and contains 41 non-ASCII characters (for example
`ñ` and `’`). Commit `1f0bb517` ("fix: add latin-1 encoding to all pipeline CSV
reads", 2026-07-01) made 10 scripts **read** the table as latin-1, while they
still **wrote** it as UTF-8.

Each save therefore doubled the bytes of every special character:

| Step | `ñ` stored as |
| --- | --- |
| Original UTF-8 | `C3 B1` (2 bytes) |
| Read as latin-1 | two characters, `Ã` and `±` |
| Written as UTF-8 | `C3 83 C2 B1` (4 bytes) |
| After the next save | 8 bytes, then 16, ... |

The pipeline saves the table twice per watershed (aggregate, then danger
ranges), so the growth was exponential over the run.

Kenny's June results (`data\full_lhd_website.archivedkenney.csv`) were produced
before commit `1f0bb517`, which is why they were not affected.

## Why the run still finished

`_update_csv` in `backend/run_wsp_pipeline.py` catches every error from the
aggregate and danger-range steps and prints only `WARN`. 585 such failures
(292 + 293) went unnoticed, and the run reported success.

## How it was fixed

The dam table is now stored as Parquet (`data\full_lhd_website.parquet`).
Parquet stores text as UTF-8 by definition, so there is no encoding setting to
get wrong. Every script reads and writes it through
`backend/lhd_processor/dam_table.py`. See the
[Parquet switch plan](../completed-plans/parquet-switch-README.md) for the
changes and tests.

The silent `WARN` handling is not fixed yet; it is listed in
[FW-002](../future-work/FW-002-deferred-fixes-after-parquet.md), section 2.

## Evidence

- `full-rebuild\dams.csv` on the PC: 48.9 GB.
- Test with the old code: after two saves, the 41 special characters had become
  182 garbled characters. With Parquet, still 41 after the same steps, and
  unchanged after 30 save/load cycles.
- Smoke test on watershed 030300 with Parquet: table stayed about 1.8 MB with
  41 special characters.

## Still to confirm

The full run on the second computer (`$HOME\lhd-staging\full-rebuild-2`):
its `dams.parquet` should be about 2 MB and still contain exactly 41 special
characters.

## Revision history

| Date | Change |
| --- | --- |
| 2026-12-01 | Written from the November 2026 analysis and the Parquet switch tests. |
