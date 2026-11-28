---
title: "Week 8 — Results, administration and Google Login"
date: 2026-11-25
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
translationKey: "worklog-week-8"
---

**Allocated period:** 02/11/2026 – 06/11/2026 (DD/MM/YYYY).  

### Week 8 Objectives:

- Complete weekly scores, game history and administrative configuration/audit flows.
- Integrate account blocking and Google Login while preserving verification boundaries.

### Tasks during this week:

| Day | Allocated date | Study / project activity | Output / verification point |
|---|---|---|---|
| Monday | 02/11/2026 | Complete weekly leaderboard/weekly_scores and game-history list/detail; join snapshots with attempts, pagination and user ownership. | Include per-session/per-word history and unanswered questions; count eligible weekly results and use BIGINT/Long for totals. |
| Tuesday | 03/11/2026 | Complete global/topic game-config GET/PUT/reset overrides, key/value/description validation and fallback. | Allow Admin configuration through the web/API; preserve existing session snapshots and global defaults when resetting overrides. |
| Wednesday | 04/11/2026 | Complete audit tables/triggers, actor/operation context and audit list/detail APIs; standardise the frontend contract. | Record before/after, time and actor; apply no-op rules and rollback on audit failure; review JSONB and pagination limits. |
| Thursday | 05/11/2026 | Complete Admin GET users/PATCH status, Cognito AdminDisableUser/AdminEnableUser, ActiveUserFilter and IAM error handling. | Block local BLOCKED users, avoid false 200 responses on AWS failure and allow same-status retries to reconcile the correct User Pool. |
| Friday | 06/11/2026 | Implement Google Login through Cognito + PKCE, auth/google, Sync and the frontend contract; review callbacks, scopes, tokens and errors. | Provide V2 and mock regression coverage; distinguish token exchange from sign-in completion after Sync and mocks from live Google E2E. |

### Week 8 Achievements:

- Completed the weekly leaderboard and weekly_scores write path and aligned PostgreSQL BIGINT totals with Java Long.
- Added paginated game history and session details by joining question snapshots with session_attempts, including unanswered questions.
- Completed global/topic configuration, required descriptions, fallback and override resets while preserving older session snapshots.
- Added configuration-audit tables/triggers, actors, before/after data and read APIs, with no-op and audit-failure rollback rules.
- Completed Admin user listing/blocking/unblocking with AdminDisableUser/AdminEnableUser, backend BLOCKED checks and IAM/AWS reconciliation handling.
- Implemented Cognito authorization-code + PKCE Google Login under the V2 frontend contract, with mock regression coverage and integration documentation.
- Distinguished mock-test success from live Google Login acceptance; end-to-end verification remains a separate step.
