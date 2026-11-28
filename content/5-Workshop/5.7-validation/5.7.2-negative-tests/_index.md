---
title: "Error and authorization test evidence"
date: 2026-11-26
weight: 2
chapter: false
pre: " <b> 5.7.2. </b> "
translationKey: "workshop-5-7-2"
---

### Product test records
Use responses, Network/Swagger screenshots or test records already retained by the team for the deployed version. Each record should identify method, endpoint, input condition, HTTP status, response and time.

| Case to verify in the records | API-contract outcome |
|---|---|
| Protected API with missing or invalid JWT | 401 |
| Learner accessing an Admin-only feature | 403 |
| Locally BLOCKED account calling a business API | 403 |
| Missing/invalid required request fields | 400 |
| Reading a missing or inaccessible resource | Endpoint-specific contract; no other user's data disclosed |
| Rate limit or dependency failure | Backend-defined status and message |

This table is a checklist for existing records, not a statement that every case passed.

### JWT and error response
Use an existing 401 result showing the endpoint and response message. Redact tokens, cookies and identifying information.

{{< workshop-image file="5.7.2-unauthorised.png" alt="401 result from the test records" caption="Figure 5.7.2.1. 401 result from the test records" >}}

### Authorization and account state
Use an existing 403 result for a Learner accessing an Admin feature or a BLOCKED account calling a business API. State which condition is being demonstrated. Local BLOCKED behavior and Cognito disable behavior should be recorded separately according to the team's actual evidence.

{{< workshop-image file="5.7.2-forbidden.png" alt="403 result from the test records" caption="Figure 5.7.2.2. 403 result from the test records" >}}

### Missing evidence
Prefer retained records; clearly identify any image still missing. Further testing can be planned separately without blocking a serving account or changing roles/status for a report screenshot. Tie results to the submitted version, and label evidence from earlier versions.
