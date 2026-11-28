---
title: "Cấu hình sao lưu và bản sao hiện có"
date: 2026-11-26
weight: 3
chapter: false
pre: " <b> 5.6.3. </b> "
translationKey: "workshop-5-6-3"
---

### Cấu hình RDS đã ghi nhận
RDS PostgreSQL của dự án có automated backup retention **1 ngày**, mã hóa storage và **Deletion protection** bật. Đây là cấu hình vận hành của database hiện tại.

Mở **RDS → database → Maintenance & backups / Configuration** để chụp retention, backup window và deletion protection theo Console thực tế.

{{< workshop-image file="5.6.3-backup-settings.png" alt="Cấu hình backup RDS hiện tại" caption="Hình 5.6.3.1. Cấu hình backup RDS hiện tại" >}}

### Các bản sao có sẵn
Mở phần **Automated backups** và **Snapshots** liên quan database để ghi nhận các bản sao thực tế đang có. Nếu không có manual snapshot thì chụp trạng thái hiện tại, không cần tạo thêm. Với EBS, chỉ ghi nhận snapshot khi thực sự có bản sao tương ứng.

{{< workshop-image file="5.6.3-available-backups.png" alt="Danh sách backup đang có" caption="Hình 5.6.3.2. Danh sách backup đang có" >}}

### Minh chứng chứng tỏ điều gì?
Cấu hình retention chứng minh chính sách đã bật; danh sách backup chứng minh bản sao đang được ghi nhận tại thời điểm chụp. Hai loại ảnh này chưa chứng minh một lần restore đã thành công.

Nếu nhóm đã có biên bản hoặc ảnh restore từ trước, có thể bổ sung vào hồ sơ với thời điểm và kết quả thật. Phần Workshop không yêu cầu tạo database restore, snapshot mới hoặc xóa tài nguyên để hoàn tất báo cáo.

### Vai trò trong dự án
Backup hỗ trợ khả năng phục hồi dữ liệu; deletion protection giảm nguy cơ xóa nhầm instance. Kết luận về RPO/RTO hoặc khả năng phục hồi chỉ được ghi khi nhóm có phép đo và bằng chứng tương ứng.
