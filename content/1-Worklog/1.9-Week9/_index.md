---
title: "Week 9 — Negative testing and AWS backend deployment"
date: 2026-11-25
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
translationKey: "worklog-week-9"
---

**Allocated period:** 09/11/2026 – 13/11/2026 (DD/MM/YYYY).  

### Week 9 Objectives:

- Review invalid/edge cases and deploy the backend with appropriate compute, networking and workload permissions.
- Configure host/application monitoring and email-alert subscriptions.

### Tasks during this week:

| Day | Allocated date | Study / project activity | Output / verification point |
|---|---|---|---|
| Monday | 09/11/2026 | Run/review negative and regression tests for Auth/Game/Admin/audio/CORS; address validation, JWT and AWS errors and Maven tests failing to resolve DB_URL. | Record edge cases; the historical 265-case run reported 239 passes and 26 failed assertions; evaluate subsequent fix runs separately. |
| Tuesday | 10/11/2026 | Set up/review VPC, public subnet, route table, Internet Gateway, Security Group and backend connectivity. | Check EC2 routing, sources/ports and outbound connectivity to external services. |
| Wednesday | 11/11/2026 | Deploy EC2 with Amazon Linux/Corretto, an encrypted gp3 EBS root volume and an IAM role/instance profile for S3/Polly/Cognito. | Provide the backend host and workload permissions, check storage/capacity and keep access keys out of source. |
| Thursday | 12/11/2026 | Configure the JAR, systemd, EnvironmentFile/properties, database connectivity and start/restart/log procedures. | Operate the backend service according to the lab notes; identify the correct unit/runtime environment and check APIs/media after deployment. |
| Friday | 13/11/2026 | Integrate CloudWatch Agent, metrics/logs/alarms/dashboard and an SNS email subscription. | Check recent telemetry and alert configuration; a confirmed subscription alone does not prove email delivery. |

### Week 9 Achievements:

- Prepared a report of invalid/edge-case tests for Auth, Game, Admin and media; the recorded run contained 265 cases, 239 passes and 26 failed assertions at that time.
- Reviewed validation, JWT verification, AWS error classification, CORS and Maven-test environment settings, tracking each fix run separately.
- Set up/reviewed the VPC, public subnet, route table, Internet Gateway and Security Group for the EC2 backend.
- Deployed the backend on Amazon Linux/Corretto EC2 with an encrypted gp3 EBS root volume and IAM role/instance profile.
- Configured JAR execution through systemd and EnvironmentFile loading and checked database connectivity, APIs and post-deployment logs.
- Integrated CloudWatch Agent, metrics, logs, alarms/dashboard and SNS email subscription for observability and alerts.
- Identified remaining acceptance evidence: subscription confirmation alone does not prove alert delivery, and a single test run does not prove every failure was fixed.
