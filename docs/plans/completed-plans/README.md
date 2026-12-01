# Completed plans

Plans that are finished. Each starts with a "Completed plan" note saying what
was done; the rest is kept as written at the time, so paths in command examples
may be out of date. How documents get here: [docs/plans/README.md](../README.md).

## Index

| Plan | Completed | Result | Related |
| --- | --- | --- | --- |
| [parquet-switch-README.md](parquet-switch-README.md) | 2026-11-16 (commit `b09a2f50`) | Dam table stored as `data/full_lhd_website.parquet`; all scripts and the website use it | Fixes [F-001](../findings/F-001-latin1-utf8-csv-blowup.md) |
| [full-rebuild-windows-runbook.md](full-rebuild-windows-runbook.md) | 2026-11-09 (full rebuild ran 11-07 to 11-09) | Every watershed processed under uv; table update failed | Led to [F-001](../findings/F-001-latin1-utf8-csv-blowup.md), [FW-002](../future-work/FW-002-deferred-fixes-after-parquet.md) |
