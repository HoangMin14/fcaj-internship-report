---
title: "Tuần 2 — IAM"
date: 2026-11-25
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
translationKey: "worklog-week-2"
---

**Khoảng ngày phân bổ:** 21/09/2026 – 25/09/2026.  

### Mục tiêu tuần 2:

- Nắm danh tính, policy, ARN, role và quy trình kiểm tra quyền trên AWS.
- Xây dựng nền tảng cấp quyền phù hợp cho backend dùng S3, Polly và Cognito.

### Các công việc cần triển khai trong tuần này:

| Thứ | Ngày phân bổ | Nội dung học / công việc | Đầu ra / điểm kiểm tra |
|---|---|---|---|
| Thứ Hai | 21/09/2026 | Học IAM, Authentication/Authorization, Root User, credentials, principal và quy trình kiểm tra quyền | Giải thích ai đang gửi request, được phép làm gì và vì sao đăng nhập được chưa có nghĩa truy cập mọi tài nguyên |
| Thứ Ba | 22/09/2026 | Học IAM User/Group/Role, AssumeRole, eventual consistency và cross-account ở mức cơ bản | Phân biệt danh tính, nhóm quyền và role session; lập bảng vai trò từng thành phần |
| Thứ Tư | 23/09/2026 | Đọc JSON policy, Action/Resource/Condition/Principal, ARN và các loại managed/inline policy | Đọc được policy mẫu; phân biệt bucket ARN với object ARN; kiểm tra tên action đúng với dịch vụ |
| Thứ Năm | 24/09/2026 | Học policy evaluation, implicit/explicit deny, trust policy và permissions policy | Phân tích tình huống có Allow nhưng vẫn bị từ chối; phân biệt quyền assume role và quyền role sử dụng |
| Thứ Sáu | 25/09/2026 | Học STS temporary credentials, EC2 Instance Profile, IMDSv2 và bổ sung credentials provider chain | Vẽ cách EC2/AWS SDK nhận credentials; giải thích khác biệt nguồn credentials giữa local và EC2 |

### Kết quả đạt được tuần 2:

- Hiểu IAM quản lý danh tính và quyền truy cập tài nguyên AWS; phân biệt Authentication với Authorization.
- Phân biệt root user, IAM user, group và role; hiểu khi nào sử dụng role và thông tin xác thực tạm thời thay cho access key dài hạn.
- Đọc được các thành phần cơ bản của policy JSON: Effect, Action, Resource, Condition và Principal trong các loại policy phù hợp.
- Hiểu implicit deny, explicit deny và cách phân tích tình huống có Allow nhưng thao tác vẫn bị từ chối.
- Phân biệt trust policy với permissions policy; hiểu vai trò của STS và EC2 Instance Profile khi backend gọi AWS.
- Có cơ sở áp dụng least privilege cho S3, Polly và Cognito; phần credentials provider chain tiếp tục đối chiếu tài liệu bổ sung vì ghi chú gốc chưa đầy đủ.
