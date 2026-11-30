# Alphabet Universe — Tổng quan dự án

Alphabet Universe là ứng dụng web học từ vựng tiếng Anh thông qua hình ảnh, âm thanh và trò chơi sắp xếp chữ cái. Tài liệu trình bày bài toán, giải pháp, luồng hoạt động đầu cuối, hạng mục mở rộng và chi phí của dự án.

## 1. Problem statement — Bài toán

Việc học từ vựng qua danh sách tĩnh thường tách rời nội dung, phát âm, luyện tập và theo dõi tiến độ. Người học cần một trải nghiệm thống nhất để học theo chủ đề, nghe cách đọc tiếng Anh, ghép từ từ những chữ cái bị xáo trộn và xem lại kết quả của mình.

Nhóm quản trị cần cập nhật chủ đề, từ vựng, hình ảnh, âm thanh và quy tắc trò chơi qua website. Những thay đổi như số lượt trả lời hoặc điểm thưởng cần được quản lý tập trung, có lịch sử và không làm thay đổi quy tắc của phiên đang chơi.

Về kỹ thuật, dự án cần giải quyết các yêu cầu:

- Xác thực và phân quyền đúng hai vai trò **Learner** và **Admin**; kiểm soát tài khoản bị khóa.
- Lưu phiên chơi, các lần trả lời, tiến độ và điểm vào database; người học có thể tiếp tục phiên khi tải lại trang.
- Cung cấp ảnh và audio cho học, chơi game và ôn tập; tái sử dụng audio đã tạo.
- Kết nối frontend HTTPS với backend đã triển khai, đồng thời có log, cảnh báo và lịch sử thao tác AWS để vận hành.
- Duy trì cấu hình phù hợp với quy mô demo và theo dõi được chi phí.

## 2. Proposed Solution — Giải pháp đề xuất

Xây dựng nền tảng gồm frontend **TypeScript và CSS**, backend **Java Spring Boot** và tầng dữ liệu **PostgreSQL trên Amazon RDS** theo kiến trúc của nhóm. Backend sử dụng mô hình Controller–Service/Impl–Repository; các chức năng học, chơi game và quản trị được cung cấp qua REST API.

### 2.1. Người sử dụng và chức năng

| Actor | Chức năng |
|---|---|
| **Learner** | Đăng ký/đăng nhập, học từ vựng theo chủ đề, nghe phát âm, chơi game, tiếp tục phiên, xem tiến độ, lịch sử, thống kê, streak và bảng xếp hạng tuần |
| **Admin** | Quản lý chủ đề/từ vựng, tạo audio còn thiếu, quản lý Learner, khóa/mở khóa tài khoản, sửa cấu hình và xem lịch sử thay đổi cấu hình |
| **Người vận hành** | Triển khai, quản trị EC2, kiểm tra log/metrics, xử lý cảnh báo, kiểm tra backup và hoạt động AWS; đây là trách nhiệm vận hành, không phải role thứ ba trong ứng dụng |

### 2.2. Kiến trúc và dịch vụ AWS

| Thành phần | Dịch vụ | Ứng dụng trong dự án |
|---|---|---|
| Frontend | **AWS Amplify** | Build và hosting frontend TypeScript và CSS, kết nối GitHub để tự build/deploy từ nhánh main |
| API và mạng | **Amazon CloudFront, AWS WAF, Amazon EC2, Amazon EBS, Amazon VPC** | CloudFront cung cấp HTTPS cho API; WAF liên kết distribution; Spring Boot chạy trên EC2 trong public subnet, EBS lưu hệ điều hành/ứng dụng, VPC tổ chức subnet và Security Group |
| Danh tính và quyền AWS | **Amazon Cognito, AWS IAM** | Cognito quản lý đăng nhập và liên kết Google; IAM cấp quyền cho thành viên và workload EC2 |
| Database | **Amazon RDS for PostgreSQL** | Lưu hồ sơ local, nội dung, tiến độ, phiên chơi, attempts, điểm tuần, cấu hình và audit nghiệp vụ |
| Hình ảnh và âm thanh | **Amazon S3, Amazon Polly** | S3 lưu ảnh/MP3; Polly tạo phát âm tiếng Anh, backend lưu MP3 để phục vụ những lần nghe sau |
| Vận hành | **AWS Systems Manager, Amazon CloudWatch, Amazon SNS, AWS CloudTrail** | Quản trị EC2, theo dõi log/metrics, gửi email cảnh báo và tra cứu/lưu hoạt động quản trị AWS |

Amplify được quản lý ở **ap-southeast-2 — Sydney**; backend và RDS ở **us-east-1 — N. Virginia**. CloudFront hoạt động ở lớp phân phối toàn cầu. Hạ tầng đã ghi nhận gồm một EC2 `t3.small` và một RDS `db.t4g.micro` Single-AZ không public; DB subnet group có hai private subnet ở hai AZ, nhưng không có nghĩa đã triển khai DB standby.

Google là nhà cung cấp đăng nhập liên kết qua Cognito. Merriam-Webster hỗ trợ tra cứu IPA trong chức năng quản trị từ vựng. Việc thay Supabase bằng RDS cần được nghiệm thu dữ liệu và kết nối backend trước khi ngừng database cũ.

Kết nối EC2 tới S3 trong us-east-1 sử dụng **alphabet-lab-s3-gateway** (`vpce-01b53ae0f9f90ca02`), liên kết **alphabet-lab-public-rt**. Route đang Active là `pl-63a5400a → vpce-01b53ae0f9f90ca02`. Trình duyệt tiếp tục tải media trực tiếp từ S3 bằng presigned URL.

### 2.3. Các chế độ chơi

| Chế độ | Điều kiện và cách chơi | Điểm thưởng |
|---|---|---|
| **CHECKPOINT** | Chọn nhóm đã học đủ và chưa vượt qua, theo nhóm tối đa 5 từ; nhóm cuối lấy số từ còn lại. Hết lượt ở một từ sẽ kết thúc checkpoint thất bại | Chỉ thưởng khi thắng, theo cấu hình đã snapshot của phiên |
| **FREE_PLAY** | Luyện tập với các từ đang hoạt động trong topic, không yêu cầu học trước; hết lượt một từ thì chuyển tiếp | Không có điểm thưởng checkpoint |
| **REVIEW** | Ôn lại topic sau khi đã học hết và vượt các checkpoint; hết lượt một từ thì chuyển tiếp | Không có điểm thưởng checkpoint |

Backend tạo chữ cái xáo trộn từ từ vựng được chọn và lưu chúng trong snapshot phiên. Khi tiếp tục phiên, hệ thống sử dụng dữ liệu đã lưu để giữ đúng nội dung và tiến độ. Điểm được ghi theo phiên checkpoint; một lần trả lời đúng không tự có điểm riêng.

### 2.4. Dữ liệu được quản lý

| Dữ liệu | Nơi lưu và mục đích |
|---|---|
| User local | `users`: liên kết Cognito sub, hồ sơ, role và status |
| Nội dung học | `topics`, `vocabularies`: chủ đề, từ, nghĩa và tham chiếu media |
| Tiến độ học topic | `user_topic_learning_progress`: vị trí đã học để xác định nội dung và checkpoint được mở |
| Từ từng trả lời đúng | `user_progress`: tiến độ theo cặp người dùng–từ vựng và thời điểm hoàn thành đầu tiên |
| Phiên và các lần trả lời | `game_sessions`, `session_attempts`: snapshot, giới hạn lượt, trạng thái, đáp án gửi lên và kết quả |
| Streak | `user_streaks`: lưu chuỗi ngày đáp ứng điều kiện của nghiệp vụ |
| Điểm tuần | `weekly_scores`: tổng điểm phục vụ nghiệp vụ bảng xếp hạng tuần |
| Cấu hình và audit | `game_configs`, `game_config_audits`: cấu hình chung/riêng topic và lịch sử thay đổi |
| File media và audit AWS | S3: ảnh/MP3 và bucket nhật ký CloudTrail; database lưu tham chiếu media |

Audit cấu hình game trong PostgreSQL và CloudTrail có mục đích khác nhau: một bên theo dõi thay đổi nghiệp vụ, một bên ghi nhận hoạt động trên AWS.

## 3. End to end workflow — Luồng hoạt động đầu cuối

### 3.1. Chuẩn bị nội dung

1. Admin đăng nhập, backend kiểm tra danh tính, role Admin và trạng thái ACTIVE.
2. Admin tạo hoặc cập nhật topic/từ vựng; dữ liệu được lưu trong PostgreSQL, file ảnh lưu trên S3.
3. Khi cần tạo audio, backend gửi từ tiếng Anh tới Polly rồi lưu MP3 vào S3. Backend hiện dùng giọng **Joanna, engine Standard**.
4. Backend lưu tham chiếu audio để các response học/game có thể cấp URL phát âm. Audio thiếu có thể được bổ sung qua chức năng generate-missing-audio.
5. Admin đặt cấu hình chung hoặc override theo topic; lịch sử thay đổi được lưu qua cơ chế audit.

### 3.2. Người học truy cập và đăng nhập

1. Người dùng mở website HTTPS được Amplify hosting.
2. Với email/mật khẩu, frontend gọi API đăng nhập để backend làm việc với Cognito. Với Google, người dùng đi qua Cognito Managed Login; frontend gửi authorization code và thông tin PKCE cần thiết tới `POST /api/auth/google` để đổi token.
3. Frontend gọi `POST /api/auth/sync` với access token để đồng bộ danh tính Cognito và hồ sơ local.
4. Các API được bảo vệ xác thực JWT, ánh xạ Cognito sub tới user local và kiểm tra trạng thái tài khoản. Role và trạng thái local được backend sử dụng cho phân quyền.
5. Frontend gọi API theo đường truy cập thiết kế: **trình duyệt → CloudFront/WAF → Internet Gateway → EC2**; backend kết nối RDS qua mạng nội bộ VPC.

### 3.3. Học, nghe và chơi game

1. **Chọn topic:** frontend lấy danh sách hoặc chi tiết chủ đề.
2. **Mở màn hình học:** `GET /api/topics/{topicId}/learning` trả nội dung phù hợp với tiến độ, nghĩa tiếng Việt và media. Người học mới được mở nhóm từ đầu; các nhóm tiếp theo phụ thuộc tiến độ/checkpoint.
3. **Nghe phát âm:** khi nhấn icon loa, trình duyệt tải MP3 trực tiếp từ S3 qua URL được cấp. URL có thời hạn; phát lại file đã có không tạo thêm một lần tổng hợp Polly.
4. **Lưu tiến độ học:** frontend gửi `PUT /api/topics/{topicId}/learning/progress` khi cập nhật vị trí đã học.
5. **Kiểm tra phiên đang chơi:** frontend gọi `GET /api/topics/{topicId}/game-sessions/active`. Nếu có phiên hợp lệ, sử dụng snapshot, câu hiện tại và số lượt đã dùng để khôi phục.
6. **Tạo phiên khi phù hợp:** `POST /api/topics/{topicId}/game-sessions` kiểm tra topic, điều kiện của mode và phiên đang hoạt động. Backend chọn từ, xáo chữ cái và lưu câu hỏi/cấu hình snapshot vào `game_sessions`.
7. **Ghép từ:** frontend hiển thị nghĩa, các chữ cái xáo trộn và icon audio khi có URL; người học sắp xếp chữ cái rồi gửi đáp án.
8. **Gửi attempt:** `POST /api/game-sessions/{sessionId}/attempts` kiểm tra quyền sở hữu, trạng thái phiên và câu hiện tại. Backend so sánh đáp án với snapshot và lưu lần trả lời vào `session_attempts`.
9. **Cập nhật kết quả:** trả lời đúng được ghi nhận vào `user_progress`; backend tính số lượt còn lại và chuyển câu theo chế độ chơi. Hết lượt trong CHECKPOINT làm phiên thất bại; FREE_PLAY/REVIEW có thể tiếp tục sang từ khác.
10. **Kết thúc checkpoint:** nếu thắng, điểm lấy từ cấu hình đã snapshot. Khi có điểm dương, backend đồng bộ `weekly_scores`; streak chỉ được cập nhật khi thỏa điều kiện thắng checkpoint đủ 5/5 từ và bật tính streak trong snapshot.
11. **Xem lại:** frontend gọi API lịch sử, chi tiết phiên, tiến độ, thống kê, streak và leaderboard. Chi tiết câu hỏi lấy từ snapshot rồi ghép attempts để không thiếu những câu chưa trả lời.
12. **Thoát phiên:** nếu chủ động bỏ phiên, frontend dùng `DELETE /api/topics/{topicId}/game-sessions/active`; lịch sử attempts và các từ đã hoàn thành được giữ lại.

Các API danh tính cá nhân lấy người dùng từ JWT. Điểm và tính đúng/sai được backend quyết định; frontend hiển thị kết quả trả về.

### 3.4. Admin thay đổi cấu hình và quản lý tài khoản

1. Admin dùng API cấu hình global hoặc theo topic, nhập giá trị và mô tả theo validation.
2. Backend ưu tiên override hợp lệ của topic khi xác định cấu hình hiệu lực. Phiên mới snapshot cấu hình; phiên đang chơi giữ các giá trị đã lưu.
3. Thay đổi cấu hình được ghi audit để Admin xem lại thông tin trước/sau.
4. Khi khóa Learner, backend cập nhật trạng thái local BLOCKED và gọi Cognito disable. Nếu AWS lỗi, local vẫn chặn API và trả thông tin để Admin thử đồng bộ lại.
5. Khi mở khóa, backend gọi Cognito enable trước rồi cập nhật local ACTIVE. Hai hệ thống cần phản ánh đúng kết quả thực tế; phản hồi lỗi không được trình bày như thao tác đã đồng bộ thành công.

### 3.5. Giám sát và vận hành

1. CloudWatch nhận CPU từ EC2 và các metric RAM/disk do agent gửi; backend gửi log theo cấu hình vận hành.
2. Khi alarm chuyển sang trạng thái cảnh báo, CloudWatch gửi thông báo tới SNS; SNS gửi email cho subscription đã xác nhận.
3. Người vận hành dùng Systems Manager Session Manager/Run Command để kiểm tra EC2 và ứng dụng; SSM Agent mở kết nối ra ngoài, không cần mở SSH inbound cho luồng quản trị này.
4. CloudTrail cung cấp **Event history 90 ngày của management events theo Region** và **Trail ghi log vào S3**. Trail của nhóm còn theo dõi S3 data events cho phạm vi media được chọn.
5. Khi có sự cố, nhóm đối chiếu log ứng dụng, metrics và hoạt động AWS, sau đó xử lý hoặc phục hồi theo dữ liệu đã kiểm chứng. CloudTrail không thay thế lịch sử chơi game hoặc log HTTP của ứng dụng.

## 4. Additional (Optioned) — Hạng mục bổ sung

Các mục dưới đây mô tả giới hạn hiện tại và hướng cải thiện; chúng không được mặc định tính thành tính năng đã triển khai hoặc cộng thêm vào ngân sách hiện có.

### 4.1. Hiện trạng cần lưu ý

- WAF hiện ở **Monitor/Count**; không mô tả nó như đã chặn mọi request độc hại.
- CloudFront cung cấp HTTPS phía người dùng, còn kết nối tới origin EC2 hiện là **HTTP 8080**.
- Cổng EC2:8080 hiện có đường truy cập trực tiếp từ Internet; luồng thiết kế qua CloudFront/WAF chưa phải đường duy nhất có thể tới backend.
- Một EC2 và RDS Single-AZ phù hợp demo, chưa tạo thành hệ thống có tự động failover.
- Cần nghiệm thu dữ liệu và kết nối RDS trước khi ngừng Supabase.
- Mã nguồn dùng Polly Standard; Calculator được nhóm chốt đang dùng Neural. Mục Cost giữ nguyên cấu hình và giá trong bản Calculator.

### 4.2. Hướng mở rộng tùy nhu cầu

| Hạng mục tùy chọn | Mục tiêu |
|---|---|
| Hạn chế truy cập origin và hoàn thiện TLS | Giảm đường truy cập bỏ qua CloudFront/WAF, bảo vệ kết nối tới backend |
| Đánh giá rule trước khi bật WAF Block | Chặn request phù hợp mà không làm lỗi các API hợp lệ |
| Bổ sung alarm RDS và kiểm tra restore | Phát hiện sự cố database và kiểm chứng khả năng khôi phục |
| Tự động hóa triển khai backend | Bổ sung pipeline build/test/deploy và cách quay lại phiên bản đã kiểm chứng |
| Cá nhân hóa nội dung ôn tập | Sử dụng lịch sử attempts để ưu tiên những từ người học thường trả lời sai |
| Nâng độ sẵn sàng khi tải tăng | Đánh giá thêm phương án ứng dụng/database dựa trên tải, mục tiêu phục hồi và ngân sách |

Các quyết định tăng tài nguyên hoặc thêm dịch vụ được đánh giá riêng về nhu cầu và chi phí; không đưa vào danh sách dịch vụ hiện có khi chưa triển khai.

## 5. Cost — Chi phí

Chi phí dưới đây giữ đúng bản [AWS Pricing Calculator](https://calculator.aws/) nhóm đã cung cấp, với EC2/RDS On-Demand sử dụng 100% tháng, tham chiếu 730 giờ. Phần lớn tài nguyên ở N. Virginia; Amplify ở Sydney.

- Amazon EC2: 16,46 USD/tháng (`t3.small`, Linux, 2 vCPU, 2 GiB RAM, đã gồm EBS 16 GB).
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

| Hạng mục | Chi phí |
|---|---:|
| Trả trước | **0,00 USD** |
| Hàng tháng | **46,37 USD** |
| 12 tháng, đã gồm trả trước | **556,44 USD** |

Tổng giữ nguyên **cả hai dòng CloudWatch và Polly Neural** theo Calculator. EBS đã nằm trong dòng EC2 nên không cộng thêm. Đây là dự toán theo cấu hình đã nhập, chưa bao gồm thuế; hóa đơn thực tế phụ thuộc lượng sử dụng và ưu đãi tài khoản. Nhân công, tên miền riêng và phí bên thứ ba không nằm trong tổng này.
