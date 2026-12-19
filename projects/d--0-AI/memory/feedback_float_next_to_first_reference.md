---
name: feedback_float_next_to_first_reference
description: Every table and figure goes right after the paragraph that first references it, pinned with [H]; appendix floats exempt (all papers)
metadata:
  type: feedback
---

Place each table and figure immediately after the paragraph that first references it, and pin it there with `[H]` (float
package) so LaTeX does not push it pages later. Appendix floats are exempt. Check with
`python "D:\Dropbox\AI\Claude Master\tools\float_placement.py" main.tex` (follows `\input{sections_*}`) and confirm in the
PDF that each float sits on the page of its first mention or the next one.

**Why:** the user stated it as a rule on 2026-12-18 (Governor and Border Emissions); floats drifting two pages from their
text make the paper hard to read.

**How to apply:** whenever adding or moving a table or figure in any manuscript, and before showing a compiled draft.
Related: [[feedback_show_fit_tables]].
