---
title: "Tuần 6 — Auth, nội dung và media của dự án"
date: 2026-11-25
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
translationKey: "worklog-week-6"
---

**Khoảng ngày phân bổ:** 19/10/2026 – 23/10/2026.  

### Mục tiêu tuần 6:

- Phát triển Auth, đồng bộ hồ sơ và các API quản lý nội dung của dự án.
- Tích hợp ảnh S3, audio Polly và lookup IPA phục vụ Frontend.

### Các công việc cần triển khai trong tuần này:

| Thứ | Ngày phân bổ | Nội dung học / công việc | Đầu ra / điểm kiểm tra |
|---|---|---|---|
| Thứ Hai | 19/10/2026 | Phát triển nhóm Auth dùng **Amazon Cognito**: register/confirm, login, forgot/reset, refresh và resend; xử lý validation/exception/challenge | Request/response và mã lỗi phù hợp; ca reset sai không bị error dispatch che thành 401; endpoint public/protected được phân biệt |
| Thứ Ba | 20/10/2026 | Hoàn thiện Sync, GET/PATCH hồ sơ, JWT validation, status và email conflict; tổ chức Service + Impl và khóa/transaction đồng bộ Cognito–DB | User local liên kết bằng cognitoSub; giữ role/status; xử lý timeout và tên không đổi; không để Sync ghi đè hồ sơ cũ |
| Thứ Tư | 21/10/2026 | Hoàn thiện Topic cho Learner/Admin, xóa mềm/restore và upload ảnh với **Amazon S3** | Ảnh lưu object key trong DB, trả presigned URL; kiểm tra multipart/loại file/dung lượng và quyền Admin |
| Thứ Năm | 22/10/2026 | Hoàn thiện Vocabulary và **Amazon Polly**: từ tiếng Anh → giọng JOANNA/STANDARD → MP3 về BE → upload S3 | Có audio key cho từ; lỗi tạo audio được xử lý; phân biệt tạo file một lần với mỗi lần người học nhấn loa |
| Thứ Sáu | 23/10/2026 | Hoàn thiện lookup IPA, backfill audio thiếu theo topic và field audioUrl cho học/game; rà contract giao FE | Dùng đúng provider/key/JSON; xử lý text/plain và lỗi ngoài; URL/file tương ứng đúng vocabulary; có hướng bổ sung audio cho topic khác |

**Dịch vụ/thành phần:** Cognito, S3, Polly, Merriam-Webster, Spring Security và PostgreSQL/Supabase.

### Kết quả đạt được tuần 6:

- Phát triển nhóm API Auth dùng Cognito, gồm đăng ký/xác nhận, đăng nhập, quên/đặt lại mật khẩu, refresh token và gửi lại mã xác nhận.
- Bổ sung validation và phân loại lỗi cho Auth; phân biệt endpoint public với endpoint yêu cầu JWT.
- Hoàn thiện luồng đồng bộ và cập nhật hồ sơ Cognito–PostgreSQL theo cognitoSub, giữ nguyên role/status và xử lý xung đột email.
- Hoàn thiện API Topic cho Learner/Admin, xóa mềm/khôi phục và upload ảnh lên Amazon S3.
- Tích hợp Amazon Polly tạo audio tiếng Anh cho vocabulary bằng giọng JOANNA/STANDARD; lưu MP3 trên S3 và lưu object key để truy xuất.
- Bổ sung audioUrl phục vụ màn hình học/game và chức năng tạo audio còn thiếu theo topic; FE có dữ liệu để gắn nút nghe phát âm.
- Hoàn thiện phần lookup IPA và xử lý lỗi định dạng phản hồi/provider; có tài liệu contract media để bàn giao FE.
