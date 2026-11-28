---
title: "Week 6 — Project authentication, content and media"
date: 2026-11-25
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
translationKey: "worklog-week-6"
---

**Allocated period:** 19/10/2026 – 23/10/2026 (DD/MM/YYYY).  

### Week 6 Objectives:

- Develop Cognito authentication, profile synchronisation and content-management APIs.
- Integrate S3 images, Polly audio and IPA lookup for frontend consumption.

### Tasks during this week:

| Day | Allocated date | Study / project activity | Output / verification point |
|---|---|---|---|
| Monday | 19/10/2026 | Develop Amazon Cognito authentication APIs: register/confirm, login, forgot/reset, refresh and resend; handle validation, exceptions and challenges. | Define appropriate requests/responses and errors; prevent error dispatch from masking an invalid reset as 401; distinguish public/protected endpoints. |
| Tuesday | 20/10/2026 | Complete Sync, GET/PATCH profile, JWT validation, status and email-conflict handling; organise Service + Impl and Cognito–DB locking/transactions. | Link local users by cognitoSub, preserve role/status, handle timeouts and unchanged names, and prevent Sync from overwriting newer profile data. |
| Wednesday | 21/10/2026 | Complete Learner/Admin topic APIs, soft delete/restore and Amazon S3 image uploads. | Store object keys in the database and return presigned URLs; validate multipart requests, file type/size and Admin access. |
| Thursday | 22/10/2026 | Complete vocabulary operations and Amazon Polly: English word → JOANNA/STANDARD → MP3 returned to backend → S3 upload. | Store audio keys and handle synthesis failures; distinguish generating an audio file from each learner playback. |
| Friday | 23/10/2026 | Complete IPA lookup, per-topic missing-audio backfill and audioUrl fields for learning/game; review the frontend contract. | Use the appropriate provider/key/JSON; handle text/plain and upstream failures; match each URL/file to its vocabulary and support additional topics. |

**Services/components:** Cognito, S3, Polly, Merriam-Webster, Spring Security and PostgreSQL/Supabase.

### Week 6 Achievements:

- Developed Cognito authentication APIs for registration/confirmation, login, password recovery/reset, token refresh and confirmation-code resend.
- Added authentication validation/error classification and separated public endpoints from JWT-protected endpoints.
- Completed Cognito–PostgreSQL profile synchronisation by cognitoSub while preserving role/status and handling email conflicts.
- Completed Learner/Admin topic APIs, soft delete/restore and Amazon S3 image uploads.
- Integrated Polly English vocabulary audio using JOANNA/STANDARD, storing MP3 files in S3 and object keys for retrieval.
- Added audioUrl fields for learning/game screens and per-topic missing-audio generation so the frontend can provide pronunciation playback.
- Completed IPA lookup and provider/response-format error handling and prepared the frontend media contract.
