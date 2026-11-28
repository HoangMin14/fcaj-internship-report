---
title: "Giám sát và email cảnh báo đã ghi nhận"
date: 2026-11-26
weight: 1
chapter: false
pre: " <b> 5.6.1. </b> "
translationKey: "workshop-5-6-1"
---

### Giám sát đã triển khai
CloudWatch nhận CPU của EC2 và các chỉ số agent **mem_used_percent**, **disk_used_percent**. RDS có các metrics riêng. Ba alarm EC2 đã cấu hình:
| Alarm | Ngưỡng |
|---|---|
| AU-LAB-EC2-CPU-High | CPU > 80% |
| AU-LAB-EC2-RAM-High | RAM > 85% |
| AU-LAB-EC2-Disk-High | Disk > 80% |

Các alarm trỏ tới SNS topic **AU-LAB-EC2-Alerts**. Topic có subscription EMAIL đã xác nhận.

{{< workshop-image file="5.6.1-sns.png" alt="SNS topic và email subscription" caption="Hình 5.6.1.1. SNS topic và email subscription" >}}

### Lịch sử cảnh báo
Mở **CloudWatch → Alarms** và **History** của alarm CPU/RAM. Nhóm đã ghi nhận cảnh báo CPU/RAM và hành động gửi SNS ngày **19/11/2026**; dùng đúng khoảng thời gian có lịch sử trong hồ sơ của nhóm. Ảnh ghi rõ timestamp, timezone và action thực tế.

{{< workshop-image file="5.6.1-alarms.png" alt="Alarm và lịch sử gửi SNS" caption="Hình 5.6.1.2. Alarm và lịch sử gửi SNS" >}}

### Bằng chứng nhận email
Dùng thư cảnh báo mà thành viên đã nhận, chụp tên alarm, thời gian và trạng thái liên quan; che địa chỉ nhận và dữ liệu cá nhân.

{{< workshop-image file="5.6.1-email.png" alt="Email cảnh báo đã nhận" caption="Hình 5.6.1.3. Email cảnh báo đã nhận" >}}

### Giá trị vận hành
Chuỗi **metric → alarm → SNS → email** giúp nhóm nhận biết tài nguyên vượt ngưỡng. Một email và alarm history khớp nhau chứng minh lần thông báo đó đã hoạt động. Các metric RDS được ghi nhận riêng; chưa có bằng chứng alarm RDS nên không ghi đã có cảnh báo database.

Phần này dùng dữ liệu lịch sử đã có. Không cần stress CPU/RAM, thay trạng thái alarm hoặc gửi thử SNS chỉ để lấy ảnh.
