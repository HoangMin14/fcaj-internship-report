---
title: "Tuần 4 — EC2"
date: 2026-11-25
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
translationKey: "worklog-week-4"
---

**Khoảng ngày phân bổ:** 05/10/2026 – 09/10/2026.  

### Mục tiêu tuần 4:

- Hiểu cách lựa chọn AMI, instance type, tài nguyên và trách nhiệm vận hành EC2.
- Giải thích vòng đời storage và các điều kiện kết nối SSH.

### Các công việc cần triển khai trong tuần này:

| Thứ | Ngày phân bổ | Nội dung học / công việc | Đầu ra / điểm kiểm tra |
|---|---|---|---|
| Thứ Hai | 05/10/2026 | So sánh hạ tầng truyền thống và cloud; pay-as-you-go, elasticity và trách nhiệm vận hành EC2 | Phân biệt việc AWS quản lý với OS/runtime/app mà người dùng vẫn quản lý |
| Thứ Ba | 06/10/2026 | Học EC2 instance, CPU/RAM/disk/network, Region/AZ/VPC/subnet | Vẽ vị trí máy backend và giải thích vai trò từng tài nguyên |
| Thứ Tư | 07/10/2026 | Học AMI, instance type và lựa chọn cấu hình lab | Lập phiếu cấu hình máy và phân biệt image với năng lực CPU/RAM |
| Thứ Năm | 08/10/2026 | Học EBS/Instance Store, root volume và vòng đời storage | Giải thích dữ liệu qua reboot/stop/terminate; kiểm tra DeleteOnTermination thay vì giả định EBS luôn còn |
| Thứ Sáu | 09/10/2026 | Học SG, port, key pair và SSH theo AMI | Giải thích đường kết nối SSH, quyền mạng và xác thực bằng key; bảo quản private key đúng cách |

### Kết quả đạt được tuần 4:

- Hiểu vai trò của EC2 trong việc chạy backend; phân biệt máy chủ cloud với cách tự vận hành hạ tầng truyền thống.
- Hiểu các thành phần CPU, RAM, storage và network để lựa chọn cấu hình máy phù hợp với ứng dụng.
- Phân biệt AMI với instance type; biết lập danh sách cấu hình cần kiểm tra trước khi Launch instance.
- Phân biệt EBS với Instance Store và ảnh hưởng của reboot, stop, terminate tới dữ liệu; biết kiểm tra DeleteOnTermination.
- Hiểu điều kiện kết nối SSH gồm địa chỉ máy, routing, Security Group, username theo AMI và private key phù hợp.
- Nắm trách nhiệm vận hành hệ điều hành/ứng dụng trên EC2 và nhu cầu giám sát; hiểu rằng tăng tài nguyên hoặc tự phục hồi cần cấu hình bổ sung.
