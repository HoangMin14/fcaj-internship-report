---
title: "Bằng chứng kiểm thử lỗi và phân quyền"
date: 2026-11-26
weight: 2
chapter: false
pre: " <b> 5.7.2. </b> "
translationKey: "workshop-5-7-2"
---

### Hồ sơ kiểm thử của sản phẩm
Dùng response, ảnh Network/Swagger hoặc bản ghi kiểm thử mà nhóm đã lưu cho cùng phiên bản triển khai. Mỗi minh chứng cần có method, endpoint, điều kiện đầu vào, HTTP status, response và thời điểm.

| Trường hợp cần đối chiếu | Kết quả theo hợp đồng API |
|---|---|
| Gọi API bảo vệ khi thiếu hoặc sai JWT | 401 |
| Learner gọi chức năng chỉ dành cho Admin | 403 |
| Tài khoản local BLOCKED gọi API nghiệp vụ | 403 |
| Request thiếu/sai field bắt buộc | 400 |
| Đọc tài nguyên không tồn tại/không được phép xem | Theo hợp đồng endpoint, không lộ dữ liệu người khác |
| Giới hạn hoặc lỗi dịch vụ phụ thuộc | Đúng mã lỗi và thông báo backend đã quy định |

Bảng là tiêu chí đối chiếu hồ sơ, không phải khẳng định mọi trường hợp đã pass.

### JWT và thông báo lỗi
Dùng một kết quả 401 đã ghi nhận, thể hiện endpoint và response có thông báo phù hợp. Che token, cookie và thông tin nhận dạng.

{{< workshop-image file="5.7.2-unauthorised.png" alt="Kết quả 401 trong hồ sơ kiểm thử" caption="Hình 5.7.2.1. Kết quả 401 trong hồ sơ kiểm thử" >}}

### Phân quyền và trạng thái
Dùng kết quả 403 đã ghi nhận cho Learner truy cập Admin hoặc tài khoản BLOCKED gọi API nghiệp vụ. Chú thích rõ đang kiểm tra điều kiện nào. Kết quả BLOCKED ở DB và Cognito disable cần được ghi tách biệt theo hồ sơ thật của nhóm.

{{< workshop-image file="5.7.2-forbidden.png" alt="Kết quả 403 trong hồ sơ kiểm thử" caption="Hình 5.7.2.2. Kết quả 403 trong hồ sơ kiểm thử" >}}

### Xử lý phần còn thiếu ảnh
Ưu tiên hồ sơ đã có; nếu thiếu, ghi rõ chưa bổ sung ảnh. Việc kiểm thử lại được nhóm lên kế hoạch riêng, không khóa tài khoản đang dùng hoặc thay role/status chỉ để làm báo cáo. Kết quả test cần gắn với phiên bản đang nộp; ảnh phiên bản cũ phải có chú thích.
