---
title: "CloudTrail: Event history and S3 trail delivery"
date: 2026-11-26
weight: 2
chapter: false
pre: " <b> 5.6.2. </b> "
translationKey: "workshop-5-6-2"
---

### Two capabilities in use
The team uses CloudTrail in two ways:
1. **Event history** for management-event lookup over the **most recent 90 days** in the selected Region.
2. **alphabetuniverse-audit-trail** for log delivery to the **aws-cloudtrail-logs-…** S3 bucket, with retention governed by that bucket's configuration.

Both belong to CloudTrail. Event history is not a bucket and does not replace Trail log storage.

### Event history evidence
Open **CloudTrail → Event history**, select the Region and a period containing existing administrative activity. Capture filters, event time, event name, identity and related resource, redacting identifiers as needed.

{{< workshop-image file="5.6.2-event-history.png" alt="CloudTrail management-event lookup" caption="Figure 5.6.2.1. CloudTrail management-event lookup" >}}

### Trail and delivered-log evidence
Open the existing Trail and inspect logging status, multi-Region scope, management events and data-event selectors. The project Trail records management events and S3 data events for the two media prefixes. Then open the destination bucket to capture delivered log objects.

{{< workshop-image file="5.6.2-trail-s3.png" alt="Trail and logs delivered to S3" caption="Figure 5.6.2.2. Trail and logs delivered to S3" >}}

### Value and diagram representation
Show **CloudTrail → Event history** as the lookup branch and **CloudTrail → S3 log bucket** as the storage branch. The recorded Trail does not export to CloudWatch Logs. S3 retention depends on the bucket policy; the 90-day Event history window must not be assigned to S3 storage.

CloudTrail records AWS operations. Admin game-configuration history is application data in RDS **game_config_audits**, evidenced in the functional section.
