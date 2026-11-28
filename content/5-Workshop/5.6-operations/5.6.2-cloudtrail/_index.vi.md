---
title: "CloudTrail: Event history và Trail lưu S3"
date: 2026-11-26
weight: 2
chapter: false
pre: " <b> 5.6.2. </b> "
translationKey: "workshop-5-6-2"
---

### Hai phần đã sử dụng
Nhóm sử dụng CloudTrail theo hai nhánh:
1. **Event history** để tra cứu các management event trong **90 ngày gần nhất**, theo Region đang xem.
2. **Trail alphabetuniverse-audit-trail** để chuyển log tới bucket S3 **aws-cloudtrail-logs-…** và lưu theo cấu hình của bucket.

Hai nhánh cùng thuộc CloudTrail. Event history không phải một bucket và không thay thế cấu hình lưu log của Trail.

### Minh chứng Event history
Mở **CloudTrail → Event history**, chọn Region và khoảng thời gian có hoạt động quản trị đã diễn ra. Chụp bộ lọc, event time, event name, identity và resource liên quan; che thông tin định danh cần thiết.

{{< workshop-image file="5.6.2-event-history.png" alt="Tra cứu management events trên CloudTrail" caption="Hình 5.6.2.1. Tra cứu management events trên CloudTrail" >}}

### Minh chứng Trail và file log
Mở Trail hiện có, xem trạng thái logging, phạm vi multi-Region, management events và data event selectors. Trail của dự án có management events và S3 data events cho hai prefix media. Sau đó mở bucket đích để chụp object log đã được giao.

{{< workshop-image file="5.6.2-trail-s3.png" alt="Trail và log đã giao vào S3" caption="Hình 5.6.2.2. Trail và log đã giao vào S3" >}}

### Ý nghĩa và cách vẽ
Sơ đồ thể hiện **CloudTrail → Event history** là nhánh tra cứu và **CloudTrail → S3 log bucket** là nhánh lưu trữ. Trail hiện được ghi nhận không gửi log sang CloudWatch Logs. Thời gian lưu trên S3 phụ thuộc chính sách của bucket; không gán mặc định 90 ngày cho nhánh này.

CloudTrail ghi thao tác AWS. Lịch sử Admin đổi cấu hình game là dữ liệu **game_config_audits** trong RDS, được minh chứng ở phần chức năng ứng dụng.
