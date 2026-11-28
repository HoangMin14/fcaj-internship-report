---
title: "RDS PostgreSQL and application data"
date: 2026-11-26
weight: 1
chapter: false
pre: " <b> 5.4.1. </b> "
translationKey: "workshop-5-4-1"
---

### Deployed database
The application uses **alphabet-lab-postgres** on RDS PostgreSQL: **db.t4g.micro**, **Single-AZ**, encrypted **20 GiB gp2** storage. The database is not publicly accessible; the backend connects within the VPC over TCP **5432**.

The **alphabet-lab-rds-subnet-group** includes two private subnets in different Availability Zones. This provides the subnet-group coverage; the current database instance remains Single-AZ.

### Configuration evidence
Open **RDS → Databases → alphabet-lab-postgres → Connectivity & security / Configuration**. Capture status, engine, instance class, public-access setting, VPC, subnet group and security group. Backup evidence is covered in [5.6.3. Backup configuration and available copies]({{< relref "5-Workshop/5.6-operations/5.6.3-backup-evidence" >}}).

{{< workshop-image file="5.4.1-rds-private.png" alt="Current RDS configuration" caption="Figure 5.4.1.1. Current RDS configuration" >}}

### Schema evidence
Open the application's database schema in the team's existing database client using read access. Capture the main tables and relationships: users, topics, vocabularies, game_sessions, session_attempts, user_progress, weekly_scores and game_config_audits. Use the actual schema for table names and counts.

{{< workshop-image file="5.4.1-schema.png" alt="Application database schema" caption="Figure 5.4.1.2. Application database schema" >}}

### Role in the product
RDS stores local accounts, learning content, game sessions, individual attempts, progress, scores and configuration audit history. The schema image demonstrates structure; linked application/data evidence is shown in [5.7.1. Learner and Admin feature evidence]({{< relref "5-Workshop/5.7-validation/5.7.1-end-to-end" >}}). Evidence queries read only the necessary data, with personal information redacted.
