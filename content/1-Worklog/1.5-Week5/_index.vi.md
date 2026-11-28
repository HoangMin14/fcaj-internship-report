---
title: "Tuần 5 — Cognito"
date: 2026-11-25
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
translationKey: "worklog-week-5"
---

**Khoảng ngày phân bổ:** 12/10/2026 – 16/10/2026.  

### Mục tiêu tuần 5:

- Hiểu User Pool, Identity Pool, App Client và vai trò các loại token.
- Liên hệ luồng đăng nhập giữa frontend TypeScript và CSS với Cognito, xác thực và đồng bộ user ở backend.

### Các công việc cần triển khai trong tuần này:

| Thứ | Ngày phân bổ | Nội dung học / công việc | Đầu ra / điểm kiểm tra |
|---|---|---|---|
| Thứ Hai | 12/10/2026 | Học vai trò Cognito và User Pool trong đăng ký/đăng nhập | Vẽ flow register → confirm → login; phân biệt danh tính Cognito và user local |
| Thứ Ba | 13/10/2026 | Học Identity Pool, IAM Role và AWS credentials so với JWT | Giải thích khi nào cần Identity Pool; không mặc định dùng User Pool thì phải có Identity Pool |
| Thứ Tư | 14/10/2026 | Đọc cấu hình app type/SPA, sign-in bằng email, self-registration và required attributes | Lập phiếu setting theo yêu cầu frontend TypeScript và CSS + Spring Boot trên pool lab |
| Thứ Năm | 15/10/2026 | Học Return URL/callback, hosted/managed login, OAuth và bổ sung phân biệt access/id/refresh token | Đối chiếu scheme/host/port/path; không dùng máy móc cổng localhost trong ví dụ khi runtime khác |
| Thứ Sáu | 16/10/2026 | Tổng hợp Frontend (TypeScript và CSS) → Cognito → Spring Boot; quan sát/test tài khoản lab và liên hệ Sync | Giải thích Bearer token, kiểm tra user local và các lỗi email chưa xác nhận/token hết hạn/callback sai |

### Kết quả đạt được tuần 5:

- Hiểu Cognito User Pool phục vụ đăng ký, xác nhận tài khoản, đăng nhập và cấp token cho ứng dụng.
- Phân biệt User Pool với Identity Pool; phân biệt JWT sử dụng cho API với AWS credentials dùng truy cập tài nguyên.
- Hiểu các lựa chọn app client, sign-in bằng email, self-registration và required attributes để đối chiếu với yêu cầu dự án.
- Phân biệt mục đích của access token, ID token và refresh token trong luồng đăng nhập.
- Hiểu yêu cầu callback/redirect URL phải khớp cấu hình; biết kiểm tra scheme, host, port và path khi tích hợp FE.
- Mô tả được luồng Frontend (TypeScript và CSS) → Cognito → Spring Boot và vai trò của Auth Sync trong liên kết cognitoSub với user local.
- Có nền tảng phân tích lỗi email chưa xác nhận, token hết hạn hoặc callback sai trước khi triển khai Auth vào ứng dụng.
