---
title: "Week 10 — Operations, deployed integration and handover"
date: 2026-11-25
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
translationKey: "worklog-week-10"
---

**Allocated period:** 16/11/2026 – 20/11/2026 (DD/MM/YYYY).  

### Week 10 Objectives:

- Operate EC2 through Systems Manager and audit AWS activity through CloudTrail.
- Connect deployed frontend/backend access and prepare architecture and RDS-migration handover.

### Tasks during this week:

| Day | Allocated date | Study / project activity | Output / verification point |
|---|---|---|---|
| Monday | 16/11/2026 | Use Systems Manager managed nodes/Agent, Session Manager and Run Command to inspect EC2 and the backend. | Provide management/command access and review service/log status; SSM usage alone does not prove SSH rules were removed. |
| Tuesday | 17/11/2026 | Use CloudTrail Event history and Trail → S3 audit logs and review scope/retention. | Keep both confirmed capabilities, distinguish AWS API auditing from app/SQL logs and record the 90-day regional management-event history. |
| Wednesday | 18/11/2026 | Coordinate Amplify/GitHub frontend deployment and configure/review CloudFront for the EC2 API: origin, viewer HTTPS, methods and caching. | Serve the frontend through Amplify and the HTTPS API through CloudFront; the origin uses HTTP 8080, not end-to-end HTTPS. |
| Thursday | 19/11/2026 | Update deployed frontend/CORS/OAuth-callback environment settings; check preflight/login, investigate 504s and prepare EBS/SNS email verification. | Record HTTP/preflight 200 and confirmed deployed login; verify Google E2E/alert email separately and avoid asserting a 504 root cause without logs. |
| Friday | 20/11/2026 | Complete architecture and handover/introduction documentation; prepare the RDS migration/rollback runbook and architecture-update guidance. | Describe links 01–22 and the target architecture; prepare migration for Monday of week 11 without marking it complete. |

### Week 10 Achievements:

- Used Systems Manager Session Manager/Run Command to administer EC2 and inspect backend service/log status.
- Confirmed use of both CloudTrail Event history and a Trail delivering logs to S3, distinct from application logs in CloudWatch.
- Coordinated frontend Amplify deployment connected to GitHub for automatic builds/deployments.
- Used CloudFront as the HTTPS entry point for the EC2 API and accurately distinguished viewer HTTPS from origin HTTP 8080.
- Updated/reviewed CORS, frontend URL and Cognito callback settings for the deployed frontend, with recorded HTTP/preflight 200 and deployed-login confirmation.
- Completed architecture diagrams, connection descriptions and handover documentation explaining service responsibilities.
- Prepared the Supabase-to-RDS migration runbook, verification and rollback steps; Google E2E, alert email and database cutover remained subject to actual verification.
