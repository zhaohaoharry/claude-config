---
name: feedback-cpp-open-tracked-view
description: "Carbon Pricing Policy — two JDE files in latex/ since 2026-12-14: manuscript_JDE (clean) and manuscript_JDE_tracking (changes against the clean base of 2026-12-14); open the tracking PDF after each build"
metadata:
  node_type: memory
  type: feedback
  originSessionId: e0f69bb2-3049-48e5-8b02-442ca6dd3b02
  modified: 2026-12-14T10:46:18.169Z
---

In the Carbon Pricing Policy project, after rebuilding do not open the clean PDF. Open the tracked working view instead. User, 2026-12-04: "don't open the manuscript VJDE. I'm working on the tracking version, so just reopen the tracking version."

Updated 2026-12-14 (user): "we have a clean version, and then you make the changes over the complete clean version with tracking ... just keep these two versions in the main folder. So it's a manuscript and manuscript tracking." The project now keeps two files in `latex/`:
- `manuscript_JDE.tex` / `.pdf`: the source that gets edited, and the clean copy.
- `manuscript_JDE_tracking.tex` / `.pdf`: the working view. The base is the clean manuscript of 2026-12-14, all black; every later change is marked (additions blue, deletions red and struck).

The fixed base is `latex/base_2026-12-14/` (manuscript and its number files); do not rebuild or overwrite it. The earlier views (changes since the version sent 2026-12-04 with the coauthor's text colored, the view with deletions, the comparison with the coauthor's v1.1, and the v1.1 files themselves) are in `latex/archive/views_20261214/`; their build scripts (`build_since_sent.py`, `build_jde_tracked.py`, `build_coauthor_views.py`) are no longer called and would need the v1.1 files moved back to run.

**Why:** the user reads and reviews in the tracked PDF. On 2026-12-14 all earlier changes were accepted as the new clean version, so only changes from that point should be marked.

**How to apply:** edit `latex/manuscript_JDE.tex`, then `bash program/python/build_jde_all.sh` (add `bib` after a citation change); it builds the two PDFs with `build_jde_tracking.py`, copies them to `D:\AI_share` and opens `manuscript_JDE_tracking.pdf`. If the user says "clean" again or sends a new version to the coauthors, ask whether the base should move (interpretation, mine: that means a new `latex/base_<date>/` snapshot). Related: [[feedback_open_pdf_in_preview]].
