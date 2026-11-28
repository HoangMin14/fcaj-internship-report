---
title: "Blog 3"
menuTitle: "Well-Architected Framework"
date: "2026-11-28"
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
translationKey: "blog-report-3-3"
---

# AWS Well-Architected Framework: A foundation for a professional cloud system

**Post author:** Nguyễn Đình Đạt — team member.

This page summarises the team member's post. It introduces the AWS Well-Architected Framework as a systematic way to design and operate on AWS: beyond making an application run, teams assess security, reliability, performance, cost and resource use.

### Key points

- The six pillars are Operational Excellence, Security, Reliability, Performance Efficiency, Cost Optimization and Sustainability.
- Each pillar provides questions for examining architectural decisions and identifying improvements.
- Infrastructure as Code, CloudWatch, IAM, backups, caching and S3 Lifecycle are options to apply according to the workload.
- Multi-AZ, Auto Scaling, Reserved Instances and Savings Plans require consideration of demand, load and usage plans.
- Architecture review is continuous, with priorities based on risk and the team's resources.

### Post image

{{< blog-image file="blog-03-well-architected.png" alt="Screenshot of Nguyễn Đình Đạt's AWS Well-Architected Framework post" caption="Figure 3.3.1. Nguyễn Đình Đạt's post about the AWS Well-Architected Framework" >}}

### Link

[View Nguyễn Đình Đạt's author page in the Facebook group](https://www.facebook.com/groups/660548818043427/user/100084999555316?locale=vi_VN).

This link opens the author's group profile; the accompanying screenshot shows the post.

### Explanatory guide

#### 1. Context

Creating an EC2 instance or S3 bucket to run an application is a starting point. Changing demand, incident resilience and budget constraints require teams to examine further design decisions. The AWS Well-Architected Framework offers questions for considering those trade-offs. [AWS: Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html).

#### 2. The six pillars

| Pillar | Question to consider | Examples discussed in the post |
|---|---|---|
| **Operational Excellence** | How does the team deploy, observe and respond to changes/incidents? | Infrastructure as Code, change tracking, CloudWatch logs/metrics and alarms |
| **Security** | Who has access, and how is data protected? | Least-privilege IAM, encryption at rest/in transit, root-account management and threat-detection tools |
| **Reliability** | How does the system recover from component failures? | Multiple Availability Zones, demand-based Auto Scaling, backups and restore tests |
| **Performance Efficiency** | Do the selected resources fit the workload? | EC2 sizing based on load, suitable caching and serverless evaluation |
| **Cost Optimization** | Does spending match value and utilisation? | Reviewing unused resources, S3 Lifecycle, considering Reserved Instances/Savings Plans for predictable demand |
| **Sustainability** | Can the same outcome require fewer resources and less energy? | Optimising code, data and utilisation; considering appropriate hardware architectures |

The pillar names follow [AWS: The pillars of the framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/the-pillars-of-the-framework.html); the examples summarise the team member's post.

#### 3. Applying the ideas to a project review

1. Describe the workload, users, data and operating objectives.
2. Draw the current architecture and identify deployed components.
3. Ask questions under each pillar and examine configuration, logs or test results.
4. Record strengths, risks and current limitations.
5. Prioritise improvements by impact, feasibility and budget.
6. Review again after architectural changes or increased demand.

This is a practical application of the post's ideas. Service choices should follow actual needs: backups require restoration checks, while long-term pricing commitments require a corresponding usage plan.

### Lessons

Nguyễn Đình Đạt's post emphasises examining a system from several perspectives and improving it through repeated reviews. The framework helps a team explain its architectural choices and identify what must be verified during operation.
