---
title: "Backend IAM role"
date: 2026-11-26
weight: 2
chapter: false
pre: " <b> 5.3.2. </b> "
translationKey: "workshop-5-3-2"
---

### Configured workload permissions
EC2 uses **AlphabetUniverseEc2BackendRole** through its instance profile. Recorded permissions include:
- S3 GetObject/PutObject for **topic-images/** and **vocabulary-audio/**.
- **polly:SynthesizeSpeech**.
- Cognito **AdminDisableUser** and **AdminEnableUser** on the application pool.
- **AmazonSSMManagedInstanceCore** and **CloudWatchAgentServerPolicy**.

### Evidence to capture
Open the existing role's **Permissions** tab. Capture policies and application Action/Resource scope, combining views if necessary. Compare the instance profile attached to EC2.

{{< workshop-image file="5.3.2-role-policy.png" alt="Assigned backend IAM permissions" caption="Figure 5.3.2.1. Assigned backend IAM permissions" >}}

### Project role
The instance profile provides temporary AWS workload credentials. Website Learner/Admin permissions belong to the application's business data.
