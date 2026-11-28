---
title: "Blog 2"
menuTitle: "Claude và bộ nhớ dự án"
date: "2026-11-28"
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
translationKey: "blog-report-3-2"
---

# Làm chủ AWS với Claude: Vì sao AI của bạn cần có bộ nhớ

Bài viết giải thích vì sao một trợ lý AI làm việc trong terminal cần có ngữ cảnh về môi trường của tổ chức. Một tệp Markdown như `CLAUDE.md` có thể ghi lại kiến trúc, quy tắc cloud, chuẩn bảo mật và lệnh kiểm tra để nhóm không phải giải thích lại từ đầu ở mỗi phiên làm việc.

### Các điểm chính

- Tệp context ghi rõ Region, lựa chọn dịch vụ, quy tắc lấy secret, cấu trúc code và cách kiểm thử.
- Khi có quyền truy cập phù hợp, AI Agent có thể hỗ trợ tạo code ứng dụng, hạ tầng và test trong cùng luồng làm việc.
- Một workflow có thể dùng AI để đọc log triển khai, điều tra lỗi và đề xuất bản sửa qua pull request.
- Tệp hướng dẫn và hook hỗ trợ kiểm soát hành vi; IAM và cơ chế cấp quyền mới giới hạn được các thao tác AWS thực tế.
- Nhóm vẫn cần review, test và phê duyệt trước khi merge hoặc triển khai lên production.

### Hình minh họa

{{< blog-image file="blog-02-claude-memory.png" alt="Claude sử dụng CLAUDE.md để hiểu ngữ cảnh dự án và hỗ trợ công việc trên AWS" caption="Hình 3.2.1. Bộ nhớ ngữ cảnh dự án trong luồng làm việc với Claude" >}}

### Liên kết bài đăng

[Xem bài viết trong AWS Study Group VN trên Facebook](https://www.facebook.com/groups/awsstudygroupfcj/?multi_permalinks=2351673822264243).

### Hướng dẫn đọc hiểu

#### 1. Vì sao AI cần ngữ cảnh dự án?

Mỗi tổ chức có những lựa chọn riêng về công cụ, Region, cách triển khai, đặt tên và phân quyền. Một câu trả lời chung có thể hợp lệ về cú pháp nhưng chưa phù hợp với môi trường thật của nhóm. Việc lưu các quy ước trong repo giúp thành viên và AI cùng tham khảo một nền tảng thống nhất.

Với Claude Code, `CLAUDE.md` là nơi lưu hướng dẫn được viết cho dự án. Cần phân biệt hướng dẫn do nhóm duy trì với tính năng auto memory ghi lại các điều đã học trong quá trình sử dụng. Tệp hướng dẫn cung cấp ngữ cảnh, không bảo đảm AI luôn làm đúng mọi quy tắc. [Claude Code: Project memory](https://code.claude.com/docs/en/memory).

#### 2. Một tệp context nên có gì?

| Nhóm thông tin | Nội dung cần ghi |
|---|---|
| Môi trường cloud | Region của từng môi trường, dịch vụ được sử dụng, cách phân biệt development/staging/production |
| Kiến trúc | Cấu trúc thư mục, thành phần chính, hợp đồng API và các quyết định kỹ thuật đã thống nhất |
| Danh tính và quyền | Cách sử dụng IAM role, phạm vi quyền, nguồn lấy secret và tài nguyên được phép truy cập |
| Chuẩn phát triển | Ngôn ngữ, công cụ hạ tầng, quy tắc đặt tên, lệnh build/test và tiêu chí review |
| Vận hành | Nơi xem log, quy trình xử lý sự cố và các thao tác cần phê duyệt |

Nội dung nên cụ thể, ngắn gọn và cập nhật theo repo. Các thông tin như mật khẩu hay secret key không phải dữ liệu cần đưa vào tệp context.

#### 3. Hỗ trợ phát triển một tính năng

Ví dụ trong bài là một worker xử lý ảnh khi người dùng upload. Yêu cầu có thể mô tả nguồn sự kiện, cách xử lý, nơi lưu kết quả và bộ test mong đợi. AI dùng ngữ cảnh đã có để đề xuất code ứng dụng, AWS CDK stack và test tương ứng.

Đây là ví dụ minh họa một workflow phát triển, không phải khẳng định nhóm đã triển khai worker đó. Kỹ sư cần kiểm tra quyền IAM, kết nối các thành phần và kết quả test trước khi chấp nhận mã được sinh ra.

#### 4. Hỗ trợ điều tra lỗi triển khai

Một workflow đề xuất có thể đi theo các bước:

1. Pipeline phát hiện lần triển khai kết thúc thất bại.
2. Job điều tra checkout đúng phiên bản source và sử dụng danh tính AWS tạm thời với quyền đọc phù hợp.
3. AI đọc các CloudFormation stack events và CloudWatch logs liên quan.
4. AI tổng hợp nguyên nhân có cơ sở, chẳng hạn thiếu cấu hình hoặc bị từ chối quyền.
5. Bản sửa được đưa vào pull request kèm giải thích và kết quả kiểm tra.
6. Kỹ sư review và quyết định bước tiếp theo.

Claude Code có tích hợp GitHub Actions; workflow cụ thể và quyền được cấp quyết định nó có thể làm gì. Luồng điều tra trên là phương án áp dụng được trình bày trong bài. [Claude Code: GitHub Actions](https://code.claude.com/docs/en/github-actions).

#### 5. Đưa kiểm tra bảo mật về sớm

Hook trước khi chạy công cụ có thể kiểm tra tham số hoặc từ chối thao tác không phù hợp. Cơ chế này hữu ích để phản hồi sớm trong terminal, nhưng cần kết hợp quyền công cụ, môi trường chạy và IAM. Kiểm tra chuỗi lệnh đơn giản không bao phủ mọi cách thực hiện cùng một hành động. [Claude Code: Hooks](https://code.claude.com/docs/en/hooks).

Khi AI cần đọc dữ liệu AWS để điều tra lỗi, dùng role và credential tạm thời trong phạm vi công việc. Quyền đọc log không đồng nghĩa với quyền sửa IAM, xóa dữ liệu hay triển khai production. [AWS: IAM security best practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html).

#### 6. Chatbot và AI Agent trong terminal

| Khía cạnh | Chatbot khi chỉ nhận nội dung người dùng dán | Agent có quyền truy cập repo/công cụ |
|---|---|---|
| Ngữ cảnh | Dựa vào nội dung được cung cấp trong cuộc trao đổi | Có thể đọc tệp hướng dẫn và source theo quyền được cấp |
| Thao tác | Đề xuất nội dung để người dùng áp dụng | Có thể sửa file, chạy lệnh và kiểm thử theo cấu hình |
| Điều tra lỗi | Người dùng cung cấp log | Có thể đọc log bằng công cụ hoặc API được cho phép |
| Kiểm chứng | Người dùng tự áp dụng và kiểm tra | Có thể hỗ trợ chạy kiểm tra; kết quả vẫn cần được review |

Sự khác nhau phụ thuộc vào công cụ và quyền được bật, không chỉ vào việc giao diện nằm trên trình duyệt hay terminal.

### Ý chính cần nhớ

Ngữ cảnh dự án giúp AI đưa ra đề xuất phù hợp hơn; quyền công cụ và IAM giới hạn phạm vi hành động; review và test giúp nhóm kiểm chứng kết quả. Ba phần này cần đi cùng nhau khi dùng AI trong công việc Cloud/DevOps.
