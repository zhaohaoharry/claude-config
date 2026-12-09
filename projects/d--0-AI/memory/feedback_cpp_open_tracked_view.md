---
name: feedback-cpp-open-tracked-view
description: "Carbon Pricing Policy — work on the three JDE files; the working view is manuscript_JDE_tracking.pdf (changes since the version sent 2026-12-04); open it after each build, not the clean PDF"
metadata:
  node_type: memory
  type: feedback
  originSessionId: e0f69bb2-3049-48e5-8b02-442ca6dd3b02
  modified: 2026-12-07T05:02:25.904Z
---

In the Carbon Pricing Policy project, after rebuilding do not open the clean PDF. Open the tracked working view instead. User, 2026-12-04: "don't open the manuscript VJDE. I'm working on the tracking version, so just reopen the tracking version."

Updated 2026-12-07 (user): the `manuscript_vJDE*` names are retired and archived in `latex/archive/vJDE_20261207/`. The project works on three files in `latex/`:
- `manuscript_JDE.tex` / `.pdf`: the source that gets edited, and the clean copy.
- `manuscript_JDE_tracking.pdf`: the working view. Base is the version sent to the coauthors on 2026-12-04 in its colored, no-deletion form (coauthor blue and waved, our earlier additions green); every later change is marked on top (additions violet, deletions red and struck).
- `manuscript_JDE_tracking_origin.pdf`: our revision against the coauthor's v1.1, with his deleted text shown.

The fixed base of the working view is `latex/overleaf_upload_2026-12-04/`; do not rebuild or overwrite that folder.

**Why:** the user reads and reviews in the tracked PDF, and the coauthors have the 2026-12-04 version, so changes must be visible against it. The user also expects new results to be written into the text so they appear there as tracked changes.

**How to apply:** edit `latex/manuscript_JDE.tex`, then `bash program/python/build_jde_all.sh` (add `bib` after a citation change); it builds the three PDFs, copies them to `D:\AI_share` and opens `manuscript_JDE_tracking.pdf`. If a new version is sent to the coauthors, ask whether the base should move to it. Related: [[feedback_open_pdf_in_preview]].
