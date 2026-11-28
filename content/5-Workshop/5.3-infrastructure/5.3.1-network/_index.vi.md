---
title: "VPC, subnet, định tuyến và Security Group"
date: 2026-11-26
weight: 1
chapter: false
pre: " <b> 5.3.1. </b> "
translationKey: "workshop-5-3-1"
---

### Cấu hình đã triển khai
VPC **alphabet-lab-vpc** có CIDR **10.20.0.0/16**. Backend ở public subnet **10.20.1.0/24**; DB subnet group dùng **10.20.11.0/24** và **10.20.13.0/24** ở hai AZ. EC2 và RDS liên lạc bằng định tuyến nội bộ VPC.

{{< workshop-image file="5.3.1-vpc-map.png" alt="VPC và subnet hiện có" caption="Hình 5.3.1.1. VPC và subnet hiện có" >}}

### Minh chứng định tuyến
Mở **VPC → Route tables**, chọn bảng đang liên kết với public subnet, xem Routes và Subnet associations. Ảnh cần thấy route Internet qua IGW của public subnet. Sau đó xem bảng liên kết với các private DB subnet để thể hiện đường đi nội bộ. Ghi tên/ID theo Console đang sử dụng.

{{< workshop-image file="5.3.1-routes.png" alt="Các bảng định tuyến đang sử dụng" caption="Hình 5.3.1.2. Các bảng định tuyến đang sử dụng" >}}

### Minh chứng quyền kết nối
Mở **EC2 → Security Groups → Inbound rules** của backend và RDS. Ghi rõ nguồn và port trong ảnh. Cấu hình backend đã được ghi nhận có **TCP 8080 từ 0.0.0.0/0** và không mở SSH 22. RDS dùng port **5432**; ảnh của SG database thể hiện nguồn được cấp quyền thực tế.

{{< workshop-image file="5.3.1-security-groups.png" alt="Inbound rules thực tế" caption="Hình 5.3.1.3. Inbound rules thực tế" >}}

### Ý nghĩa trong dự án
Public subnet phục vụ kết nối API origin và outbound của EC2; database đặt private. Sơ đồ và báo cáo cần giữ đúng đường truy cập trực tiếp 8080 nếu nó vẫn tồn tại, cùng phạm vi bảo vệ thực tế của WAF.
