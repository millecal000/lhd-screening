# Findings

What we have discovered about the pipeline and its results, with the evidence.
How findings relate to future work and plans: [docs/plans/README.md](../README.md).

## Index

| ID | Finding | Status | Found | Led to |
| --- | --- | --- | --- | --- |
| [F-001](F-001-latin1-utf8-csv-blowup.md) | The dam CSV grew to 48.9 GB (latin-1 read, UTF-8 write) | Fixed; confirmation pending | 2026-11-09 | [Parquet switch](../completed-plans/parquet-switch-README.md), [FW-002](../future-work/FW-002-deferred-fixes-after-parquet.md) |
| [F-002](F-002-dems-in-degrees.md) | Many DEMs are in degrees, but the WSP code assumes metres | Open | 2026-11-19 | [FW-001](../future-work/FW-001-point-selection.md) |
| [F-003](F-003-kenny-csv-vs-conda-archive.md) | Kenny's CSV and the conda archive give different dam heights | Partially explained (48 of 55 dams reproduced by the June 18 code) | 2026-12-01 | [FW-001](../future-work/FW-001-point-selection.md) |
| [F-004](F-004-uv-vs-conda-inputs-030300.md) | uv and conda inputs differ slightly; the large result changes come from flowlines | Explained for 030300; full run not yet checked | 2026-12-01 | [uv vs conda full-run validation](../uv-vs-conda-full-run-validation.md), [FW-001](../future-work/FW-001-point-selection.md) |

**Status values:** Open · Partially explained · Explained · Fixed (link the
fix) · Confirmed fixed.

## Adding a finding

1. Take the next number (the next one is **F-005**) and copy the template below
   into `F-005-short-name.md`.
2. Put images in `images/` and data files in `data/`, named starting with the ID
   (for example `images/F-004-map.jpg`).
3. Add a row to the index above.

## Template

```markdown
# F-###: <One-line statement of what was found>

| | |
| --- | --- |
| **Status** | Open |
| **Found** | <YYYY-MM-DD>, <how: which run, analysis or question> |
| **Affects** | <which results, files or steps> |
| **Related** | <links to other findings, future work, plans> |

## Contents

- [What happened](#what-happened)
- [Cause](#cause)
- [Evidence](#evidence)
- [Next steps](#next-steps)

## What happened

## Cause

## Evidence

## Next steps

## Revision history

| Date | Change |
| --- | --- |
| <YYYY-MM-DD> | Written. |
```
