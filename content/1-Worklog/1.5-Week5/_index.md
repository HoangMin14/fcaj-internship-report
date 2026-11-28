---
title: "Week 5 — Cognito: user pools, app clients and authentication flows"
date: 2026-11-25
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
translationKey: "worklog-week-5"
---

**Allocated period:** 12/10/2026 – 16/10/2026 (DD/MM/YYYY).  

### Week 5 Objectives:

- Understand Cognito User Pools, Identity Pools and token purposes.
- Connect frontend authentication concepts with the backend's local-user synchronisation flow.

### Tasks during this week:

| Day | Allocated date | Study / project activity | Output / verification point |
|---|---|---|---|
| Monday | 12/10/2026 | Study Cognito and User Pools for registration and sign-in. | Draw register → confirm → login and distinguish a Cognito identity from a local database user. |
| Tuesday | 13/10/2026 | Study Identity Pools, IAM roles and AWS credentials compared with JWTs. | Explain when an Identity Pool is needed; do not assume every User Pool application needs one. |
| Wednesday | 14/10/2026 | Review SPA/app-client settings, email sign-in, self-registration and required attributes. | Prepare settings for the TypeScript/CSS frontend + Spring Boot requirements using a lab pool. |
| Thursday | 15/10/2026 | Study return/callback URLs, hosted/managed login, OAuth and access/ID/refresh token differences. | Compare scheme, host, port and path; do not reuse a sample localhost port when the runtime differs. |
| Friday | 16/10/2026 | Consolidate the TypeScript/CSS frontend → Cognito → Spring Boot flow; observe/test a lab account and relate it to Auth Sync. | Explain Bearer tokens, local-user checks and unconfirmed-email, expired-token and incorrect-callback errors. |

### Week 5 Achievements:

- Understood User Pools for registration, account confirmation, sign-in and token issuance.
- Distinguished User Pools from Identity Pools and API JWTs from AWS resource-access credentials.
- Understood app-client choices, email sign-in, self-registration and required attributes in relation to project requirements.
- Distinguished access tokens, ID tokens and refresh tokens in the sign-in flow.
- Understood callback/redirect URL matching and how to check scheme, host, port and path during frontend integration.
- Described the TypeScript/CSS frontend → Cognito → Spring Boot flow and Auth Sync's role in linking cognitoSub with a local user.
- Established a basis for investigating unconfirmed-email, expired-token and incorrect-callback errors before implementing application authentication.
