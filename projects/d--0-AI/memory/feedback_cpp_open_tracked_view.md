---
name: feedback-cpp-open-tracked-view
description: "Carbon Pricing Policy — only two JDE files in latex/ and D:\\AI_share: manuscript_JDE (clean) and manuscript_JDE_tracking (additions colored, deletions dropped at each 'clean'); open the tracking PDF after each build"
metadata:
  node_type: memory
  type: feedback
  originSessionId: e0f69bb2-3049-48e5-8b02-442ca6dd3b02
  modified: 2026-12-14T15:51:06.521Z
---

In the Carbon Pricing Policy project, after rebuilding do not open the clean PDF. Open the tracked working view instead. User, 2026-12-04: "don't open the manuscript VJDE. I'm working on the tracking version, so just reopen the tracking version."

**Two files only** (user, 2026-12-14): "we have two copies, a manuscript and a manuscript tracking ... in the LaTeX folder, we only have these two versions of the text file, and they also only sync the two versions to me in the share folder."
- `latex/manuscript_JDE.tex` / `.pdf`: the source that gets edited, and the clean copy.
- `latex/manuscript_JDE_tracking.tex` / `.pdf`: the working view against the base `latex/base_2026-12-14/` (fixed, never overwritten).
Do not leave extra views (`_adds`, `_last`, comparisons) in `latex/` or in `D:\AI_share`. If a one-off view is needed, build it, send it, then move it to `latex/archive/`.

**"Clean"** (user, 2026-12-14: "when i say clean, I mean drop the deletion, but keep the colored add"): the tracking view drops every deletion made so far and keeps every addition since the base in color. Deletions made after the clean show in red until the next clean. Done with `bash program/python/build_jde_all.sh clean`, which saves the current manuscript and number files as `latex/base_2026-12-14/clean_point/`; a deletion is dropped when the same deleted text is also a deletion between the base and the clean point. "Clean" never moves the base. A clean of the whole paper was done on 2026-12-14.

**Why:** the user reads and reviews in the tracked PDF and wants one view, with the additions visible and the accepted deletions gone.

**How to apply:** edit `latex/manuscript_JDE.tex`, then `bash program/python/build_jde_all.sh` (add `bib` after a citation change, `clean` when the user says clean); it builds the two PDFs, copies them to `D:\AI_share` and opens `manuscript_JDE_tracking.pdf`. If the user sends a new version to the coauthors, ask whether the base should move (interpretation, mine: a new `latex/base_<date>/` snapshot). Related: [[feedback_open_pdf_in_preview]].
