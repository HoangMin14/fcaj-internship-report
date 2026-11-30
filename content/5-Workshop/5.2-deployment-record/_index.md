---
title: "Deployment record and evidence inventory"
date: 2026-11-26
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
translationKey: "workshop-5-2"
---

### System inventory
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

### Deployment records
Inspect the handed-over repository/commit and existing deployment history. Amplify identifies the frontend branch, commit and deployment status. Use recorded JAR-version or release information for the backend where available. Identify a commit as deployed only when the corresponding record supports it.

{{< workshop-image file="5.2-deployment-record.png" alt="Version and deployment history" caption="Figure 5.2.1. Version and deployment history" >}}

### Preparing evidence
Use the team's existing viewing access and assign owners for AWS Console, application, data and alert-email screenshots. Child pages identify the views to inspect. Redact secrets in shared copies.

Use actual record counts, email times and resource states from the team's evidence instead of example values.
