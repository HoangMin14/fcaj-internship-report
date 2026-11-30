---
title: "Bản đề xuất"
date: 2026-11-27
weight: 2
chapter: false
pre: " <b> 2. </b> "
translationKey: "proposal"
---

# Alphabet Universe

## Nền tảng học từ vựng tiếng Anh thông qua trò chơi trên AWS

### 1. Tóm tắt điều hành

Alphabet Universe là nền tảng web hỗ trợ người học làm quen và ghi nhớ từ vựng tiếng Anh thông qua hình ảnh, âm thanh và trò chơi sắp xếp chữ cái. Hệ thống cung cấp nội dung học theo chủ đề, các chế độ luyện tập, tiến độ cá nhân, lịch sử chơi và bảng xếp hạng tuần. Quản trị viên có thể cập nhật nội dung, cấu hình trò chơi và quản lý tài khoản ngay trên website. Giải pháp sử dụng TypeScript và CSS cho giao diện, Java Spring Boot cho backend và Amazon RDS for PostgreSQL cho dữ liệu nghiệp vụ. AWS Amplify hỗ trợ build và hosting frontend; Amazon EC2 chạy backend; Amazon CloudFront cung cấp điểm vào HTTPS cho API. Amazon Cognito quản lý danh tính, Amazon S3 lưu ảnh và âm thanh, còn Amazon Polly tạo phát âm tiếng Anh. Đề xuất hướng đến một sản phẩm demo hoàn chỉnh, dễ bàn giao và có khả năng tiếp tục phát triển. Cấu hình ban đầu ưu tiên chi phí phù hợp với nhóm sinh viên, kết hợp giám sát, cảnh báo, quản trị từ xa và audit để hình thành quy trình vận hành trên AWS.

### 2. Tuyên bố vấn đề

*Vấn đề hiện tại:* Việc học từ vựng bằng danh sách tĩnh thường tách rời các hoạt động đọc nghĩa, nghe phát âm, luyện ghi nhớ và theo dõi tiến độ. Người học khó có một trải nghiệm liên tục, trong khi người quản lý nội dung phải cập nhật dữ liệu ở nhiều nơi hoặc phụ thuộc vào đội kỹ thuật. Đối với nhóm phát triển, ứng dụng còn cần một môi trường triển khai ổn định, cơ chế xác thực, nơi lưu media và dữ liệu tập trung. Khả năng phát hiện sự cố, kiểm soát quyền và quản lý chi phí cũng là yêu cầu để hệ thống có thể được bàn giao và sử dụng.

*Giải pháp:* Xây dựng một ứng dụng thống nhất với hai vai trò **Learner** và **Admin**. Learner học từ vựng theo chủ đề, nghe phát âm, chơi game và xem kết quả cá nhân. Admin quản lý chủ đề, từ vựng, tài khoản, cấu hình game và lịch sử thay đổi cấu hình. Game gồm ba chế độ: **CHECKPOINT** kiểm tra một nhóm 5 từ và có thể thưởng điểm theo cấu hình; **FREE_PLAY** phục vụ luyện tập tự do; **REVIEW** phục vụ ôn tập. FREE_PLAY và REVIEW không cộng điểm thưởng checkpoint. Câu hỏi và cấu hình của mỗi phiên được lưu để giữ nguyên nội dung khi tiếp tục chơi.

*Lợi ích và giá trị đầu tư:* Nền tảng kết hợp học và luyện tập trong cùng trải nghiệm, giúp người học theo dõi việc học của mình. Nội dung và cấu hình được quản lý tập trung, giảm nhu cầu sửa mã nguồn cho các thay đổi thông thường. Việc sử dụng dịch vụ AWS cho danh tính, lưu trữ và database giúp nhóm tập trung vào nghiệp vụ đồng thời xây dựng năng lực triển khai và vận hành. Giá trị đầu tư được đánh giá bằng mức độ hoàn thiện chức năng, khả năng tái sử dụng nội dung và chất lượng vận hành. Hiệu quả ghi nhớ từ vựng và mức tiết kiệm thời gian cần được đo bằng thử nghiệm người dùng; đề xuất không cam kết một tỷ lệ cải thiện hoặc thời gian hoàn vốn chưa được kiểm chứng.

### 3. Kiến trúc giải pháp

Alphabet Universe kết hợp máy chủ ứng dụng trên EC2 với các dịch vụ AWS được quản lý. Frontend trên Amplify giao tiếp với backend thông qua CloudFront. Backend xử lý nghiệp vụ, kết nối RDS trong mạng riêng và sử dụng Cognito, S3, Polly để cung cấp xác thực và media. Backend và RDS sử dụng Region **us-east-1 — N. Virginia**. Amplify hiện được quản lý tại **ap-southeast-2 — Sydney**. CloudFront nằm ở lớp phân phối toàn cầu.

{{< proposal-image file="architecture-overview.png" alt="Kiến trúc tổng thể Alphabet Universe trên AWS" caption="Hình 1. Kiến trúc giải pháp Alphabet Universe." >}}

*Dịch vụ AWS sử dụng*

- **AWS Amplify:** build và hosting frontend được viết bằng TypeScript và CSS từ GitHub.
- **Amazon CloudFront:** điểm vào HTTPS cho API; không cache phản hồi nghiệp vụ cá nhân.
- **AWS WAF:** Web ACL liên kết CloudFront để theo dõi và xây dựng chính sách lọc request.
- **AWS IAM:** quản lý quyền thành viên và role/instance profile của backend.
- **Amazon Cognito:** đăng ký, đăng nhập, token và liên kết danh tính Google.
- **Amazon Polly:** tạo MP3 phát âm tiếng Anh từ nội dung từ vựng.
- **Amazon S3:** lưu ảnh, audio và bucket riêng cho nhật ký audit.
- **Amazon EC2:** chạy REST API Java Spring Boot.
- **Amazon EBS:** lưu hệ điều hành và ứng dụng của EC2.
- **Amazon VPC:** phân tách subnet ứng dụng/database, kiểm soát kết nối và định tuyến EC2 tới S3 cùng Region qua **S3 Gateway Endpoint**; không cần NAT Gateway cho đường truy cập S3 này.
- **Amazon RDS for PostgreSQL:** lưu dữ liệu người dùng local và nghiệp vụ học/game.
- **AWS Systems Manager:** quản trị EC2 bằng Session Manager và Run Command.
- **Amazon CloudWatch:** theo dõi log, metrics và tình trạng tài nguyên.
- **Amazon SNS:** gửi cảnh báo vận hành qua email.
- **AWS CloudTrail:** tra cứu hoạt động quản trị AWS và lưu audit logs vào S3.

*Thiết kế thành phần*

- **Giao diện:** Frontend sử dụng TypeScript và CSS, cung cấp màn hình Learner và Admin; Amplify tự build/deploy từ GitHub.
- **Backend:** Spring Boot trên một EC2 trong public subnet, xử lý API, phân quyền và nghiệp vụ.
- **Danh tính:** Cognito quản lý đăng nhập và token; PostgreSQL lưu role, trạng thái và hồ sơ local. Google là nhà cung cấp danh tính liên kết.
- **Database:** RDS Single-AZ không public, sử dụng DB subnet group gồm hai private subnet ở hai AZ. Hai subnet không đồng nghĩa đã có standby.
- **Media:** backend tạo audio bằng Polly rồi lưu S3. Trình duyệt nghe lại file có sẵn bằng URL được cấp; không tổng hợp giọng nói lại sau mỗi lần nhấn loa.
- **Dữ liệu học/game:** PostgreSQL lưu nội dung, tiến độ, session, attempts, điểm tuần, streak và cấu hình. Snapshot giữ ổn định câu hỏi và cấu hình của phiên.
- **Vận hành:** Systems Manager hỗ trợ truy cập quản trị; CloudWatch và SNS hỗ trợ quan sát/cảnh báo; CloudTrail có Event history và Trail lưu S3.
- **Tích hợp ngoài AWS:** Google phục vụ đăng nhập liên kết; Merriam-Webster hỗ trợ tra cứu IPA.

RDS đã có trong hạ tầng; việc ngừng sử dụng Supabase được chốt sau nghiệm thu chuyển dữ liệu và kiểm tra backend. WAF hiện ở chế độ theo dõi. CloudFront đang kết nối origin EC2 bằng HTTP 8080; việc hạn chế truy cập trực tiếp origin và hoàn thiện TLS thuộc phạm vi củng cố trước bàn giao.

### 4. Triển khai kỹ thuật

*Các giai đoạn triển khai*

Dự án được tổ chức thành bốn giai đoạn:

1. **Nghiên cứu và thiết kế:** xác định đối tượng sử dụng, chức năng, mô hình dữ liệu và kiến trúc AWS.
2. **Đánh giá tính khả thi và ngân sách:** lựa chọn cấu hình EC2/RDS, cách lưu media, cơ chế xác thực và các khoản chi vận hành.
3. **Phát triển và tích hợp:** hoàn thiện frontend/backend, chức năng học/game/Admin, Cognito, S3 và Polly; thống nhất hợp đồng API giữa các thành viên.
4. **Kiểm thử, triển khai và hoàn thiện:** kiểm tra chức năng và trường hợp lỗi, chuyển dữ liệu sang RDS, tích hợp môi trường public, giám sát và chuẩn bị bàn giao.

*Yêu cầu kỹ thuật*

- **Frontend:** TypeScript và CSS, gọi REST API, xử lý trạng thái đăng nhập, hiển thị media và kết quả học/game.
- **Backend:** Java Spring Boot, Spring Security, Maven và kiến trúc Controller–Service/Impl–Repository.
- **Dữ liệu:** PostgreSQL với constraint, index và transaction phù hợp; lưu tiến độ và điểm đúng nghiệp vụ, tránh ghi trùng khi request đồng thời.
- **Tích hợp AWS:** AWS SDK for Java; role cấp quyền cho workload; tách cấu hình môi trường khỏi mã nguồn.
- **Bảo mật:** kiểm tra JWT và trạng thái local, phân quyền Learner/Admin, CORS/callback theo môi trường, hoàn thiện quyền truy cập origin và TLS.
- **Vận hành:** systemd, log/metrics, cảnh báo email, backup và kiểm tra khả năng khôi phục.

Phạm vi nghiệm thu gồm cả đăng nhập sai, thiếu quyền, tài khoản bị khóa, request không hợp lệ, phiên game đã kết thúc, audio thiếu và lỗi dịch vụ phụ thuộc. Các hướng dẫn tạo tài nguyên, nhập cấu hình, chạy lệnh và kiểm tra từng bước được trình bày trong Workshop.

### 5. Lộ trình & Mốc triển khai

| Giai đoạn | Thời gian dự kiến | Mốc đầu ra |
|---|---|---|
| Nền tảng và thiết kế | 14/09–16/10/2026 | Kiến thức AWS nền tảng, phạm vi chức năng và mô hình kiến trúc |
| Phát triển sản phẩm | 19/10–06/11/2026 | Auth, học/game, quản trị, thống kê và tích hợp media |
| Triển khai và tích hợp | 09/11–20/11/2026 | Backend EC2, frontend Amplify, API HTTPS, giám sát và audit |
| Chuyển database và củng cố | 23/11–27/11/2026 | RDS, kiểm tra chuyển dữ liệu, kiểm soát truy cập origin và backup |
| Nghiệm thu, bàn giao | 30/11–04/12/2026 | Demo đầu cuối, kiểm thử, tài liệu và Workshop |

Đây là lộ trình dự án; mốc hoàn thành được xác nhận bằng kết quả thực tế. FE phụ trách trải nghiệm và tích hợp API; BE phụ trách nghiệp vụ/dữ liệu; DevOps phụ trách hạ tầng/vận hành; cả nhóm phối hợp kiểm thử và nghiệm thu.

### 6. Ước tính ngân sách

Ngân sách được trình bày theo bản ước tính của nhóm trên [AWS Pricing Calculator](https://calculator.aws/), với đầy đủ các dòng dịch vụ và cấu hình thể hiện trong ba ảnh chi phí. Các giá trị ở mục này là **thông số của bản tính Calculator**, không phải xác nhận rằng mọi thông số đó đã được đổi trên môi trường triển khai.

*Giả định và phạm vi tính toán*

- **Region:** phần lớn dịch vụ sử dụng `us-east-1 — N. Virginia`; Amplify sử dụng `ap-southeast-2 — Sydney`.
- **Thời gian:** EC2 và RDS sử dụng On-Demand, mức sử dụng **100% tháng**, tham chiếu **730 giờ/tháng**.
- **Người dùng:** **100 người dùng hoạt động/tháng (MAU)** trên Cognito; không có lưu lượng M2M hoặc multi-region replication trong bản tính.
- **Media:** S3 Standard **5,5 GB**, **5.000 PUT/COPY/POST/LIST** và **100.000 GET/SELECT/other requests**; không nhập lưu lượng S3 Select.
- **Bảo vệ API:** CloudFront dùng **Pay-as-you-go**, WAF có **1 Web ACL**, **3 AWS Managed Rule Groups**, dự toán **100.000 request/tháng**.
- **Giám sát:** Calculator hiện có **hai dòng CloudWatch**, được giữ nguyên để tổng chi phí và nội dung Proposal khớp bằng chứng.
- **Đơn vị tiền tệ:** USD; các số bên dưới là monthly cost được AWS hiển thị, chưa bao gồm thuế.

*Chi phí hạ tầng*

- Amazon EC2: 16,46 USD/tháng (`t3.small`, Linux, 2 vCPU, 2 GiB RAM, 730 giờ, đã gồm EBS 16 GB).
- Amazon EBS: đã gồm trong EC2 (gp3 16 GiB, 3.000 IOPS, 125 MiB/s).
- Amazon VPC: 3,65 USD/tháng (1 public IPv4, 730 giờ).
- Amazon RDS for PostgreSQL: 13,98 USD/tháng (`db.t4g.micro`, 2 vCPU, 1 GiB RAM, Single-AZ, gp2 20 GB).
- AWS Amplify: 1,77 USD/tháng (build Standard 8 GB RAM/4 vCPU, 100 phút build, 1 GB lưu trữ, 5 GB truyền dữ liệu).
- Amazon CloudFront: 0,00 USD/tháng (request và truyền ra Internet tính phí bằng 0, 0,01 GB về origin).
- AWS WAF: 8,06 USD/tháng (1 Web ACL, 3 Managed Rule Groups, 100.000 request).
- Amazon S3: 0,19 USD/tháng (5,5 GB Standard, 5.000 PUT/COPY/POST/LIST, 100.000 GET/other requests).
- Amazon Cognito: 0,00 USD/tháng (100 người dùng hoạt động).
- Amazon Polly: 0,16 USD/tháng (Neural, 1.000 request × 10 ký tự).
- Amazon CloudWatch — dòng 1: 0,60 USD/tháng (2 metrics).
- Amazon CloudWatch — dòng 2: 1,40 USD/tháng (2 metrics, 1 GB log, 3 standard alarm metrics).
- AWS CloudTrail: 0,10 USD/tháng (1 Trail, 100.000 S3 data events).
- Amazon SNS: 0,00 USD/tháng (100 request, 100 email).
- AWS Systems Manager: không có phí riêng trong estimate (Session Manager, Run Command trên EC2).
- AWS IAM: không có phí riêng trong estimate (role và policy).

*Tổng ngân sách theo AWS Pricing Calculator*

| Hạng mục | Chi phí |
|---|---:|
| Trả trước — Upfront cost | **0,00 USD** |
| Hàng tháng — Monthly cost | **46,37 USD** |
| 12 tháng — Total 12 months cost, đã gồm trả trước | **556,44 USD** |

Tổng trên giữ nguyên số AWS hiển thị, bao gồm **cả hai dòng CloudWatch** và **Polly Neural** trong estimate. Phí thực trả còn phụ thuộc mức sử dụng, điều kiện ưu đãi và thuế. Tổng 12 tháng là phép dự toán cùng cấu hình, không phải cam kết giá cố định hoặc hợp đồng trả trước.

{{< proposal-image file="budget-estimate-01.png" alt="AWS Pricing Calculator: tổng chi phí và các dịch vụ đầu danh sách Alphabet Universe" caption="Hình 2. Dự đoán chi phí trên AWS." >}}

{{< proposal-image file="budget-estimate-02.png" alt="AWS Pricing Calculator: chi phí các dịch vụ Alphabet Universe phần tiếp theo" caption="Hình 3. Dự đoán chi phí trên AWS." >}}

{{< proposal-image file="budget-estimate-03.png" alt="AWS Pricing Calculator: CloudTrail, CloudWatch và SNS tại trang 2" caption="Hình 4. Dự đoán chi phí trên AWS." >}}

*Định hướng tối ưu*

Trong giai đoạn vận hành tiếp theo, nhóm sẽ rà soát engine Polly theo nhu cầu thực tế, số lượng metrics, retention, snapshot, lưu lượng truyền dữ liệu và các dòng estimate để tránh dự toán không phản ánh cấu hình triển khai. Tái sử dụng MP3 trên S3, chọn EC2/RDS theo tải đo được và theo dõi Billing giúp kiểm soát chi phí. Ngân sách trên được ghi nhận theo bản dự toán hiện tại của nhóm.

*Chi phí phát triển và phần cứng*

Phiên bản 1 sử dụng máy tính và thiết bị nhóm đang có, không đề xuất mua phần cứng chuyên dụng. Bản Calculator trên không bao gồm nhân công, tên miền riêng, phí API bên thứ ba hoặc chi phí Supabase còn tồn tại trong giai đoạn chuyển đổi.

### 7. Đánh giá rủi ro

*Ma trận rủi ro*

Đánh giá định tính dưới đây áp dụng cho cấu hình demo hiện tại:

| Rủi ro | Ảnh hưởng | Khả năng | Biện pháp giảm thiểu |
|---|---|---|---|
| EC2 hoặc RDS Single-AZ gặp sự cố | Cao | Trung bình | Theo dõi CloudWatch, xác định quy trình restart/restore; kiểm tra khả năng khôi phục từ backup |
| Mất hoặc sai lệch dữ liệu khi chuyển từ Supabase sang RDS | Cao | Trung bình | Sao lưu trước cutover; đối chiếu bảng, số bản ghi, constraint, sequence và dữ liệu nghiệp vụ |
| Gọi thẳng EC2:8080 bỏ qua CloudFront/WAF hoặc truyền origin bằng HTTP | Cao | Trung bình | Hạn chế đường truy cập origin, hoàn thiện TLS; kiểm thử cả đường CloudFront và đường trực tiếp |
| Tài khoản BLOCKED ở local nhưng Cognito chưa khóa, hoặc ngược lại | Cao | Trung bình | Kiểm tra local trên API bảo vệ; xử lý lỗi AWS rõ ràng; cho phép thử lại thao tác đồng bộ |
| Request đồng thời gây ghi trùng điểm, tiến độ hoặc kết quả checkpoint | Cao | Trung bình | Transaction, khóa/constraint phù hợp, chống xử lý phiên đã kết thúc và kiểm thử đồng thời |
| Audio thiếu, S3 URL hết hạn hoặc dịch vụ phụ thuộc lỗi | Trung bình | Trung bình | Tái sử dụng media đã có, cấp lại URL khi cần, đặt timeout và thông báo lỗi phù hợp |
| Lộ thông tin đăng nhập hoặc cấp quyền IAM quá rộng | Cao | Thấp | Dùng role cho workload; tách bí mật khỏi mã nguồn; rà soát quyền và che dữ liệu nhạy cảm trong ảnh/log |
| Chi phí vượt dự toán khi tăng request, log, snapshot hoặc tính năng có phí | Trung bình | Trung bình | Rà soát Billing, ngưỡng cảnh báo ngân sách, log retention, tài nguyên và giả định Calculator |

*Chiến lược giảm thiểu*

- **Bảo vệ dữ liệu:** duy trì backup và kiểm tra phục hồi; chỉ ngừng database cũ sau nghiệm thu chuyển dữ liệu.
- **Bảo mật truy cập:** sử dụng least privilege, kiểm tra JWT/role/status; đánh giá WAF rule trước khi chuyển từ Monitor/Count sang chặn.
- **Độ tin cậy nghiệp vụ:** kiểm thử trường hợp sai và request đồng thời bên cạnh happy path; phiên đã hoàn tất không được ghi thưởng lần hai.
- **Vận hành và chi phí:** sử dụng log, metric và cảnh báo để phát hiện lỗi; tăng cấu hình hoặc độ sẵn sàng khi có số liệu chứng minh cần thiết.

*Kế hoạch dự phòng*

Nếu bản triển khai mới gặp lỗi, nhóm có thể quay lại bản ứng dụng đã kiểm chứng và phục hồi database từ bản sao phù hợp. Việc quay lại database cũ sau cutover phải đối chiếu các bản ghi mới phát sinh để tránh mất cập nhật. Nếu Polly hoặc tra cứu IPA tạm thời không phản hồi, tiếp tục dùng media/dữ liệu đã lưu và báo rõ phần chức năng bị ảnh hưởng. Khi EC2 hoặc RDS ngừng hoạt động, ưu tiên kiểm tra cảnh báo và dữ liệu trước khi phục hồi; cấu hình Single-AZ hiện tại không được xem là hệ thống tự chuyển đổi dự phòng.

### 8. Kết quả kỳ vọng

*Cải tiến kỹ thuật*

- Hoàn thiện nền tảng học từ vựng với **Learner** và **Admin**, giao diện viết bằng TypeScript và CSS, kết hợp API Java Spring Boot thống nhất.
- Người học có thể học theo chủ đề, nghe phát âm tiếng Anh, chơi CHECKPOINT/FREE_PLAY/REVIEW, tiếp tục phiên và xem lịch sử, tiến độ, thống kê, streak và bảng điểm tuần.
- Admin quản lý chủ đề, từ vựng, tài khoản, cấu hình và lịch sử audit; cấu hình phiên được snapshot để thay đổi của Admin không làm sai phiên đang chơi.
- Lưu bền vững dữ liệu nghiệp vụ trên RDS PostgreSQL; tách ảnh/audio sang S3 và tái sử dụng MP3 đã tạo bằng Polly.
- Vận hành được backend EC2 với IAM role, Systems Manager, CloudWatch, SNS và CloudTrail.

*Tiêu chí nghiệm thu*

| Nhóm | Kết quả cần kiểm chứng |
|---|---|
| Tích hợp | Luồng đăng nhập → học/nghe → tạo hoặc resume game → submit → xem kết quả hoạt động xuyên suốt trên môi trường đã deploy |
| Nghiệp vụ game | Điểm chỉ được thưởng khi đủ điều kiện checkpoint; FREE_PLAY/REVIEW không nhận thưởng checkpoint; không ghi thưởng trùng |
| Phân quyền | Người dùng không đọc/sửa dữ liệu của tài khoản khác; API Admin chỉ cho Admin hợp lệ; tài khoản bị khóa bị từ chối theo nghiệp vụ |
| Dữ liệu | Tiến độ, attempts, session, điểm tuần và cấu hình tồn tại sau restart; dữ liệu chuyển RDS được đối chiếu trước khi ngừng Supabase |
| Media và xử lý lỗi | Ảnh/audio hoạt động; URL hết hạn, thiếu đầu vào, token sai hoặc lỗi AWS được xử lý rõ ràng |
| Vận hành | Nhóm có thể truy cập EC2 bằng SSM, tìm log, kiểm tra alarm/email và thực hiện bài kiểm tra phục hồi |
| Bàn giao | Có sơ đồ kiến trúc, ba ảnh dự toán chi phí, tài liệu chức năng/API và Workshop Việt/Anh để thành viên tiếp tục bảo trì |

*Giá trị dài hạn*

Alphabet Universe tạo nền tảng để mở rộng nội dung học, cải thiện trải nghiệm bằng phản hồi người dùng, tự động hóa triển khai và nâng cấp khả năng chịu lỗi khi nhu cầu tăng. Dự án cũng giúp nhóm tích lũy kinh nghiệm phối hợp FE–BE–DevOps từ thiết kế đến vận hành trên AWS. Hiệu quả ghi nhớ từ vựng sẽ được đánh giá bằng thử nghiệm người dùng thay vì gắn một tỷ lệ cải thiện chưa đo lường.
