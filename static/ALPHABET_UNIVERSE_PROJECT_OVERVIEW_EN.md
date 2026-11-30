# Alphabet Universe — Project overview

Alphabet Universe is a web application for learning English vocabulary through images, audio and letter-arrangement games. This document describes the problem, proposed solution, end-to-end workflow, optional improvements and project costs.

## 1. Problem statement

Static vocabulary lists often separate content, pronunciation, practice and progress tracking. Learners need a unified experience for studying topics, listening to English pronunciation, arranging shuffled letters into words and reviewing their results.

Administrators need to maintain topics, vocabulary, images, audio and game rules through the website. Settings such as attempt limits and rewards require centralised management and an audit history, while sessions already in progress must retain their original rules.

The project addresses the following technical requirements:

- Authenticate users and enforce the two application roles, **Learner** and **Admin**, including restrictions on blocked accounts.
- Persist sessions, attempts, progress and scores so learners can resume after refreshing the page.
- Provide images and audio for learning, games and review, while reusing existing audio files.
- Connect the HTTPS frontend to the deployed backend and provide logs, alerts and an AWS activity history for operations.
- Maintain infrastructure appropriate for a demonstration project and make its costs visible.

## 2. Proposed Solution

Build a platform with a **TypeScript and CSS** frontend, a **Java Spring Boot** backend and **PostgreSQL on Amazon RDS**, following the team's architecture. The backend uses Controller–Service/Impl–Repository layers and exposes learning, game and administration functions through REST APIs.

### 2.1. Users and capabilities

| Actor | Capabilities |
|---|---|
| **Learner** | Register/sign in, study topic-based vocabulary, listen to pronunciation, play and resume games, view progress, history, statistics, streaks and the weekly leaderboard |
| **Admin** | Manage topics/vocabulary, generate missing audio, manage Learners, block/unblock accounts, edit game configuration and inspect configuration audit history |
| **Operator** | Deploy and administer EC2, inspect logs/metrics, investigate alerts, check backups and review AWS activity; this is an operational responsibility rather than a third application role |

### 2.2. Architecture and AWS services

| Component | Services | Application in the project |
|---|---|---|
| Frontend | **AWS Amplify** | Build and host the TypeScript and CSS frontend, connected to GitHub for automatic builds/deployments from the main branch |
| API and networking | **Amazon CloudFront, AWS WAF, Amazon EC2, Amazon EBS, Amazon VPC** | CloudFront provides HTTPS for the API; WAF is associated with the distribution; Spring Boot runs on EC2 in a public subnet; EBS stores the operating system/application; VPC organises subnets and Security Groups |
| Identity and AWS permissions | **Amazon Cognito, AWS IAM** | Cognito manages sign-in and Google federation; IAM grants permissions to members and the EC2 workload |
| Database | **Amazon RDS for PostgreSQL** | Store local profiles, content, progress, sessions, attempts, weekly scores, configuration and business audit history |
| Images and audio | **Amazon S3, Amazon Polly** | S3 stores images/MP3s; Polly generates English pronunciation, which the backend saves for later playback |
| Operations | **AWS Systems Manager, Amazon CloudWatch, Amazon SNS, AWS CloudTrail** | Administer EC2, observe logs/metrics, send email alerts, and investigate/store AWS administration activity |

Amplify is managed in **ap-southeast-2 — Sydney**; the backend and RDS are in **us-east-1 — N. Virginia**. CloudFront operates at the global distribution layer. The recorded infrastructure includes one EC2 `t3.small` and one private Single-AZ RDS `db.t4g.micro`. The DB subnet group spans two private subnets in two Availability Zones; this alone does not mean a standby database has been deployed.

Google is a federated identity provider through Cognito. Merriam-Webster supports IPA lookup in vocabulary administration. Replacing Supabase with RDS requires acceptance checks on migrated data and backend connectivity before retiring the old database.

EC2-to-S3 traffic in us-east-1 uses **alphabet-lab-s3-gateway** (`vpce-01b53ae0f9f90ca02`), associated with **alphabet-lab-public-rt**. The active route is `pl-63a5400a → vpce-01b53ae0f9f90ca02`. Browser media downloads continue to use presigned URLs directly to S3.

### 2.3. Game modes

| Mode | Eligibility and behaviour | Rewards |
|---|---|---|
| **CHECKPOINT** | Select a fully studied batch that has not been passed, containing up to 5 words; the final batch uses the remaining words. Exhausting attempts for one word ends the checkpoint as failed | Awarded only on a win, using the session's configuration snapshot |
| **FREE_PLAY** | Practise active vocabulary in the topic without requiring prior study; exhausting attempts for a word moves the session forward | No checkpoint reward |
| **REVIEW** | Revise a topic after studying all words and passing its checkpoints; exhausting attempts for a word moves the session forward | No checkpoint reward |

The backend creates shuffled letters from the selected vocabulary and stores them in the session snapshot. Resuming a session uses the saved content and progress. Points are recorded at checkpoint-session level; a correct attempt does not automatically earn a separate reward.

### 2.4. Managed data

| Data | Storage and purpose |
|---|---|
| Local user | `users`: Cognito sub association, profile, role and status |
| Learning content | `topics`, `vocabularies`: topics, words, meanings and media references |
| Topic learning progress | `user_topic_learning_progress`: learning position used to determine available content and checkpoints |
| Correctly answered words | `user_progress`: progress for each user–vocabulary pair and the first completion time |
| Sessions and attempts | `game_sessions`, `session_attempts`: snapshots, attempt limits, status, submitted answers and results |
| Streak | `user_streaks`: consecutive days that satisfy the business rules |
| Weekly scores | `weekly_scores`: accumulated points for the weekly leaderboard |
| Configuration and audit | `game_configs`, `game_config_audits`: global/topic settings and their change history |
| Media files and AWS audit logs | S3: images/MP3s and the CloudTrail log bucket; media references are stored in the database |

Game configuration auditing in PostgreSQL and CloudTrail serve different purposes: one records business configuration changes, while the other records AWS activity.

## 3. End to end workflow

### 3.1. Content preparation

1. An Admin signs in; the backend verifies identity, the Admin role and ACTIVE status.
2. The Admin creates or updates topics/vocabulary. Records are saved in PostgreSQL and image files are stored in S3.
3. When audio generation is needed, the backend sends the English word to Polly and saves the resulting MP3 to S3. The backend currently uses **Joanna with the Standard engine**.
4. The backend stores the audio reference so learning/game responses can provide a playback URL. Missing audio can be added through the generate-missing-audio function.
5. The Admin sets global configuration or topic overrides, with changes recorded by the audit mechanism.

### 3.2. Learner access and sign-in

1. The user opens the HTTPS website hosted by Amplify.
2. For email/password sign-in, the frontend calls the login API and the backend communicates with Cognito. For Google sign-in, the user goes through Cognito Managed Login; the frontend sends the authorization code and required PKCE information to `POST /api/auth/google` to exchange them for tokens.
3. The frontend calls `POST /api/auth/sync` with the access token to synchronise the Cognito identity and local profile.
4. Protected APIs validate the JWT, map the Cognito sub to a local user and check account status. The backend uses local role and status for authorisation.
5. Frontend API requests follow the designed path: **browser → CloudFront/WAF → Internet Gateway → EC2**. The backend connects to RDS through the private VPC network.

### 3.3. Learning, listening and gameplay

1. **Select a topic:** the frontend retrieves topic listings or details.
2. **Open learning content:** `GET /api/topics/{topicId}/learning` returns content appropriate to the learner's progress, Vietnamese meanings and media. New learners start with the first batch; later batches depend on learning/checkpoint progress.
3. **Listen to pronunciation:** clicking the speaker icon makes the browser retrieve the MP3 directly from S3 through an issued URL. URLs expire; replaying an existing file does not trigger another Polly synthesis request.
4. **Save learning progress:** the frontend sends `PUT /api/topics/{topicId}/learning/progress` when updating the learning position.
5. **Check for an active game:** the frontend calls `GET /api/topics/{topicId}/game-sessions/active`. If a valid session exists, it restores the snapshot, current question and attempts already used.
6. **Create a session when appropriate:** `POST /api/topics/{topicId}/game-sessions` validates the topic, mode eligibility and active-session rules. The backend selects vocabulary, shuffles letters and saves question/configuration snapshots in `game_sessions`.
7. **Arrange letters:** the frontend displays the meaning, shuffled letters and an audio icon when a URL is available. The learner arranges the letters and submits an answer.
8. **Submit an attempt:** `POST /api/game-sessions/{sessionId}/attempts` checks session ownership, status and the current question. The backend compares the answer with the snapshot and records the attempt in `session_attempts`.
9. **Update results:** correct answers are recorded in `user_progress`; the backend calculates remaining attempts and advances according to the mode. Exhausting attempts fails a CHECKPOINT, while FREE_PLAY/REVIEW can continue to another word.
10. **Complete a checkpoint:** a win uses the snapshotted reward configuration. When points are positive, the backend updates `weekly_scores`. A streak updates only when the learner wins a full 5/5-word checkpoint and the snapshot enables streak tracking.
11. **Review results:** the frontend calls history, session-detail, progress, statistics, streak and leaderboard APIs. Question details come from the snapshot and are combined with attempts, including questions that have not been answered.
12. **Abandon a session:** when the learner explicitly leaves an active game, the frontend uses `DELETE /api/topics/{topicId}/game-sessions/active`; attempt history and completed-word progress are retained.

Personal APIs derive the current user from the JWT. The backend determines correctness and scoring; the frontend displays the returned results.

### 3.4. Admin configuration and account management

1. An Admin uses global or topic configuration APIs and supplies values and descriptions that meet validation rules.
2. The backend gives valid topic overrides precedence when resolving effective configuration. New sessions snapshot the settings, while sessions already in progress retain their saved values.
3. Configuration changes produce audit records containing before/after information for later inspection.
4. Blocking a Learner updates local status to BLOCKED and invokes Cognito disable. If AWS fails, local API checks continue to block the account and the response explains that synchronisation needs to be retried.
5. Unblocking invokes Cognito enable before updating local status to ACTIVE. Responses must reflect the actual outcome across the two systems; a failed synchronisation must not be presented as completed.

### 3.5. Monitoring and operations

1. CloudWatch receives EC2 CPU metrics and agent-reported RAM/disk metrics; backend logs are delivered according to the operating configuration.
2. When an alarm enters its configured alert state, CloudWatch notifies SNS, which emails confirmed subscriptions.
3. Operators use Systems Manager Session Manager/Run Command to inspect EC2 and the application. SSM Agent establishes outbound connections, so this administration path does not require inbound SSH.
4. CloudTrail provides **90-day Event history for management events by Region** and **Trail delivery to S3**. The team's Trail also captures S3 data events for selected media prefixes.
5. During an incident, the team correlates application logs, metrics and AWS activity before remediation or recovery. CloudTrail does not replace game history or application HTTP logs.

## 4. Additional (Optioned)

The following items describe current limitations and potential improvements. They are not automatically treated as deployed features or added to the existing budget.

### 4.1. Current scope and limitations

- WAF is currently in **Monitor/Count** mode; it must not be described as blocking every malicious request.
- CloudFront provides HTTPS to viewers, while the EC2 origin connection currently uses **HTTP on port 8080**.
- EC2 port 8080 currently has a direct Internet access path, so the designed CloudFront/WAF route is not the only possible route to the backend.
- One EC2 instance and Single-AZ RDS are suitable for the demonstration configuration, without establishing automatic failover.
- Data migration and backend connectivity must be accepted before Supabase is retired.
- The source uses Polly Standard, while the team's approved Calculator estimate uses Neural. The Cost section preserves the Calculator configuration and prices.

### 4.2. Optional improvements

| Optional item | Objective |
|---|---|
| Restrict origin access and complete TLS | Reduce paths that bypass CloudFront/WAF and protect backend connections |
| Evaluate rules before enabling WAF Block | Block matching requests while preserving legitimate API traffic |
| Add RDS alarms and test restoration | Detect database incidents and verify recovery capability |
| Automate backend deployment | Add a build/test/deploy pipeline and a way to return to a verified release |
| Personalise review content | Use attempt history to prioritise words the learner frequently answers incorrectly |
| Improve availability as demand grows | Assess application/database options against measured load, recovery objectives and budget |

Capacity increases and additional services are evaluated separately for need and cost. They should be listed as deployed services only after implementation.

## 5. Cost

The following amounts preserve the team's supplied [AWS Pricing Calculator](https://calculator.aws/) estimate. EC2/RDS use On-Demand at 100% monthly utilisation, referenced to 730 hours. Most resources are in N. Virginia, with Amplify in Sydney.

- Amazon EC2: USD 16.46/month (`t3.small`, Linux, 2 vCPUs, 2 GiB RAM, including 16 GB EBS).
- Amazon EBS: included in EC2 (16 GiB gp3, 3,000 IOPS, 125 MiB/s).
- Amazon VPC: USD 3.65/month (1 public IPv4 address, 730 hours).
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

| Item | Cost |
|---|---:|
| Upfront | **USD 0.00** |
| Monthly | **USD 46.37** |
| 12 months, including upfront | **USD 556.44** |

The total preserves **both CloudWatch rows and Polly Neural** from the Calculator. EBS is already included in the EC2 row and is not added again. This is an estimate based on the entered configuration, excluding taxes; actual bills depend on usage and account benefits. Labour, a custom domain and third-party fees are outside this total.
