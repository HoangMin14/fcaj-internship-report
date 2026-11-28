---
title: "Minh chứng chức năng Learner và Admin"
date: 2026-11-26
weight: 1
chapter: false
pre: " <b> 5.7.1. </b> "
translationKey: "workshop-5-7-1"
---

### Màn hình học đã hoàn thành
Mở ứng dụng đã deploy bằng tài khoản minh họa của nhóm và đi tới một topic có dữ liệu. Chụp từ vựng, ảnh, nghĩa, icon âm thanh và trạng thái tiến độ đang hiển thị. Dùng nội dung và dữ liệu sẵn có của sản phẩm.

{{< workshop-image file="5.7.1-learning.png" alt="Màn hình học của sản phẩm" caption="Hình 5.7.1.1. Màn hình học của sản phẩm" >}}

### Trò chơi và lịch sử phiên
Sản phẩm có các chế độ CHECKPOINT, FREE_PLAY và REVIEW. Dùng màn hình phiên/lịch sử đã lưu để minh chứng câu hỏi sắp xếp chữ, kết quả, lượt trả lời và điểm của phiên theo nghiệp vụ tương ứng. Chụp mã phiên và thông tin đủ đối chiếu, che dữ liệu cá nhân.

{{< workshop-image file="5.7.1-game-history.png" alt="Phiên chơi và kết quả đã lưu" caption="Hình 5.7.1.2. Phiên chơi và kết quả đã lưu" >}}

### Đối chiếu dữ liệu RDS
Với một phiên đã có, mở bản ghi **game_sessions** và các **session_attempts** liên quan bằng view hoặc SELECT chỉ đọc. Đối chiếu cùng sessionId trên giao diện. Nếu chứng minh điểm tuần hoặc tiến độ, dùng thêm bản ghi tương ứng của **weekly_scores** và **user_progress**.

{{< workshop-image file="5.7.1-rds-data.png" alt="Dữ liệu RDS khớp với phiên trên giao diện" caption="Hình 5.7.1.3. Dữ liệu RDS khớp với phiên trên giao diện" >}}

Ảnh phải dùng một ví dụ thực tế thống nhất; không cần tạo thêm phiên, gửi lại đáp án hoặc cộng điểm để có dữ liệu chụp.

### Chức năng Admin và audit
Mở trang quản lý cấu hình và lịch sử audit. Dùng một thay đổi Admin đã thực hiện để chụp config key, giá trị trước/sau, actor và thời gian; đối chiếu với bản ghi **game_config_audits**. Che identity khi chia sẻ.

{{< workshop-image file="5.7.1-admin-audit.png" alt="Lịch sử thay đổi cấu hình của Admin" caption="Hình 5.7.1.4. Lịch sử thay đổi cấu hình của Admin" >}}

### Cách ghi kết quả
Với mỗi ảnh, nêu tài khoản minh họa theo role, topic/session hoặc audit dùng đối chiếu và kết quả hiển thị. Chỉ đánh dấu đã có minh chứng khi ảnh/bản ghi thực tế đã được bổ sung.
