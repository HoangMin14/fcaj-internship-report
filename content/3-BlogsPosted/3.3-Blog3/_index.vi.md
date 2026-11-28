---
title: "Blog 3"
menuTitle: "Well-Architected Framework"
date: "2026-11-28"
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
translationKey: "blog-report-3-3"
---

# AWS Well-Architected Framework: Nền tảng cho một hệ thống cloud chuyên nghiệp

**Tác giả bài đăng:** Nguyễn Đình Đạt — thành viên nhóm.

Trang này tóm tắt nội dung bài viết của thành viên nhóm. Bài viết giới thiệu AWS Well-Architected Framework như một cách nhìn có hệ thống khi thiết kế và vận hành trên AWS: ứng dụng cần chạy được, đồng thời phải được xem xét về bảo mật, độ tin cậy, hiệu năng, chi phí và sử dụng tài nguyên.

### Các điểm chính

- Framework gồm 6 trụ cột: Operational Excellence, Security, Reliability, Performance Efficiency, Cost Optimization và Sustainability.
- Mỗi trụ cột đặt ra những câu hỏi để đánh giá quyết định kiến trúc và xác định phần cần cải thiện.
- Công cụ và dịch vụ như Infrastructure as Code, CloudWatch, IAM, backup, cache và S3 Lifecycle là những lựa chọn có thể áp dụng tùy bài toán.
- Multi-AZ, Auto Scaling, Reserved Instances và Savings Plans cần được cân nhắc theo nhu cầu, tải và kế hoạch sử dụng.
- Rà soát kiến trúc là quá trình liên tục, có ưu tiên theo mức độ rủi ro và nguồn lực của nhóm.

### Hình ảnh bài đăng

{{< blog-image file="blog-03-well-architected.png" alt="Ảnh chụp bài viết về AWS Well-Architected Framework của Nguyễn Đình Đạt" caption="Hình 3.3.1. AWS Well-Architected Framework" >}}

### Liên kết

[Xem trang tác giả Nguyễn Đình Đạt trong nhóm Facebook](https://www.facebook.com/groups/660548818043427/user/100084999555316?locale=vi_VN).

Liên kết trên mở trang tác giả trong nhóm; nội dung bài được thể hiện trong ảnh chụp đi kèm.

### Hướng dẫn đọc hiểu

#### 1. Bối cảnh

Tạo một EC2 hoặc bucket S3 để ứng dụng hoạt động là bước khởi đầu. Khi hệ thống cần đáp ứng tải thay đổi, hạn chế sự cố và sử dụng ngân sách hợp lý, nhóm phải đánh giá thêm các quyết định thiết kế. AWS Well-Architected Framework cung cấp cách đặt câu hỏi và xem xét những đánh đổi đó. [AWS: Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html).

#### 2. Sáu trụ cột

| Trụ cột | Câu hỏi cần quan tâm | Ví dụ được bài viết đề cập |
|---|---|---|
| **Operational Excellence — Vận hành hiệu quả** | Nhóm triển khai, quan sát và xử lý thay đổi/sự cố như thế nào? | Infrastructure as Code, theo dõi thay đổi, log/metrics và cảnh báo CloudWatch |
| **Security — Bảo mật** | Ai được truy cập và dữ liệu được bảo vệ ra sao? | Least privilege với IAM, mã hóa khi lưu/truyền, quản lý root account, công cụ phát hiện mối đe dọa |
| **Reliability — Độ tin cậy** | Hệ thống phục hồi khi thành phần gặp lỗi như thế nào? | Nhiều Availability Zone, Auto Scaling theo nhu cầu, backup và kiểm tra restore |
| **Performance Efficiency — Hiệu năng tối ưu** | Tài nguyên được chọn có phù hợp workload không? | Chọn EC2 theo tải, dùng cache khi phù hợp, đánh giá serverless |
| **Cost Optimization — Tối ưu chi phí** | Chi tiêu có tương xứng với giá trị và mức sử dụng không? | Rà soát tài nguyên dư thừa, S3 Lifecycle, đánh giá Reserved Instances/Savings Plans khi có nhu cầu ổn định |
| **Sustainability — Tính bền vững** | Có thể giảm tài nguyên và năng lượng cần cho cùng kết quả không? | Tối ưu code, dữ liệu và mức sử dụng tài nguyên; cân nhắc kiến trúc phần cứng phù hợp |

Danh sách sáu trụ cột dựa trên [AWS: The pillars of the framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/the-pillars-of-the-framework.html); cột ví dụ là phần tổng hợp nội dung bài đăng của thành viên.

#### 3. Cách sử dụng khi rà soát một dự án

1. Mô tả workload, người dùng, dữ liệu và mục tiêu vận hành.
2. Vẽ kiến trúc hiện tại, ghi rõ những thành phần đã triển khai.
3. Đặt câu hỏi theo từng trụ cột và đối chiếu với bằng chứng như cấu hình, log hoặc kết quả kiểm thử.
4. Ghi lại điểm mạnh, rủi ro và giới hạn đang tồn tại.
5. Chọn hạng mục cần cải thiện theo tác động, khả năng thực hiện và ngân sách.
6. Rà soát lại sau khi thay đổi kiến trúc hoặc khi nhu cầu sử dụng tăng.

Đây là cách vận dụng các ý trong bài vào công việc rà soát. Việc lựa chọn một dịch vụ cần bám nhu cầu thực tế; chẳng hạn có backup cần đi cùng kiểm tra khôi phục, còn dùng phương án cam kết chi phí dài hạn cần có kế hoạch sử dụng tương ứng.

### Bài học rút ra

Bài viết của Nguyễn Đình Đạt nhấn mạnh việc xem xét hệ thống theo nhiều góc độ và cải thiện qua từng lần rà soát. Framework hỗ trợ nhóm giải thích vì sao chọn một phương án kiến trúc và cần kiểm chứng điều gì trong quá trình vận hành.
