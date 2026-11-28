---
title: "EC2, EBS and SSM management"
date: 2026-11-26
weight: 3
chapter: false
pre: " <b> 5.3.3. </b> "
translationKey: "workshop-5-3-3"
---

### Instance and storage
**alphabet-lab-backend-ec2** uses **t3.small**, recorded private IP **10.20.1.50**, a public subnet and required IMDSv2. Its root EBS is encrypted **16 GiB gp3**.

Inspect existing EC2 **Details/Storage** and volume information to capture sizing, subnet, role, metadata settings and encryption.

{{< workshop-image file="5.3.3-ec2-ebs.png" alt="Project EC2 and EBS" caption="Figure 5.3.3.1. Project EC2 and EBS" >}}

### Established administration
SSM Agent manages the instance and the team has used Session Manager. Capture the existing **Managed nodes/Fleet Manager** record and **Session Manager → Session history**.

{{< workshop-image file="5.3.3-ssm-session.png" alt="SSM node and session history" caption="Figure 5.3.3.2. SSM node and session history" >}}

### Project role
EC2 runs the application; EBS stores its operating system/JAR and local files. RDS holds learning/game data. Existing SSM history demonstrates administration without repeating the original operations.
