---
name: feedback-cpp-open-tracked-view
description: "Carbon Pricing Policy — after a build open the tracked PDF, not the clean manuscript_vJDE.pdf"
metadata:
  node_type: memory
  type: feedback
  originSessionId: e0f69bb2-3049-48e5-8b02-442ca6dd3b02
  modified: 2026-12-04T02:02:58.589Z
---

In the Carbon Pricing Policy project, after rebuilding do not open `latex/manuscript_vJDE.pdf`. Open the tracked version instead. User, 2026-12-04: "don't open the manuscript VJDE. I'm working on the tracking version, so just reopen the tracking version."

**Why:** the user reads and reviews in the tracked PDF; opening the clean one pulls them away from where they are working.

**How to apply:** `code -r latex/manuscript_vJDE_tracked_over_coauthor.pdf` after each build. My interpretation: "tracking version" means the view over the coauthor's copy (blue coauthor additions, green ours); the user did not name the file, so switch to `manuscript_vJDE_tracked.pdf` if they say so. Still copy all three PDFs to `D:\AI_share`. Related: [[feedback_open_pdf_in_preview]].
