# Future work

Ideas and fixes we want to do later (the backlog). When work starts on one,
move it up to `docs/plans/` (see [docs/plans/README.md](../README.md#moving-a-document)).

## Index

| ID | Idea | Status | Added | Affects | From findings |
| --- | --- | --- | --- | --- | --- |
| [FW-001](FW-001-point-selection.md) | Upstream and downstream point selection for the water-surface drop | Idea | 2026-11-19 | Dam height and danger ranges | [F-002](../findings/F-002-dems-in-degrees.md), [F-003](../findings/F-003-kenny-csv-vs-conda-archive.md) |
| [FW-002](FW-002-deferred-fixes-after-parquet.md) | Deferred fixes after the Parquet switch (NLDI/TNM retries, loud errors, encoding of side files, Parquet follow-ups) | Idea; sections 1–3 detailed in the active [uv-run-2-plan.md](../uv-run-2-plan.md) | 2026-11-16 | Pipeline reliability | [F-001](../findings/F-001-latin1-utf8-csv-blowup.md) |

**Status values:** Idea · Planned (scope agreed, not started). When work
starts, the document moves to `docs/plans/`.

## Adding an idea

1. Take the next number (the next one is **FW-003**) and copy the template below
   into `FW-003-short-name.md`.
2. Put images in `images/` and data files in `data/`.
3. Add a row to the index above, and link the findings it comes from.

## Template

```markdown
# FW-###: <Short title>

| | |
| --- | --- |
| **Status** | Idea |
| **Added** | <YYYY-MM-DD> |
| **Affects** | <results or parts of the pipeline> |
| **Code** | <files involved> |
| **Related findings** | <links> |

## Contents

- [Summary](#summary)
- [Background](#background)
- [Ideas for improvement](#ideas-for-improvement)
- [Next steps](#next-steps)

## Summary

<One or two sentences: what should be improved and why.>

## Background

## Ideas for improvement

## Next steps

## Revision history

| Date | Change |
| --- | --- |
| <YYYY-MM-DD> | Written. |
```
