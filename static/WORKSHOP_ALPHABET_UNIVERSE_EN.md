# Alphabet Universe Workshop

**Updated:** 30 November 2026. **Contents:** 23 sections, 50 image positions shared with the Vietnamese edition.

This Workshop presents the completed team project and instructions for collecting evidence from the existing system. The Clean up section documents control locations only; it does not execute resource deletion.

## Contents

- [5. Workshop](#ws-5)
- [5.1. Completed project overview](#ws-5-1)
- [5.2. Deployment record and evidence inventory](#ws-5-2)
- [5.3. Network and compute infrastructure](#ws-5-3)
  - [5.3.1. VPC, subnets, routing and Security Groups](#ws-5-3-1)
  - [5.3.2. Backend IAM role](#ws-5-3-2)
  - [5.3.3. EC2, EBS and SSM management](#ws-5-3-3)
- [5.4. Database, media and identity](#ws-5-4)
  - [5.4.1. RDS PostgreSQL and application data](#ws-5-4-1)
  - [5.4.2. S3 images, audio and Polly](#ws-5-4-2)
  - [5.4.3. Cognito and Google sign-in](#ws-5-4-3)
- [5.5. Deployment and integration evidence](#ws-5-5)
  - [5.5.1. Running Spring Boot backend](#ws-5-5-1)
  - [5.5.2. CloudFront, HTTPS and WAF scope](#ws-5-5-2)
  - [5.5.3. Amplify frontend and sign-in integration](#ws-5-5-3)
- [5.6. Operations, audit and backup evidence](#ws-5-6)
  - [5.6.1. Recorded monitoring and email alerts](#ws-5-6-1)
  - [5.6.2. CloudTrail: Event history and S3 trail delivery](#ws-5-6-2)
  - [5.6.3. Backup configuration and available copies](#ws-5-6-3)
- [5.7. Completed features and test records](#ws-5-7)
  - [5.7.1. Learner and Admin feature evidence](#ws-5-7-1)
  - [5.7.2. Error and authorization test evidence](#ws-5-7-2)
- [5.8. Clean up resources](#ws-5-8)

<a id="ws-5"></a>

## 5. Workshop

## Alphabet Universe — Deployed system and project evidence

The team has completed the Alphabet Universe English-vocabulary application and deployed it on AWS. This Workshop presents the architecture, implemented settings, completed features and operational results of the project.

Chapters follow the system's components. At each image position, a member opens an existing resource or retained result record to capture evidence. The instructions help complete the report for the product already built.

### Contents
- [5.1. Completed project overview](#ws-5-1)
- [5.2. Deployment record and evidence inventory](#ws-5-2)
- [5.3. Network and compute infrastructure](#ws-5-3)
- [5.4. Database, media and identity](#ws-5-4)
- [5.5. Deployment and integration evidence](#ws-5-5)
- [5.6. Operations, audit and backup evidence](#ws-5-6)
- [5.7. Completed features and test records](#ws-5-7)
- [5.8. Clean up resources](#ws-5-8)

### Evidence set
The Workshop contains **23 pages per language** and **50 shared image positions**. Screenshots come from AWS Console, product screens, RDS data and real operational/test records. As images are added, compare settings and captions against the captured state.

Missing images retain a placeholder. Backup configuration, WAF Monitor mode and test records are described within the scope of the available evidence.

**Section 5.8 note:** capture deletion controls only. Do not click Delete/Terminate or change/delete resources.

<a id="ws-5-1"></a>

### 5.1. Completed project overview

Alphabet Universe is a completed English vocabulary application combining images, audio and letter-arrangement games. The team has implemented the frontend, backend, business data and AWS deployment. This Workshop documents the existing system and its deployment evidence.

#### Project architecture
Amplify hosts the frontend built with TypeScript and CSS; CloudFront provides HTTPS access to the Spring Boot API on EC2. Cognito manages identity, RDS PostgreSQL persists business data, S3 stores images/audio and Polly generates pronunciation. IAM, VPC, EBS, Systems Manager, CloudWatch, SNS, CloudTrail and WAF support infrastructure, permissions and operations.

![Deployed Alphabet Universe architecture](img/workshop/5.1-architecture.png)

*Figure 5.1.1. Deployed Alphabet Universe architecture*

EC2 accesses S3 in the same Region through **alphabet-lab-s3-gateway**, associated with the public route table. Browsers retrieve media directly using presigned URLs, separately from the EC2-to-S3 connection.

#### Evidence scope
- Backend infrastructure is in **us-east-1**; Amplify is managed in **ap-southeast-2**.
- **Learner** and **Admin** roles with learning/game data in RDS.
- Images should identify the actual Region, configuration, timestamp and resource state.
- Operational records come from existing logs, alert history and data.

#### Adding evidence
Open existing resources or completed application screens, inspect the relevant information and capture the indicated views. Export the team's current architecture drawing. Reconcile captions and report statements with the images before submission.

<a id="ws-5-2"></a>

### 5.2. Deployment record and evidence inventory

#### System inventory
| Component | Recorded configuration |
|---|---|
| Frontend | Amplify **english-learn-game-FE**, GitHub integration, main branch |
| Backend | **alphabet-lab-backend-ec2**, Spring Boot |
| Backend service | **alphabet-universe-backend.service** |
| Database | RDS PostgreSQL **alphabet-lab-postgres** |
| Media | S3 **wordmotion-topic-images** |
| S3 routing | S3 Gateway Endpoint **alphabet-lab-s3-gateway**, `vpce-01b53ae0f9f90ca02`, service `com.amazonaws.us-east-1.s3`, associated with **alphabet-lab-public-rt** |
| HTTPS API | The project's CloudFront distribution |
| Identity | The User Pool/App Client configured for the application |

#### Deployment records
Inspect the handed-over repository/commit and existing deployment history. Amplify identifies the frontend branch, commit and deployment status. Use recorded JAR-version or release information for the backend where available. Identify a commit as deployed only when the corresponding record supports it.

![Version and deployment history](img/workshop/5.2-deployment-record.png)

*Figure 5.2.1. Version and deployment history*

#### Preparing evidence
Use the team's existing viewing access and assign owners for AWS Console, application, data and alert-email screenshots. Child pages identify the views to inspect. Redact secrets in shared copies.

Use actual record counts, email times and resource states from the team's evidence instead of example values.

<a id="ws-5-3"></a>

### 5.3. Network and compute infrastructure

Backend infrastructure is deployed in a VPC in **us-east-1**. The child pages document the existing network, workload permissions and running server, with the Console views needed for evidence.

#### Evidence sections

- [5.3.1. VPC, subnets, routing and Security Groups](#ws-5-3-1)
- [5.3.2. Backend IAM role](#ws-5-3-2)
- [5.3.3. EC2, EBS and SSM management](#ws-5-3-3)

Overview images should show EC2 in its public subnet and the database in private subnets. The IAM role represents permissions; SSM represents the management channel already used.

<a id="ws-5-3-1"></a>

#### 5.3.1. VPC, subnets, routing and Security Groups

##### Implemented configuration
**alphabet-lab-vpc** uses **10.20.0.0/16**. The backend public subnet is **10.20.1.0/24**. The DB subnet group covers **10.20.11.0/24** and **10.20.13.0/24** in two AZs. EC2-to-RDS communication uses local VPC routing.

![Existing VPC and subnets](img/workshop/5.3.1-vpc-map.png)

*Figure 5.3.1.1. Existing VPC and subnets*

##### Routing evidence
Route table **alphabet-lab-public-rt** (`rtb-0ce5ea8f37411563e`) is associated with subnet **alphabet-lab-public-a** (`subnet-014548b8caf45704a`). The team verified three **Active** routes:

| Destination | Target |
|---|---|
| `10.20.0.0/16` | `local` |
| `0.0.0.0/0` | `igw-05cdafdf3f08caf9a` |
| `pl-63a5400a` — S3 prefix list | `vpce-01b53ae0f9f90ca02` |

Open **VPC → Route tables → alphabet-lab-public-rt → Routes** to capture these routes and their current status. Keep the Internet Gateway route in place.

![Public route table with S3 Gateway Endpoint route](img/workshop/5.3.1-routes.png)

*Figure 5.3.1.2. Routes in alphabet-lab-public-rt*

##### Connectivity evidence
Inspect backend/RDS **Security Groups → Inbound rules**, recording actual sources and ports. The recorded backend configuration allows **TCP 8080 from 0.0.0.0/0** without SSH 22. RDS uses **5432**; capture its actual authorised source.

![Actual inbound rules](img/workshop/5.3.1-security-groups.png)

*Figure 5.3.1.3. Actual inbound rules*

##### S3 Gateway Endpoint

On **30 November 2026**, the team created **alphabet-lab-s3-gateway**, ID `vpce-01b53ae0f9f90ca02`, in **alphabet-lab-vpc**. It uses service `com.amazonaws.us-east-1.s3`, type **Gateway**, status **Available** (**Disponible** in the French console), the **Full access** endpoint policy, and an association with **alphabet-lab-public-rt**. Existing IAM and bucket policies still control S3 permissions.

The S3 prefix-list route sends EC2 connections to S3 in the same Region through the gateway endpoint. No NAT Gateway is required for this path, and the gateway endpoint has no additional usage charge; S3 storage and request charges still apply. Browsers continue to retrieve images/audio directly using presigned URLs.

The team uploaded a topic image through Admin/backend and confirmed that the new object `topic-images/41a65432-b3c3-4563-93d2-9d389884ccf5.jpg`, modified at **15:41:44 on 30 November 2026 (UTC+7)**, contained the selected image. This verifies the upload and object content; it does not replace website image-display or audio-playback tests.

Open **VPC → Endpoints → alphabet-lab-s3-gateway → Details** and capture its name, ID, service, Gateway type, VPC and current status.

![S3 Gateway Endpoint in alphabet-lab-vpc](img/workshop/5.3.1-s3-vpc-endpoint.png)

*Figure 5.3.1.4. S3 Gateway Endpoint alphabet-lab-s3-gateway.*

##### Project role
The public subnet supports the API origin and EC2 egress; the database remains private. Preserve any existing direct-8080 path in the diagram/report and describe WAF's actual coverage.

<a id="ws-5-3-2"></a>

#### 5.3.2. Backend IAM role

##### Configured workload permissions

EC2 uses **AlphabetUniverseEc2BackendRole** through its instance profile. Recorded permissions include:

- S3 GetObject/PutObject for **topic-images/** and **vocabulary-audio/**.
- **polly:SynthesizeSpeech**.
- Cognito **AdminDisableUser** and **AdminEnableUser** on the application pool.
- **AmazonSSMManagedInstanceCore** and **CloudWatchAgentServerPolicy**.

##### Evidence to capture

Open the existing role's **Permissions** tab. Capture policies and application Action/Resource scope, combining views if necessary. Compare the instance profile attached to EC2.

![Assigned backend IAM permissions](img/workshop/5.3.2-role-policy.png)

*Figure 5.3.2.1. Assigned backend IAM permissions*

##### Project role

The instance profile provides temporary AWS workload credentials. Website Learner/Admin permissions belong to the application's business data.

<a id="ws-5-3-3"></a>

#### 5.3.3. EC2, EBS and SSM management

##### Instance and storage

**alphabet-lab-backend-ec2** uses **t3.small**, recorded private IP **10.20.1.50**, a public subnet and required IMDSv2. Its root EBS is encrypted **16 GiB gp3**.

Inspect existing EC2 **Details/Storage** and volume information to capture sizing, subnet, role, metadata settings and encryption.

![Project EC2 and EBS](img/workshop/5.3.3-ec2-ebs.png)

*Figure 5.3.3.1. Project EC2 and EBS*

##### Established administration

SSM Agent manages the instance and the team has used Session Manager. Capture the existing **Managed nodes/Fleet Manager** record and **Session Manager → Session history**.

![SSM node and session history](img/workshop/5.3.3-ssm-session.png)

*Figure 5.3.3.2. SSM node and session history*

##### Project role

EC2 runs the application; EBS stores its operating system/JAR and local files. RDS holds learning/game data. Existing SSM history demonstrates administration without repeating the original operations.

<a id="ws-5-4"></a>

### 5.4. Database, media and identity

RDS stores application data, S3 and Polly provide images/pronunciation, and Cognito manages authentication and Google sign-in. This section documents services already integrated into the product.

#### Evidence sections

- [5.4.1. RDS PostgreSQL and application data](#ws-5-4-1)
- [5.4.2. S3 images, audio and Polly](#ws-5-4-2)
- [5.4.3. Cognito and Google sign-in](#ws-5-4-3)

Pair configuration evidence with relevant data or application screens so readers can see how each service supports learning and gameplay.

<a id="ws-5-4-1"></a>

#### 5.4.1. RDS PostgreSQL and application data

##### Deployed database

The application uses **alphabet-lab-postgres** on RDS PostgreSQL: **db.t4g.micro**, **Single-AZ**, encrypted **20 GiB gp2** storage. The database is not publicly accessible; the backend connects within the VPC over TCP **5432**.

The **alphabet-lab-rds-subnet-group** includes two private subnets in different Availability Zones. This provides the subnet-group coverage; the current database instance remains Single-AZ.

##### Configuration evidence

Open **RDS → Databases → alphabet-lab-postgres → Connectivity & security / Configuration**. Capture status, engine, instance class, public-access setting, VPC, subnet group and security group. Backup evidence is covered in [5.6.3. Backup configuration and available copies](#ws-5-6-3).

![Current RDS configuration](img/workshop/5.4.1-rds-private.png)

*Figure 5.4.1.1. Current RDS configuration*

##### Schema evidence

Open the application's database schema in the team's existing database client using read access. Capture the main tables and relationships: users, topics, vocabularies, game_sessions, session_attempts, user_progress, weekly_scores and game_config_audits. Use the actual schema for table names and counts.

![Application database schema](img/workshop/5.4.1-schema.png)

*Figure 5.4.1.2. Application database schema*

##### Role in the product

RDS stores local accounts, learning content, game sessions, individual attempts, progress, scores and configuration audit history. The schema image demonstrates structure; linked application/data evidence is shown in [5.7.1. Learner and Admin feature evidence](#ws-5-7-1). Evidence queries read only the necessary data, with personal information redacted.

<a id="ws-5-4-2"></a>

#### 5.4.2. S3 images, audio and Polly

##### Application media
The **wordmotion-topic-images** S3 bucket stores images under **topic-images/** and MP3 files under **vocabulary-audio/**. The backend issues download URLs valid for **15 minutes**; browsers retrieve media directly from S3.

Open **S3 → Buckets → wordmotion-topic-images → Objects**. Capture real application objects in both prefixes and their relevant format/size details. The experimental **audio/** prefix is not evidence of the application's audio flow.

![Application images and MP3 files in S3](img/workshop/5.4.2-s3-objects.png)

*Figure 5.4.2.1. Application images and MP3 files in S3*

The backend uploads images/MP3 files to S3 in the same Region through **alphabet-lab-s3-gateway**, using the S3 prefix-list route in **alphabet-lab-public-rt**. Browsers receive presigned URLs and download files directly from S3, without traversing the VPC gateway endpoint.

##### Integrated pronunciation
The backend uses Polly with the **Joanna** voice, **Standard** engine and **MP3** output for English pronunciation. Generated files are stored in S3 and reused when a learner selects the audio icon.

Evidence includes the voice/engine settings in the delivered code and an existing learning/game screen with its audio control. An existing MP3 request in browser Network can support this; redact its signed query and do not share a live download URL.

![Polly settings and pronunciation in the product](img/workshop/5.4.2-polly.png)

*Figure 5.4.2.2. Polly settings and pronunciation in the product*

##### Role in the product
Polly provides pronunciation and S3 delivers the generated files. Playback uses the media associated with the vocabulary item. Screenshots demonstrate integration and storage; actual pronunciation checks should reflect the team's recorded test results.

<a id="ws-5-4-3"></a>

#### 5.4.3. Cognito and Google sign-in

##### Implemented identity

Cognito User Pools manages authentication. The application supports email/password sign-in and Google federation through Cognito. The backend validates access JWTs; application roles **learner/admin** and **ACTIVE/BLOCKED** status are stored in the local users table.

##### App Client and OAuth

Open **Cognito → User pools → App clients → the project's App Client**. Inspect managed-login/Hosted UI settings: callback URLs, sign-out URLs, authorization code grant and configured scopes. Compare the deployed Amplify domain with the frontend callback and the backend allowlist in a redacted configuration record.

![Project App Client and OAuth settings](img/workshop/5.4.3-app-client.png)

*Figure 5.4.3.1. Project App Client and OAuth settings*

##### Google identity provider

Open **Social and external providers / Identity providers → Google** to capture the provider and attribute mapping, together with its association with the App Client. Redact client secrets and other sensitive values.

![Configured Google identity provider](img/workshop/5.4.3-google-provider.png)

*Figure 5.4.3.2. Configured Google identity provider*

##### Project flow

The browser redirects through Cognito and Google, then receives an authorization code at the callback. The frontend sends the code, redirectUri and PKCE codeVerifier to **POST /api/auth/google**, where the backend exchanges them with Cognito. The frontend uses the access token for **POST /api/auth/sync** and subsequent protected APIs.

Configuration screenshots record the existing integration; creating another User Pool, App Client or Google OAuth client is unnecessary.

<a id="ws-5-5"></a>

### 5.5. Deployment and integration evidence

The frontend and backend are deployed and integrated through the HTTPS API domain. These pages record the running application, request-distribution settings and sign-in integration.

#### Evidence sections

- [5.5.1. Running Spring Boot backend](#ws-5-5-1)
- [5.5.2. CloudFront, HTTPS and WAF scope](#ws-5-5-2)
- [5.5.3. Amplify frontend and sign-in integration](#ws-5-5-3)

Capture deployment history and service status from the team's existing environment. Describe HTTPS, caching and WAF coverage for the corresponding connection segments.

<a id="ws-5-5-1"></a>

#### 5.5.1. Running Spring Boot backend

##### Backend deployment

Spring Boot runs on **alphabet-lab-backend-ec2**, port **8080**, through the **alphabet-universe-backend.service** systemd unit. RDS, Cognito, S3 and Polly connections are configured for the deployed environment.

##### Service evidence

Use existing operational records or an SSM session the team is already using to inspect service status and startup logs. These read-only commands may be used:
```bash
sudo systemctl status alphabet-universe-backend.service --no-pager
sudo journalctl -u alphabet-universe-backend.service -n 50 --no-pager
```
Capture the service state and relevant application startup lines. Redact personal data and sensitive connection details from logs. Inspection does not require a build, installation or backend restart.

![Backend running under systemd](img/workshop/5.5.1-service.png)

*Figure 5.5.1.1. Backend running under systemd*

##### API contract evidence

Open **/swagger-ui/index.html** through the team's API domain to view Auth, User, Learning, Game, Admin and reporting groups. Inspect **/v3/api-docs** if a schema needs confirmation. Do not include Swagger authorization headers or tokens in screenshots.

![API groups in the deployed backend](img/workshop/5.5.1-swagger.png)

*Figure 5.5.1.2. API groups in the deployed backend*

##### Role in the project

The service image demonstrates the running deployment; Swagger documents the contract integrated by the frontend. Business results and persistence evidence are covered in [5.7.1. Learner and Admin feature evidence](#ws-5-7-1).

<a id="ws-5-5-2"></a>

#### 5.5.2. CloudFront, HTTPS and WAF scope

##### Integrated API path

The browser calls the API over HTTPS through CloudFront. The **SignLy** distribution forwards requests to EC2 using **HTTP on port 8080**. Browser-facing HTTPS and the origin protocol are separate connection segments.

Open **CloudFront → Distributions → the API distribution → Origins**. Capture its current origin domain, protocol and port.

![CloudFront API origin](img/workshop/5.5.2-origin.png)

*Figure 5.5.2.1. CloudFront API origin*

##### Cache behavior

The recorded API behavior uses **CachingDisabled** and the **AllViewer** origin request policy. Capture the actual viewer protocol policy, allowed methods, cache policy and origin request policy.

![API behavior with caching disabled](img/workshop/5.5.2-behavior.png)

*Figure 5.5.2.2. API behavior with caching disabled*

##### Current WAF coverage

A Web ACL is associated with CloudFront; recorded protections use **Monitor/Count** mode. Open **WAF → Web ACL/protection pack → Rules / Associated resources / Sampled requests** to capture the association and rule actions.

![WAF association and Monitor mode](img/workshop/5.5.2-waf.png)

*Figure 5.5.2.3. WAF association and Monitor mode*

##### Evidence boundaries

WAF observes requests passing through its associated distribution. The EC2 security group was recorded as allowing **8080 from 0.0.0.0/0**, so direct EC2 access remains outside that WAF coverage. The report records this configuration; Monitor evidence must not be labelled as attack-blocking results.

These screenshots document the current settings. They do not require changing the origin request policy, enabling Block actions or closing a port for the report.

<a id="ws-5-5-3"></a>

#### 5.5.3. Amplify frontend and sign-in integration

##### Deployed frontend

The **english-learn-game-FE** Amplify app is managed in **ap-southeast-2 (Sydney)** and connected to GitHub **main** for automatic builds/deployments. The backend and RDS are in **us-east-1**.

Open **Amplify → application → main → Deployment history**. Capture the domain, commit/branch and completed deployment. A new deployment is not needed for a screenshot.

![Amplify deployment from GitHub main](img/workshop/5.5.3-amplify.png)

*Figure 5.5.3.1. Amplify deployment from GitHub main*

##### Frontend, backend and Cognito integration

The HTTPS frontend calls the CloudFront HTTPS API domain. Its origin is included in backend CORS settings. Google sign-in returns to the frontend callback and then uses the code-exchange and sync APIs.

Compare the Amplify deployment domain, Cognito callback/sign-out URLs and the corresponding backend allowlist. Show only non-secret backend settings; do not capture the entire environment file.

![Matching application domain and sign-in callback](img/workshop/5.5.3-callbacks.png)

*Figure 5.5.3.2. Matching application domain and sign-in callback*

##### Product evidence

Open the deployed application and its completed sign-in/callback screens. Use the team's existing Google sign-in screenshots or test records to trace the flow. Configuration images are not a substitute for functional results; missing result images can be collected during normal use or an agreed test session.

<a id="ws-5-6"></a>

### 5.6. Operations, audit and backup evidence

The team's operational tools include Systems Manager, CloudWatch, SNS and CloudTrail; database backup settings are part of RDS. This section brings together configuration, existing logs, emails and available copies.

#### Evidence sections

- [5.6.1. Recorded monitoring and email alerts](#ws-5-6-1)
- [5.6.2. CloudTrail: Event history and S3 trail delivery](#ws-5-6-2)
- [5.6.3. Backup configuration and available copies](#ws-5-6-3)

Use operational history and retained records to describe real events. CloudTrail includes Event history and Trail delivery to S3; backup evidence and restore validation are different forms of evidence.

<a id="ws-5-6-1"></a>

#### 5.6.1. Recorded monitoring and email alerts

##### Implemented monitoring

CloudWatch receives EC2 CPU metrics and the agent metrics **mem_used_percent** and **disk_used_percent**. RDS has its own metrics. Three EC2 alarms are configured:

| Alarm | Threshold |
|---|---|
| AU-LAB-EC2-CPU-High | CPU > 80% |
| AU-LAB-EC2-RAM-High | RAM > 85% |
| AU-LAB-EC2-Disk-High | Disk > 80% |

They notify the **AU-LAB-EC2-Alerts** SNS topic, which has a confirmed EMAIL subscription.

![SNS topic and email subscription](img/workshop/5.6.1-sns.png)

*Figure 5.6.1.1. SNS topic and email subscription*

##### Alert history

Open **CloudWatch → Alarms** and the CPU/RAM alarm **History**. The team recorded CPU/RAM alerts and SNS actions on **19 November 2026**; use the actual historical period retained in the team's records. Include the timestamp, timezone and action shown.

![Alarms and SNS action history](img/workshop/5.6.1-alarms.png)

*Figure 5.6.1.2. Alarms and SNS action history*

##### Email delivery evidence

Use an alarm email already received by a team member. Capture the alarm name, time and relevant state, with the recipient address and personal data redacted.

![Previously received alarm email](img/workshop/5.6.1-email.png)

*Figure 5.6.1.3. Previously received alarm email*

##### Operational value

The **metric → alarm → SNS → email** chain informs the team when a resource exceeds a threshold. Matching email and alarm-history records demonstrate that particular notification. RDS metrics are recorded separately; do not claim database alarms without evidence.

This section uses existing history. CPU/RAM stress, forced alarm transitions and new SNS test messages are unnecessary for screenshots.

<a id="ws-5-6-2"></a>

#### 5.6.2. CloudTrail: Event history and S3 trail delivery

##### Two capabilities in use

The team uses CloudTrail in two ways:

1. **Event history** for management-event lookup over the **most recent 90 days** in the selected Region.
2. **alphabetuniverse-audit-trail** for log delivery to the **aws-cloudtrail-logs-…** S3 bucket, with retention governed by that bucket's configuration.

Both belong to CloudTrail. Event history is not a bucket and does not replace Trail log storage.

##### Event history evidence

Open **CloudTrail → Event history**, select the Region and a period containing existing administrative activity. Capture filters, event time, event name, identity and related resource, redacting identifiers as needed.

![CloudTrail management-event lookup](img/workshop/5.6.2-event-history.png)

*Figure 5.6.2.1. CloudTrail management-event lookup*

##### Trail and delivered-log evidence

Open the existing Trail and inspect logging status, multi-Region scope, management events and data-event selectors. The project Trail records management events and S3 data events for the two media prefixes. Then open the destination bucket to capture delivered log objects.

![Trail and logs delivered to S3](img/workshop/5.6.2-trail-s3.png)

*Figure 5.6.2.2. Trail and logs delivered to S3*

##### Value and diagram representation

Show **CloudTrail → Event history** as the lookup branch and **CloudTrail → S3 log bucket** as the storage branch. The recorded Trail does not export to CloudWatch Logs. S3 retention depends on the bucket policy; the 90-day Event history window must not be assigned to S3 storage.

CloudTrail records AWS operations. Admin game-configuration history is application data in RDS **game_config_audits**, evidenced in the functional section.

<a id="ws-5-6-3"></a>

#### 5.6.3. Backup configuration and available copies

##### Recorded RDS settings

The project's RDS PostgreSQL database has **one day** of automated-backup retention, encrypted storage and **Deletion protection** enabled. These are settings of the existing database.

Open **RDS → database → Maintenance & backups / Configuration** to capture retention, the backup window and deletion protection as currently displayed.

![Current RDS backup settings](img/workshop/5.6.3-backup-settings.png)

*Figure 5.6.3.1. Current RDS backup settings*

##### Available backups

Inspect the database's **Automated backups** and **Snapshots** to record the copies actually available. If there is no manual snapshot, capture that current state without creating one. Include an EBS snapshot only if a corresponding copy exists.

![Available backup records](img/workshop/5.6.3-available-backups.png)

*Figure 5.6.3.2. Available backup records*

##### What does the evidence establish?

Retention settings demonstrate the configured policy; the backup list demonstrates copies recorded at capture time. Neither alone proves a successful restore.

If the team already has restore records or screenshots, they may be included with their actual date and outcome. This Workshop does not require a restored database, new snapshot or resource deletion to complete the report.

##### Role in the project

Backups support data recovery; deletion protection reduces the risk of accidental instance deletion. RPO/RTO or recovery-success claims require the team's own measurements and supporting evidence.

<a id="ws-5-7"></a>

### 5.7. Completed features and test records

This section links product screens to persisted data and the team's test records. Examples use existing game sessions, audit entries and real responses.

#### Evidence sections

- [5.7.1. Learner and Admin feature evidence](#ws-5-7-1)
- [5.7.2. Error and authorization test evidence](#ws-5-7-2)

Each result needs enough input, time and version context to be understood. Track missing images for completion rather than presenting expected outcomes as observed test results.

<a id="ws-5-7-1"></a>

#### 5.7.1. Learner and Admin feature evidence

##### Completed learning screen

Open the deployed application using a team demonstration account and an existing topic. Capture vocabulary, image, meaning, audio control and the displayed progress state. Use the product's existing content and data.

![Product learning screen](img/workshop/5.7.1-learning.png)

*Figure 5.7.1.1. Product learning screen*

##### Game and session history

The product includes CHECKPOINT, FREE_PLAY and REVIEW modes. Use an existing session/history view to demonstrate letter-order questions, results, attempts and the session's scoring behavior. Capture the session identifier and enough context for comparison, with personal data redacted.

![Existing game session and saved result](img/workshop/5.7.1-game-history.png)

*Figure 5.7.1.2. Existing game session and saved result*

##### RDS data comparison

For an existing session, inspect its **game_sessions** record and related **session_attempts** through a view or read-only SELECT. Match the same sessionId shown in the UI. Include corresponding **weekly_scores** and **user_progress** records when demonstrating weekly points or progress.

![RDS data matching the displayed session](img/workshop/5.7.1-rds-data.png)

*Figure 5.7.1.3. RDS data matching the displayed session*

Use one consistent real example. A new session, resubmitted answer or extra points are not needed for screenshots.

##### Admin features and audit

Open configuration management and audit history. Use an existing Admin change to capture the config key, before/after values, actor and time, then compare it with **game_config_audits**. Redact identity information before sharing.

![Admin configuration change history](img/workshop/5.7.1-admin-audit.png)

*Figure 5.7.1.4. Admin configuration change history*

##### Recording outcomes

For each image, identify the demonstration role, topic/session or audit used for comparison and the displayed result. Mark evidence as available only when the real screenshot/record has been added.

<a id="ws-5-7-2"></a>

#### 5.7.2. Error and authorization test evidence

##### Product test records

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

##### JWT and error response

Use an existing 401 result showing the endpoint and response message. Redact tokens, cookies and identifying information.

![401 result from the test records](img/workshop/5.7.2-unauthorised.png)

*Figure 5.7.2.1. 401 result from the test records*

##### Authorization and account state

Use an existing 403 result for a Learner accessing an Admin feature or a BLOCKED account calling a business API. State which condition is being demonstrated. Local BLOCKED behavior and Cognito disable behavior should be recorded separately according to the team's actual evidence.

![403 result from the test records](img/workshop/5.7.2-forbidden.png)

*Figure 5.7.2.2. 403 result from the test records*

##### Missing evidence

Prefer retained records; clearly identify any image still missing. Further testing can be planned separately without blocking a serving account or changing roles/status for a report screenshot. Tie results to the submitted version, and label evidence from earlier versions.

<a id="ws-5-8"></a>

### 5.8. Clean up resources

#### Scope: capture deletion controls only

**SCREENSHOTS ONLY — DO NOT DELETE RESOURCES.**

This Clean up section records where Alphabet Universe resources are managed for deletion. Members open existing list/detail pages, identify the deletion control and take a screenshot. The team's system remains in place.

**Do not click Delete, Delete app, Delete user pool, Delete volume, Delete VPC, Terminate or a trash icon — including an initial button that opens a confirmation dialog. Do not press Enter/Space while a deletion control has focus.**

If a confirmation dialog is accidentally open, do not type a resource name/confirmation phrase or select approval checkboxes. Choose **Cancel** or close it with **X**.

#### Screenshot procedure for every resource

1. Verify the account, Region and project resource name/ID.
2. Open its list/detail page; select only its checkbox if needed to reveal action controls.
3. For an Actions or Instance state menu, open the menu only; do not select Delete/Terminate.
4. Capture the name/ID, current state and deletion control together. Combine two views of the same resource if necessary.
5. If a control is disabled, unavailable or hidden, capture the current state and note what you can observe. Do not change permissions, protections or settings to make it available.
6. Close the menu or return to the list through normal navigation. Leave the resource intact.

The order below is a **screenshot order**, not an actual deletion procedure. AWS links help identify controls; do not carry out the linked deletion steps.

#### Screenshot locations by service

##### 1. AWS Amplify

**Resource:** english-learn-game-FE. **Region:** ap-southeast-2.

**Page/menu navigation:** Amplify → app → App settings → General settings.

**Stop point:** Open the app's General settings and capture its name and the Delete app area. Do not click the button.

Control reference: [AWS Amplify — AWS](https://docs.aws.amazon.com/hands-on/latest/deploy-webapp-amplify/module-five.html).

![Figure 5.8.1. AWS Amplify: deletion control — not executed](img/workshop/5.8-cleanup-amplify.png)

*Figure 5.8.1. AWS Amplify: deletion control — not executed*

##### 2. Amazon CloudFront

**Resource:** Distribution API SignLy. **Region:** Global.

**Page/menu navigation:** CloudFront → Distributions → select distribution.

**Stop point:** Select the distribution and capture its name/ID, status and Delete control. Leave a disabled Delete control as it is; do not disable the distribution.

Control reference: [Amazon CloudFront — AWS](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/HowToDeleteDistribution.html).

![Figure 5.8.2. Amazon CloudFront: deletion control — not executed](img/workshop/5.8-cleanup-cloudfront.png)

*Figure 5.8.2. Amazon CloudFront: deletion control — not executed*

##### 3. AWS WAF

**Resource:** CloudFront Web ACL. **Region:** Global (CloudFront).

**Page/menu navigation:** WAF → Resources & protection packs (web ACLs) / Web ACLs → select Web ACL.

**Stop point:** Capture the Web ACL, association and Delete/trash control if available. Do not click the icon or disassociate any resources.

Control reference: [AWS WAF — AWS](https://docs.aws.amazon.com/waf/latest/developerguide/web-acl-deleting.html).

![Figure 5.8.3. AWS WAF: deletion control — not executed](img/workshop/5.8-cleanup-waf.png)

*Figure 5.8.3. AWS WAF: deletion control — not executed*

##### 4. Amazon EC2

**Resource:** alphabet-lab-backend-ec2. **Region:** us-east-1.

**Page/menu navigation:** EC2 → Instances → select instance → open Instance state.

**Stop point:** Only open the Instance state menu and capture the name/ID, state and Terminate (delete) instance entry. Do not select it, stop or reboot the instance.

Control reference: [Amazon EC2 — AWS](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/terminating-instances.html).

![Figure 5.8.4. Amazon EC2: deletion control — not executed](img/workshop/5.8-cleanup-ec2.png)

*Figure 5.8.4. Amazon EC2: deletion control — not executed*

##### 5. Amazon EBS

**Resource:** EC2 root volume. **Region:** us-east-1.

**Page/menu navigation:** EC2 → Volumes → select volume → open Actions.

**Stop point:** Match the volume ID to EC2, then capture its state/attachment and Delete volume entry. An attached volume can disable the action; do not detach it.

Control reference: [Amazon EBS — AWS](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-deleting-volume.html).

![Figure 5.8.5. Amazon EBS: deletion control — not executed](img/workshop/5.8-cleanup-ebs.png)

*Figure 5.8.5. Amazon EBS: deletion control — not executed*

##### 6. Amazon RDS

**Resource:** alphabet-lab-postgres. **Region:** us-east-1.

**Page/menu navigation:** RDS → Databases → select DB → open Actions.

**Stop point:** Capture the DB identifier/status and Delete entry. Preserve deletion protection; do not modify it, create a snapshot or enter a deletion confirmation.

Control reference: [Amazon RDS — AWS](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_DeleteInstance.html).

![Figure 5.8.6. Amazon RDS: deletion control — not executed](img/workshop/5.8-cleanup-rds.png)

*Figure 5.8.6. Amazon RDS: deletion control — not executed*

##### 7. Amazon S3 — media

**Resource:** wordmotion-topic-images. **Region:** bucket Region.

**Page/menu navigation:** S3 → Buckets → select bucket media.

**Stop point:** Capture the media bucket name and Delete button in the bucket list. Do not click Delete, empty the bucket or delete objects/versions.

Control reference: [Amazon S3 — media — AWS](https://docs.aws.amazon.com/AmazonS3/latest/userguide/delete-bucket.html).

![Figure 5.8.7. Amazon S3 — media: deletion control — not executed](img/workshop/5.8-cleanup-s3-media.png)

*Figure 5.8.7. Amazon S3 — media: deletion control — not executed*

##### 8. Amazon S3 — CloudTrail logs

**Resource:** aws-cloudtrail-logs-… (actual Trail bucket). **Region:** bucket Region.

**Page/menu navigation:** S3 → Buckets → select bucket log.

**Stop point:** Match the bucket to the Trail before capturing Delete. Keep all logs; do not empty the bucket, change lifecycle settings or delete it.

Control reference: [Amazon S3 — CloudTrail logs — AWS](https://docs.aws.amazon.com/AmazonS3/latest/userguide/delete-bucket.html).

![Figure 5.8.8. Amazon S3 — CloudTrail logs: deletion control — not executed](img/workshop/5.8-cleanup-s3-logs.png)

*Figure 5.8.8. Amazon S3 — CloudTrail logs: deletion control — not executed*

##### 9. Amazon Cognito

**Resource:** project User Pool. **Region:** us-east-1.

**Page/menu navigation:** Cognito → User pools → project pool → Settings / User pool security.

**Stop point:** Capture the User Pool identity, Delete user pool control if visible, and current protection state. Do not delete, deactivate protection, or remove users or App Clients.

Control reference: [Amazon Cognito — AWS](https://docs.aws.amazon.com/cognito/latest/developerguide/user-pool-settings-deletion-protection.html).

![Figure 5.8.9. Amazon Cognito: deletion control — not executed](img/workshop/5.8-cleanup-cognito.png)

*Figure 5.8.9. Amazon Cognito: deletion control — not executed*

##### 10. Amazon CloudWatch

**Resource:** AU-LAB-EC2-CPU-High / RAM-High / Disk-High. **Region:** us-east-1.

**Page/menu navigation:** CloudWatch → Alarms → All alarms → select alarm → open Actions.

**Stop point:** Capture the alarm name, state and Delete entry. Do not select Delete, disable actions, change thresholds or force an alarm state.

Control reference: [Amazon CloudWatch — AWS](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Edit-CloudWatch-Alarm.html).

![Figure 5.8.10. Amazon CloudWatch: deletion control — not executed](img/workshop/5.8-cleanup-cloudwatch.png)

*Figure 5.8.10. Amazon CloudWatch: deletion control — not executed*

##### 11. Amazon SNS

**Resource:** AU-LAB-EC2-Alerts. **Region:** us-east-1.

**Page/menu navigation:** SNS → Topics → select topic.

**Stop point:** Capture the topic name/ARN and Delete button. Do not delete topics/subscriptions or publish a message for the screenshot.

Control reference: [Amazon SNS — AWS](https://docs.aws.amazon.com/sns/latest/dg/sns-delete-subscription-topic.html).

![Figure 5.8.11. Amazon SNS: deletion control — not executed](img/workshop/5.8-cleanup-sns.png)

*Figure 5.8.11. Amazon SNS: deletion control — not executed*

##### 12. AWS CloudTrail

**Resource:** alphabetuniverse-audit-trail. **Region:** Trail home Region.

**Page/menu navigation:** CloudTrail → Trails → open Trail.

**Stop point:** Capture the Trail name, logging status and Delete control. Do not click Delete, stop logging or change event selectors.

Control reference: [AWS CloudTrail — AWS](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-delete-trails-console.html).

![Figure 5.8.12. AWS CloudTrail: deletion control — not executed](img/workshop/5.8-cleanup-cloudtrail.png)

*Figure 5.8.12. AWS CloudTrail: deletion control — not executed*

##### 13. AWS IAM

**Resource:** AlphabetUniverseEc2BackendRole. **Region:** Global.

**Page/menu navigation:** IAM → Roles → find and select role.

**Stop point:** Capture the role name and Delete button in the Roles list. Do not click Delete, detach policies/instance profiles or revoke sessions.

Control reference: [AWS IAM — AWS](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_manage_delete.html).

![Figure 5.8.13. AWS IAM: deletion control — not executed](img/workshop/5.8-cleanup-iam.png)

*Figure 5.8.13. AWS IAM: deletion control — not executed*

##### 14. S3 Gateway Endpoint

**Resource:** alphabet-lab-s3-gateway (`vpce-01b53ae0f9f90ca02`), VPC alphabet-lab-vpc. **Region:** us-east-1.

**Page/menu navigation:** VPC → Endpoints → select the endpoint → open Actions.

**Stop point:** Capture the endpoint name/ID and the **Delete VPC endpoints** menu entry. Open the menu only; do not select the deletion action, open a confirmation dialog, or remove route-table associations. Section numbering is the screenshot order.

![Figure 5.8.14. S3 Gateway Endpoint: deletion control — not executed](img/workshop/5.8-cleanup-vpc-endpoint.png)

*Figure 5.8.14. S3 Gateway Endpoint: deletion control — not executed*

##### 15. Amazon VPC

**Resource:** alphabet-lab-vpc. **Region:** us-east-1.

**Page/menu navigation:** VPC → Your VPCs → select VPC → open Actions.

**Stop point:** Capture the VPC name/ID, CIDR and Delete VPC entry. Do not select it, delete network components or detach the Internet Gateway.

Control reference: [Amazon VPC — AWS](https://docs.aws.amazon.com/vpc/latest/userguide/delete-vpc.html).

![Figure 5.8.15. Amazon VPC: deletion control — not executed](img/workshop/5.8-cleanup-vpc.png)

*Figure 5.8.15. Amazon VPC: deletion control — not executed*

