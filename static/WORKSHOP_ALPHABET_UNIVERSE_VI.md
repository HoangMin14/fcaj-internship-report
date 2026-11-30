# Workshop Alphabet Universe

**Cập nhật:** 30/11/2026. **Nội dung:** 23 mục, 50 vị trí ảnh dùng chung với bản tiếng Anh.

Workshop trình bày dự án nhóm đã hoàn thành và hướng dẫn bổ sung minh chứng từ hệ thống hiện có. Mục Clean up chỉ hướng dẫn chụp vị trí thao tác; không thực thi xóa tài nguyên.

## Mục lục

- [5. Workshop](#ws-5)
- [5.1. Tổng quan dự án đã triển khai](#ws-5-1)
- [5.2. Thông tin triển khai và hồ sơ minh chứng](#ws-5-2)
- [5.3. Hạ tầng mạng và máy chủ](#ws-5-3)
  - [5.3.1. VPC, subnet, định tuyến và Security Group](#ws-5-3-1)
  - [5.3.2. IAM Role của backend](#ws-5-3-2)
  - [5.3.3. EC2, EBS và quản trị bằng SSM](#ws-5-3-3)
- [5.4. Database, media và danh tính](#ws-5-4)
  - [5.4.1. RDS PostgreSQL và dữ liệu nghiệp vụ](#ws-5-4-1)
  - [5.4.2. Ảnh, âm thanh S3 và Polly](#ws-5-4-2)
  - [5.4.3. Cognito và đăng nhập Google](#ws-5-4-3)
- [5.5. Minh chứng triển khai và tích hợp](#ws-5-5)
  - [5.5.1. Backend Spring Boot đang vận hành](#ws-5-5-1)
  - [5.5.2. CloudFront, HTTPS và phạm vi WAF](#ws-5-5-2)
  - [5.5.3. Frontend Amplify và tích hợp đăng nhập](#ws-5-5-3)
- [5.6. Minh chứng vận hành, audit và sao lưu](#ws-5-6)
  - [5.6.1. Giám sát và email cảnh báo đã ghi nhận](#ws-5-6-1)
  - [5.6.2. CloudTrail: Event history và Trail lưu S3](#ws-5-6-2)
  - [5.6.3. Cấu hình sao lưu và bản sao hiện có](#ws-5-6-3)
- [5.7. Chức năng hoàn thành và hồ sơ kiểm thử](#ws-5-7)
  - [5.7.1. Minh chứng chức năng Learner và Admin](#ws-5-7-1)
  - [5.7.2. Bằng chứng kiểm thử lỗi và phân quyền](#ws-5-7-2)
- [5.8. Clean up tài nguyên](#ws-5-8)

<a id="ws-5"></a>

## 5. Workshop

## Alphabet Universe — Hệ thống đã triển khai và minh chứng

Nhóm đã hoàn thành ứng dụng học từ vựng tiếng Anh Alphabet Universe và triển khai lên AWS. Workshop trình bày kiến trúc, cấu hình đã sử dụng, các chức năng đã xây dựng và kết quả vận hành của dự án.

Các chương được tổ chức theo thành phần của hệ thống. Tại mỗi vị trí ảnh, thành viên mở tài nguyên hiện có hoặc hồ sơ kết quả đã lưu để chụp minh chứng. Nội dung hướng dẫn giúp hoàn thiện báo cáo của sản phẩm đã làm xong.

### Nội dung
- [5.1. Tổng quan dự án đã triển khai](#ws-5-1)
- [5.2. Thông tin triển khai và hồ sơ minh chứng](#ws-5-2)
- [5.3. Hạ tầng mạng và máy chủ](#ws-5-3)
- [5.4. Database, media và danh tính](#ws-5-4)
- [5.5. Minh chứng triển khai và tích hợp](#ws-5-5)
- [5.6. Minh chứng vận hành, audit và sao lưu](#ws-5-6)
- [5.7. Chức năng hoàn thành và hồ sơ kiểm thử](#ws-5-7)
- [5.8. Clean up tài nguyên](#ws-5-8)

### Bộ minh chứng
Workshop có **23 trang cho mỗi ngôn ngữ**, dùng chung **50 vị trí ảnh**. Ảnh lấy từ AWS Console, màn hình sản phẩm, dữ liệu RDS và hồ sơ vận hành/kiểm thử thật. Khi ảnh được bổ sung, nhóm rà lại thông số và chú thích để khớp đúng trạng thái đã chụp.

Các phần chưa có ảnh vẫn được hiển thị vị trí chờ. Cấu hình backup, WAF Monitor và lịch sử test được mô tả theo đúng phạm vi bằng chứng hiện có.

**Lưu ý mục 5.8:** chỉ chụp vị trí nút/menu xóa. Không bấm Delete/Terminate, không thay đổi hay xóa tài nguyên.

<a id="ws-5-1"></a>

### 5.1. Tổng quan dự án đã triển khai

Alphabet Universe là ứng dụng học từ vựng tiếng Anh qua hình ảnh, âm thanh và trò chơi sắp xếp chữ cái. Nhóm đã hoàn thành frontend, backend, dữ liệu nghiệp vụ và triển khai trên AWS. Phần Workshop trình bày hệ thống đang có cùng các ảnh minh chứng cho kết quả triển khai.

#### Kiến trúc của dự án
Frontend sử dụng TypeScript và CSS được hosting bằng Amplify; CloudFront cung cấp điểm vào HTTPS cho API Spring Boot trên EC2. Cognito quản lý danh tính, RDS PostgreSQL lưu nghiệp vụ, S3 lưu ảnh/audio và Polly tạo phát âm. IAM, VPC, EBS, Systems Manager, CloudWatch, SNS, CloudTrail và WAF đảm nhiệm các phần hạ tầng, quyền và vận hành.

![Kiến trúc Alphabet Universe đã triển khai](img/workshop/5.1-architecture.png)

*Hình 5.1.1. Kiến trúc Alphabet Universe đã triển khai*

EC2 truy cập S3 cùng Region qua **S3 Gateway Endpoint alphabet-lab-s3-gateway**, liên kết với public route table. Trình duyệt tải media trực tiếp bằng presigned URL; luồng này khác với kết nối EC2–S3.

#### Phạm vi minh chứng
- Hạ tầng backend tại **us-east-1**; Amplify được quản lý tại **ap-southeast-2**.
- Hai vai trò **Learner** và **Admin**; dữ liệu học/game được lưu trên RDS.
- Ảnh cần phản ánh đúng Region, cấu hình, thời điểm và trạng thái của tài nguyên nhóm đang sử dụng.
- Phần ghi nhận vận hành dựa trên log, lịch sử cảnh báo và dữ liệu đã có.

#### Cách bổ sung ảnh
Mở tài nguyên hiện có hoặc màn hình đã hoàn thành, xem thông tin cần chứng minh và chụp tại vị trí được chỉ dẫn. Sơ đồ lấy từ bản vẽ hiện tại của nhóm. Chú thích và nội dung báo cáo được đối chiếu với ảnh trước khi nộp.

<a id="ws-5-2"></a>

### 5.2. Thông tin triển khai và hồ sơ minh chứng

#### Thông tin của hệ thống
| Thành phần | Giá trị được ghi nhận |
|---|---|
| Frontend | Amplify app **english-learn-game-FE**, tích hợp GitHub, branch main |
| Backend | EC2 **alphabet-lab-backend-ec2**, Spring Boot |
| Dịch vụ backend | **alphabet-universe-backend.service** |
| Database | RDS PostgreSQL **alphabet-lab-postgres** |
| Media | S3 bucket **wordmotion-topic-images** |
| Định tuyến S3 | S3 Gateway Endpoint **alphabet-lab-s3-gateway**, `vpce-01b53ae0f9f90ca02`, service `com.amazonaws.us-east-1.s3`, liên kết **alphabet-lab-public-rt** |
| API HTTPS | CloudFront distribution của dự án |
| Danh tính | Cognito User Pool và App Client đang cấu hình cho ứng dụng |

#### Hồ sơ cần đối chiếu
Mở repository/commit đã bàn giao và lịch sử deployment hiện có. Với frontend, Amplify thể hiện branch, commit và trạng thái deployment. Với backend, dùng thông tin phiên bản JAR hoặc biên bản triển khai nhóm đã lưu nếu có. Chỉ ghi một commit là bản đang chạy khi hồ sơ tương ứng xác nhận được.

![Phiên bản và lịch sử triển khai](img/workshop/5.2-deployment-record.png)

*Hình 5.2.1. Phiên bản và lịch sử triển khai*

#### Chuẩn bị chụp ảnh
Dùng quyền xem tài nguyên đã được nhóm cấp. Lập danh sách người phụ trách chụp AWS Console, màn hình sản phẩm, dữ liệu và email cảnh báo. Các trang con phía sau chỉ dẫn đúng màn hình cần mở; thông tin mật được che trong bản chia sẻ.

Các số lượng bản ghi, thời điểm nhận thư và trạng thái tài nguyên được lấy từ ảnh thực tế của nhóm, thay vì điền theo ví dụ.

<a id="ws-5-3"></a>

### 5.3. Hạ tầng mạng và máy chủ

Hạ tầng backend được triển khai trong VPC tại **us-east-1**. Các trang con mô tả mạng, quyền workload và máy chủ đã vận hành, kèm vị trí cần chụp trong AWS Console.

#### Các phần minh chứng

- [5.3.1. VPC, subnet, định tuyến và Security Group](#ws-5-3-1)
- [5.3.2. IAM Role của backend](#ws-5-3-2)
- [5.3.3. EC2, EBS và quản trị bằng SSM](#ws-5-3-3)

Ảnh tổng quan cần thể hiện đúng EC2 public subnet và database private subnet. Role IAM là quan hệ cấp quyền; SSM là kênh quản trị đã sử dụng.

<a id="ws-5-3-1"></a>

#### 5.3.1. VPC, subnet, định tuyến và Security Group

##### Cấu hình đã triển khai
VPC **alphabet-lab-vpc** có CIDR **10.20.0.0/16**. Backend ở public subnet **10.20.1.0/24**; DB subnet group dùng **10.20.11.0/24** và **10.20.13.0/24** ở hai AZ. EC2 và RDS liên lạc bằng định tuyến nội bộ VPC.

![VPC và subnet hiện có](img/workshop/5.3.1-vpc-map.png)

*Hình 5.3.1.1. VPC và subnet hiện có*

##### Minh chứng định tuyến
Route table **alphabet-lab-public-rt** (`rtb-0ce5ea8f37411563e`) liên kết với subnet **alphabet-lab-public-a** (`subnet-014548b8caf45704a`). Nhóm đã đối chiếu ba route có trạng thái **Active**:

| Destination | Target |
|---|---|
| `10.20.0.0/16` | `local` |
| `0.0.0.0/0` | `igw-05cdafdf3f08caf9a` |
| `pl-63a5400a` — prefix list S3 | `vpce-01b53ae0f9f90ca02` |

Mở **VPC → Route tables → alphabet-lab-public-rt → Routes** để chụp đúng ba route và trạng thái hiện tại. Giữ nguyên route Internet Gateway.

![Route table public có route S3 Gateway Endpoint](img/workshop/5.3.1-routes.png)

*Hình 5.3.1.2. Các route của alphabet-lab-public-rt*

##### Minh chứng quyền kết nối
Mở **EC2 → Security Groups → Inbound rules** của backend và RDS. Ghi rõ nguồn và port trong ảnh. Cấu hình backend đã được ghi nhận có **TCP 8080 từ 0.0.0.0/0** và không mở SSH 22. RDS dùng port **5432**; ảnh của SG database thể hiện nguồn được cấp quyền thực tế.

![Inbound rules thực tế](img/workshop/5.3.1-security-groups.png)

*Hình 5.3.1.3. Inbound rules thực tế*

##### S3 Gateway Endpoint

Ngày **30/11/2026**, nhóm đã tạo **alphabet-lab-s3-gateway**, ID `vpce-01b53ae0f9f90ca02`, trong VPC **alphabet-lab-vpc**. Endpoint dùng dịch vụ `com.amazonaws.us-east-1.s3`, loại **Gateway**, trạng thái **Available** (Console tiếng Pháp: **Disponible**), policy **Full access** và liên kết với **alphabet-lab-public-rt**. IAM và bucket policy hiện có vẫn kiểm soát quyền truy cập S3.

Route prefix list S3 chuyển kết nối EC2 tới S3 cùng Region qua gateway endpoint. Endpoint không yêu cầu NAT Gateway và không có phí sử dụng riêng; phí storage và request S3 vẫn áp dụng. Trình duyệt tiếp tục tải ảnh/audio trực tiếp bằng presigned URL.

Nhóm đã upload ảnh chủ đề qua Admin/backend và xác nhận object mới `topic-images/41a65432-b3c3-4563-93d2-9d389884ccf5.jpg`, cập nhật lúc **15:41:44 ngày 30/11/2026 (UTC+7)**, chứa đúng ảnh đã chọn. Đây là kiểm thử upload và nội dung object; không thay thế kiểm thử hiển thị ảnh hoặc phát audio trên website.

Mở **VPC → Endpoints → alphabet-lab-s3-gateway → Details**; chụp tên, ID, service, loại Gateway, VPC và trạng thái hiện tại.

![S3 Gateway Endpoint trong alphabet-lab-vpc](img/workshop/5.3.1-s3-vpc-endpoint.png)

*Hình 5.3.1.4. S3 Gateway Endpoint alphabet-lab-s3-gateway.*

##### Ý nghĩa trong dự án
Public subnet phục vụ kết nối API origin và outbound của EC2; database đặt private. Sơ đồ và báo cáo cần giữ đúng đường truy cập trực tiếp 8080 nếu nó vẫn tồn tại, cùng phạm vi bảo vệ thực tế của WAF.

<a id="ws-5-3-2"></a>

#### 5.3.2. IAM Role của backend

##### Quyền workload đã cấu hình

EC2 sử dụng **AlphabetUniverseEc2BackendRole** qua instance profile. Quyền được ghi nhận gồm:

- S3 GetObject/PutObject cho **topic-images/** và **vocabulary-audio/**.
- **polly:SynthesizeSpeech**.
- Cognito **AdminDisableUser** và **AdminEnableUser** trên User Pool của ứng dụng.
- **AmazonSSMManagedInstanceCore** và **CloudWatchAgentServerPolicy** cho quản trị/agent.

##### Ảnh cần chụp

Mở **IAM → Roles → AlphabetUniverseEc2BackendRole → Permissions**. Chụp danh sách policy và phần Action/Resource của policy ứng dụng; có thể ghép hai view nếu cần. Xem role đang gắn ở EC2 để đối chiếu instance profile.

![Quyền IAM đã cấp cho backend](img/workshop/5.3.2-role-policy.png)

*Hình 5.3.2.1. Quyền IAM đã cấp cho backend*

##### Ý nghĩa trong dự án

Role cung cấp credentials tạm thời cho workload trên EC2. Đây là quyền truy cập tài nguyên AWS; vai trò Learner/Admin của website được quản lý trong dữ liệu nghiệp vụ.

<a id="ws-5-3-3"></a>

#### 5.3.3. EC2, EBS và quản trị bằng SSM

##### Máy chủ và ổ đĩa

EC2 **alphabet-lab-backend-ec2** sử dụng **t3.small**, private IP được ghi nhận **10.20.1.50**, public subnet và IMDSv2 required. Root EBS **gp3 16 GiB**, mã hóa.

Mở **EC2 → Instances → Details/Storage** và volume tương ứng để chụp instance type, subnet, IAM role, metadata setting và encrypted volume.

![EC2 và EBS của dự án](img/workshop/5.3.3-ec2-ebs.png)

*Hình 5.3.3.1. EC2 và EBS của dự án*

##### Quản trị đã sử dụng

Systems Manager quản lý EC2 qua SSM Agent; nhóm đã sử dụng Session Manager. Mở **Managed nodes/Fleet Manager** và **Session Manager → Session history** để chụp node và phiên quản trị đã ghi nhận.

![SSM node và lịch sử phiên](img/workshop/5.3.3-ssm-session.png)

*Hình 5.3.3.2. SSM node và lịch sử phiên*

##### Ý nghĩa trong dự án

EC2 chạy ứng dụng; EBS lưu hệ điều hành/JAR và dữ liệu cục bộ của máy. Dữ liệu học/game nằm trên RDS. Minh chứng SSM cho thấy kênh quản trị của nhóm và không cần diễn tập lại thao tác quản trị để lấy ảnh.

<a id="ws-5-4"></a>

### 5.4. Database, media và danh tính

RDS lưu dữ liệu nghiệp vụ; S3 và Polly cung cấp hình ảnh/phát âm; Cognito quản lý xác thực và đăng nhập Google. Phần này ghi nhận các dịch vụ đã kết nối trong sản phẩm.

#### Các phần minh chứng

- [5.4.1. RDS PostgreSQL và dữ liệu nghiệp vụ](#ws-5-4-1)
- [5.4.2. Ảnh, âm thanh S3 và Polly](#ws-5-4-2)
- [5.4.3. Cognito và đăng nhập Google](#ws-5-4-3)

Ảnh cấu hình đi kèm dữ liệu hoặc màn hình ứng dụng liên quan để người đọc hiểu dịch vụ được sử dụng ở đâu trong luồng học/game.

<a id="ws-5-4-1"></a>

#### 5.4.1. RDS PostgreSQL và dữ liệu nghiệp vụ

##### Database đã triển khai

Ứng dụng sử dụng RDS PostgreSQL **alphabet-lab-postgres**, instance **db.t4g.micro**, **Single-AZ**, ổ **20 GiB gp2** có mã hóa. Database không public; kết nối backend đi trong VPC qua TCP **5432**.

DB subnet group **alphabet-lab-rds-subnet-group** gồm hai private subnet ở hai AZ. Cấu hình này đáp ứng phạm vi subnet group; instance hiện tại vẫn là Single-AZ.

##### Minh chứng cấu hình

Mở **RDS → Databases → alphabet-lab-postgres → Connectivity & security / Configuration**. Chụp trạng thái, engine, instance class, Publicly accessible, VPC, subnet group và security group. Thông tin backup được trình bày riêng tại [5.6.3. Cấu hình sao lưu và bản sao hiện có](#ws-5-6-3).

![Cấu hình RDS đang sử dụng](img/workshop/5.4.1-rds-private.png)

*Hình 5.4.1.1. Cấu hình RDS đang sử dụng*

##### Minh chứng cấu trúc dữ liệu

Mở schema của database ứng dụng bằng công cụ nhóm đang dùng với quyền xem. Chụp các bảng và quan hệ chính: users, topics, vocabularies, game_sessions, session_attempts, user_progress, weekly_scores và game_config_audits. Tên bảng và số lượng phải theo schema thực tế.

![Schema của database ứng dụng](img/workshop/5.4.1-schema.png)

*Hình 5.4.1.2. Schema của database ứng dụng*

##### Vai trò trong sản phẩm

RDS lưu tài khoản local, nội dung học, phiên chơi, từng lần trả lời, tiến độ, điểm và lịch sử chỉnh cấu hình. Ảnh schema chứng minh cấu trúc; bằng chứng dữ liệu liên kết với giao diện được bổ sung tại [5.7.1. Minh chứng chức năng Learner và Admin](#ws-5-7-1). Các truy vấn phục vụ chụp ảnh chỉ đọc dữ liệu cần thiết và che thông tin cá nhân.

<a id="ws-5-4-2"></a>

#### 5.4.2. Ảnh, âm thanh S3 và Polly

##### Media của ứng dụng
S3 bucket **wordmotion-topic-images** lưu ảnh ở prefix **topic-images/** và MP3 ở **vocabulary-audio/**. Backend cấp đường dẫn tải ký sẵn có hiệu lực **15 phút**; trình duyệt tải media trực tiếp từ S3.

Mở **S3 → Buckets → wordmotion-topic-images → Objects**. Chụp object thật trong hai prefix ứng dụng và thông tin định dạng/kích thước phù hợp. Prefix **audio/** chứa file thử không được dùng làm bằng chứng cho luồng audio của ứng dụng.

![Ảnh và MP3 ứng dụng trên S3](img/workshop/5.4.2-s3-objects.png)

*Hình 5.4.2.1. Ảnh và MP3 ứng dụng trên S3*

Backend upload ảnh/MP3 tới S3 cùng Region qua **alphabet-lab-s3-gateway**, theo route prefix list S3 của **alphabet-lab-public-rt**. Trình duyệt nhận presigned URL rồi tải file trực tiếp từ S3; không đi qua gateway endpoint của VPC.

##### Phát âm đã tích hợp
Backend sử dụng Polly **Joanna**, engine **Standard**, định dạng **MP3** để tạo phát âm tiếng Anh. MP3 được lưu trên S3 và dùng lại khi người học nhấn icon âm thanh.

Minh chứng phần này gồm cấu hình giọng/engine trong code đang bàn giao và màn hình học/game đang có icon audio. Có thể đối chiếu Network của một file MP3 đã có; che query ký sẵn và không chia sẻ URL còn hiệu lực.

![Cấu hình Polly và phát âm trong sản phẩm](img/workshop/5.4.2-polly.png)

*Hình 5.4.2.2. Cấu hình Polly và phát âm trong sản phẩm*

##### Ý nghĩa trong dự án
Polly cung cấp phát âm; S3 phân phối file đã tạo. Mỗi lần nghe sử dụng media của đúng từ vựng. Ảnh chụp chứng minh tích hợp và vị trí lưu file; việc nghe thực tế được ghi nhận theo kết quả kiểm thử của nhóm.

<a id="ws-5-4-3"></a>

#### 5.4.3. Cognito và đăng nhập Google

##### Danh tính đã triển khai

Cognito User Pool quản lý xác thực tài khoản. Ứng dụng có đăng nhập email/mật khẩu và Google liên kết qua Cognito. Backend xác thực access JWT; role **learner/admin** và status **ACTIVE/BLOCKED** được quản lý trong bảng users của ứng dụng.

##### App Client và OAuth

Mở **Cognito → User pools → App clients → App client của dự án**. Xem cấu hình managed login/Hosted UI: callback URL, sign-out URL, Authorization code grant và scopes đã cấu hình. Đối chiếu domain Amplify đang chạy với callback của FE và allowlist của BE trong hồ sơ cấu hình đã che bí mật.

![App Client và OAuth của dự án](img/workshop/5.4.3-app-client.png)

*Hình 5.4.3.1. App Client và OAuth của dự án*

##### Google identity provider

Mở phần **Social and external providers / Identity providers → Google** để chụp provider và attribute mapping, cùng danh sách provider được gắn vào App Client. Che client secret và các giá trị nhạy cảm.

![Google provider đã liên kết](img/workshop/5.4.3-google-provider.png)

*Hình 5.4.3.2. Google provider đã liên kết*

##### Luồng của dự án

Trình duyệt chuyển tới Cognito và Google, sau đó nhận authorization code tại callback. FE chuyển code, redirectUri và PKCE codeVerifier tới **POST /api/auth/google** để BE đổi token với Cognito. FE dùng access token gọi **POST /api/auth/sync**, sau đó sử dụng các API được bảo vệ.

Ảnh cấu hình ghi nhận phần đã tích hợp; không cần tạo lại User Pool, App Client hay Google OAuth client để minh chứng.

<a id="ws-5-5"></a>

### 5.5. Minh chứng triển khai và tích hợp

Frontend và backend đã triển khai và kết nối qua domain HTTPS của API. Các trang dưới ghi nhận bản đang chạy, cấu hình phân phối request và tích hợp đăng nhập.

#### Các phần minh chứng

- [5.5.1. Backend Spring Boot đang vận hành](#ws-5-5-1)
- [5.5.2. CloudFront, HTTPS và phạm vi WAF](#ws-5-5-2)
- [5.5.3. Frontend Amplify và tích hợp đăng nhập](#ws-5-5-3)

Lịch sử deployment và trạng thái service được chụp từ môi trường nhóm đang sử dụng. Phạm vi HTTPS, cache và WAF được mô tả đúng theo từng đoạn kết nối.

<a id="ws-5-5-1"></a>

#### 5.5.1. Backend Spring Boot đang vận hành

##### Bản triển khai backend

Spring Boot được vận hành trên EC2 **alphabet-lab-backend-ec2**, cổng **8080**, bằng systemd service **alphabet-universe-backend.service**. Các kết nối RDS, Cognito, S3 và Polly được cấu hình cho môi trường triển khai.

##### Minh chứng service

Dùng hồ sơ vận hành đã có hoặc phiên SSM đang được nhóm sử dụng để xem trạng thái service và log khởi động. Có thể đọc bằng các lệnh sau:
```bash
sudo systemctl status alphabet-universe-backend.service --no-pager
sudo journalctl -u alphabet-universe-backend.service -n 50 --no-pager
```
Chụp trạng thái và các dòng log thể hiện ứng dụng đã chạy. Che thông tin cá nhân và thông tin kết nối nhạy cảm trong log. Việc xem trạng thái không yêu cầu build, cài đặt hay restart backend.

![Backend đang chạy bằng systemd](img/workshop/5.5.1-service.png)

*Hình 5.5.1.1. Backend đang chạy bằng systemd*

##### Minh chứng hợp đồng API

Mở **/swagger-ui/index.html** qua domain API của nhóm; xem danh sách các nhóm Auth, User, Learning, Game, Admin và các API tổng hợp. Đối chiếu **/v3/api-docs** khi cần xác nhận schema. Không chụp Authorization header hoặc token trên Swagger.

![Danh sách API của backend triển khai](img/workshop/5.5.1-swagger.png)

*Hình 5.5.1.2. Danh sách API của backend triển khai*

##### Ý nghĩa trong dự án

Ảnh service chứng minh tiến trình triển khai; Swagger chứng minh hợp đồng API mà FE tích hợp. Kết quả nghiệp vụ và việc lưu dữ liệu được minh chứng tại [5.7.1. Minh chứng chức năng Learner và Admin](#ws-5-7-1).

<a id="ws-5-5-2"></a>

#### 5.5.2. CloudFront, HTTPS và phạm vi WAF

##### Đường gọi API đã tích hợp

Trình duyệt gọi API bằng HTTPS qua CloudFront. Distribution **SignLy** chuyển tiếp tới EC2 bằng **HTTP, port 8080**. HTTPS phía trình duyệt và giao thức tới origin là hai đoạn kết nối khác nhau.

Mở **CloudFront → Distributions → distribution của API → Origins**. Chụp origin domain, protocol và port đang cấu hình.

![CloudFront origin của API](img/workshop/5.5.2-origin.png)

*Hình 5.5.2.1. CloudFront origin của API*

##### Cache behavior

Behavior API sử dụng **CachingDisabled** và origin request policy **AllViewer** theo cấu hình được ghi nhận. Ảnh cần thể hiện viewer protocol policy, allowed methods, cache policy và origin request policy thực tế.

![Behavior API không cache](img/workshop/5.5.2-behavior.png)

*Hình 5.5.2.2. Behavior API không cache*

##### WAF đang áp dụng

Web ACL được gắn vào CloudFront; các biện pháp bảo vệ được ghi nhận ở chế độ **Monitor/Count**. Mở **WAF → Web ACL/protection pack → Rules / Associated resources / Sampled requests** để chụp association và rule action.

![WAF association và chế độ Monitor](img/workshop/5.5.2-waf.png)

*Hình 5.5.2.3. WAF association và chế độ Monitor*

##### Phạm vi của minh chứng

WAF quan sát request đi qua distribution được gắn. Security group EC2 đã được ghi nhận mở **8080 từ 0.0.0.0/0**, nên đường gọi trực tiếp EC2 còn nằm ngoài phạm vi WAF. Báo cáo ghi rõ cấu hình này; ảnh Monitor không được chú thích thành kết quả chặn tấn công.

Các ảnh tại đây ghi nhận cấu hình đang dùng, không yêu cầu đổi origin request policy, bật rule Block hay đóng port để phục vụ chụp ảnh.

<a id="ws-5-5-3"></a>

#### 5.5.3. Frontend Amplify và tích hợp đăng nhập

##### Frontend đã triển khai

Amplify app **english-learn-game-FE** được quản lý ở **ap-southeast-2 (Sydney)**, kết nối GitHub branch **main** để tự build/deploy. Backend và RDS thuộc **us-east-1**.

Mở **Amplify → ứng dụng → main → Deployment history**. Chụp domain, commit/branch và deployment đã hoàn thành. Không cần redeploy để có ảnh mới.

![Amplify deployment từ GitHub main](img/workshop/5.5.3-amplify.png)

*Hình 5.5.3.1. Amplify deployment từ GitHub main*

##### Kết nối FE, BE và Cognito

Giao diện HTTPS gọi domain HTTPS của CloudFront cho API. Origin FE được đưa vào cấu hình CORS của backend. Google login quay về callback của FE rồi sử dụng API đổi code và sync.

Đối chiếu ba phần: domain của deployment Amplify, callback/sign-out trong Cognito và allowlist tương ứng của backend. Ảnh cấu hình backend chỉ thể hiện những giá trị không bí mật; không chụp toàn bộ file môi trường.

![Đối chiếu domain và callback đăng nhập](img/workshop/5.5.3-callbacks.png)

*Hình 5.5.3.2. Đối chiếu domain và callback đăng nhập*

##### Minh chứng trên sản phẩm

Mở ứng dụng đang triển khai và màn hình đăng nhập/callback đã hoàn thành. Dùng ảnh hoặc bản ghi kiểm thử Google login mà nhóm đã có để đối chiếu luồng. Các ảnh cấu hình không thay thế cho kết quả kiểm thử; nếu chưa có ảnh kết quả thì bổ sung từ lần sử dụng hoặc kiểm thử đã được nhóm thống nhất.

<a id="ws-5-6"></a>

### 5.6. Minh chứng vận hành, audit và sao lưu

Các công cụ vận hành của nhóm gồm Systems Manager, CloudWatch, SNS và CloudTrail; cấu hình backup thuộc RDS. Phần này tập hợp cấu hình cùng log, email và bản sao đã có.

#### Các phần minh chứng

- [5.6.1. Giám sát và email cảnh báo đã ghi nhận](#ws-5-6-1)
- [5.6.2. CloudTrail: Event history và Trail lưu S3](#ws-5-6-2)
- [5.6.3. Cấu hình sao lưu và bản sao hiện có](#ws-5-6-3)

Dùng lịch sử vận hành và hồ sơ đã lưu để mô tả sự kiện thực tế. Hai nhánh CloudTrail gồm Event history và Trail lưu S3; backup và kiểm chứng restore là hai loại bằng chứng khác nhau.

<a id="ws-5-6-1"></a>

#### 5.6.1. Giám sát và email cảnh báo đã ghi nhận

##### Giám sát đã triển khai

CloudWatch nhận CPU của EC2 và các chỉ số agent **mem_used_percent**, **disk_used_percent**. RDS có các metrics riêng. Ba alarm EC2 đã cấu hình:

| Alarm | Ngưỡng |
|---|---|
| AU-LAB-EC2-CPU-High | CPU > 80% |
| AU-LAB-EC2-RAM-High | RAM > 85% |
| AU-LAB-EC2-Disk-High | Disk > 80% |

Các alarm trỏ tới SNS topic **AU-LAB-EC2-Alerts**. Topic có subscription EMAIL đã xác nhận.

![SNS topic và email subscription](img/workshop/5.6.1-sns.png)

*Hình 5.6.1.1. SNS topic và email subscription*

##### Lịch sử cảnh báo

Mở **CloudWatch → Alarms** và **History** của alarm CPU/RAM. Nhóm đã ghi nhận cảnh báo CPU/RAM và hành động gửi SNS ngày **19/11/2026**; dùng đúng khoảng thời gian có lịch sử trong hồ sơ của nhóm. Ảnh ghi rõ timestamp, timezone và action thực tế.

![Alarm và lịch sử gửi SNS](img/workshop/5.6.1-alarms.png)

*Hình 5.6.1.2. Alarm và lịch sử gửi SNS*

##### Bằng chứng nhận email

Dùng thư cảnh báo mà thành viên đã nhận, chụp tên alarm, thời gian và trạng thái liên quan; che địa chỉ nhận và dữ liệu cá nhân.

![Email cảnh báo đã nhận](img/workshop/5.6.1-email.png)

*Hình 5.6.1.3. Email cảnh báo đã nhận*

##### Giá trị vận hành

Chuỗi **metric → alarm → SNS → email** giúp nhóm nhận biết tài nguyên vượt ngưỡng. Một email và alarm history khớp nhau chứng minh lần thông báo đó đã hoạt động. Các metric RDS được ghi nhận riêng; chưa có bằng chứng alarm RDS nên không ghi đã có cảnh báo database.

Phần này dùng dữ liệu lịch sử đã có. Không cần stress CPU/RAM, thay trạng thái alarm hoặc gửi thử SNS chỉ để lấy ảnh.

<a id="ws-5-6-2"></a>

#### 5.6.2. CloudTrail: Event history và Trail lưu S3

##### Hai phần đã sử dụng

Nhóm sử dụng CloudTrail theo hai nhánh:

1. **Event history** để tra cứu các management event trong **90 ngày gần nhất**, theo Region đang xem.
2. **Trail alphabetuniverse-audit-trail** để chuyển log tới bucket S3 **aws-cloudtrail-logs-…** và lưu theo cấu hình của bucket.

Hai nhánh cùng thuộc CloudTrail. Event history không phải một bucket và không thay thế cấu hình lưu log của Trail.

##### Minh chứng Event history

Mở **CloudTrail → Event history**, chọn Region và khoảng thời gian có hoạt động quản trị đã diễn ra. Chụp bộ lọc, event time, event name, identity và resource liên quan; che thông tin định danh cần thiết.

![Tra cứu management events trên CloudTrail](img/workshop/5.6.2-event-history.png)

*Hình 5.6.2.1. Tra cứu management events trên CloudTrail*

##### Minh chứng Trail và file log

Mở Trail hiện có, xem trạng thái logging, phạm vi multi-Region, management events và data event selectors. Trail của dự án có management events và S3 data events cho hai prefix media. Sau đó mở bucket đích để chụp object log đã được giao.

![Trail và log đã giao vào S3](img/workshop/5.6.2-trail-s3.png)

*Hình 5.6.2.2. Trail và log đã giao vào S3*

##### Ý nghĩa và cách vẽ

Sơ đồ thể hiện **CloudTrail → Event history** là nhánh tra cứu và **CloudTrail → S3 log bucket** là nhánh lưu trữ. Trail hiện được ghi nhận không gửi log sang CloudWatch Logs. Thời gian lưu trên S3 phụ thuộc chính sách của bucket; không gán mặc định 90 ngày cho nhánh này.

CloudTrail ghi thao tác AWS. Lịch sử Admin đổi cấu hình game là dữ liệu **game_config_audits** trong RDS, được minh chứng ở phần chức năng ứng dụng.

<a id="ws-5-6-3"></a>

#### 5.6.3. Cấu hình sao lưu và bản sao hiện có

##### Cấu hình RDS đã ghi nhận

RDS PostgreSQL của dự án có automated backup retention **1 ngày**, mã hóa storage và **Deletion protection** bật. Đây là cấu hình vận hành của database hiện tại.

Mở **RDS → database → Maintenance & backups / Configuration** để chụp retention, backup window và deletion protection theo Console thực tế.

![Cấu hình backup RDS hiện tại](img/workshop/5.6.3-backup-settings.png)

*Hình 5.6.3.1. Cấu hình backup RDS hiện tại*

##### Các bản sao có sẵn

Mở phần **Automated backups** và **Snapshots** liên quan database để ghi nhận các bản sao thực tế đang có. Nếu không có manual snapshot thì chụp trạng thái hiện tại, không cần tạo thêm. Với EBS, chỉ ghi nhận snapshot khi thực sự có bản sao tương ứng.

![Danh sách backup đang có](img/workshop/5.6.3-available-backups.png)

*Hình 5.6.3.2. Danh sách backup đang có*

##### Minh chứng chứng tỏ điều gì?

Cấu hình retention chứng minh chính sách đã bật; danh sách backup chứng minh bản sao đang được ghi nhận tại thời điểm chụp. Hai loại ảnh này chưa chứng minh một lần restore đã thành công.

Nếu nhóm đã có biên bản hoặc ảnh restore từ trước, có thể bổ sung vào hồ sơ với thời điểm và kết quả thật. Phần Workshop không yêu cầu tạo database restore, snapshot mới hoặc xóa tài nguyên để hoàn tất báo cáo.

##### Vai trò trong dự án

Backup hỗ trợ khả năng phục hồi dữ liệu; deletion protection giảm nguy cơ xóa nhầm instance. Kết luận về RPO/RTO hoặc khả năng phục hồi chỉ được ghi khi nhóm có phép đo và bằng chứng tương ứng.

<a id="ws-5-7"></a>

### 5.7. Chức năng hoàn thành và hồ sơ kiểm thử

Phần này nối màn hình sản phẩm với dữ liệu đã lưu và hồ sơ kiểm thử của nhóm. Các ví dụ sử dụng phiên chơi, audit và response thực tế đang có.

#### Các phần minh chứng

- [5.7.1. Minh chứng chức năng Learner và Admin](#ws-5-7-1)
- [5.7.2. Bằng chứng kiểm thử lỗi và phân quyền](#ws-5-7-2)

Mỗi kết quả cần đủ điều kiện đầu vào, thời điểm và phiên bản để đọc hiểu. Ảnh đang thiếu được ghi nhận để bổ sung; không lấy tiêu chí mong đợi làm kết quả kiểm thử thực tế.

<a id="ws-5-7-1"></a>

#### 5.7.1. Minh chứng chức năng Learner và Admin

##### Màn hình học đã hoàn thành

Mở ứng dụng đã deploy bằng tài khoản minh họa của nhóm và đi tới một topic có dữ liệu. Chụp từ vựng, ảnh, nghĩa, icon âm thanh và trạng thái tiến độ đang hiển thị. Dùng nội dung và dữ liệu sẵn có của sản phẩm.

![Màn hình học của sản phẩm](img/workshop/5.7.1-learning.png)

*Hình 5.7.1.1. Màn hình học của sản phẩm*

##### Trò chơi và lịch sử phiên

Sản phẩm có các chế độ CHECKPOINT, FREE_PLAY và REVIEW. Dùng màn hình phiên/lịch sử đã lưu để minh chứng câu hỏi sắp xếp chữ, kết quả, lượt trả lời và điểm của phiên theo nghiệp vụ tương ứng. Chụp mã phiên và thông tin đủ đối chiếu, che dữ liệu cá nhân.

![Phiên chơi và kết quả đã lưu](img/workshop/5.7.1-game-history.png)

*Hình 5.7.1.2. Phiên chơi và kết quả đã lưu*

##### Đối chiếu dữ liệu RDS

Với một phiên đã có, mở bản ghi **game_sessions** và các **session_attempts** liên quan bằng view hoặc SELECT chỉ đọc. Đối chiếu cùng sessionId trên giao diện. Nếu chứng minh điểm tuần hoặc tiến độ, dùng thêm bản ghi tương ứng của **weekly_scores** và **user_progress**.

![Dữ liệu RDS khớp với phiên trên giao diện](img/workshop/5.7.1-rds-data.png)

*Hình 5.7.1.3. Dữ liệu RDS khớp với phiên trên giao diện*

Ảnh phải dùng một ví dụ thực tế thống nhất; không cần tạo thêm phiên, gửi lại đáp án hoặc cộng điểm để có dữ liệu chụp.

##### Chức năng Admin và audit

Mở trang quản lý cấu hình và lịch sử audit. Dùng một thay đổi Admin đã thực hiện để chụp config key, giá trị trước/sau, actor và thời gian; đối chiếu với bản ghi **game_config_audits**. Che identity khi chia sẻ.

![Lịch sử thay đổi cấu hình của Admin](img/workshop/5.7.1-admin-audit.png)

*Hình 5.7.1.4. Lịch sử thay đổi cấu hình của Admin*

##### Cách ghi kết quả

Với mỗi ảnh, nêu tài khoản minh họa theo role, topic/session hoặc audit dùng đối chiếu và kết quả hiển thị. Chỉ đánh dấu đã có minh chứng khi ảnh/bản ghi thực tế đã được bổ sung.

<a id="ws-5-7-2"></a>

#### 5.7.2. Bằng chứng kiểm thử lỗi và phân quyền

##### Hồ sơ kiểm thử của sản phẩm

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

##### JWT và thông báo lỗi

Dùng một kết quả 401 đã ghi nhận, thể hiện endpoint và response có thông báo phù hợp. Che token, cookie và thông tin nhận dạng.

![Kết quả 401 trong hồ sơ kiểm thử](img/workshop/5.7.2-unauthorised.png)

*Hình 5.7.2.1. Kết quả 401 trong hồ sơ kiểm thử*

##### Phân quyền và trạng thái

Dùng kết quả 403 đã ghi nhận cho Learner truy cập Admin hoặc tài khoản BLOCKED gọi API nghiệp vụ. Chú thích rõ đang kiểm tra điều kiện nào. Kết quả BLOCKED ở DB và Cognito disable cần được ghi tách biệt theo hồ sơ thật của nhóm.

![Kết quả 403 trong hồ sơ kiểm thử](img/workshop/5.7.2-forbidden.png)

*Hình 5.7.2.2. Kết quả 403 trong hồ sơ kiểm thử*

##### Xử lý phần còn thiếu ảnh

Ưu tiên hồ sơ đã có; nếu thiếu, ghi rõ chưa bổ sung ảnh. Việc kiểm thử lại được nhóm lên kế hoạch riêng, không khóa tài khoản đang dùng hoặc thay role/status chỉ để làm báo cáo. Kết quả test cần gắn với phiên bản đang nộp; ảnh phiên bản cũ phải có chú thích.

<a id="ws-5-8"></a>

### 5.8. Clean up tài nguyên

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

![Hình 5.8.1. AWS Amplify: vị trí xóa — chưa thực thi](img/workshop/5.8-cleanup-amplify.png)

*Hình 5.8.1. AWS Amplify: vị trí xóa — chưa thực thi*

##### 2. Amazon CloudFront

**Tài nguyên:** Distribution API SignLy. **Region:** Global.

**Đường mở trang/menu:** CloudFront → Distributions → chọn distribution.

**Điểm dừng:** Chọn đúng distribution để chụp tên/ID, trạng thái và nút Delete. Nếu Delete bị mờ, giữ nguyên. Không nhấn Disable để mở khóa Delete.

Đối chiếu vị trí chức năng trong [Amazon CloudFront — AWS](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/HowToDeleteDistribution.html).

![Hình 5.8.2. Amazon CloudFront: vị trí xóa — chưa thực thi](img/workshop/5.8-cleanup-cloudfront.png)

*Hình 5.8.2. Amazon CloudFront: vị trí xóa — chưa thực thi*

##### 3. AWS WAF

**Tài nguyên:** Web ACL gắn CloudFront. **Region:** Global (CloudFront).

**Đường mở trang/menu:** WAF → Resources & protection packs (web ACLs) / Web ACLs → chọn Web ACL.

**Điểm dừng:** Chụp Web ACL, association và vị trí Delete/thùng rác nếu Console hiển thị. Không bấm biểu tượng và không Disassociate tài nguyên để chuẩn bị xóa.

Đối chiếu vị trí chức năng trong [AWS WAF — AWS](https://docs.aws.amazon.com/waf/latest/developerguide/web-acl-deleting.html).

![Hình 5.8.3. AWS WAF: vị trí xóa — chưa thực thi](img/workshop/5.8-cleanup-waf.png)

*Hình 5.8.3. AWS WAF: vị trí xóa — chưa thực thi*

##### 4. Amazon EC2

**Tài nguyên:** alphabet-lab-backend-ec2. **Region:** us-east-1.

**Đường mở trang/menu:** EC2 → Instances → chọn instance → mở menu Instance state.

**Điểm dừng:** Chỉ mở menu Instance state, chụp tên/ID, state và dòng Terminate (delete) instance. Không chọn dòng đó; không Stop hoặc Reboot instance.

Đối chiếu vị trí chức năng trong [Amazon EC2 — AWS](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/terminating-instances.html).

![Hình 5.8.4. Amazon EC2: vị trí xóa — chưa thực thi](img/workshop/5.8-cleanup-ec2.png)

*Hình 5.8.4. Amazon EC2: vị trí xóa — chưa thực thi*

##### 5. Amazon EBS

**Tài nguyên:** Root volume của EC2. **Region:** us-east-1.

**Đường mở trang/menu:** EC2 → Volumes → chọn volume → mở menu Actions.

**Điểm dừng:** Đối chiếu volume ID với EC2 rồi chụp state/attachment và dòng Delete volume. Volume đang gắn có thể làm nút bị mờ; không Detach để chụp.

Đối chiếu vị trí chức năng trong [Amazon EBS — AWS](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-deleting-volume.html).

![Hình 5.8.5. Amazon EBS: vị trí xóa — chưa thực thi](img/workshop/5.8-cleanup-ebs.png)

*Hình 5.8.5. Amazon EBS: vị trí xóa — chưa thực thi*

##### 6. Amazon RDS

**Tài nguyên:** alphabet-lab-postgres. **Region:** us-east-1.

**Đường mở trang/menu:** RDS → Databases → chọn DB → mở menu Actions.

**Điểm dừng:** Chụp DB identifier/status và vị trí Delete. Giữ nguyên Deletion protection. Không vào Modify để tắt bảo vệ, không tạo snapshot và không nhập xác nhận xóa.

Đối chiếu vị trí chức năng trong [Amazon RDS — AWS](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_DeleteInstance.html).

![Hình 5.8.6. Amazon RDS: vị trí xóa — chưa thực thi](img/workshop/5.8-cleanup-rds.png)

*Hình 5.8.6. Amazon RDS: vị trí xóa — chưa thực thi*

##### 7. Amazon S3 — media

**Tài nguyên:** wordmotion-topic-images. **Region:** Region của bucket.

**Đường mở trang/menu:** S3 → Buckets → chọn bucket media.

**Điểm dừng:** Chụp bucket name và nút Delete trên trang danh sách. Không bấm Delete, không Empty bucket và không xóa object/version bên trong.

Đối chiếu vị trí chức năng trong [Amazon S3 — media — AWS](https://docs.aws.amazon.com/AmazonS3/latest/userguide/delete-bucket.html).

![Hình 5.8.7. Amazon S3 — media: vị trí xóa — chưa thực thi](img/workshop/5.8-cleanup-s3-media.png)

*Hình 5.8.7. Amazon S3 — media: vị trí xóa — chưa thực thi*

##### 8. Amazon S3 — CloudTrail logs

**Tài nguyên:** aws-cloudtrail-logs-… (đúng bucket của Trail). **Region:** Region của bucket.

**Đường mở trang/menu:** S3 → Buckets → chọn bucket log.

**Điểm dừng:** Đối chiếu tên bucket với Trail trước khi chụp nút Delete. Giữ toàn bộ log; không Empty, không thay lifecycle và không xóa bucket.

Đối chiếu vị trí chức năng trong [Amazon S3 — CloudTrail logs — AWS](https://docs.aws.amazon.com/AmazonS3/latest/userguide/delete-bucket.html).

![Hình 5.8.8. Amazon S3 — CloudTrail logs: vị trí xóa — chưa thực thi](img/workshop/5.8-cleanup-s3-logs.png)

*Hình 5.8.8. Amazon S3 — CloudTrail logs: vị trí xóa — chưa thực thi*

##### 9. Amazon Cognito

**Tài nguyên:** User Pool của Alphabet Universe. **Region:** us-east-1.

**Đường mở trang/menu:** Cognito → User pools → pool của dự án → Settings / User pool security.

**Điểm dừng:** Chụp nhận diện User Pool, vị trí Delete user pool nếu có và trạng thái bảo vệ hiện tại. Không bấm Delete, không tắt Deletion protection, không xóa user hoặc App Client.

Đối chiếu vị trí chức năng trong [Amazon Cognito — AWS](https://docs.aws.amazon.com/cognito/latest/developerguide/user-pool-settings-deletion-protection.html).

![Hình 5.8.9. Amazon Cognito: vị trí xóa — chưa thực thi](img/workshop/5.8-cleanup-cognito.png)

*Hình 5.8.9. Amazon Cognito: vị trí xóa — chưa thực thi*

##### 10. Amazon CloudWatch

**Tài nguyên:** AU-LAB-EC2-CPU-High / RAM-High / Disk-High. **Region:** us-east-1.

**Đường mở trang/menu:** CloudWatch → Alarms → All alarms → chọn alarm → mở menu Actions.

**Điểm dừng:** Chụp tên alarm, state và dòng Delete. Không chọn Delete, không Disable actions, không đổi ngưỡng hoặc ép trạng thái alarm.

Đối chiếu vị trí chức năng trong [Amazon CloudWatch — AWS](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Edit-CloudWatch-Alarm.html).

![Hình 5.8.10. Amazon CloudWatch: vị trí xóa — chưa thực thi](img/workshop/5.8-cleanup-cloudwatch.png)

*Hình 5.8.10. Amazon CloudWatch: vị trí xóa — chưa thực thi*

##### 11. Amazon SNS

**Tài nguyên:** AU-LAB-EC2-Alerts. **Region:** us-east-1.

**Đường mở trang/menu:** SNS → Topics → chọn topic.

**Điểm dừng:** Chụp topic name/ARN và nút Delete. Không nhấn Delete topic/subscription và không Publish tin nhắn để lấy ảnh.

Đối chiếu vị trí chức năng trong [Amazon SNS — AWS](https://docs.aws.amazon.com/sns/latest/dg/sns-delete-subscription-topic.html).

![Hình 5.8.11. Amazon SNS: vị trí xóa — chưa thực thi](img/workshop/5.8-cleanup-sns.png)

*Hình 5.8.11. Amazon SNS: vị trí xóa — chưa thực thi*

##### 12. AWS CloudTrail

**Tài nguyên:** alphabetuniverse-audit-trail. **Region:** Home Region của Trail.

**Đường mở trang/menu:** CloudTrail → Trails → mở Trail.

**Điểm dừng:** Chụp tên Trail, trạng thái logging và vị trí nút Delete. Không bấm Delete, không Stop logging, không sửa event selectors.

Đối chiếu vị trí chức năng trong [AWS CloudTrail — AWS](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-delete-trails-console.html).

![Hình 5.8.12. AWS CloudTrail: vị trí xóa — chưa thực thi](img/workshop/5.8-cleanup-cloudtrail.png)

*Hình 5.8.12. AWS CloudTrail: vị trí xóa — chưa thực thi*

##### 13. AWS IAM

**Tài nguyên:** AlphabetUniverseEc2BackendRole. **Region:** Global.

**Đường mở trang/menu:** IAM → Roles → tìm và chọn role.

**Điểm dừng:** Chụp role name và nút Delete trong danh sách Roles. Không bấm Delete, không gỡ policy/instance profile và không revoke session.

Đối chiếu vị trí chức năng trong [AWS IAM — AWS](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_manage_delete.html).

![Hình 5.8.13. AWS IAM: vị trí xóa — chưa thực thi](img/workshop/5.8-cleanup-iam.png)

*Hình 5.8.13. AWS IAM: vị trí xóa — chưa thực thi*

##### 14. S3 Gateway Endpoint

**Tài nguyên:** alphabet-lab-s3-gateway (`vpce-01b53ae0f9f90ca02`), VPC alphabet-lab-vpc. **Region:** us-east-1.

**Đường mở trang/menu:** VPC → Endpoints → chọn endpoint → mở menu Actions.

**Điểm dừng:** Chụp tên/ID endpoint và vị trí mục **Delete VPC endpoints** trong menu. Chỉ mở menu; không chọn mục xóa, không mở hộp xác nhận và không gỡ liên kết route table. Thứ tự mục là thứ tự chụp ảnh.

![Hình 5.8.14. S3 Gateway Endpoint: vị trí xóa — chưa thực thi](img/workshop/5.8-cleanup-vpc-endpoint.png)

*Hình 5.8.14. S3 Gateway Endpoint: vị trí xóa — chưa thực thi*

##### 15. Amazon VPC

**Tài nguyên:** alphabet-lab-vpc. **Region:** us-east-1.

**Đường mở trang/menu:** VPC → Your VPCs → chọn VPC → mở menu Actions.

**Điểm dừng:** Chụp VPC name/ID, CIDR và dòng Delete VPC. Không chọn Delete VPC; không xóa subnet, SG, route table, ENI hoặc tháo Internet Gateway.

Đối chiếu vị trí chức năng trong [Amazon VPC — AWS](https://docs.aws.amazon.com/vpc/latest/userguide/delete-vpc.html).

![Hình 5.8.15. Amazon VPC: vị trí xóa — chưa thực thi](img/workshop/5.8-cleanup-vpc.png)

*Hình 5.8.15. Amazon VPC: vị trí xóa — chưa thực thi*

