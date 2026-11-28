---
title: "Tuần 7 — Learn, Game và tiến độ"
date: 2026-11-25
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
translationKey: "worklog-week-7"
---

**Khoảng ngày phân bổ:** 26/10/2026 – 30/10/2026.  

### Mục tiêu tuần 7:

- Hoàn thiện learning/progress và luồng game CHECKPOINT, FREE_PLAY, REVIEW.
- Lưu attempts/snapshot và hỗ trợ resume, bỏ phiên, streak, progress, statistics.

### Các công việc cần triển khai trong tuần này:

| Thứ | Ngày phân bổ | Nội dung học / công việc | Đầu ra / điểm kiểm tra |
|---|---|---|---|
| Thứ Hai | 26/10/2026 | Hoàn thiện API learning/learning progress và đường ghi user_progress; đối chiếu schema, sequence và upsert | Tiến độ theo user/topic/từ được lưu; giữ first_completed_at; không tính best_score riêng từng từ khi điểm theo CHECKPOINT |
| Thứ Ba | 27/10/2026 | Hoàn thiện tạo session CHECKPOINT/FREE_PLAY/REVIEW; chọn câu, xáo trộn chữ và snapshot câu/config/audioKey | Phiên dùng nội dung và cấu hình chốt lúc tạo; rà unique active session và trường hợp nội dung bị Admin sửa |
| Thứ Tư | 28/10/2026 | Hoàn thiện submit attempt: quyền sở hữu, thứ tự câu, letters/timeMs, đúng/sai, số lượt và kết thúc phiên | Từng lần trả lời hợp lệ lưu session_attempts; điểm theo snapshot; xử lý retry/vượt lượt và request sai |
| Thứ Năm | 29/10/2026 | Hoàn thiện resume và DELETE active/bỏ phiên; tương thích snapshot cũ và ký lại URL audio | Reload giữ câu hiện tại/attempts; bỏ phiên ghi trạng thái theo code và giữ lịch sử; không tạo phiên mới chỉ để đổi URL |
| Thứ Sáu | 30/10/2026 | Hoàn thiện GET streak, progress và game-statistics; kiểm tra ACTIVE, mốc ngày và query tổng hợp | GET chỉ đọc; thống kê/chuỗi có quy tắc rõ; phân biệt tiến độ học, từng từ đúng và checkpoint đã vượt qua |

**Dữ liệu chính:** game_sessions, session_attempts, user_progress, user_topic_learning_progress và user_streaks.

**Ghi chú:** Một số edge case từng được để V2 hoặc cần xác nhận lại không tự trở thành “đã hết lỗi” khi gom vào worklog.

### Kết quả đạt được tuần 7:

- Hoàn thiện luồng học và cập nhật tiến độ theo người dùng, topic và từ vựng; phân biệt tiến độ học với điểm thưởng CHECKPOINT.
- Xây dựng luồng tạo phiên CHECKPOINT, FREE_PLAY và REVIEW, chọn câu hỏi và xáo trộn chữ cái cho game.
- Lưu snapshot câu hỏi, cấu hình và audio key khi tạo phiên để giữ dữ liệu đã áp dụng cho phiên đang chơi.
- Hoàn thiện xử lý submit attempt: kiểm tra quyền sở hữu, câu hiện tại, đáp án, số lượt còn lại và điều kiện kết thúc phiên; lưu từng lần trả lời hợp lệ.
- Bổ sung resume phiên đang chơi và bỏ phiên qua DELETE active, giữ lịch sử attempt và khôi phục tiến độ khi tải lại trang.
- Có API streak, progress và game-statistics để FE hiển thị chuỗi ngày học, tiến độ và thống kê; các API GET giữ vai trò chỉ đọc.
- Đã xác định các edge case cần theo dõi hoặc để V2 theo ghi chú; các kết quả trên không thay thế kiểm thử lại những trường hợp đó.
