---
name: cheap-models-for-record-review
description: "Same-firm review and similar simple yes/no judging goes to Haiku, after rules settle what they can; never to the session's top model"
metadata:
  type: feedback
---

For simple bulk judgments (are these two records the same firm?), settle everything possible with programmed rules first, then send only undecided cases to the cheapest model that passes a pilot on already-judged cases. Compact the case text and use an agent type that does not load CLAUDE.md (Explore).

**Why:** on 2026-12-16 the user's 5-hour limit was exhausted by 95 Opus reviewers on 18,986 cases, most of which rules could settle; the user said to use a cheaper model and design the process to save tokens. Haiku 5.5 matched earlier verdicts 98% (ASIF) and 87% (cross-dataset), no worse than Sonnet.
**How to apply:** say the expected scale before launching many agents. Haiku is too lenient when names differ, so require field support before a Haiku SAME joins records. See [[firm-matching-accuracy]].
