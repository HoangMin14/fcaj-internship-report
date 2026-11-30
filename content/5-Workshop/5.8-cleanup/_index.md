---
title: "Clean up resources"
date: 2026-11-27
weight: 8
chapter: false
pre: " <b> 5.8. </b> "
translationKey: "workshop-5-8"
---

### Scope: capture deletion controls only

**SCREENSHOTS ONLY — DO NOT DELETE RESOURCES.**

This Clean up section records where Alphabet Universe resources are managed for deletion. Members open existing list/detail pages, identify the deletion control and take a screenshot. The team's system remains in place.

**Do not click Delete, Delete app, Delete user pool, Delete volume, Delete VPC, Terminate or a trash icon — including an initial button that opens a confirmation dialog. Do not press Enter/Space while a deletion control has focus.**

If a confirmation dialog is accidentally open, do not type a resource name/confirmation phrase or select approval checkboxes. Choose **Cancel** or close it with **X**.

### Screenshot procedure for every resource

1. Verify the account, Region and project resource name/ID.
2. Open its list/detail page; select only its checkbox if needed to reveal action controls.
3. For an Actions or Instance state menu, open the menu only; do not select Delete/Terminate.
4. Capture the name/ID, current state and deletion control together. Combine two views of the same resource if necessary.
5. If a control is disabled, unavailable or hidden, capture the current state and note what you can observe. Do not change permissions, protections or settings to make it available.
6. Close the menu or return to the list through normal navigation. Leave the resource intact.

The order below is a **screenshot order**, not an actual deletion procedure. AWS links help identify controls; do not carry out the linked deletion steps.

### Screenshot locations by service

#### 1. AWS Amplify

**Resource:** english-learn-game-FE. **Region:** ap-southeast-2.

**Page/menu navigation:** Amplify → app → App settings → General settings.

**Stop point:** Open the app's General settings and capture its name and the Delete app area. Do not click the button.

Control reference: [AWS Amplify — AWS](https://docs.aws.amazon.com/hands-on/latest/deploy-webapp-amplify/module-five.html).

{{< workshop-image file="5.8-cleanup-amplify.png" alt="Figure 5.8.1. AWS Amplify: deletion control — not executed" caption="Figure 5.8.1. AWS Amplify: deletion control — not executed" >}}

#### 2. Amazon CloudFront

**Resource:** Distribution API SignLy. **Region:** Global.

**Page/menu navigation:** CloudFront → Distributions → select distribution.

**Stop point:** Select the distribution and capture its name/ID, status and Delete control. Leave a disabled Delete control as it is; do not disable the distribution.

Control reference: [Amazon CloudFront — AWS](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/HowToDeleteDistribution.html).

{{< workshop-image file="5.8-cleanup-cloudfront.png" alt="Figure 5.8.2. Amazon CloudFront: deletion control — not executed" caption="Figure 5.8.2. Amazon CloudFront: deletion control — not executed" >}}

#### 3. AWS WAF

**Resource:** CloudFront Web ACL. **Region:** Global (CloudFront).

**Page/menu navigation:** WAF → Resources & protection packs (web ACLs) / Web ACLs → select Web ACL.

**Stop point:** Capture the Web ACL, association and Delete/trash control if available. Do not click the icon or disassociate any resources.

Control reference: [AWS WAF — AWS](https://docs.aws.amazon.com/waf/latest/developerguide/web-acl-deleting.html).

{{< workshop-image file="5.8-cleanup-waf.png" alt="Figure 5.8.3. AWS WAF: deletion control — not executed" caption="Figure 5.8.3. AWS WAF: deletion control — not executed" >}}

#### 4. Amazon EC2

**Resource:** alphabet-lab-backend-ec2. **Region:** us-east-1.

**Page/menu navigation:** EC2 → Instances → select instance → open Instance state.

**Stop point:** Only open the Instance state menu and capture the name/ID, state and Terminate (delete) instance entry. Do not select it, stop or reboot the instance.

Control reference: [Amazon EC2 — AWS](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/terminating-instances.html).

{{< workshop-image file="5.8-cleanup-ec2.png" alt="Figure 5.8.4. Amazon EC2: deletion control — not executed" caption="Figure 5.8.4. Amazon EC2: deletion control — not executed" >}}

#### 5. Amazon EBS

**Resource:** EC2 root volume. **Region:** us-east-1.

**Page/menu navigation:** EC2 → Volumes → select volume → open Actions.

**Stop point:** Match the volume ID to EC2, then capture its state/attachment and Delete volume entry. An attached volume can disable the action; do not detach it.

Control reference: [Amazon EBS — AWS](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-deleting-volume.html).

{{< workshop-image file="5.8-cleanup-ebs.png" alt="Figure 5.8.5. Amazon EBS: deletion control — not executed" caption="Figure 5.8.5. Amazon EBS: deletion control — not executed" >}}

#### 6. Amazon RDS

**Resource:** alphabet-lab-postgres. **Region:** us-east-1.

**Page/menu navigation:** RDS → Databases → select DB → open Actions.

**Stop point:** Capture the DB identifier/status and Delete entry. Preserve deletion protection; do not modify it, create a snapshot or enter a deletion confirmation.

Control reference: [Amazon RDS — AWS](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_DeleteInstance.html).

{{< workshop-image file="5.8-cleanup-rds.png" alt="Figure 5.8.6. Amazon RDS: deletion control — not executed" caption="Figure 5.8.6. Amazon RDS: deletion control — not executed" >}}

#### 7. Amazon S3 — media

**Resource:** wordmotion-topic-images. **Region:** bucket Region.

**Page/menu navigation:** S3 → Buckets → select bucket media.

**Stop point:** Capture the media bucket name and Delete button in the bucket list. Do not click Delete, empty the bucket or delete objects/versions.

Control reference: [Amazon S3 — media — AWS](https://docs.aws.amazon.com/AmazonS3/latest/userguide/delete-bucket.html).

{{< workshop-image file="5.8-cleanup-s3-media.png" alt="Figure 5.8.7. Amazon S3 — media: deletion control — not executed" caption="Figure 5.8.7. Amazon S3 — media: deletion control — not executed" >}}

#### 8. Amazon S3 — CloudTrail logs

**Resource:** aws-cloudtrail-logs-… (actual Trail bucket). **Region:** bucket Region.

**Page/menu navigation:** S3 → Buckets → select bucket log.

**Stop point:** Match the bucket to the Trail before capturing Delete. Keep all logs; do not empty the bucket, change lifecycle settings or delete it.

Control reference: [Amazon S3 — CloudTrail logs — AWS](https://docs.aws.amazon.com/AmazonS3/latest/userguide/delete-bucket.html).

{{< workshop-image file="5.8-cleanup-s3-logs.png" alt="Figure 5.8.8. Amazon S3 — CloudTrail logs: deletion control — not executed" caption="Figure 5.8.8. Amazon S3 — CloudTrail logs: deletion control — not executed" >}}

#### 9. Amazon Cognito

**Resource:** project User Pool. **Region:** us-east-1.

**Page/menu navigation:** Cognito → User pools → project pool → Settings / User pool security.

**Stop point:** Capture the User Pool identity, Delete user pool control if visible, and current protection state. Do not delete, deactivate protection, or remove users or App Clients.

Control reference: [Amazon Cognito — AWS](https://docs.aws.amazon.com/cognito/latest/developerguide/user-pool-settings-deletion-protection.html).

{{< workshop-image file="5.8-cleanup-cognito.png" alt="Figure 5.8.9. Amazon Cognito: deletion control — not executed" caption="Figure 5.8.9. Amazon Cognito: deletion control — not executed" >}}

#### 10. Amazon CloudWatch

**Resource:** AU-LAB-EC2-CPU-High / RAM-High / Disk-High. **Region:** us-east-1.

**Page/menu navigation:** CloudWatch → Alarms → All alarms → select alarm → open Actions.

**Stop point:** Capture the alarm name, state and Delete entry. Do not select Delete, disable actions, change thresholds or force an alarm state.

Control reference: [Amazon CloudWatch — AWS](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Edit-CloudWatch-Alarm.html).

{{< workshop-image file="5.8-cleanup-cloudwatch.png" alt="Figure 5.8.10. Amazon CloudWatch: deletion control — not executed" caption="Figure 5.8.10. Amazon CloudWatch: deletion control — not executed" >}}

#### 11. Amazon SNS

**Resource:** AU-LAB-EC2-Alerts. **Region:** us-east-1.

**Page/menu navigation:** SNS → Topics → select topic.

**Stop point:** Capture the topic name/ARN and Delete button. Do not delete topics/subscriptions or publish a message for the screenshot.

Control reference: [Amazon SNS — AWS](https://docs.aws.amazon.com/sns/latest/dg/sns-delete-subscription-topic.html).

{{< workshop-image file="5.8-cleanup-sns.png" alt="Figure 5.8.11. Amazon SNS: deletion control — not executed" caption="Figure 5.8.11. Amazon SNS: deletion control — not executed" >}}

#### 12. AWS CloudTrail

**Resource:** alphabetuniverse-audit-trail. **Region:** Trail home Region.

**Page/menu navigation:** CloudTrail → Trails → open Trail.

**Stop point:** Capture the Trail name, logging status and Delete control. Do not click Delete, stop logging or change event selectors.

Control reference: [AWS CloudTrail — AWS](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-delete-trails-console.html).

{{< workshop-image file="5.8-cleanup-cloudtrail.png" alt="Figure 5.8.12. AWS CloudTrail: deletion control — not executed" caption="Figure 5.8.12. AWS CloudTrail: deletion control — not executed" >}}

#### 13. AWS IAM

**Resource:** AlphabetUniverseEc2BackendRole. **Region:** Global.

**Page/menu navigation:** IAM → Roles → find and select role.

**Stop point:** Capture the role name and Delete button in the Roles list. Do not click Delete, detach policies/instance profiles or revoke sessions.

Control reference: [AWS IAM — AWS](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_manage_delete.html).

{{< workshop-image file="5.8-cleanup-iam.png" alt="Figure 5.8.13. AWS IAM: deletion control — not executed" caption="Figure 5.8.13. AWS IAM: deletion control — not executed" >}}

#### 14. S3 Gateway Endpoint

**Resource:** alphabet-lab-s3-gateway (`vpce-01b53ae0f9f90ca02`), VPC alphabet-lab-vpc. **Region:** us-east-1.

**Page/menu navigation:** VPC → Endpoints → select the endpoint → open Actions.

**Stop point:** Capture the endpoint name/ID and the **Delete VPC endpoints** menu entry. Open the menu only; do not select the deletion action, open a confirmation dialog, or remove route-table associations. Section numbering is the screenshot order.

{{< workshop-image file="5.8-cleanup-vpc-endpoint.png" alt="Figure 5.8.14. S3 Gateway Endpoint: deletion control — not executed" caption="Figure 5.8.14. S3 Gateway Endpoint: deletion control — not executed" >}}

#### 15. Amazon VPC

**Resource:** alphabet-lab-vpc. **Region:** us-east-1.

**Page/menu navigation:** VPC → Your VPCs → select VPC → open Actions.

**Stop point:** Capture the VPC name/ID, CIDR and Delete VPC entry. Do not select it, delete network components or detach the Internet Gateway.

Control reference: [Amazon VPC — AWS](https://docs.aws.amazon.com/vpc/latest/userguide/delete-vpc.html).

{{< workshop-image file="5.8-cleanup-vpc.png" alt="Figure 5.8.15. Amazon VPC: deletion control — not executed" caption="Figure 5.8.15. Amazon VPC: deletion control — not executed" >}}

