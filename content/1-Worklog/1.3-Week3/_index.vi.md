---
title: "Tuần 3 — VPC"
date: 2026-11-25
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
translationKey: "worklog-week-3"
---

**Khoảng ngày phân bổ:** 28/09/2026 – 02/10/2026.  

### Mục tiêu tuần 3:

- Hiểu quan hệ Region, AZ, VPC, subnet và các điều kiện kết nối mạng.
- Đọc routing và so sánh Security Group/NACL để chuẩn bị triển khai EC2.

### Các công việc cần triển khai trong tuần này:

| Thứ | Ngày phân bổ | Nội dung học / công việc | Đầu ra / điểm kiểm tra |
|---|---|---|---|
| Thứ Hai | 28/09/2026 | Học VPC; bổ sung Region, AZ, IPv4/CIDR, subnet và public/private IP cho mục ghi chú còn thiếu | Vẽ VPC trong Region, subnet theo AZ và nhận biết phạm vi địa chỉ |
| Thứ Ba | 29/09/2026 | Học route table, destination/target, local route, Internet Gateway và public subnet | Đọc route table và lần đường EC2 đi Internet; kiểm tra điều kiện IP/routing liên quan |
| Thứ Tư | 30/09/2026 | Học Security Group, inbound/outbound, allow rules và stateful | Giải thích rule port/source và đường phản hồi; phân biệt firewall mạng với xác thực ứng dụng |
| Thứ Năm | 01/10/2026 | Học NACL default/custom, association, thứ tự rule, Allow/Deny và stateless | So sánh SG/NACL và mô phỏng kiểm tra hai chiều traffic |
| Thứ Sáu | 02/10/2026 | Đọc Resource Map và cấu hình mạng lab, tổng hợp routing/SG/NACL | Vẽ đường browser tới backend và trình tự tìm nguyên nhân timeout |

### Kết quả đạt được tuần 3:

- Hiểu quan hệ giữa Region, Availability Zone, VPC và subnet; nắm cách dùng IP/CIDR để chia mạng.
- Đọc được route table theo Destination và Target; giải thích route local và đường kết nối qua Internet Gateway.
- Phân biệt public subnet với private subnet dựa trên routing; biết rằng kết nối Internet của EC2 còn phụ thuộc địa chỉ IP và các rule mạng.
- Hiểu Security Group kiểm soát inbound/outbound và có tính stateful; lựa chọn source/port theo kết nối cần cho phép.
- Phân biệt Security Group với NACL về phạm vi áp dụng, Allow/Deny, thứ tự rule và tính stateful/stateless.
- Đọc Resource Map, mô tả đường đi từ browser tới backend và lập trình tự kiểm tra routing, Security Group, NACL khi bị timeout.
- Kết quả tuần này là nền tảng học và quan sát mạng phục vụ EC2; việc triển khai mạng của dự án được ghi ở tuần triển khai.
