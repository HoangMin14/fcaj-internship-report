---
title: "Tuần 8 — Kết quả chơi, Admin và Google Login"
date: 2026-11-25
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
translationKey: "worklog-week-8"
---

**Khoảng ngày phân bổ:** 02/11/2026 – 06/11/2026.  

### Mục tiêu tuần 8:

- Hoàn thiện điểm tuần, lịch sử chơi và quản trị cấu hình/audit/user.
- Tích hợp khóa/mở tài khoản và Google Login theo contract, phân biệt test mock với kiểm thử thực tế.

### Các công việc cần triển khai trong tuần này:

| Thứ | Ngày phân bổ | Nội dung học / công việc | Đầu ra / điểm kiểm tra |
|---|---|---|---|
| Thứ Hai | 02/11/2026 | Hoàn thiện weekly leaderboard/weekly_scores và game-history list/detail; ghép snapshot với attempts, phân trang và quyền user | Có lịch sử từng phiên/từ, kể cả câu chưa trả lời; điểm tuần chỉ từ phiên đủ điều kiện; tổng điểm dùng BIGINT/Long |
| Thứ Ba | 03/11/2026 | Hoàn thiện game-config global/topic: GET/PUT/reset override, validate key/value/description và fallback | Admin chỉnh cấu hình qua web/API; phiên cũ giữ snapshot; reset không làm mất cấu hình mặc định |
| Thứ Tư | 04/11/2026 | Hoàn thiện trigger/bảng audit, actor/operation context và GET audit list/detail; chuẩn hóa contract bàn giao FE | Có before/after, thời gian/người thao tác; no-op theo rule, audit lỗi rollback; rà JSONB và giới hạn phân trang |
| Thứ Năm | 05/11/2026 | Hoàn thiện Admin GET users/PATCH status; tích hợp **Cognito AdminDisableUser/AdminEnableUser**, ActiveUserFilter và xử lý lỗi **IAM** | User BLOCKED bị backend chặn; AWS lỗi không trả 200 giả; cho gửi lại cùng status để đồng bộ; quyền phải đúng User Pool |
| Thứ Sáu | 06/11/2026 | Triển khai **Google Login qua Cognito + PKCE**, API auth/google, Sync và contract FE; callback/scopes/token/error | Có bản V2 và regression mock; phân biệt exchange token với hoàn tất đăng nhập sau Sync; chưa coi test mock là Google E2E thật |

### Kết quả đạt được tuần 8:

- Hoàn thiện bảng xếp hạng tuần và đường ghi weekly_scores; thống nhất tổng điểm PostgreSQL BIGINT với kiểu Long phía Java.
- Bổ sung lịch sử chơi phân trang và chi tiết phiên, kết hợp snapshot câu hỏi với session_attempts để hiển thị cả câu chưa trả lời.
- Hoàn thiện quản lý cấu hình global/topic, mô tả bắt buộc, fallback và reset override; phiên cũ tiếp tục dùng snapshot đã lưu.
- Bổ sung bảng/trigger audit cấu hình, thông tin người thao tác, before/after và API đọc lịch sử audit; thống nhất nguyên tắc no-op và rollback khi audit lỗi.
- Hoàn thiện Admin xem danh sách người dùng và khóa/mở khóa; tích hợp AdminDisableUser/AdminEnableUser, kiểm tra BLOCKED ở backend và xử lý trường hợp IAM/AWS chưa đồng bộ.
- Triển khai Google Login qua Cognito với authorization code và PKCE theo contract V2; có regression mock và tài liệu phối hợp FE.
- Phân biệt kết quả test mock Google Login với nghiệm thu đăng nhập Google thực tế; E2E cần được kiểm chứng riêng.
