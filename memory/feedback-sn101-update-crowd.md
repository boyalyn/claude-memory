---
name: feedback-sn101-update-crowd
description: When SN101 crowd-structure findings change, update the snapshot-rebuilt crowd (crowd2.py / judge /snapeval) and re-check conclusions
metadata:
  type: feedback
---

Keep the rebuilt crowd used for scoring (boya-server ~/lab/subnets/sn101-mvp/crowd2.py, judge_service /snapeval, experiment_log/analysis/score_any.py) in sync with what we learn about the real crowd.

**Why:** 2026-10-18 the user reminded "我们的重建人群记得更新" after we found the crowd is two fixed-answer groups (BC ~137, G2 ~100-110); the old rebuild still used random quota picks.
**How to apply:** after any new finding about how real miners tag (group sizes, co-occurrence, variants), update the rebuild, keep the old mode selectable, re-score the key comparisons under both, and note the cutover time for live snap_eval rows. Project details in [[project-sn101-prep]].
