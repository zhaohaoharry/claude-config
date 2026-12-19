---
name: use-unified-firm-match
description: For any firm-level analysis, use the user's cleaned CESD-ASIF-customs match (China Firm Panel Build), not new matching
metadata:
  type: feedback
---
Do not build new firm matches (name matching, etc.). Use the cleaned matching data the user generated on 2026-12-17: `D:\0. Research Data\1. Firm\China Firm Panel Build\output\` (`unified_firm_id`, `xwalk_cesd_asif`, `xwalk_customs_asif`, `cesd_plant_panel`, `customs_firm_panel`, `asif_firm_panel`; documented in `docs\CESD_CUSTOMS_UNIFIED_README.md`).
**Why:** the user said on 2026-12-18 that this is the dataset to use for analysis from now on.
**How to apply:** exception: to replicate the coauthors' published PLEI, use their own estimation files (`ProdEmisInten_*`, their firm-level panel), because the replication target is built on their sample. Say which sample each result uses. Related: [[no-big-dropbox-downloads]].
