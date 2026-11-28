---
title: "RDS PostgreSQL và dữ liệu nghiệp vụ"
date: 2026-11-26
weight: 1
chapter: false
pre: " <b> 5.4.1. </b> "
translationKey: "workshop-5-4-1"
---

### Database đã triển khai
Ứng dụng sử dụng RDS PostgreSQL **alphabet-lab-postgres**, instance **db.t4g.micro**, **Single-AZ**, ổ **20 GiB gp2** có mã hóa. Database không public; kết nối backend đi trong VPC qua TCP **5432**.

DB subnet group **alphabet-lab-rds-subnet-group** gồm hai private subnet ở hai AZ. Cấu hình này đáp ứng phạm vi subnet group; instance hiện tại vẫn là Single-AZ.

### Minh chứng cấu hình
Mở **RDS → Databases → alphabet-lab-postgres → Connectivity & security / Configuration**. Chụp trạng thái, engine, instance class, Publicly accessible, VPC, subnet group và security group. Thông tin backup được trình bày riêng tại [5.6.3. Cấu hình sao lưu và bản sao hiện có]({{< relref "5-Workshop/5.6-operations/5.6.3-backup-evidence" >}}).

{{< workshop-image file="5.4.1-rds-private.png" alt="Cấu hình RDS đang sử dụng" caption="Hình 5.4.1.1. Cấu hình RDS đang sử dụng" >}}

### Minh chứng cấu trúc dữ liệu
Mở schema của database ứng dụng bằng công cụ nhóm đang dùng với quyền xem. Chụp các bảng và quan hệ chính: users, topics, vocabularies, game_sessions, session_attempts, user_progress, weekly_scores và game_config_audits. Tên bảng và số lượng phải theo schema thực tế.

{{< workshop-image file="5.4.1-schema.png" alt="Schema của database ứng dụng" caption="Hình 5.4.1.2. Schema của database ứng dụng" >}}

### Vai trò trong sản phẩm
RDS lưu tài khoản local, nội dung học, phiên chơi, từng lần trả lời, tiến độ, điểm và lịch sử chỉnh cấu hình. Ảnh schema chứng minh cấu trúc; bằng chứng dữ liệu liên kết với giao diện được bổ sung tại [5.7.1. Minh chứng chức năng Learner và Admin]({{< relref "5-Workshop/5.7-validation/5.7.1-end-to-end" >}}). Các truy vấn phục vụ chụp ảnh chỉ đọc dữ liệu cần thiết và che thông tin cá nhân.
