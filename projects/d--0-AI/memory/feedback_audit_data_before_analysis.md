---
name: audit-data-before-analysis
description: Audit every input (files, units, totals, coverage, outliers) before any estimation; user wants maximum strictness on data
metadata:
  type: feedback
---
Audit all inputs before running any analysis: file validity after download, key uniqueness, coverage by year, totals against official figures, largest records, and that no category drops silently.
**Why:** 2026-12-23, corrupted station files and a silently dropped industry were found only after results had been reported; the user said data mistakes invalidate everything built on them.
**How to apply:** run audit scripts first (example: Governor and Border Emissions, program/python/audit/), and make loaders stop with an assert when a variable is missing for a whole group or year. See [[feedback_keep_source_data_unless_clear_fix]].
