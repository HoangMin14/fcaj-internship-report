---
title: "Tuần 10 — Vận hành, tích hợp deploy và bàn giao"
date: 2026-11-25
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
translationKey: "worklog-week-10"
---

**Khoảng ngày phân bổ:** 16/11/2026 – 20/11/2026.  

### Mục tiêu tuần 10:

- Vận hành EC2 qua Systems Manager và kiểm toán AWS API qua CloudTrail.
- Tích hợp FE/BE đã deploy, bàn giao kiến trúc và chuẩn bị chuyển database sang RDS.

### Các công việc cần triển khai trong tuần này:

| Thứ | Ngày phân bổ | Nội dung học / công việc | Đầu ra / điểm kiểm tra |
|---|---|---|---|
| Thứ Hai | 16/11/2026 | Sử dụng **Systems Manager**: managed node/Agent, Session Manager và Run Command để kiểm tra EC2/backend | Có kênh quản trị và chạy lệnh; đối chiếu service/log. Không mặc định dùng SSM là đã tự xóa rule SSH |
| Thứ Ba | 17/11/2026 | Sử dụng **CloudTrail** với Event history và Trail → **S3 audit logs**, đối chiếu scope và retention | Giữ đủ hai nhánh đã được bạn xác nhận; phân biệt audit AWS API với log app/SQL và cửa sổ Event history 90 ngày |
| Thứ Tư | 18/11/2026 | Phối hợp FE trên **Amplify/GitHub** và cấu hình/đối chiếu **CloudFront** cho API EC2: origin, HTTPS viewer, methods và cache | FE tải từ Amplify rồi gọi API HTTPS qua CloudFront; origin hiện HTTP 8080, không ghi HTTPS end-to-end |
| Thứ Năm | 19/11/2026 | Hoàn thiện env CORS/frontend/OAuth callback theo FE deploy; kiểm tra preflight/login và phân loại 504; chuẩn bị kiểm chứng EBS/SNS email | Có kết quả HTTP/preflight 200 và bạn xác nhận login deploy được; Google E2E/mail cảnh báo còn phải kiểm chứng riêng; không chốt nguyên nhân 504 khi thiếu log |
| Thứ Sáu | 20/11/2026 | Hoàn thiện sơ đồ AWS và tài liệu bàn giao/giới thiệu; chuẩn bị phương án **RDS**, runbook migration/rollback và cách cập nhật kiến trúc | Có mô tả đường 01–22 và kiến trúc đích; các bước chuyển DB được chuẩn bị để thực hiện ở T2 tuần 11, chưa tự đánh dấu migration hoàn tất |

### Kết quả đạt được tuần 10:

- Sử dụng Systems Manager để quản trị EC2 qua Session Manager/Run Command và kiểm tra service, log backend.
- Đã xác nhận sử dụng cả CloudTrail Event history và Trail lưu log về S3; phân biệt nhật ký thao tác AWS với log ứng dụng trong CloudWatch.
- Phối hợp FE triển khai Amplify kết nối GitHub để tự build/deploy; xác định rõ FE được phục vụ từ Amplify.
- Sử dụng CloudFront làm điểm vào HTTPS cho API backend EC2; mô tả đúng viewer HTTPS và origin hiện dùng HTTP port 8080.
- Cập nhật/đối chiếu biến môi trường CORS, frontend URL và Cognito callback theo FE deploy; đã có kết quả preflight/HTTP 200 và xác nhận đăng nhập trên bản deploy.
- Hoàn thiện sơ đồ kiến trúc, mô tả các đường đi và tài liệu bàn giao để member hiểu vai trò từng dịch vụ.
- Chuẩn bị runbook chuyển Supabase sang RDS, các bước kiểm tra và rollback; Google E2E, email cảnh báo và cutover database được theo dõi theo kết quả thực tế.
