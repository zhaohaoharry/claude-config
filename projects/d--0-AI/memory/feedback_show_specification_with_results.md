---
name: show-specification-with-results
description: every regression result shown to the user comes with the exact regression that produced it
metadata:
  type: feedback
---

Whenever regression results are reported (chat, tables, notes), state the regression first: the unit of observation and sample, the outcome, every right-hand-side variable with its definition and units, the fixed effects, the clustering, N, and which regression each reported coefficient comes from (never mix columns from different regressions without saying so). Then say in one sentence what the coefficient compares.

**Why:** Hao Zhao, 2026-12-28/29, Governor and Border Emissions: "every time you show me this regression results, you need to show me what do you run. Otherwise, I don't understand what the coefficients are" and "I cannot check your work."

**How to apply:** all projects. Write the equation in plain text in chat (no LaTeX). Related: [[feedback_show_fit_tables]], [[feedback_answer_in_chat]].

Repeated 2026-12-29 after a table was shown with only a one-line description: the specification must be written out as an explicit equation for EVERY table in the reply (each table its own equation, sample, N, variable definitions), placed directly above that table. A sentence such as "Regression: Y = Border + ln(density) + FE" buried in the text, or a pointer to an earlier message, does not count.
