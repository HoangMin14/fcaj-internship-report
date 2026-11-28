---
title: "Backend Spring Boot đang vận hành"
date: 2026-11-26
weight: 1
chapter: false
pre: " <b> 5.5.1. </b> "
translationKey: "workshop-5-5-1"
---

### Bản triển khai backend
Spring Boot được vận hành trên EC2 **alphabet-lab-backend-ec2**, cổng **8080**, bằng systemd service **alphabet-universe-backend.service**. Các kết nối RDS, Cognito, S3 và Polly được cấu hình cho môi trường triển khai.

### Minh chứng service
Dùng hồ sơ vận hành đã có hoặc phiên SSM đang được nhóm sử dụng để xem trạng thái service và log khởi động. Có thể đọc bằng các lệnh sau:
```bash
sudo systemctl status alphabet-universe-backend.service --no-pager
sudo journalctl -u alphabet-universe-backend.service -n 50 --no-pager
```
Chụp trạng thái và các dòng log thể hiện ứng dụng đã chạy. Che thông tin cá nhân và thông tin kết nối nhạy cảm trong log. Việc xem trạng thái không yêu cầu build, cài đặt hay restart backend.

{{< workshop-image file="5.5.1-service.png" alt="Backend đang chạy bằng systemd" caption="Hình 5.5.1.1. Backend đang chạy bằng systemd" >}}

### Minh chứng hợp đồng API
Mở **/swagger-ui/index.html** qua domain API của nhóm; xem danh sách các nhóm Auth, User, Learning, Game, Admin và các API tổng hợp. Đối chiếu **/v3/api-docs** khi cần xác nhận schema. Không chụp Authorization header hoặc token trên Swagger.

{{< workshop-image file="5.5.1-swagger.png" alt="Danh sách API của backend triển khai" caption="Hình 5.5.1.2. Danh sách API của backend triển khai" >}}

### Ý nghĩa trong dự án
Ảnh service chứng minh tiến trình triển khai; Swagger chứng minh hợp đồng API mà FE tích hợp. Kết quả nghiệp vụ và việc lưu dữ liệu được minh chứng tại [5.7.1. Minh chứng chức năng Learner và Admin]({{< relref "5-Workshop/5.7-validation/5.7.1-end-to-end" >}}).
