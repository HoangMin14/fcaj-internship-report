---
title: "Completed project overview"
date: 2026-11-26
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
translationKey: "workshop-5-1"
---

Alphabet Universe is a completed English vocabulary application combining images, audio and letter-arrangement games. The team has implemented the frontend, backend, business data and AWS deployment. This Workshop documents the existing system and its deployment evidence.

### Project architecture
Amplify hosts the frontend built with TypeScript and CSS; CloudFront provides HTTPS access to the Spring Boot API on EC2. Cognito manages identity, RDS PostgreSQL persists business data, S3 stores images/audio and Polly generates pronunciation. IAM, VPC, EBS, Systems Manager, CloudWatch, SNS, CloudTrail and WAF support infrastructure, permissions and operations.

{{< workshop-image file="5.1-architecture.png" alt="Deployed Alphabet Universe architecture" caption="Figure 5.1.1. Deployed Alphabet Universe architecture" >}}

EC2 accesses S3 in the same Region through **alphabet-lab-s3-gateway**, associated with the public route table. Browsers retrieve media directly using presigned URLs, separately from the EC2-to-S3 connection.

### Evidence scope
- Backend infrastructure is in **us-east-1**; Amplify is managed in **ap-southeast-2**.
- **Learner** and **Admin** roles with learning/game data in RDS.
- Images should identify the actual Region, configuration, timestamp and resource state.
- Operational records come from existing logs, alert history and data.

### Adding evidence
Open existing resources or completed application screens, inspect the relevant information and capture the indicated views. Export the team's current architecture drawing. Reconcile captions and report statements with the images before submission.
