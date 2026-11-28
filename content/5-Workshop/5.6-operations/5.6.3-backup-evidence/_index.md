---
title: "Backup configuration and available copies"
date: 2026-11-26
weight: 3
chapter: false
pre: " <b> 5.6.3. </b> "
translationKey: "workshop-5-6-3"
---

### Recorded RDS settings
The project's RDS PostgreSQL database has **one day** of automated-backup retention, encrypted storage and **Deletion protection** enabled. These are settings of the existing database.

Open **RDS → database → Maintenance & backups / Configuration** to capture retention, the backup window and deletion protection as currently displayed.

{{< workshop-image file="5.6.3-backup-settings.png" alt="Current RDS backup settings" caption="Figure 5.6.3.1. Current RDS backup settings" >}}

### Available backups
Inspect the database's **Automated backups** and **Snapshots** to record the copies actually available. If there is no manual snapshot, capture that current state without creating one. Include an EBS snapshot only if a corresponding copy exists.

{{< workshop-image file="5.6.3-available-backups.png" alt="Available backup records" caption="Figure 5.6.3.2. Available backup records" >}}

### What does the evidence establish?
Retention settings demonstrate the configured policy; the backup list demonstrates copies recorded at capture time. Neither alone proves a successful restore.

If the team already has restore records or screenshots, they may be included with their actual date and outcome. This Workshop does not require a restored database, new snapshot or resource deletion to complete the report.

### Role in the project
Backups support data recovery; deletion protection reduces the risk of accidental instance deletion. RPO/RTO or recovery-success claims require the team's own measurements and supporting evidence.
