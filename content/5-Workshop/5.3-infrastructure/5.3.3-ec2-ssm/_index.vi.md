---
title: "EC2, EBS và quản trị bằng SSM"
date: 2026-11-26
weight: 3
chapter: false
pre: " <b> 5.3.3. </b> "
translationKey: "workshop-5-3-3"
---

### Máy chủ và ổ đĩa
EC2 **alphabet-lab-backend-ec2** sử dụng **t3.small**, private IP được ghi nhận **10.20.1.50**, public subnet và IMDSv2 required. Root EBS **gp3 16 GiB**, mã hóa.

Mở **EC2 → Instances → Details/Storage** và volume tương ứng để chụp instance type, subnet, IAM role, metadata setting và encrypted volume.

{{< workshop-image file="5.3.3-ec2-ebs.png" alt="EC2 và EBS của dự án" caption="Hình 5.3.3.1. EC2 và EBS của dự án" >}}

### Quản trị đã sử dụng
Systems Manager quản lý EC2 qua SSM Agent; nhóm đã sử dụng Session Manager. Mở **Managed nodes/Fleet Manager** và **Session Manager → Session history** để chụp node và phiên quản trị đã ghi nhận.

{{< workshop-image file="5.3.3-ssm-session.png" alt="SSM node và lịch sử phiên" caption="Hình 5.3.3.2. SSM node và lịch sử phiên" >}}

### Ý nghĩa trong dự án
EC2 chạy ứng dụng; EBS lưu hệ điều hành/JAR và dữ liệu cục bộ của máy. Dữ liệu học/game nằm trên RDS. Minh chứng SSM cho thấy kênh quản trị của nhóm và không cần diễn tập lại thao tác quản trị để lấy ảnh.
