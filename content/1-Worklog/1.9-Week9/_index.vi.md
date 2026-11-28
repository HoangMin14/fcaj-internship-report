---
title: "Tuần 9 — Kiểm thử và triển khai backend AWS"
date: 2026-11-25
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
translationKey: "worklog-week-9"
---

**Khoảng ngày phân bổ:** 09/11/2026 – 13/11/2026.  

### Mục tiêu tuần 9:

- Rà soát các trường hợp sai/biên và triển khai backend với compute, mạng, IAM phù hợp.
- Thiết lập quan sát hệ thống/ứng dụng và cấu hình đăng ký email cảnh báo.

### Các công việc cần triển khai trong tuần này:

| Thứ | Ngày phân bổ | Nội dung học / công việc | Đầu ra / điểm kiểm tra |
|---|---|---|---|
| Thứ Hai | 09/11/2026 | Chạy/rà negative test và regression Auth/Game/Admin/audio/CORS; sửa validation/JWT/lỗi AWS; xử lý Maven test không resolve DB_URL | Có báo cáo ca sai/biên; vòng lịch sử 265 case ghi 239 đạt, 26 assertion chưa đạt; các vòng sửa được kiểm tra riêng, không cộng chồng số test |
| Thứ Ba | 10/11/2026 | Thiết lập/đối chiếu **VPC**, public subnet, route table, **Internet Gateway**, **Security Group** và đường kết nối backend | Routing và rule phù hợp cho EC2; xác định source/port và yêu cầu gọi các dịch vụ ngoài |
| Thứ Tư | 11/11/2026 | Triển khai **EC2** Amazon Linux/Corretto, **EBS** root gp3 mã hóa và **IAM Role/Instance Profile** cho S3/Polly/Cognito | Backend có máy chạy và quyền workload; kiểm tra storage/dung lượng; không đặt access key trong source |
| Thứ Năm | 12/11/2026 | Cấu hình JAR, systemd, EnvironmentFile/properties, DB connection và quy trình start/restart/log | Service backend vận hành được theo ghi chú thực hành; xác định đúng unit/env runtime, kiểm tra API và media sau deploy |
| Thứ Sáu | 13/11/2026 | Tích hợp **CloudWatch Agent**, metrics/logs/alarms/dashboard và **SNS** email subscription | Có cấu hình quan sát/cảnh báo; xác nhận metric/log mới; subscription confirmed chưa đủ chứng minh email đã được giao |

### Kết quả đạt được tuần 9:

- Đã có báo cáo kiểm thử các trường hợp sai/biên cho Auth, Game, Admin và media; vòng được ghi nhận gồm 265 ca, 239 đạt và 26 assertion chưa đạt tại thời điểm báo cáo.
- Rà soát validation, xác thực JWT, phân loại lỗi AWS, CORS và cấu hình môi trường khi chạy Maven test; theo dõi kết quả từng vòng sửa riêng.
- Thiết lập/đối chiếu mạng VPC, public subnet, route table, Internet Gateway và Security Group phục vụ backend EC2.
- Triển khai backend trên EC2 với Amazon Linux/Corretto, EBS root gp3 mã hóa và IAM Role/Instance Profile cho quyền truy cập dịch vụ AWS.
- Cấu hình chạy JAR bằng systemd, nạp biến môi trường qua EnvironmentFile và kiểm tra kết nối database, API, log sau deploy.
- Tích hợp CloudWatch Agent, metrics, logs, alarms/dashboard và SNS email subscription để quan sát, cảnh báo sự cố.
- Xác định bước nghiệm thu còn cần bằng chứng: không coi subscription confirmed là đã nhận email cảnh báo và không coi toàn bộ ca lỗi đã được xử lý chỉ từ một vòng test.
