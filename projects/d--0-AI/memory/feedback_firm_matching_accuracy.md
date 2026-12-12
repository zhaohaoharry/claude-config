---
name: feedback_firm_matching_accuracy
description: "Firm matching (ASIF/CESD/customs/registration) — exact rules may settle a link; fuzzy scores only propose candidates, which Claude reviews; outlier output/industry/location changes re-open links"
metadata:
  node_type: memory
  type: feedback
  originSessionId: 926ba290-bf56-41ee-ae49-101e1fefd80a
  modified: 2026-12-12T05:36:15.330Z
---

In firm-level record linkage (cross-year panels and cross-dataset matches), only credible exact rules settle a link on their own (e.g. same organization code and same county). A fuzzy string score (e.g. matchit ≥ 0.7) never settles a link: it only proposes candidates, and every candidate not passing an exact rule is judged by Claude on name, organization code, location, industry, legal representative and founding year together. Only near-identical strings may skip review, and those are still sampled. Implausible changes over time (output/sales/employment jumps, industry or county changes) flag even accepted links for re-review and possible splitting.

**Why:** the user's goal is very accurate matching that many projects reuse; loose fuzzy thresholds created false matches in their old TradeAndEmission code.

**How to apply:** store rule, score, review verdict and flags on every link; build lives in `D:\0. Research Data\1. Firm\China Firm Panel Build\` (see docs/PLAN.md). Related: [[research_data_repository]].
