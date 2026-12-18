---
name: no-big-dropbox-downloads
description: Never open/download large files from the shared Dropbox TradeAndEmission folder; use local data in D:\0. Research Data first, ask before any big download
metadata:
  type: feedback
---
Do not download big data from the Dropbox folder (`D:\Dropbox\TradeAndEmission`). Look first for a local version in `D:\0. Research Data` (start with `DATA_CATALOGUE.md`). If a very big file is needed, ask before downloading it.
**Why:** the user said on 2026-12-17 that many of these datasets already exist locally.
**How to apply:** Dropbox files can be online-only, so reading or listing a zip, or a recursive grep, can trigger a download. Check the file attributes first (Offline / RecallOnDataAccess) and skip those.
