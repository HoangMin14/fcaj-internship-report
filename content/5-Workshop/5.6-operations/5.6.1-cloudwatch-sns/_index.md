---
title: "Recorded monitoring and email alerts"
date: 2026-11-26
weight: 1
chapter: false
pre: " <b> 5.6.1. </b> "
translationKey: "workshop-5-6-1"
---

### Implemented monitoring
CloudWatch receives EC2 CPU metrics and the agent metrics **mem_used_percent** and **disk_used_percent**. RDS has its own metrics. Three EC2 alarms are configured:
| Alarm | Threshold |
|---|---|
| AU-LAB-EC2-CPU-High | CPU > 80% |
| AU-LAB-EC2-RAM-High | RAM > 85% |
| AU-LAB-EC2-Disk-High | Disk > 80% |

They notify the **AU-LAB-EC2-Alerts** SNS topic, which has a confirmed EMAIL subscription.

{{< workshop-image file="5.6.1-sns.png" alt="SNS topic and email subscription" caption="Figure 5.6.1.1. SNS topic and email subscription" >}}

### Alert history
Open **CloudWatch → Alarms** and the CPU/RAM alarm **History**. The team recorded CPU/RAM alerts and SNS actions on **19 November 2026**; use the actual historical period retained in the team's records. Include the timestamp, timezone and action shown.

{{< workshop-image file="5.6.1-alarms.png" alt="Alarms and SNS action history" caption="Figure 5.6.1.2. Alarms and SNS action history" >}}

### Email delivery evidence
Use an alarm email already received by a team member. Capture the alarm name, time and relevant state, with the recipient address and personal data redacted.

{{< workshop-image file="5.6.1-email.png" alt="Previously received alarm email" caption="Figure 5.6.1.3. Previously received alarm email" >}}

### Operational value
The **metric → alarm → SNS → email** chain informs the team when a resource exceeds a threshold. Matching email and alarm-history records demonstrate that particular notification. RDS metrics are recorded separately; do not claim database alarms without evidence.

This section uses existing history. CPU/RAM stress, forced alarm transitions and new SNS test messages are unnecessary for screenshots.
