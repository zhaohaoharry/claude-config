---
name: district_overlap_rule_dot_grid
description: Dot grid assigns each pixel ONE district via documented overlap rule (AEWSD/WRMWSD -> WRMWSD; KTWD/Rag Gulch -> KTWD; ag over municipal; else deeper-inside); dot_panel duplicates removed 2026-12-11
metadata:
  node_type: memory
  type: project
  originSessionId: f36c3e39-09db-4483-89d6-c626fc1ce2ad
  modified: 2026-12-11T06:18:37.757Z
---

Since 2026-12-11 create_sampling_dots.py STEP 3 resolves pixels inside two district polygons (1,233 dots, 13 pairs)
to one district: documented AEWSD x WRMWSD -> WRMWSD (~20k-acre checkerboard, WRMWSD serves it; both districts count
it in crop surveys, so AEWSD's own crop/demand tables overstate vs our panel by ~19%); KTWD x Rag Gulch -> KTWD
(consolidated 2009); ag district over City/West Kern/Lebec/KCWA; else polygon the dot is deeper inside. Ledger
program/1_data/log/overlap_dot_resolution.csv.

**Why:** before, dot_panel held both copies (32,058 duplicate dot-years) and plot_panel kept one only by a missing
decision_id accident; the manuscript macro \DotGridPixYrPerYr was inflated (51,660 -> 50,427).

**How to apply:** never sum acres over district from an old dot_panel backup; plot_panel changed only for 12 boundary
dots (Cawelo/NK/SSJMUD), so estimation outputs are stale only marginally until the next structural rerun. When
comparing with AEWSD documents, add the overlap acres. Related: [[overlap_resolution_deoverlap]],
[[feedback_every_number_has_document_evidence]].
