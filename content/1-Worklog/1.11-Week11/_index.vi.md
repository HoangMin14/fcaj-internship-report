---
title: "Tuần 11 — Chuyển Supabase sang RDS — cập nhật thứ Hai"
date: 2026-11-25
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
translationKey: "worklog-week-11"
---

**Thời gian cập nhật:** Thứ Hai, ngày **23/11/2026**.

### Mục tiêu tuần 11:

- Bắt đầu chuyển cơ sở dữ liệu PostgreSQL từ Supabase sang Amazon RDS for PostgreSQL.
- Xác định quy trình sao lưu, chuyển dữ liệu và kiểm tra hoạt động của backend sau khi thay đổi database.

### Các công việc cần triển khai trong tuần này:

| Thứ | Ngày | Nội dung công việc | Kết quả |
|---|---|---|---|
| Thứ Hai | 23/11/2026 | Bắt đầu thực hiện chuyển **Supabase PostgreSQL → Amazon RDS for PostgreSQL**; rà soát quy trình sao lưu và dump/restore, yêu cầu private subnet, Security Group và TLS; chuẩn bị cách kiểm tra schema, dữ liệu và kết nối backend | Khởi động quá trình chuyển đổi database, xác định trình tự thực hiện và phương án kiểm tra, khôi phục khi gặp lỗi |

### Kết quả đạt được tuần 11:

**Tính đến thứ Hai, ngày 23/11/2026:**

- Đã bắt đầu công việc chuyển cơ sở dữ liệu của Alphabet Universe từ Supabase sang Amazon RDS for PostgreSQL.
- Nắm được trình tự chuyển đổi: sao lưu PostgreSQL, chuẩn bị môi trường RDS, dump/restore dữ liệu và kiểm tra backend.
- Xác định các yêu cầu kết nối giữa EC2 và RDS, gồm private subnet, Security Group và TLS.
- Chuẩn bị hướng kiểm tra schema, dữ liệu và API sau khi chuyển đổi, đồng thời giữ phương án khôi phục khi có lỗi.
- Chuẩn bị hướng cập nhật sơ đồ kiến trúc để thể hiện Amazon RDS thay cho Supabase.

**Trạng thái:** Quá trình chuyển đổi đang được thực hiện.
