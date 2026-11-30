---
title: "Tổng quan dự án đã triển khai"
date: 2026-11-26
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
translationKey: "workshop-5-1"
---

Alphabet Universe là ứng dụng học từ vựng tiếng Anh qua hình ảnh, âm thanh và trò chơi sắp xếp chữ cái. Nhóm đã hoàn thành frontend, backend, dữ liệu nghiệp vụ và triển khai trên AWS. Phần Workshop trình bày hệ thống đang có cùng các ảnh minh chứng cho kết quả triển khai.

### Kiến trúc của dự án
Frontend sử dụng TypeScript và CSS được hosting bằng Amplify; CloudFront cung cấp điểm vào HTTPS cho API Spring Boot trên EC2. Cognito quản lý danh tính, RDS PostgreSQL lưu nghiệp vụ, S3 lưu ảnh/audio và Polly tạo phát âm. IAM, VPC, EBS, Systems Manager, CloudWatch, SNS, CloudTrail và WAF đảm nhiệm các phần hạ tầng, quyền và vận hành.

{{< workshop-image file="5.1-architecture.png" alt="Kiến trúc Alphabet Universe đã triển khai" caption="Hình 5.1.1. Kiến trúc Alphabet Universe đã triển khai" >}}

EC2 truy cập S3 cùng Region qua **S3 Gateway Endpoint alphabet-lab-s3-gateway**, liên kết với public route table. Trình duyệt tải media trực tiếp bằng presigned URL; luồng này khác với kết nối EC2–S3.

### Phạm vi minh chứng
- Hạ tầng backend tại **us-east-1**; Amplify được quản lý tại **ap-southeast-2**.
- Hai vai trò **Learner** và **Admin**; dữ liệu học/game được lưu trên RDS.
- Ảnh cần phản ánh đúng Region, cấu hình, thời điểm và trạng thái của tài nguyên nhóm đang sử dụng.
- Phần ghi nhận vận hành dựa trên log, lịch sử cảnh báo và dữ liệu đã có.

### Cách bổ sung ảnh
Mở tài nguyên hiện có hoặc màn hình đã hoàn thành, xem thông tin cần chứng minh và chụp tại vị trí được chỉ dẫn. Sơ đồ lấy từ bản vẽ hiện tại của nhóm. Chú thích và nội dung báo cáo được đối chiếu với ảnh trước khi nộp.
