---
title: "Week 7 — Learning, game sessions and progress"
date: 2026-11-25
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
translationKey: "worklog-week-7"
---

**Allocated period:** 26/10/2026 – 30/10/2026 (DD/MM/YYYY).  

### Week 7 Objectives:

- Implement learning/progress and the CHECKPOINT, FREE_PLAY and REVIEW game flows.
- Persist attempts and snapshots and support resume, cancellation, streaks and statistics.

### Tasks during this week:

| Day | Allocated date | Study / project activity | Output / verification point |
|---|---|---|---|
| Monday | 26/10/2026 | Complete learning/learning-progress APIs and user_progress writes; review the schema, sequences and upserts. | Persist progress by user/topic/vocabulary, preserve first_completed_at and keep CHECKPOINT scoring separate from per-word progress. |
| Tuesday | 27/10/2026 | Complete CHECKPOINT/FREE_PLAY/REVIEW session creation, question selection, letter shuffling and question/config/audioKey snapshots. | Keep session content/configuration fixed at creation; review active-session uniqueness and Admin edits to source content. |
| Wednesday | 28/10/2026 | Complete submit-attempt ownership, question order, letters/timeMs, correctness, attempt limits and session completion. | Persist valid attempts in session_attempts; use score snapshots and handle retries, excess attempts and invalid requests. |
| Thursday | 29/10/2026 | Complete resume and DELETE active-session cancellation, older-snapshot compatibility and renewed audio URLs. | Keep the current question/attempts on reload, preserve history on cancellation and avoid creating a new session only to renew a URL. |
| Friday | 30/10/2026 | Complete GET streak, progress and game-statistics; review ACTIVE status, date boundaries and aggregate queries. | Keep GET read-only and define statistics/streak rules; distinguish learning position, correctly answered words and passed checkpoints. |

**Main data:** `game_sessions`, `session_attempts`, `user_progress`, `user_topic_learning_progress` and `user_streaks`.

**Follow-up:** Edge cases deferred to V2 or awaiting confirmation are not automatically resolved by inclusion in this worklog.

### Week 7 Achievements:

- Completed learning and progress updates by user/topic/vocabulary and distinguished learning progress from CHECKPOINT rewards.
- Implemented CHECKPOINT, FREE_PLAY and REVIEW session creation, question selection and letter shuffling.
- Stored question, configuration and audio-key snapshots at session creation to preserve the data applied to an ongoing session.
- Completed attempt handling for ownership, current question, answer, remaining attempts and session completion, persisting every valid submission.
- Added resume and cancellation through DELETE active while preserving attempt history and restoring progress after reload.
- Provided streak, progress and game-statistics APIs for frontend summaries while keeping GET operations read-only.
- Identified edge cases for follow-up or V2; these outcomes do not replace retesting those cases.
