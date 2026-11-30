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
Route table **alphabet-lab-public-rt** (`rtb-0ce5ea8f37411563e`) liên kết với subnet **alphabet-lab-public-a** (`subnet-014548b8caf45704a`). Nhóm đã đối chiếu ba route có trạng thái **Active**:

| Destination | Target |
|---|---|
| `10.20.0.0/16` | `local` |
| `0.0.0.0/0` | `igw-05cdafdf3f08caf9a` |
| `pl-63a5400a` — prefix list S3 | `vpce-01b53ae0f9f90ca02` |

Mở **VPC → Route tables → alphabet-lab-public-rt → Routes** để chụp đúng ba route và trạng thái hiện tại. Giữ nguyên route Internet Gateway.

{{< workshop-image file="5.3.1-routes.png" alt="Route table public có route S3 Gateway Endpoint" caption="Hình 5.3.1.2. Các route của alphabet-lab-public-rt" >}}

### Minh chứng quyền kết nối
Mở **EC2 → Security Groups → Inbound rules** của backend và RDS. Ghi rõ nguồn và port trong ảnh. Cấu hình backend đã được ghi nhận có **TCP 8080 từ 0.0.0.0/0** và không mở SSH 22. RDS dùng port **5432**; ảnh của SG database thể hiện nguồn được cấp quyền thực tế.

{{< workshop-image file="5.3.1-security-groups.png" alt="Inbound rules thực tế" caption="Hình 5.3.1.3. Inbound rules thực tế" >}}

### S3 Gateway Endpoint

Ngày **30/11/2026**, nhóm đã tạo **alphabet-lab-s3-gateway**, ID `vpce-01b53ae0f9f90ca02`, trong VPC **alphabet-lab-vpc**. Endpoint dùng dịch vụ `com.amazonaws.us-east-1.s3`, loại **Gateway**, trạng thái **Available** (Console tiếng Pháp: **Disponible**), policy **Full access** và liên kết với **alphabet-lab-public-rt**. IAM và bucket policy hiện có vẫn kiểm soát quyền truy cập S3.

Route prefix list S3 chuyển kết nối EC2 tới S3 cùng Region qua gateway endpoint. Endpoint không yêu cầu NAT Gateway và không có phí sử dụng riêng; phí storage và request S3 vẫn áp dụng. Trình duyệt tiếp tục tải ảnh/audio trực tiếp bằng presigned URL.

Nhóm đã upload ảnh chủ đề qua Admin/backend và xác nhận object mới `topic-images/41a65432-b3c3-4563-93d2-9d389884ccf5.jpg`, cập nhật lúc **15:41:44 ngày 30/11/2026 (UTC+7)**, chứa đúng ảnh đã chọn. Đây là kiểm thử upload và nội dung object; không thay thế kiểm thử hiển thị ảnh hoặc phát audio trên website.

Mở **VPC → Endpoints → alphabet-lab-s3-gateway → Details**; chụp tên, ID, service, loại Gateway, VPC và trạng thái hiện tại.

{{< workshop-image file="5.3.1-s3-vpc-endpoint.png" alt="S3 Gateway Endpoint trong alphabet-lab-vpc" caption="Hình 5.3.1.4. S3 Gateway Endpoint alphabet-lab-s3-gateway." >}}

### Ý nghĩa trong dự án
Public subnet phục vụ kết nối API origin và outbound của EC2; database đặt private. Sơ đồ và báo cáo cần giữ đúng đường truy cập trực tiếp 8080 nếu nó vẫn tồn tại, cùng phạm vi bảo vệ thực tế của WAF.
