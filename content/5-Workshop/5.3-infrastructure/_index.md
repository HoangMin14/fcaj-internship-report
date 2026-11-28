---
title: "Network and compute infrastructure"
date: 2026-11-26
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
translationKey: "workshop-5-3"
---

Backend infrastructure is deployed in a VPC in **us-east-1**. The child pages document the existing network, workload permissions and running server, with the Console views needed for evidence.

### Evidence sections
- [5.3.1. VPC, subnets, routing and Security Groups]({{< relref "5-Workshop/5.3-infrastructure/5.3.1-network" >}})
- [5.3.2. Backend IAM role]({{< relref "5-Workshop/5.3-infrastructure/5.3.2-iam" >}})
- [5.3.3. EC2, EBS and SSM management]({{< relref "5-Workshop/5.3-infrastructure/5.3.3-ec2-ssm" >}})

Overview images should show EC2 in its public subnet and the database in private subnets. The IAM role represents permissions; SSM represents the management channel already used.
