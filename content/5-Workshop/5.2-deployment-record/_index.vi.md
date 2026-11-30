---
title: "Thông tin triển khai và hồ sơ minh chứng"
date: 2026-11-26
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
translationKey: "workshop-5-2"
---

### Thông tin của hệ thống
| Thành phần | Giá trị được ghi nhận |
|---|---|
| Frontend | Amplify app **english-learn-game-FE**, tích hợp GitHub, branch main |
| Backend | EC2 **alphabet-lab-backend-ec2**, Spring Boot |
| Dịch vụ backend | **alphabet-universe-backend.service** |
| Database | RDS PostgreSQL **alphabet-lab-postgres** |
| Media | S3 bucket **wordmotion-topic-images** |
| Định tuyến S3 | S3 Gateway Endpoint **alphabet-lab-s3-gateway**, `vpce-01b53ae0f9f90ca02`, service `com.amazonaws.us-east-1.s3`, liên kết **alphabet-lab-public-rt** |
| API HTTPS | CloudFront distribution của dự án |
| Danh tính | Cognito User Pool và App Client đang cấu hình cho ứng dụng |

### Hồ sơ cần đối chiếu
Mở repository/commit đã bàn giao và lịch sử deployment hiện có. Với frontend, Amplify thể hiện branch, commit và trạng thái deployment. Với backend, dùng thông tin phiên bản JAR hoặc biên bản triển khai nhóm đã lưu nếu có. Chỉ ghi một commit là bản đang chạy khi hồ sơ tương ứng xác nhận được.

{{< workshop-image file="5.2-deployment-record.png" alt="Phiên bản và lịch sử triển khai" caption="Hình 5.2.1. Phiên bản và lịch sử triển khai" >}}

### Chuẩn bị chụp ảnh
Dùng quyền xem tài nguyên đã được nhóm cấp. Lập danh sách người phụ trách chụp AWS Console, màn hình sản phẩm, dữ liệu và email cảnh báo. Các trang con phía sau chỉ dẫn đúng màn hình cần mở; thông tin mật được che trong bản chia sẻ.

Các số lượng bản ghi, thời điểm nhận thư và trạng thái tài nguyên được lấy từ ảnh thực tế của nhóm, thay vì điền theo ví dụ.
