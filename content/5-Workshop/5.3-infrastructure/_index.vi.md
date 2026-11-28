---
title: "Hạ tầng mạng và máy chủ"
date: 2026-11-26
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
translationKey: "workshop-5-3"
---

Hạ tầng backend được triển khai trong VPC tại **us-east-1**. Các trang con mô tả mạng, quyền workload và máy chủ đã vận hành, kèm vị trí cần chụp trong AWS Console.

### Các phần minh chứng
- [5.3.1. VPC, subnet, định tuyến và Security Group]({{< relref "5-Workshop/5.3-infrastructure/5.3.1-network" >}})
- [5.3.2. IAM Role của backend]({{< relref "5-Workshop/5.3-infrastructure/5.3.2-iam" >}})
- [5.3.3. EC2, EBS và quản trị bằng SSM]({{< relref "5-Workshop/5.3-infrastructure/5.3.3-ec2-ssm" >}})

Ảnh tổng quan cần thể hiện đúng EC2 public subnet và database private subnet. Role IAM là quan hệ cấp quyền; SSM là kênh quản trị đã sử dụng.
