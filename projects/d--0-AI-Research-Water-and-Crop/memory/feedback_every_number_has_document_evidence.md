---
name: feedback_every_number_has_document_evidence
description: Every data value must come from an existing dataset or a document page saved as an image with the number marked; sourced CSV + evidence PNG must match exactly
metadata:
  node_type: memory
  type: feedback
  originSessionId: f36c3e39-09db-4483-89d6-c626fc1ce2ad
  modified: 2026-12-11T03:58:02.936Z
---

Every piece of data in the project is either (a) taken from an existing, citable data source, or (b) verified in an
actual document, and for (b) the document page is saved as an image (screenshot / rendered page) with the number
boxed, stored in the project next to the sourced CSV, so the number in the data and the number on the page are
identical and anyone can check them. Unverifiable data is not tolerated (stated 2026-12-11, after RES Referee 2
flagged unverifiable inputs).

**Why:** the previous submission used numbers that could not be traced; the author treats that as intolerable.

**How to apply:** sourced CSVs follow the data_rebuild contract and add an `evidence_png` column; pages rendered with
PyMuPDF at 150 dpi with red boxes around recorded cells (e.g. quality_reports/data_rebuild_2026-11-19/district_demand/
CONTRACT.txt). Constructed series (e.g. crop-based demand) are cross-checked against district-reported figures, with
a scatter of reported (x) vs constructed (y). Related: [[feedback_every_number_has_provenance]],
[[feedback_verify_by_reexecution_not_rederivation]].
