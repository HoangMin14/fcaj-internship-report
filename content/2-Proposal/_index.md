---
title: "Proposal"
date: 2026-11-27
weight: 2
chapter: false
pre: " <b> 2. </b> "
translationKey: "proposal"
---

# Alphabet Universe

## An English vocabulary learning platform built around games on AWS

### 1. Executive summary

Alphabet Universe is a web platform that helps learners explore and remember English vocabulary through images, audio and letter-arrangement games. It provides topic-based learning, practice modes, personal progress, game history and a weekly leaderboard. Administrators maintain content, game settings and accounts directly through the website. The solution uses TypeScript and CSS for the frontend, Java Spring Boot for the backend and Amazon RDS for PostgreSQL for business data. AWS Amplify builds and hosts the frontend, Amazon EC2 runs the backend, and Amazon CloudFront provides an HTTPS API entry point. Amazon Cognito manages identities, Amazon S3 stores images/audio, and Amazon Polly generates English pronunciation. The proposal targets a complete demonstration product that can be handed over and developed further. Initial infrastructure prioritises a student team's budget while combining monitoring, alerts, remote administration and auditing to establish an AWS operating model.

### 2. Problem statement

*Current problem:* Static vocabulary lists often separate reading meanings, listening to pronunciation, practising recall and tracking progress. Learners lack a continuous experience, while content managers must maintain material across different places or depend on developers. The team also needs a stable deployment environment, authentication, media storage and centralised data. Incident detection, access control and cost management are necessary for an application that can be handed over and used.

*Solution:* Build a unified application with **Learner** and **Admin** roles. Learners study topics, listen to pronunciation, play and review personal results. Administrators manage topics, vocabulary, accounts, game settings and configuration audit history. The game has three modes: **CHECKPOINT** assesses a batch of 5 words and may award configurable points; **FREE_PLAY** supports open practice; **REVIEW** supports revision. FREE_PLAY and REVIEW do not award checkpoint points. Questions and configuration are saved per session so resumed games retain their content.

*Benefits and investment value:* The platform combines learning and practice in one experience and gives learners a record of their activity. Centralised content and configuration reduce source-code changes for routine updates. AWS identity, storage and database services help the team focus on application logic while building deployment and operations capability. Investment value is assessed through feature completeness, content reuse and operational quality. Vocabulary retention and time savings require user testing; no unverified improvement percentage or payback period is promised.

### 3. Solution architecture

Alphabet Universe combines an EC2-hosted application server with managed AWS services. The Amplify frontend communicates with the backend through CloudFront. The backend implements business logic, connects privately to RDS, and integrates Cognito, S3 and Polly for identity and media. The backend and RDS use **us-east-1 — N. Virginia**. Amplify is currently managed in **ap-southeast-2 — Sydney**. CloudFront operates at the global distribution layer.

{{< proposal-image file="architecture-overview.png" alt="Overall Alphabet Universe architecture on AWS" caption="Figure 1. Alphabet Universe solution architecture." >}}

*AWS services used*

- **AWS Amplify:** build and host the frontend written in TypeScript and CSS from GitHub.
- **Amazon CloudFront:** HTTPS API entry point without caching personal business responses.
- **AWS WAF:** a CloudFront-associated web ACL for observing traffic and developing request-filtering policies.
- **AWS IAM:** member permissions and the backend role/instance profile.
- **Amazon Cognito:** registration, login, tokens and Google identity federation.
- **Amazon Polly:** generate English vocabulary pronunciation as MP3.
- **Amazon S3:** store images/audio and maintain a separate audit-log bucket.
- **Amazon EC2:** run the Java Spring Boot REST API.
- **Amazon EBS:** store the EC2 operating system and application.
- **Amazon VPC:** separate application/database subnets, control connectivity, and route EC2-to-S3 traffic in the same Region through an **S3 Gateway Endpoint**, without requiring a NAT Gateway for this S3 access path.
- **Amazon RDS for PostgreSQL:** persist local users and learning/game business data.
- **AWS Systems Manager:** administer EC2 using Session Manager and Run Command.
- **Amazon CloudWatch:** observe logs, metrics and resource health.
- **Amazon SNS:** deliver operational alerts by email.
- **AWS CloudTrail:** investigate AWS administration activity and deliver audit logs to S3.

*Component design*

- **Frontend:** Learner/Admin screens built with TypeScript and CSS; Amplify automatically builds/deploys from GitHub.
- **Backend:** Spring Boot on one EC2 instance in a public subnet implements APIs, authorisation and business rules.
- **Identity:** Cognito manages sign-in and tokens; PostgreSQL stores local roles, status and profiles. Google is a federated identity provider.
- **Database:** private Single-AZ RDS uses a DB subnet group covering two private subnets in two AZs. Those subnets do not imply a standby is deployed.
- **Media:** the backend generates audio with Polly and saves it to S3. Browsers replay existing files through issued URLs rather than synthesising speech again on every click.
- **Learning/game data:** PostgreSQL stores content, progress, sessions, attempts, weekly scores, streaks and configuration. Snapshots keep session questions and settings stable.
- **Operations:** Systems Manager enables administration; CloudWatch/SNS provide observation and alerts; CloudTrail offers Event history and Trail delivery to S3.
- **External integrations:** Google supports federated sign-in; Merriam-Webster supports IPA lookup.

RDS infrastructure is present; Supabase retirement follows data-migration and backend acceptance checks. WAF currently observes traffic. CloudFront reaches the EC2 origin over HTTP 8080; restricting direct origin access and completing TLS are improvement items before handover.

### 4. Technical implementation

*Implementation phases*

The project is organised into four phases:

1. **Research and design:** define users, features, the data model and AWS architecture.
2. **Feasibility and budgeting:** select EC2/RDS sizing, media storage, authentication and operating-cost assumptions.
3. **Development and integration:** complete frontend/backend, learning/game/Admin functions, Cognito, S3 and Polly; agree on the team API contract.
4. **Testing, deployment and completion:** validate normal and failure cases, migrate to RDS, integrate public environments, establish monitoring and prepare handover.

*Technical requirements*

- **Frontend:** TypeScript and CSS, REST API integration, login-state handling and learning/game media/results.
- **Backend:** Java Spring Boot, Spring Security, Maven and Controller–Service/Impl–Repository layers.
- **Data:** PostgreSQL constraints, indexes and transactions; correct progress/scoring and duplicate-write protection under concurrency.
- **AWS integration:** AWS SDK for Java, role-based workload permissions and environment settings separate from source code.
- **Security:** JWT/local-status checks, Learner/Admin authorisation, environment-specific CORS/callbacks and completed origin-access/TLS controls.
- **Operations:** systemd, logs/metrics, email alerts, backups and recovery testing.

Acceptance covers invalid sign-in, insufficient permissions, blocked accounts, invalid requests, ended game sessions, missing audio and dependency failures. Resource-creation instructions, configuration fields, commands and step-by-step validation belong in the Workshop.

### 5. Roadmap and milestones

| Phase | Planned period | Deliverable |
|---|---|---|
| Foundations and design | 14 September–16 October 2026 | AWS foundations, functional scope and architecture model |
| Product development | 19 October–6 November 2026 | Authentication, learning/game, administration, statistics and media integration |
| Deployment and integration | 9–20 November 2026 | EC2 backend, Amplify frontend, HTTPS API, monitoring and audit |
| Database migration and improvements | 23–27 November 2026 | RDS, migration validation, origin-access controls and backups |
| Acceptance and handover | 30 November–4 December 2026 | End-to-end demo, tests, documentation and Workshop |

This is the project roadmap; completion is confirmed against actual results. FE owns the experience/API integration, BE owns business logic/data, DevOps owns infrastructure/operations, and the team collaborates on testing and acceptance.

### 6. Budget estimate

The budget follows the team's [AWS Pricing Calculator](https://calculator.aws/) estimate, preserving the service rows and settings shown in the three cost screenshots. Settings in this section describe **the Calculator estimate**, not a claim that every setting has been changed in the deployed environment.

*Assumptions and scope*

- **Regions:** most services use `us-east-1 — N. Virginia`; Amplify uses `ap-southeast-2 — Sydney`.
- **Runtime:** EC2 and RDS use On-Demand with **100% monthly utilisation**, referenced to **730 hours/month**.
- **Users:** **100 monthly active users (MAUs)** in Cognito, with no M2M traffic or multi-region replication in the estimate.
- **Media:** **5.5 GB of S3 Standard storage**, **5,000 PUT/COPY/POST/LIST** and **100,000 GET/SELECT/other requests**, without S3 Select usage.
- **API protection:** CloudFront uses **Pay-as-you-go**; WAF has **one web ACL**, **three AWS Managed Rule Groups** and an assumed **100,000 requests/month**.
- **Monitoring:** the Calculator currently contains **two CloudWatch rows**, retained so the proposal matches the evidence and estimate total.
- **Currency:** USD; the amounts below are AWS-displayed monthly costs, excluding taxes.

*Infrastructure costs*

- Amazon EC2: USD 16.46/month (`t3.small`, Linux, 2 vCPUs, 2 GiB RAM, 730 hours, including 16 GB EBS).
- Amazon EBS: included in EC2 (16 GiB gp3, 3,000 IOPS, 125 MiB/s).
- Amazon VPC: USD 3.65/month (1 public IPv4, 730 hours).
- Amazon RDS for PostgreSQL: USD 13.98/month (`db.t4g.micro`, 2 vCPUs, 1 GiB RAM, Single-AZ, 20 GB gp2).
- AWS Amplify: USD 1.77/month (Standard build: 8 GB RAM/4 vCPUs, 100 build minutes, 1 GB storage, 5 GB transfer).
- Amazon CloudFront: USD 0.00/month (zero billable requests/Internet transfer, 0.01 GB to origin).
- AWS WAF: USD 8.06/month (1 web ACL, 3 Managed Rule Groups, 100,000 requests).
- Amazon S3: USD 0.19/month (5.5 GB Standard, 5,000 PUT/COPY/POST/LIST, 100,000 GET/other requests).
- Amazon Cognito: USD 0.00/month (100 monthly active users).
- Amazon Polly: USD 0.16/month (Neural, 1,000 requests × 10 characters).
- Amazon CloudWatch — row 1: USD 0.60/month (2 metrics).
- Amazon CloudWatch — row 2: USD 1.40/month (2 metrics, 1 GB logs, 3 standard alarm metrics).
- AWS CloudTrail: USD 0.10/month (1 Trail, 100,000 S3 data events).
- Amazon SNS: USD 0.00/month (100 requests, 100 emails).
- AWS Systems Manager: no separate charge in the estimate (Session Manager and Run Command on EC2).
- AWS IAM: no separate charge in the estimate (roles and policies).

*AWS Pricing Calculator totals*

| Item | Cost |
|---|---:|
| Upfront cost | **USD 0.00** |
| Monthly cost | **USD 46.37** |
| Total 12 months cost, including upfront cost | **USD 556.44** |

These totals preserve the AWS display, including **both CloudWatch rows** and **Polly Neural**. Actual charges depend on usage, benefits and taxes. The 12-month amount projects the same configuration; it is not a fixed-price guarantee or an upfront commitment.

{{< proposal-image file="budget-estimate-01.png" alt="AWS Pricing Calculator: Alphabet Universe totals and first service rows" caption="Figure 2. AWS cost estimate." >}}

{{< proposal-image file="budget-estimate-02.png" alt="AWS Pricing Calculator: Alphabet Universe service costs continued" caption="Figure 3. AWS cost estimate." >}}

{{< proposal-image file="budget-estimate-03.png" alt="AWS Pricing Calculator: CloudTrail, CloudWatch and SNS on page 2" caption="Figure 4. AWS cost estimate." >}}

*Cost optimisation*

During subsequent operations, the team will review Polly engines, metric counts, retention, snapshots, data transfer and estimate rows against the deployed configuration. Reusing S3 MP3s, sizing EC2/RDS from measured demand and reviewing Billing support cost control. The budget above records the current team estimate.

*Development and hardware costs*

Version 1 uses existing team computers and equipment, with no dedicated hardware purchase proposed. The Calculator excludes labour, a custom domain, third-party API fees and any Supabase costs that remain during migration.

### 7. Risk assessment

*Risk matrix*

The following qualitative assessment applies to the current demonstration configuration:

| Risk | Impact | Likelihood | Mitigation |
|---|---|---|---|
| EC2 or Single-AZ RDS failure | High | Medium | Monitor with CloudWatch; define restart/restore procedures and verify backup recovery |
| Data loss or inconsistency during Supabase-to-RDS migration | High | Medium | Back up before cutover; compare tables, row counts, constraints, sequences and business records |
| Direct EC2:8080 access bypasses CloudFront/WAF, or origin traffic uses HTTP | High | Medium | Restrict origin access, complete TLS, and test CloudFront and direct paths |
| Local BLOCKED status and Cognito enable/disable status diverge | High | Medium | Enforce local checks on protected APIs, report AWS failures clearly and allow controlled synchronisation retries |
| Concurrent requests duplicate scores, progress or checkpoint outcomes | High | Medium | Use transactions and suitable locks/constraints; prevent repeated completion and test concurrency |
| Missing audio, expired S3 URLs or dependency failures | Medium | Medium | Reuse existing media, renew URLs when needed, and apply timeouts and clear errors |
| Exposed credentials or overly broad IAM permissions | High | Low | Use workload roles, keep secrets outside source control, review access and redact sensitive screenshots/logs |
| Requests, logs, snapshots or paid features exceed the budget | Medium | Medium | Review Billing, proposed budget alerts, retention, resources and Calculator assumptions |

*Mitigation strategy*

- **Data protection:** maintain backups and test restoration; retire the old database only after migration acceptance.
- **Access security:** enforce least privilege and JWT/role/status checks; evaluate WAF rules before moving from Monitor/Count to blocking.
- **Business correctness:** test invalid input and concurrent requests alongside happy paths; completed sessions must not receive duplicate rewards.
- **Operations and cost:** use logs, metrics and alerts to identify faults; increase capacity or availability when measurements justify it.

*Contingency plan*

If a new release fails, the team can return to a verified application version and restore an appropriate database backup. Reverting to the old database after cutover must reconcile new writes. If Polly or IPA lookup is temporarily unavailable, use stored media/data and clearly identify affected functionality. When EC2 or RDS is unavailable, investigate alerts and data integrity before recovery; the current Single-AZ configuration must not be described as automatic failover.

### 8. Expected outcomes

*Technical improvements*

- Complete a vocabulary-learning platform with **Learner** and **Admin** roles, a frontend built with TypeScript and CSS, and consistent Java Spring Boot APIs.
- Enable topic-based study, English pronunciation, CHECKPOINT/FREE_PLAY/REVIEW, session resumption, history, progress, statistics, streaks and the weekly leaderboard.
- Let administrators manage topics, vocabulary, accounts, configuration and audit history; snapshot session settings so later configuration changes do not alter games already in progress.
- Persist business data in RDS PostgreSQL, store media separately on S3 and reuse Polly-generated MP3s.
- Operate the EC2 backend with IAM roles, Systems Manager, CloudWatch, SNS and CloudTrail.

*Acceptance criteria*

| Area | Outcome to verify |
|---|---|
| Integration | Sign-in → study/listen → create or resume a game → submit → review results works across deployed components |
| Game rules | Award points only for eligible checkpoint completion; FREE_PLAY/REVIEW do not award checkpoint points; rewards are not duplicated |
| Authorisation | Users cannot read/change another account's data; only valid Admins access Admin APIs; blocked accounts are rejected according to the business rules |
| Data | Progress, attempts, sessions, weekly scores and configuration survive restarts; migration is checked before Supabase retirement |
| Media and errors | Images/audio work; expired URLs, missing input, invalid tokens and AWS failures receive clear handling |
| Operations | Team members can access EC2 through SSM, inspect logs, check alarms/email and perform a recovery exercise |
| Handover | Architecture, three cost-estimate screenshots, functional/API documentation and Vietnamese/English Workshop material support maintenance |

*Long-term value*

Alphabet Universe provides a foundation for expanding learning content, improving the experience through user feedback, automating deployment and increasing resilience as demand grows. It also builds FE–BE–DevOps collaboration experience from design to AWS operations. Vocabulary-retention benefits will be assessed through user testing rather than an unmeasured improvement percentage.
