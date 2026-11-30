# Hướng dẫn chụp ảnh Workshop Alphabet Universe

**Cập nhật:** 30/11/2026. Bộ ảnh gồm **50 vị trí** dùng chung cho hai bản ngôn ngữ.

## 1. Bộ ba file gửi nhóm

1. `WORKSHOP_ALPHABET_UNIVERSE_VI.md` — toàn bộ Workshop tiếng Việt.
2. `WORKSHOP_ALPHABET_UNIVERSE_EN.md` — toàn bộ Workshop tiếng Anh.
3. `HUONG_DAN_ANH_WORKSHOP.md` — file này, gồm tên ảnh, nơi lưu và cách chụp.

Workshop mô tả dự án nhóm đã hoàn thành. Thành viên bổ sung ảnh từ tài nguyên, giao diện, dữ liệu và hồ sơ đang có. Hướng dẫn chụp Clean up được tích hợp tại phần 5 của file này, không cần gửi thêm file hướng dẫn riêng.

## 2. Nơi lưu ảnh

### Khi bổ sung vào website Hugo của nhóm

```text
D:\AWS\report\static\img\workshop\
```

Ví dụ:

```text
D:\AWS\report\static\img\workshop\5.1-architecture.png
D:\AWS\report\static\img\workshop\5.8-cleanup-rds.png
```

### Khi gửi hoặc đọc ba Markdown độc lập

Đặt ảnh theo đường dẫn tương đối mà hai bản Workshop sử dụng:

```text
workshop-gui-nhom/
├── WORKSHOP_ALPHABET_UNIVERSE_VI.md
├── WORKSHOP_ALPHABET_UNIVERSE_EN.md
├── HUONG_DAN_ANH_WORKSHOP.md
└── img/
    └── workshop/
        ├── 5.1-architecture.png
        ├── ...các ảnh khác trong bảng...
        └── 5.8-cleanup-vpc.png
```

Chỉ cần một bộ ảnh cho cả hai ngôn ngữ. Dùng đúng filename và định dạng PNG; không thêm hậu tố “(1)” hay chỉ sửa đuôi JPG/HEIC thành PNG. Không lưu ảnh nguồn vào `public/`.

## 3. Trình tự chụp và bàn giao

1. Chia nhau các dòng trong bảng 50 ảnh; mở mục tương ứng trong bản Workshop để đọc bối cảnh.
2. Chọn đúng account, Region và tài nguyên của dự án. Amplify ở **ap-southeast-2**; backend/RDS ở **us-east-1**; CloudFront và WAF cho distribution dùng phạm vi **Global**.
3. Mở trang Console, giao diện hoặc hồ sơ đã có theo bảng. Với lịch sử game, audit, alarm, email và kiểm thử lỗi, dùng dữ liệu/bản ghi thực tế.
4. Chụp đủ tên tài nguyên hoặc mã bản ghi, trạng thái/kết quả và thời điểm liên quan. Có thể ghép hai view cùng tài nguyên vào một PNG khi cần.
5. Che thông tin nhạy cảm, lưu đúng tên và chuyển ảnh cho người phụ trách tổng hợp. Nếu thiếu quyền hoặc chưa có hồ sơ, ghi rõ phần còn thiếu.
6. Thêm ảnh vào thư mục nguồn rồi build/cập nhật website; hai bản Markdown độc lập nhận ảnh khi có đúng cây thư mục ở phần 2.
7. Kiểm tra ảnh và chú thích trên cả hai ngôn ngữ trước khi gửi hoặc nộp.

## 4. Danh sách đầy đủ 50 ảnh

| STT | Mục Workshop | Tên file chính xác | Màn hình/hồ sơ cần chụp và điểm dừng |
|---|---|---|---|
| 1 | 5.1 | `5.1-architecture.png` | **Kiến trúc Alphabet Universe đã triển khai.** Xuất PNG từ sơ đồ hiện tại của nhóm; thấy Amplify, CloudFront/WAF, EC2, RDS, auth/media và vận hành. |
| 2 | 5.2 | `5.2-deployment-record.png` | **Phiên bản và lịch sử triển khai.** Amplify deployment history hoặc hồ sơ commit/release nhóm đã lưu, có tên app/branch/commit và thời điểm. |
| 3 | 5.3.1 | `5.3.1-vpc-map.png` | **VPC và subnet hiện có.** VPC → Resource map/Subnets: chọn alphabet-lab-vpc, chụp CIDR và AZ của ba subnet. |
| 4 | 5.3.1 | `5.3.1-routes.png` | **Public route table sau khi thêm endpoint.** Chụp alphabet-lab-public-rt với ba route Active: local, IGW và pl-63a5400a → vpce-01b53ae0f9f90ca02. Ghi đè ảnh route cũ. |
| 5 | 5.3.1 | `5.3.1-security-groups.png` | **Inbound rules thực tế.** Security Groups backend/RDS → Inbound rules, thấy port và source; giữ nguyên giá trị thực tế. |
| 6 | 5.3.1 | `5.3.1-s3-vpc-endpoint.png` | **S3 Gateway Endpoint đã triển khai.** VPC → Endpoints → alphabet-lab-s3-gateway → Details: tên/ID, service com.amazonaws.us-east-1.s3, Gateway, Available/Disponible và đúng VPC. |
| 7 | 5.3.2 | `5.3.2-role-policy.png` | **Quyền IAM đã cấp cho backend.** IAM role hiện có → Permissions; chụp policy và Action/Resource liên quan. |
| 8 | 5.3.3 | `5.3.3-ec2-ebs.png` | **EC2 và EBS của dự án.** EC2 Details/Storage và EBS volume: type, subnet, role, dung lượng, mã hóa. |
| 9 | 5.3.3 | `5.3.3-ssm-session.png` | **SSM node và lịch sử phiên.** Systems Manager Managed nodes và Session history hiện có, thấy instance/status/thời gian. |
| 10 | 5.4.1 | `5.4.1-rds-private.png` | **Cấu hình RDS đang sử dụng.** RDS → database hiện có → Connectivity & security và Configuration; thấy Single-AZ, private, class, storage và subnet group. |
| 11 | 5.4.1 | `5.4.1-schema.png` | **Schema của database ứng dụng.** Mở sơ đồ schema/danh sách bảng RDS trong công cụ DB hiện có; dùng view hoặc SELECT chỉ đọc, không chỉnh schema. |
| 12 | 5.4.2 | `5.4.2-s3-objects.png` | **Ảnh và MP3 ứng dụng trên S3.** S3 → bucket media → Objects; chụp topic-images/ và vocabulary-audio/ cùng object thật, không dùng audio/apple.mp3 thử nghiệm. |
| 13 | 5.4.2 | `5.4.2-polly.png` | **Cấu hình Polly và phát âm trong sản phẩm.** Chụp code cấu hình Joanna/Standard/MP3 của bản bàn giao và icon phát âm trên màn hình đã hoàn thành; có thể ghép ảnh. Không cần tổng hợp âm thanh mới trên Console. |
| 14 | 5.4.3 | `5.4.3-app-client.png` | **App Client và OAuth của dự án.** Cognito → App Client hiện có → managed login/Hosted UI; thấy callback, sign-out, grant và scopes, che secret. |
| 15 | 5.4.3 | `5.4.3-google-provider.png` | **Google provider đã liên kết.** Cognito → Google provider → mapping và provider association của App Client; không hiển thị client secret. |
| 16 | 5.5.1 | `5.5.1-service.png` | **Backend đang chạy bằng systemd.** Dùng ảnh vận hành đã lưu hoặc đọc systemctl status/journalctl trong phiên quản trị hiện có; chụp service active và log liên quan, che dữ liệu nhạy cảm. |
| 17 | 5.5.1 | `5.5.1-swagger.png` | **Danh sách API của backend triển khai.** Mở Swagger qua domain API của dự án, chụp nhóm endpoint và server URL phù hợp; không chụp token/Authorize. |
| 18 | 5.5.2 | `5.5.2-origin.png` | **CloudFront origin của API.** CloudFront → API distribution → Origins; chụp origin và HTTP:8080 hiện tại, không vào thao tác lưu thay đổi. |
| 19 | 5.5.2 | `5.5.2-behavior.png` | **Behavior API không cache.** CloudFront → Behaviors → xem chi tiết; chụp CachingDisabled, AllViewer, protocol và allowed methods thực tế. |
| 20 | 5.5.2 | `5.5.2-waf.png` | **WAF association và chế độ Monitor.** WAF scope CloudFront (Global) → Web ACL hiện có; chụp resource association cùng Monitor/Count actions. Không đổi sang Block để tạo minh chứng. |
| 21 | 5.5.3 | `5.5.3-amplify.png` | **Amplify deployment từ GitHub main.** Amplify ở Sydney → english-learn-game-FE → main → deployment history; chụp Deployed và commit/domain hiện có, không redeploy. |
| 22 | 5.5.3 | `5.5.3-callbacks.png` | **Đối chiếu domain và callback đăng nhập.** Ghép view domain Amplify, callback/sign-out Cognito và phần allowlist không bí mật của backend; bổ sung ảnh kết quả Google login đã lưu nếu có. |
| 23 | 5.6.1 | `5.6.1-sns.png` | **SNS topic và email subscription.** SNS → AU-LAB-EC2-Alerts → Subscriptions; chụp EMAIL Confirmed, che địa chỉ nhận. Không publish tin mới. |
| 24 | 5.6.1 | `5.6.1-alarms.png` | **Alarm và lịch sử gửi SNS.** CloudWatch → 3 alarm EC2; chụp ngưỡng và History CPU/RAM có action gửi SNS. Nếu lịch sử đã hết thời hạn, dùng ảnh/bản ghi nhóm đã lưu và ghi thời điểm của ảnh. |
| 25 | 5.6.1 | `5.6.1-email.png` | **Email cảnh báo đã nhận.** Hộp thư của thành viên nhận SNS → thư cảnh báo đã nhận; chụp tên alarm, timestamp và state, che email cá nhân. |
| 26 | 5.6.2 | `5.6.2-event-history.png` | **Tra cứu management events trên CloudTrail.** CloudTrail → Event history; chụp một hoạt động quản trị đã có, kèm Region, khoảng thời gian và chi tiết cần thiết, che identity khi chia sẻ. |
| 27 | 5.6.2 | `5.6.2-trail-s3.png` | **Trail và log đã giao vào S3.** CloudTrail → alphabetuniverse-audit-trail → cấu hình logging/selectors, rồi bucket log → object hiện có. Có thể ghép hai view; không tạo Trail hay thao tác AWS mới để phát sinh log. |
| 28 | 5.6.3 | `5.6.3-backup-settings.png` | **Cấu hình backup RDS hiện tại.** RDS → database → Maintenance & backups/Configuration; chụp retention 1 ngày và deletion protection theo trạng thái thực tế, không chỉnh cấu hình. |
| 29 | 5.6.3 | `5.6.3-available-backups.png` | **Danh sách backup đang có.** RDS → Automated backups/Snapshots của database; chụp bản sao hiện có hoặc trạng thái trống. Không tạo snapshot/restore chỉ để có ảnh. |
| 30 | 5.7.1 | `5.7.1-learning.png` | **Màn hình học của sản phẩm.** Web đã deploy → Learner → topic có dữ liệu → màn hình học; chụp ảnh/từ/nghĩa/icon âm thanh và tiến độ hiện có. |
| 31 | 5.7.1 | `5.7.1-game-history.png` | **Phiên chơi và kết quả đã lưu.** Web → lịch sử/chi tiết phiên đã có; thấy sessionId, mode, status, điểm và attempts. Có thể ghép màn hình game đã lưu; không tạo phiên mới chỉ để chụp. |
| 32 | 5.7.1 | `5.7.1-rds-data.png` | **Dữ liệu RDS khớp với phiên trên giao diện.** Công cụ DB → SELECT/view game_sessions và session_attempts cùng sessionId ở ảnh giao diện; thêm điểm/tiến độ liên quan nếu minh chứng nội dung đó; che dữ liệu cá nhân. |
| 33 | 5.7.1 | `5.7.1-admin-audit.png` | **Lịch sử thay đổi cấu hình của Admin.** Web Admin → config và audit của một thay đổi đã có; đối chiếu game_config_audits bằng view chỉ đọc. Chụp before/after, actor, time theo dữ liệu thực tế. |
| 34 | 5.7.2 | `5.7.2-unauthorised.png` | **Kết quả 401 trong hồ sơ kiểm thử.** Dùng ảnh/bản ghi API bảo vệ thiếu/sai JWT đã có; thể hiện method, endpoint, status và response, che token/cookie. Nếu chưa có ảnh, để vị trí chờ bổ sung. |
| 35 | 5.7.2 | `5.7.2-forbidden.png` | **Kết quả 403 trong hồ sơ kiểm thử.** Dùng ảnh/bản ghi Learner gọi Admin hoặc local BLOCKED gọi API nghiệp vụ đã có; ghi đúng điều kiện. Không đổi role hay khóa tài khoản thật để lấy ảnh. |
| 36 | 5.8 | `5.8-cleanup-amplify.png` | **AWS Amplify: chỉ chụp vị trí xóa.** Amplify → app → App settings → General settings. Mở trang General settings của app và chụp tên app cùng khu vực Delete app. Chỉ nhìn nút, không nhấn. |
| 37 | 5.8 | `5.8-cleanup-cloudfront.png` | **Amazon CloudFront: chỉ chụp vị trí xóa.** CloudFront → Distributions → chọn distribution. Chọn đúng distribution để chụp tên/ID, trạng thái và nút Delete. Nếu Delete bị mờ, giữ nguyên. Không nhấn Disable để mở khóa Delete. |
| 38 | 5.8 | `5.8-cleanup-waf.png` | **AWS WAF: chỉ chụp vị trí xóa.** WAF → Resources & protection packs (web ACLs) / Web ACLs → chọn Web ACL. Chụp Web ACL, association và vị trí Delete/thùng rác nếu Console hiển thị. Không bấm biểu tượng và không Disassociate tài nguyên để chuẩn bị xóa. |
| 39 | 5.8 | `5.8-cleanup-ec2.png` | **Amazon EC2: chỉ chụp vị trí xóa.** EC2 → Instances → chọn instance → mở menu Instance state. Chỉ mở menu Instance state, chụp tên/ID, state và dòng Terminate (delete) instance. Không chọn dòng đó; không Stop hoặc Reboot instance. |
| 40 | 5.8 | `5.8-cleanup-ebs.png` | **Amazon EBS: chỉ chụp vị trí xóa.** EC2 → Volumes → chọn volume → mở menu Actions. Đối chiếu volume ID với EC2 rồi chụp state/attachment và dòng Delete volume. Volume đang gắn có thể làm nút bị mờ; không Detach để chụp. |
| 41 | 5.8 | `5.8-cleanup-rds.png` | **Amazon RDS: chỉ chụp vị trí xóa.** RDS → Databases → chọn DB → mở menu Actions. Chụp DB identifier/status và vị trí Delete. Giữ nguyên Deletion protection. Không vào Modify để tắt bảo vệ, không tạo snapshot và không nhập xác nhận xóa. |
| 42 | 5.8 | `5.8-cleanup-s3-media.png` | **Amazon S3 — media: chỉ chụp vị trí xóa.** S3 → Buckets → chọn bucket media. Chụp bucket name và nút Delete trên trang danh sách. Không bấm Delete, không Empty bucket và không xóa object/version bên trong. |
| 43 | 5.8 | `5.8-cleanup-s3-logs.png` | **Amazon S3 — CloudTrail logs: chỉ chụp vị trí xóa.** S3 → Buckets → chọn bucket log. Đối chiếu tên bucket với Trail trước khi chụp nút Delete. Giữ toàn bộ log; không Empty, không thay lifecycle và không xóa bucket. |
| 44 | 5.8 | `5.8-cleanup-cognito.png` | **Amazon Cognito: chỉ chụp vị trí xóa.** Cognito → User pools → pool của dự án → Settings / User pool security. Chụp nhận diện User Pool, vị trí Delete user pool nếu có và trạng thái bảo vệ hiện tại. Không bấm Delete, không tắt Deletion protection, không xóa user hoặc App Client. |
| 45 | 5.8 | `5.8-cleanup-cloudwatch.png` | **Amazon CloudWatch: chỉ chụp vị trí xóa.** CloudWatch → Alarms → All alarms → chọn alarm → mở menu Actions. Chụp tên alarm, state và dòng Delete. Không chọn Delete, không Disable actions, không đổi ngưỡng hoặc ép trạng thái alarm. |
| 46 | 5.8 | `5.8-cleanup-sns.png` | **Amazon SNS: chỉ chụp vị trí xóa.** SNS → Topics → chọn topic. Chụp topic name/ARN và nút Delete. Không nhấn Delete topic/subscription và không Publish tin nhắn để lấy ảnh. |
| 47 | 5.8 | `5.8-cleanup-cloudtrail.png` | **AWS CloudTrail: chỉ chụp vị trí xóa.** CloudTrail → Trails → mở Trail. Chụp tên Trail, trạng thái logging và vị trí nút Delete. Không bấm Delete, không Stop logging, không sửa event selectors. |
| 48 | 5.8 | `5.8-cleanup-iam.png` | **AWS IAM: chỉ chụp vị trí xóa.** IAM → Roles → tìm và chọn role. Chụp role name và nút Delete trong danh sách Roles. Không bấm Delete, không gỡ policy/instance profile và không revoke session. |
| 49 | 5.8 | `5.8-cleanup-vpc-endpoint.png` | **S3 Gateway Endpoint: chỉ chụp vị trí xóa.** Chọn endpoint, mở Actions; chụp tên/ID và mục Delete VPC endpoints. Không chọn mục xóa hoặc gỡ route table. |
| 50 | 5.8 | `5.8-cleanup-vpc.png` | **Amazon VPC: chỉ chụp vị trí xóa.** VPC → Your VPCs → chọn VPC → mở menu Actions. Chụp VPC name/ID, CIDR và dòng Delete VPC. Không chọn Delete VPC; không xóa subnet, SG, route table, ENI hoặc tháo Internet Gateway. |

## 5. Hướng dẫn chi tiết 15 ảnh Clean up

**CHỈ CHỤP ẢNH. KHÔNG NHẤN DELETE/TERMINATE, KỂ CẢ ĐỂ MỞ HỘP XÁC NHẬN.**

#### Phạm vi: chỉ chụp vị trí xóa

**CHỈ CHỤP ẢNH — KHÔNG XÓA TÀI NGUYÊN.**

Mục Clean up ghi lại nơi quản lý thao tác xóa các tài nguyên của Alphabet Universe. Công việc của member là mở trang danh sách/chi tiết, tìm vị trí nút hoặc mục menu xóa và chụp ảnh. Hệ thống của nhóm vẫn được giữ nguyên.

**Không bấm Delete, Delete app, Delete user pool, Delete volume, Delete VPC, Terminate hoặc biểu tượng thùng rác — kể cả nút đầu tiên dùng để mở hộp xác nhận. Không nhấn Enter/Space khi con trỏ đang ở nút xóa.**

Nếu hộp xác nhận đã mở ngoài ý muốn, không nhập tên tài nguyên/cụm xác nhận, không đánh dấu ô đồng ý; chọn **Cancel** hoặc đóng hộp bằng **X**.

#### Quy trình chụp áp dụng cho mọi ảnh

1. Xác nhận đúng tài khoản, Region và tên/ID tài nguyên của dự án.
2. Mở trang danh sách hoặc chi tiết; chỉ chọn checkbox của đúng tài nguyên khi cần hiển thị thanh thao tác.
3. Nếu nút nằm trong menu Actions hoặc Instance state, chỉ mở menu, không chọn mục Delete/Terminate.
4. Chụp cùng lúc tên/ID, trạng thái tài nguyên và vị trí nút/menu xóa. Có thể ghép hai view cùng tài nguyên nếu cần.
5. Nếu nút bị mờ, không có quyền hoặc không thấy nút, chụp trạng thái hiện tại và ghi rõ lý do quan sát được. Không thay quyền, bảo vệ hoặc cấu hình để làm nút khả dụng.
6. Sau khi chụp, đóng menu hoặc quay về danh sách bằng điều hướng thông thường. Giữ nguyên tài nguyên.

Thứ tự dưới đây là **thứ tự chụp ảnh**, không phải quy trình xóa thật. Tài liệu AWS được liên kết để đối chiếu vị trí điều khiển; không thực hiện các bước xóa trong tài liệu đó.

#### Vị trí cần chụp theo từng dịch vụ

##### 1. AWS Amplify

**Tài nguyên:** english-learn-game-FE. **Region:** ap-southeast-2.

**Đường mở trang/menu:** Amplify → app → App settings → General settings.

**Điểm dừng:** Mở trang General settings của app và chụp tên app cùng khu vực Delete app. Chỉ nhìn nút, không nhấn.

Đối chiếu vị trí chức năng trong [AWS Amplify — AWS](https://docs.aws.amazon.com/hands-on/latest/deploy-webapp-amplify/module-five.html).

**Tên ảnh cần lưu:** `5.8-cleanup-amplify.png`.

##### 2. Amazon CloudFront

**Tài nguyên:** Distribution API SignLy. **Region:** Global.

**Đường mở trang/menu:** CloudFront → Distributions → chọn distribution.

**Điểm dừng:** Chọn đúng distribution để chụp tên/ID, trạng thái và nút Delete. Nếu Delete bị mờ, giữ nguyên. Không nhấn Disable để mở khóa Delete.

Đối chiếu vị trí chức năng trong [Amazon CloudFront — AWS](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/HowToDeleteDistribution.html).

**Tên ảnh cần lưu:** `5.8-cleanup-cloudfront.png`.

##### 3. AWS WAF

**Tài nguyên:** Web ACL gắn CloudFront. **Region:** Global (CloudFront).

**Đường mở trang/menu:** WAF → Resources & protection packs (web ACLs) / Web ACLs → chọn Web ACL.

**Điểm dừng:** Chụp Web ACL, association và vị trí Delete/thùng rác nếu Console hiển thị. Không bấm biểu tượng và không Disassociate tài nguyên để chuẩn bị xóa.

Đối chiếu vị trí chức năng trong [AWS WAF — AWS](https://docs.aws.amazon.com/waf/latest/developerguide/web-acl-deleting.html).

**Tên ảnh cần lưu:** `5.8-cleanup-waf.png`.

##### 4. Amazon EC2

**Tài nguyên:** alphabet-lab-backend-ec2. **Region:** us-east-1.

**Đường mở trang/menu:** EC2 → Instances → chọn instance → mở menu Instance state.

**Điểm dừng:** Chỉ mở menu Instance state, chụp tên/ID, state và dòng Terminate (delete) instance. Không chọn dòng đó; không Stop hoặc Reboot instance.

Đối chiếu vị trí chức năng trong [Amazon EC2 — AWS](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/terminating-instances.html).

**Tên ảnh cần lưu:** `5.8-cleanup-ec2.png`.

##### 5. Amazon EBS

**Tài nguyên:** Root volume của EC2. **Region:** us-east-1.

**Đường mở trang/menu:** EC2 → Volumes → chọn volume → mở menu Actions.

**Điểm dừng:** Đối chiếu volume ID với EC2 rồi chụp state/attachment và dòng Delete volume. Volume đang gắn có thể làm nút bị mờ; không Detach để chụp.

Đối chiếu vị trí chức năng trong [Amazon EBS — AWS](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-deleting-volume.html).

**Tên ảnh cần lưu:** `5.8-cleanup-ebs.png`.

##### 6. Amazon RDS

**Tài nguyên:** alphabet-lab-postgres. **Region:** us-east-1.

**Đường mở trang/menu:** RDS → Databases → chọn DB → mở menu Actions.

**Điểm dừng:** Chụp DB identifier/status và vị trí Delete. Giữ nguyên Deletion protection. Không vào Modify để tắt bảo vệ, không tạo snapshot và không nhập xác nhận xóa.

Đối chiếu vị trí chức năng trong [Amazon RDS — AWS](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_DeleteInstance.html).

**Tên ảnh cần lưu:** `5.8-cleanup-rds.png`.

##### 7. Amazon S3 — media

**Tài nguyên:** wordmotion-topic-images. **Region:** Region của bucket.

**Đường mở trang/menu:** S3 → Buckets → chọn bucket media.

**Điểm dừng:** Chụp bucket name và nút Delete trên trang danh sách. Không bấm Delete, không Empty bucket và không xóa object/version bên trong.

Đối chiếu vị trí chức năng trong [Amazon S3 — media — AWS](https://docs.aws.amazon.com/AmazonS3/latest/userguide/delete-bucket.html).

**Tên ảnh cần lưu:** `5.8-cleanup-s3-media.png`.

##### 8. Amazon S3 — CloudTrail logs

**Tài nguyên:** aws-cloudtrail-logs-… (đúng bucket của Trail). **Region:** Region của bucket.

**Đường mở trang/menu:** S3 → Buckets → chọn bucket log.

**Điểm dừng:** Đối chiếu tên bucket với Trail trước khi chụp nút Delete. Giữ toàn bộ log; không Empty, không thay lifecycle và không xóa bucket.

Đối chiếu vị trí chức năng trong [Amazon S3 — CloudTrail logs — AWS](https://docs.aws.amazon.com/AmazonS3/latest/userguide/delete-bucket.html).

**Tên ảnh cần lưu:** `5.8-cleanup-s3-logs.png`.

##### 9. Amazon Cognito

**Tài nguyên:** User Pool của Alphabet Universe. **Region:** us-east-1.

**Đường mở trang/menu:** Cognito → User pools → pool của dự án → Settings / User pool security.

**Điểm dừng:** Chụp nhận diện User Pool, vị trí Delete user pool nếu có và trạng thái bảo vệ hiện tại. Không bấm Delete, không tắt Deletion protection, không xóa user hoặc App Client.

Đối chiếu vị trí chức năng trong [Amazon Cognito — AWS](https://docs.aws.amazon.com/cognito/latest/developerguide/user-pool-settings-deletion-protection.html).

**Tên ảnh cần lưu:** `5.8-cleanup-cognito.png`.

##### 10. Amazon CloudWatch

**Tài nguyên:** AU-LAB-EC2-CPU-High / RAM-High / Disk-High. **Region:** us-east-1.

**Đường mở trang/menu:** CloudWatch → Alarms → All alarms → chọn alarm → mở menu Actions.

**Điểm dừng:** Chụp tên alarm, state và dòng Delete. Không chọn Delete, không Disable actions, không đổi ngưỡng hoặc ép trạng thái alarm.

Đối chiếu vị trí chức năng trong [Amazon CloudWatch — AWS](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Edit-CloudWatch-Alarm.html).

**Tên ảnh cần lưu:** `5.8-cleanup-cloudwatch.png`.

##### 11. Amazon SNS

**Tài nguyên:** AU-LAB-EC2-Alerts. **Region:** us-east-1.

**Đường mở trang/menu:** SNS → Topics → chọn topic.

**Điểm dừng:** Chụp topic name/ARN và nút Delete. Không nhấn Delete topic/subscription và không Publish tin nhắn để lấy ảnh.

Đối chiếu vị trí chức năng trong [Amazon SNS — AWS](https://docs.aws.amazon.com/sns/latest/dg/sns-delete-subscription-topic.html).

**Tên ảnh cần lưu:** `5.8-cleanup-sns.png`.

##### 12. AWS CloudTrail

**Tài nguyên:** alphabetuniverse-audit-trail. **Region:** Home Region của Trail.

**Đường mở trang/menu:** CloudTrail → Trails → mở Trail.

**Điểm dừng:** Chụp tên Trail, trạng thái logging và vị trí nút Delete. Không bấm Delete, không Stop logging, không sửa event selectors.

Đối chiếu vị trí chức năng trong [AWS CloudTrail — AWS](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-delete-trails-console.html).

**Tên ảnh cần lưu:** `5.8-cleanup-cloudtrail.png`.

##### 13. AWS IAM

**Tài nguyên:** AlphabetUniverseEc2BackendRole. **Region:** Global.

**Đường mở trang/menu:** IAM → Roles → tìm và chọn role.

**Điểm dừng:** Chụp role name và nút Delete trong danh sách Roles. Không bấm Delete, không gỡ policy/instance profile và không revoke session.

Đối chiếu vị trí chức năng trong [AWS IAM — AWS](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_manage_delete.html).

**Tên ảnh cần lưu:** `5.8-cleanup-iam.png`.

##### 14. S3 Gateway Endpoint

**Tài nguyên:** alphabet-lab-s3-gateway (`vpce-01b53ae0f9f90ca02`), VPC alphabet-lab-vpc. **Region:** us-east-1.

**Đường mở trang/menu:** VPC → Endpoints → chọn endpoint → mở menu Actions.

**Điểm dừng:** Chụp tên/ID endpoint và vị trí mục **Delete VPC endpoints** trong menu. Chỉ mở menu; không chọn mục xóa, không mở hộp xác nhận và không gỡ liên kết route table. Thứ tự mục là thứ tự chụp ảnh.


#### 15. Amazon VPC

**Tài nguyên:** alphabet-lab-vpc. **Region:** us-east-1.

**Đường mở trang/menu:** VPC → Your VPCs → chọn VPC → mở menu Actions.

**Điểm dừng:** Chụp VPC name/ID, CIDR và dòng Delete VPC. Không chọn Delete VPC; không xóa subnet, SG, route table, ENI hoặc tháo Internet Gateway.

Đối chiếu vị trí chức năng trong [Amazon VPC — AWS](https://docs.aws.amazon.com/vpc/latest/userguide/delete-vpc.html).

**Tên ảnh cần lưu:** `5.8-cleanup-vpc.png`.

## 6. Chất lượng ảnh và đối chiếu thông tin

- Chọn ảnh đủ rõ để đọc phần cần chứng minh; giữ tỷ lệ ảnh gốc.
- Với ảnh nhiều view, ghép các view cùng một tài nguyên hoặc một tình huống, có chú thích rõ.
- Ảnh UI và dữ liệu RDS cần dùng cùng sessionId hoặc audit khi được đối chiếu.
- Với lịch sử cảnh báo/email, giữ timestamp và timezone của bằng chứng. Nếu lịch sử Console đã hết thời hạn, dùng hồ sơ nhóm đã lưu và ghi đúng thời điểm của ảnh.
- WAF Monitor/Count, HTTP:8080 tới origin và RDS Single-AZ được mô tả theo trạng thái thực tế; không thay cấu hình chỉ để chụp cho giống minh họa.
- Ảnh backup thể hiện cấu hình/bản sao hiện có; kết quả restore chỉ dùng khi nhóm có hồ sơ thực tế.
- Che password, AWS access/secret key, Google client secret, token/cookie, code/codeVerifier, query chữ ký của presigned URL và dữ liệu cá nhân không cần công bố.
- Không chụp toàn bộ file môi trường, header Authorization hoặc thông tin đăng nhập.

## 7. Checklist trước khi gửi nhóm

- [ ] Ba file Markdown được gửi cùng phiên bản.
- [ ] 50 tên ảnh trong bảng khớp đường dẫn đã gắn trong hai bản Workshop.
- [ ] Những ảnh đã có được đặt trong đúng `img/workshop/`; phần chưa có được ghi nhận để bổ sung.
- [ ] Ảnh rõ, đúng tài nguyên/sự kiện và đã che thông tin cần thiết.
- [ ] Member chụp Clean up không nhấn bất kỳ nút xóa nào hoặc thay đổi cấu hình/dữ liệu.
- [ ] Mở thử bản Việt và bản Anh để kiểm tra ảnh, mục lục và chú thích.

Để cập nhật website online, đưa ảnh nguồn lên repository và build/triển khai bản mới. Việc chỉ lưu ảnh trên máy chưa cập nhật ảnh trên website đã triển khai.
