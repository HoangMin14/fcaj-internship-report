# Hướng dẫn chụp 9 ảnh Workshop còn thiếu — Alphabet Universe

Tài liệu dành cho các thành viên bổ sung minh chứng cho dự án đã hoàn thành. Mỗi mục hướng dẫn mở đúng màn hình, lấy đúng dữ liệu và lưu đúng tên để ảnh xuất hiện trong Workshop tiếng Việt và tiếng Anh.

Ưu tiên ảnh, dữ liệu và kết quả kiểm thử đã có của phiên bản đang nộp. Hai mục cuối có hướng dẫn gửi GET để kiểm tra lại nếu nhóm cần bổ sung bằng chứng. Các bước này không yêu cầu tạo lại hạ tầng, chỉnh cấu hình game, khóa tài khoản hay xóa tài nguyên.

## 1. Danh sách ảnh và người cần phối hợp

| STT | Tên file chính xác | Nội dung | Người phù hợp để chụp |
|---|---|---|---|
| 1 | `5.4.1-schema.png` | Danh sách bảng/schema ứng dụng trên RDS | Thành viên BE hoặc người có quyền kết nối database |
| 2 | `5.4.2-polly.png` | Cấu hình Polly trong code và icon phát âm trong sản phẩm | BE phối hợp với FE |
| 3 | `5.5.3-callbacks.png` | Domain Amplify, callback/sign-out Cognito và allowlist BE | Người quản trị AWS phối hợp FE/BE |
| 4 | `5.6.1-email.png` | Email cảnh báo CloudWatch qua SNS đã nhận | Chủ hộp thư đăng ký SNS |
| 5 | `5.6.2-trail-s3.png` | Trail đang ghi log và file log đã giao vào S3 | Người có quyền đọc CloudTrail và bucket log |
| 6 | `5.7.1-rds-data.png` | Một phiên chơi và lượt trả lời đã lưu trên RDS | BE phối hợp người giữ tài khoản Learner của phiên |
| 7 | `5.7.1-admin-audit.png` | Audit cấu hình: trước/sau, người sửa, thời gian | Người giữ tài khoản Admin phối hợp BE |
| 8 | `5.7.2-unauthorised.png` | API bảo vệ trả 401 khi không gửi JWT | BE hoặc người phụ trách kiểm thử API |
| 9 | `5.7.2-forbidden.png` | Learner gọi API Admin bị từ chối bằng 403 | BE hoặc người phụ trách kiểm thử API |

**Một người chỉ có quyền xem AWS Console sẽ chưa lấy được toàn bộ 9 ảnh.** Chẳng hạn, email nằm trong hộp thư cá nhân; audit nghiệp vụ nằm trong ứng dụng/database; schema phải xem qua SQL client.

## 2. Chuẩn bị trước khi chụp

### 2.1. Thư mục lưu ảnh

Lưu toàn bộ 9 file tại thư mục của website báo cáo:

```text
D:\AWS\report\static\img\workshop\
```

Nếu member làm trên máy khác, dùng thư mục tương đương `<thu-muc-report>/static/img/workshop/`. Tên file phải giống bảng trên, kể cả dấu chấm, dấu gạch nối và phần mở rộng `.png`. Riêng ảnh 401 dùng `unauthorised`, không đổi thành `unauthorized`.

Trong gói `D:\AWS\AWS.zip` đã đối chiếu, có 39 ảnh Workshop và còn thiếu đúng 9 ảnh trên. Đường dẫn ảnh bên trong ZIP là `AWS/report/static/img/workshop/`. Tại thời điểm kiểm tra, thư mục Workshop của bản report trên máy này chỉ có `.gitkeep`; các ảnh trong ZIP cần được chép về đúng thư mục nếu chưa đưa vào source báo cáo.

Chỉ chép các file PNG từ thư mục tương ứng trong ZIP. Không tạo thêm đường dẫn lồng như `static/img/workshop/AWS/report/static/img/workshop/`. Khi đã tập hợp đủ, bộ ảnh Workshop dự kiến có 48 tên ảnh được các trang sử dụng.

### 2.2. Thông tin dự án dùng để tìm tài nguyên

| Thành phần | Giá trị để đối chiếu |
|---|---|
| Frontend | TypeScript và CSS, hosting trên AWS Amplify |
| Domain FE | `https://main.d3ffvw6ykpsyix.amplifyapp.com` |
| API qua CloudFront | `https://dbnmkfeh4hw8u.cloudfront.net` |
| Region Amplify | `ap-southeast-2` — Sydney |
| Region backend và các dịch vụ chính | `us-east-1` — N. Virginia |
| EC2 backend | `alphabet-lab-backend-ec2` |
| RDS PostgreSQL | `alphabet-lab-postgres` |
| Cognito User Pool | `us-east-1_i2fjAyM0t` |
| Cognito App client ID | `2ggkvcbqmfdbni8n7fe1g83sqm` |
| S3 media | `wordmotion-topic-images` |
| SNS topic | `AU-LAB-EC2-Alerts` |
| CloudTrail Trail | `alphabetuniverse-audit-trail` |

Các tên trên dùng để tìm đúng dự án. Nếu môi trường hiện tại đã đổi tên/domain, người quản trị xác nhận giá trị thực tế trước khi chụp; không đổi cấu hình chỉ để khớp bảng.

### 2.3. Cách chụp và ghép ảnh

1. Mở đúng màn hình, chờ dữ liệu tải xong và điều chỉnh vùng hiển thị để đọc được tên tài nguyên, tiêu đề hoặc kết quả.
2. Trên Windows, nhấn `Win + Shift + S`, chọn vùng cần chụp rồi mở Snipping Tool để lưu PNG.
3. Nếu một ảnh cần hai hoặc ba màn hình, chụp từng phần rồi ghép bằng Paint hoặc công cụ sẵn có. Có thể đặt tên tạm `phan-a.png`, `phan-b.png`; file ghép cuối cùng dùng đúng tên trong danh sách.
4. Đặt các phần cạnh nhau hoặc trên/dưới, giữ chữ đủ lớn. Nhãn như “Cấu hình BE”, “Cognito”, “Kết quả RDS” giúp người đọc hiểu ảnh ghép.
5. Giữ nguyên kết quả và nội dung dữ liệu khi ghép. Có thể cắt vùng thừa, che thông tin cá nhân hoặc bí mật.

Không đưa mật khẩu DB, Access Token, Refresh Token, cookie, AWS secret key hoặc toàn bộ file `.env` vào ảnh. Tài liệu chỉ yêu cầu chụp các phần cấu hình không bí mật và kết quả cần chứng minh.

## 3. Chuẩn bị quyền đọc RDS — dùng chung cho ảnh 1, 6 và 7

RDS hiện được thiết kế private. AWS Console cho xem cấu hình RDS nhưng không tự hiển thị bảng ứng dụng như DBeaver/pgAdmin. Laptop ngoài VPC cần đường kết nối riêng đã được thiết lập; không bật Publicly accessible hoặc mở cổng 5432 ra Internet để chụp ảnh. [AWS: Public và private access của RDS](https://docs.aws.amazon.com/AmazonRDS/latest/gettingstartedguide/security-public-private.html).

Chọn **một** trong hai cách dưới đây, theo quyền truy cập nhóm đang có.

### 3.1. Cách A — đã kết nối bằng DBeaver hoặc pgAdmin

1. Mở kết nối database mà BE đang dùng trên RDS.
2. Kiểm tra Host trong cấu hình kết nối, đối chiếu với Endpoint tại RDS → Databases → `alphabet-lab-postgres` → Connectivity & security.
3. Xác nhận database đang chọn là database ứng dụng. Tên DB instance `alphabet-lab-postgres` và tên database PostgreSQL không nhất thiết giống nhau.
4. Mở SQL Editor hoặc Query Tool. Chỉ chạy các câu SELECT trong tài liệu này.
5. Nếu kết nối còn trỏ tới `supabase.com`, dừng đối chiếu: đó là nguồn cũ, chưa phải bằng chứng dữ liệu trên RDS.

### 3.2. Cách B — đang vào được EC2 qua Systems Manager

**Bước 1 — Mở terminal EC2 hiện có.** Vào EC2 tại N. Virginia → Instances → chọn `alphabet-lab-backend-ec2` → Connect → Session Manager → Connect. Nếu instance chưa xuất hiện hoặc không có quyền Start session, nhờ người quản trị đang được cấp quyền thực hiện phần chụp database. [AWS: Bắt đầu phiên Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-working-with-sessions-start.html).

**Bước 2 — Kiểm tra có SQL client chưa.** Chạy tại terminal Linux:

```bash
psql --version
```

Nếu trả phiên bản, tiếp tục. Nếu báo `command not found`, nhờ người phụ trách EC2 cài PostgreSQL client phù hợp. Trên Amazon Linux 2023, có thể kiểm tra gói sẵn có bằng `dnf list --available 'postgresql*'`; nếu có gói client `postgresql17`, lệnh cài là `sudo dnf install postgresql17`. Chỉ cần client, không cần dựng PostgreSQL server trên EC2. Đây là bước bổ sung phần mềm khi máy thiếu client, không phải bước bắt buộc chạy lại trên mọi máy. [AWS: Cài psql và tìm thông tin kết nối RDS](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ConnectToPostgreSQLInstance.html).

**Bước 3 — Lấy đúng thông tin kết nối.** Người phụ trách BE cung cấp Endpoint, port, tên database và username hiện tại. Lấy Endpoint/port từ Connectivity & security. Tên database cần khớp cấu hình ứng dụng; nếu ô DB name trên Console là dấu gạch ngang, hỏi BE thay vì đoán tên.

**Bước 4 — Kết nối bằng tài khoản DB đã được cấp quyền đọc.** Thay ba giá trị mẫu bằng thông tin thực tế rồi chạy:

```bash
psql "host=<RDS_ENDPOINT> port=5432 dbname=<TEN_DATABASE_UNG_DUNG> user=<DB_USERNAME> sslmode=require" -W
```

`-W` yêu cầu nhập mật khẩu ở dấu nhắc. Không điền mật khẩu vào câu lệnh hay ảnh. Khi đã kết nối, dấu nhắc chuyển sang dạng `ten_database=>` hoặc `ten_database=#`; đây mới là nơi nhập SQL. [AWS: Kết nối RDS PostgreSQL bằng psql](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ConnectToPostgreSQLInstance.psql.html).

**Bước 5 — Xem kết nối và làm gọn kết quả.** Các lệnh sau nhập bên trong psql, mỗi lệnh một dòng:

```text
\conninfo
\pset pager off
\dt public.*
```

`\conninfo` hiển thị kết nối đang dùng; `\dt` liệt kê bảng; `\pset pager off` giúp kết quả không bị giữ trong màn hình phân trang. Nhập `\q` khi đã chụp xong để thoát psql. Các lệnh có dấu `\` là lệnh riêng của psql; DBeaver/pgAdmin chỉ cần chạy các khối SQL SELECT. [PostgreSQL 17: psql](https://www.postgresql.org/docs/17/app-psql.html).

### 3.3. Nếu chưa kết nối được

| Biểu hiện | Cần kiểm tra |
|---|---|
| Timeout đến RDS | Endpoint/port đúng chưa; EC2 có đường mạng tới RDS và được SG RDS cho phép TCP 5432 không. Nhờ người phụ trách mạng kiểm tra cấu hình đang dùng. |
| `password authentication failed` | Username/mật khẩu DB; quyền AWS Console không thay thế thông tin đăng nhập PostgreSQL. |
| `database ... does not exist` | Đang dùng nhầm tên DB instance làm tên database hoặc chọn nhầm database. |
| Có kết nối nhưng thiếu bảng | Đúng database/schema chưa; user có quyền xem schema và SELECT bảng không. |
| Không vào được Session Manager | Đúng Region/instance chưa; nhờ người có quyền SSM đang có trong nhóm chụp. |

## 4. Ảnh 1 — Schema ứng dụng trên RDS

**Tên file:** `5.4.1-schema.png`

**Mục tiêu:** thấy các bảng của Alphabet Universe trong database RDS thực tế. Ảnh danh sách bảng đủ rõ đã phù hợp; không bắt buộc dựng lại ERD.

### Thao tác từng bước

1. Kết nối RDS theo mục 3.
2. Trong DBeaver, mở database → Schemas → public → Tables. Với pgAdmin, mở Databases → database ứng dụng → Schemas → public → Tables. Tên nhánh có thể khác nhẹ theo phiên bản.
3. Mở SQL Editor/Query Tool và chạy:

```sql
SELECT table_schema, table_name
FROM information_schema.tables
WHERE table_schema = 'public'
  AND table_type = 'BASE TABLE'
ORDER BY table_name;
```

4. Tìm các bảng liên quan như `users`, `topics`, `vocabularies`, `game_configs`, `game_sessions`, `session_attempts`, `game_config_audits`, `user_progress`, `weekly_scores`. Danh sách thực tế mới là kết quả để nộp.
5. Chụp cây thư mục bảng và bảng kết quả SELECT. Giữ phần nhận diện kết nối RDS; có thể ghép thêm vùng Endpoint trên RDS Console nếu ảnh SQL chưa thể hiện nơi kết nối.
6. Lưu đúng tên file tại `static/img/workshop/`.

**Ảnh đạt:** đọc được schema `public`, nhiều bảng nghiệp vụ và nhận diện kết nối RDS. Chỉ chụp trang RDS trạng thái Available chưa chứng minh schema ứng dụng.

**Nếu thiếu bảng:** kiểm tra đúng database và quyền đọc trước. Không chạy migration hoặc tạo bảng để làm đầy ảnh. Nếu chỉ truy cập được Supabase, ghi nhận chưa lấy được minh chứng RDS và chuyển phần này cho người đã thực hiện migration.

## 5. Ảnh 2 — Polly và chức năng phát âm

**Tên file:** `5.4.2-polly.png`

**Mục tiêu:** chứng minh cấu hình tổng hợp âm thanh trong backend và nơi người học sử dụng âm thanh trong sản phẩm.

### Phần A — Chụp cấu hình BE

1. Mở source của bản bàn giao trong VS Code hoặc IntelliJ.
2. Mở file:

```text
D:\AWS\PJ_AWS_1\aws-workshop-main\backend\src\main\java\com\aws\alphabetuniverse\vocabulary\service\impl\PollyAudioServiceImpl.java
```

3. Tìm method `generateAudio` và đoạn xây dựng `SynthesizeSpeechRequest`.
4. Chụp đoạn code thể hiện các dòng sau, kèm tên file:

```java
.text(word.trim())
.voiceId(VoiceId.JOANNA)
.engine(Engine.STANDARD)
.outputFormat(OutputFormat.MP3)
```

Source hiện tại dùng **Joanna / Standard / MP3**. Không chọn Neural trên Polly Console rồi chụp thay cho cấu hình BE. Cấu hình dự toán chi phí và cấu hình engine của code là hai thông tin cần phân biệt.

### Phần B — Chụp nơi dùng trong ứng dụng

1. Mở frontend đã deploy, đăng nhập bằng tài khoản minh họa của nhóm.
2. Mở màn hình học của topic đã có audio.
3. Chọn một từ đã có icon âm thanh, chụp rõ từ vựng và icon.
4. Bấm icon một lần để kiểm tra file hiện có phát được. Nếu cần kiểm tra kỹ hơn, mở Developer Tools → Network → Media hoặc lọc `mp3`, rồi bấm lại.
5. Đối chiếu từ đang hiển thị với âm thanh thực sự nghe được. HTTP 200 chỉ chứng minh tải thành công, chưa tự chứng minh phát âm đúng từ.
6. Ghép phần A và B thành một PNG, ghi nhãn “Cấu hình Polly trong BE” và “Icon phát âm trên màn hình học”.

Nếu chụp thêm Network, che phần query của URL ký sẵn và các header xác thực. Việc phát lại MP3 đã lưu không cần tạo lại audio bằng Polly.

**Ảnh đạt:** cấu hình code đọc được và icon gắn với một từ cụ thể. Ảnh tĩnh thể hiện vị trí chức năng; kết quả nghe đúng từ do người chụp kiểm tra.

**Nếu icon chưa có hoặc không nghe:** chuyển cho BE/FE kiểm tra field audio và file media đã lưu. Với dữ liệu ứng dụng, kiểm tra prefix `vocabulary-audio/` trong bucket `wordmotion-topic-images`; không lấy một MP3 thử nghiệm không liên quan để khẳng định audio của từ đang chụp.

## 6. Ảnh 3 — Domain và callback đăng nhập Google

**Tên file:** `5.5.3-callbacks.png`

**Mục tiêu:** đối chiếu ba nơi đang cấu hình cùng domain FE: Amplify, Cognito và backend.

### Phần A — Amplify

1. AWS Console → chọn Region Sydney (`ap-southeast-2`).
2. Mở AWS Amplify → ứng dụng frontend → nhánh `main`.
3. Tìm domain đang phục vụ frontend và trạng thái deploy.
4. Chụp vùng có domain `https://main.d3ffvw6ykpsyix.amplifyapp.com`. Nếu domain đã thay đổi, ghi nhận domain hiện tại để đối chiếu cả ba phần.

### Phần B — Cognito

1. Chuyển Region N. Virginia (`us-east-1`).
2. Mở Amazon Cognito → User pools → pool `us-east-1_i2fjAyM0t`.
3. Mở App clients → chọn client có ID `2ggkvcbqmfdbni8n7fe1g83sqm`.
4. Tìm cấu hình Managed login/Hosted UI hoặc Login pages, tùy giao diện Console. Xem danh sách Allowed callback URLs và Allowed sign-out URLs.
5. Chụp các giá trị production sau nếu chúng đang hiện diện:

| Loại | Giá trị đang dùng để đối chiếu |
|---|---|
| Callback | `https://main.d3ffvw6ykpsyix.amplifyapp.com/callback` |
| Sign-out | `https://main.d3ffvw6ykpsyix.amplifyapp.com/login` |

Nếu Console chỉ hiển thị đầy đủ trong trang Edit, có thể mở trang để xem/chụp rồi Cancel, không Save thay đổi. Callback là cấu hình cấp app client. [AWS: Cấu hình app client Cognito](https://docs.aws.amazon.com/cognito/latest/developerguide/user-pool-settings-client-apps.html).

### Phần C — Allowlist không bí mật của backend

1. Người phụ trách EC2 mở Session Manager.
2. Chỉ hiển thị ba biến cần đối chiếu bằng lệnh:

```bash
sudo grep -E '^(FRONTEND_URL|CORS_ALLOWED_ORIGINS|AWS_COGNITO_ALLOWED_REDIRECT_URIS)=' /etc/alphabet-universe/backend.env
```

3. Chụp ba dòng đầu ra, không chụp toàn bộ file env. Nếu đường dẫn EnvironmentFile đã đổi, người phụ trách BE xác nhận đường dẫn hiện tại.
4. Kiểm tra `FRONTEND_URL` là domain FE; `CORS_ALLOWED_ORIGINS` có origin FE, không thêm `/callback`; `AWS_COGNITO_ALLOWED_REDIRECT_URIS` có đầy đủ URL callback.
5. Có thể giữ thêm các URL localhost đang được cấu hình. Không cần xóa chúng để làm ảnh gọn.

### Ghép và kiểm tra

Ghép A/B/C theo thứ tự Domain FE → Callback Cognito → Allowlist BE. Giữ kích thước để đọc trọn URL. Nếu ba phần khác nhau, ghi nhận sai lệch cho người quản trị xử lý theo kế hoạch; không sửa trực tiếp chỉ để chụp ảnh.

**Ảnh đạt:** thấy cùng domain production và đúng path `/callback`, `/login` tại vị trí tương ứng. Ảnh cấu hình này chưa thay thế bằng chứng Google login thành công; chỉ thêm ảnh kết quả đăng nhập đã có nếu nhóm muốn minh họa thêm.

## 7. Ảnh 4 — Email cảnh báo CloudWatch qua SNS

**Tên file:** `5.6.1-email.png`

**Mục tiêu:** có thư cảnh báo thực sự đã tới hộp thư đăng ký, thay vì chỉ chứng minh đã tạo topic.

### Thao tác từng bước

1. Nhờ người giữ hộp thư đã đăng ký topic `AU-LAB-EC2-Alerts` thực hiện phần này.
2. Nếu chưa biết ai đăng ký, người quản trị mở SNS tại N. Virginia → Topics → `AU-LAB-EC2-Alerts` → Subscriptions để đối chiếu email với nhóm. Không công khai địa chỉ cá nhân trong ảnh nộp.
3. Chủ hộp thư mở Inbox, Spam/Junk hoặc All Mail.
4. Tìm theo một trong các tên alarm đang dùng: `AU-LAB-EC2-CPU-High`, `AU-LAB-EC2-RAM-High`, `AU-LAB-EC2-Disk-High`. Có thể tìm thêm cụm `AWS Notifications`.
5. Mở email liên quan lần cảnh báo đã thực hành. Nếu có nhiều thư, chọn thư báo trạng thái ALARM với tên alarm và thời gian rõ ràng.
6. Chụp tiêu đề, tên alarm, chuyển trạng thái và timestamp; mở rộng phần nội dung nếu bị thu gọn.
7. Che email người nhận và các đường dẫn quản lý subscription không cần xuất hiện; giữ nội dung cảnh báo.

**Ảnh đạt:** nhìn thấy một email cảnh báo và alarm của dự án. Email Confirm subscription chỉ chứng minh bước xác nhận đăng ký, không phải email cảnh báo.

### Nếu không tìm thấy thư

| Trường hợp | Hướng xử lý để lấy đúng minh chứng |
|---|---|
| Member không phải người nhận SNS | Nhờ chủ hộp thư đã đăng ký gửi ảnh. IAM AWS không cấp quyền đọc hộp thư cá nhân. |
| Chỉ tìm thấy thư xác nhận | Kiểm tra lịch sử alarm và hộp thư khác của nhóm; chưa thể kết luận cảnh báo đã được nhận. |
| Subscription đang Pending confirmation | Ghi nhận trạng thái thực tế cho người quản trị; không giả ảnh email đã gửi. |
| Alarm đang OK nên không có thư mới | Dùng thư cảnh báo cũ đã nhận, ghi đúng thời điểm. Không tăng tải EC2 hay đổi ngưỡng alarm chỉ để có ảnh. |
| Topic có subscription nhưng chưa có email cảnh báo | Ảnh subscription không thay thế ảnh này. Nhóm bổ sung bằng chứng trong đợt kiểm thử thông báo riêng nếu cần. |

Email phải xác nhận subscription trước khi nhận thông báo; CloudWatch có thể gửi thay đổi trạng thái alarm tới topic SNS đã cấu hình. [AWS: SNS email](https://docs.aws.amazon.com/sns/latest/dg/sns-email-notifications.html), [AWS: Thông báo khi alarm thay đổi](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Notify_Users_Alarm_Changes.html).

## 8. Ảnh 5 — CloudTrail và log đã giao vào S3

**Tên file:** `5.6.2-trail-s3.png`

**Mục tiêu:** cùng một Trail có cấu hình lưu trữ và có object log thực tế trong bucket đích.

### Phần A — Chụp Trail

1. AWS Console → N. Virginia → CloudTrail → Trails.
2. Mở `alphabetuniverse-audit-trail`.
3. Chụp tên Trail, trạng thái Logging và phần Storage location/S3 bucket.
4. Xem phần Event selectors hoặc Event types để biết loại sự kiện thực tế được bật. Có thể ghép thêm vùng này nếu còn đọc rõ.
5. Ghi lại đúng bucket đích từ trang Trail; không đoán tên suffix của bucket log.

### Phần B — Chụp object đã được lưu

1. Mở Amazon S3 → bucket lấy được ở phần A.
2. Vào Objects, đi theo prefix đã cấu hình. Với Trail thông thường, đường dẫn dạng:

```text
[prefix-neu-co]/AWSLogs/<ACCOUNT_ID>/CloudTrail/<REGION>/<YYYY>/<MM>/<DD>/
```

3. Chọn một ngày đã có dữ liệu. Tìm object có đuôi `.json.gz`.
4. Chụp breadcrumb bucket/prefix và danh sách object, có Last modified, Size.
5. Ghép phần A và B; tên bucket giữa hai phần phải khớp nhau.

CloudTrail giao file log nén gzip vào bucket S3 đã cấu hình; prefix có thể khác nếu nhóm dùng cấu hình riêng. [AWS: Tìm và xem file log CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/get-and-view-cloudtrail-log-files.html).

### Không nhầm hai nhánh CloudTrail

- **Event history:** xem management events trong 90 ngày gần nhất theo Region.
- **Trail → S3:** file log được giao vào bucket theo cấu hình Trail và được giữ theo chính sách lưu trữ của bucket.

Event history và Trail là hai cơ chế riêng. Chụp Event history không chứng minh file log đã tới S3. [AWS: CloudTrail Event history](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/view-cloudtrail-events.html).

**Ảnh đạt:** Trail đúng dự án, bucket đích khớp và có object log. Ảnh chỉ có tên bucket hoặc thư mục rỗng chưa chứng minh log đã được giao.

**Nếu AccessDenied:** người chụp có thể có quyền xem Trail nhưng chưa được list/read bucket log. Nhờ người có quyền đọc bucket thực hiện; quyền đọc cần đúng bucket/prefix, không cần mở public bucket.

**Nếu không có object:** kiểm tra bucket/prefix/ngày/Region và delivery status của Trail. Không xóa/tạo lại Trail hoặc tạo sự kiện thay đổi tài nguyên để phục vụ ảnh.

## 9. Ảnh 6 — Phiên chơi và lượt trả lời đã lưu trên RDS

**Tên file:** `5.7.1-rds-data.png`

**Mục tiêu:** cùng một `sessionId` xuất hiện trong lịch sử của người chơi và các bảng RDS.

### Bước 1 — Chọn phiên đã có

1. Đăng nhập frontend bằng tài khoản Learner minh họa của nhóm.
2. Mở lịch sử chơi, chọn một phiên đã kết thúc và có lượt trả lời.
3. Ghi lại `sessionId`, topic, chế độ và kết quả/điểm đang hiển thị. Ưu tiên dùng cùng phiên với ảnh `5.7.1-game-history.png` nếu ảnh đó đã có.
4. Nếu UI không hiển thị ID, người phụ trách BE có thể đọc lịch sử bằng API với token của chính Learner đó:

```http
GET https://dbnmkfeh4hw8u.cloudfront.net/api/users/me/game-history?page=0&size=10
GET https://dbnmkfeh4hw8u.cloudfront.net/api/users/me/game-history/{sessionId}
```

Thay `{sessionId}` bằng ID thực tế. API `/me` chỉ dùng dữ liệu thuộc tài khoản đang xác thực. Nếu dùng response API làm minh chứng, chú thích là “Đối chiếu API và RDS”; không gọi đó là ảnh màn hình lịch sử FE.

### Bước 2 — Đọc bản ghi trên RDS

Kết nối theo mục 3. Các tên cột dưới đây đã đối chiếu với Entity của backend. Ví dụ sử dụng ID `123`; **phải thay 123 bằng sessionId vừa chọn trong cả hai câu SQL**.

```sql
SELECT id, topic_id, mode, status, score, is_won,
       started_at, ended_at
FROM public.game_sessions
WHERE id = 123;
```

```sql
SELECT id, session_id, vocab_id,
       is_correct, points, time_ms, created_at
FROM public.session_attempts
WHERE session_id = 123
ORDER BY id
LIMIT 20;
```

Giữ cột `session_id` của bảng attempts để thấy quan hệ với `game_sessions.id`. Nếu phiên có hơn 20 lượt, xem các hàng tiếp theo hoặc chụp thêm phần phù hợp; không kết luận chỉ có 20 lượt từ câu SELECT có LIMIT.

### Bước 3 — Chụp và đối chiếu

1. Chụp vùng lịch sử FE hoặc response API có sessionId.
2. Chụp kết quả game_sessions và session_attempts cùng ID.
3. Ghép ba phần, đánh dấu nhẹ sessionId trùng nhau.
4. Đối chiếu mode, status, score/is_won với kết quả API/UI. Các tầng có thể dùng tên field khác nhau, ví dụ DB `is_won` và response `won`/`sessionWon` tùy endpoint.
5. Giữ đơn vị thời gian và múi giờ khi đối chiếu timestamp; chênh hiển thị UTC/giờ địa phương không tự chứng minh dữ liệu sai.

**Ảnh đạt:** cùng sessionId ở lịch sử/API, game_sessions và ít nhất một attempt của phiên đó; kết quả phù hợp. Chỉ chụp bảng có dữ liệu nhưng khác phiên chưa đạt mục tiêu đối chiếu.

Không cộng dồn `session_attempts.points` để khẳng định bằng `game_sessions.score`: thưởng checkpoint có thể được ghi ở cấp phiên. Ảnh này cũng chưa tự chứng minh toàn bộ điểm tuần/tiến độ; nếu báo cáo có kết luận đó, cần thêm đối chiếu bảng tương ứng.

**Nếu SELECT không có hàng:** kiểm tra sessionId, database và môi trường FE đang gọi. Nếu dữ liệu vẫn ở Supabase hoặc phiên chưa được chuyển sang RDS, ghi đúng thực trạng để BE xác minh cutover; không tạo bản ghi giả để chụp.

## 10. Ảnh 7 — Lịch sử audit cấu hình Admin

**Tên file:** `5.7.1-admin-audit.png`

**Mục tiêu:** một thay đổi cấu hình đã có được đối chiếu bằng key, action, người thực hiện, thời gian và before/after.

### Bước 1 — Lấy một audit hiện có

1. Người có tài khoản Admin ACTIVE mở màn hình quản lý cấu hình và lịch sử audit đã triển khai.
2. Chọn một thay đổi có dữ liệu trước/sau rõ ràng, ưu tiên action UPDATE.
3. Ghi lại audit ID, config key và thời điểm.
4. Nếu FE chưa có màn hình audit, đọc qua Swagger/Postman bằng tài khoản Admin:

```http
GET https://dbnmkfeh4hw8u.cloudfront.net/api/admin/game-configs/audits?page=0&size=10
GET https://dbnmkfeh4hw8u.cloudfront.net/api/admin/game-configs/audits/{auditId}
```

Chọn ID thực tế từ response danh sách. API detail hiện trả các field như `id`, `operationId`, `actorUserId`, `scope`, `topicId`, `configKey`, `action`, `beforeData`, `afterData`, `changedAt`.

### Bước 2 — Đối chiếu trên RDS

Thay `456` bằng audit ID vừa chọn:

```sql
SELECT id, actor_user_id, scope, topic_id,
       config_key, action, changed_at
FROM public.game_config_audits
WHERE id = 456;
```

```sql
SELECT id,
       jsonb_pretty(before_data) AS before_data,
       jsonb_pretty(after_data) AS after_data
FROM public.game_config_audits
WHERE id = 456;
```

Nếu đang dùng psql và JSON dài, có thể nhập `\x on` trước khi xem một bản ghi rồi `\x off` để trở lại bảng ngang. DBeaver/pgAdmin có thể mở giá trị JSON trong trình xem của ô, tùy phiên bản.

### Bước 3 — Chụp

1. Chụp UI Admin hoặc response detail có key, action, actorUserId, changedAt và before/after.
2. Chụp kết quả SELECT của cùng audit ID.
3. Ghép hai phần, giữ audit ID đọc được. Actor ID có thể dùng để đối chiếu mà không công khai email hoặc Cognito sub.
4. Nếu dùng API, ghi nhãn “API đọc audit” và “Bản ghi RDS”; không ghi rằng FE đã có màn hình audit khi FE chưa triển khai.

**Ảnh đạt:** cùng audit ID giữa hai phía và thấy giá trị thay đổi. INSERT có thể có before_data NULL, DELETE có thể có after_data NULL; đó là ngữ nghĩa action, không tự động là lỗi audit.

**Nếu audit rỗng:** không có bằng chứng thay đổi để chụp ở thời điểm đó. Nhờ người phụ trách kiểm tra lịch sử sẵn có hoặc ghi nhận thiếu minh chứng. Không tự PUT cấu hình, sửa trực tiếp DB hay reset override để tạo ảnh.

Audit này là lịch sử cấu hình game của ứng dụng trong `game_config_audits`. Nó khác CloudTrail ghi các hoạt động API AWS; ảnh CloudTrail không thay thế ảnh audit nghiệp vụ.

## 11. Ảnh 8 — API bảo vệ trả 401 khi thiếu JWT

**Tên file:** `5.7.2-unauthorised.png`

**Mục tiêu:** chứng minh endpoint yêu cầu xác thực từ chối request không có token.

Ưu tiên ảnh test đã lưu của bản triển khai đang nộp. Nếu chưa có và nhóm cần kiểm tra lại, dùng một GET không thay đổi dữ liệu theo các bước dưới đây.

### Cách chụp bằng Postman

1. Tạo request mới, chọn method GET.
2. Nhập URL:

```text
https://dbnmkfeh4hw8u.cloudfront.net/api/users/me
```

3. Trong Authorization, chọn **No Auth**, không dùng Inherit auth from parent.
4. Kiểm tra Headers: không còn dòng Authorization được thêm thủ công hoặc pre-request script gắn token.
5. Request này không có body. Bấm Send một lần.
6. Kết quả cần đối chiếu là HTTP **401 Unauthorized**.
7. Chụp cùng khung: method GET, URL, lựa chọn No Auth và status response. Nếu response có body, để phần body hiển thị.

Với cấu hình Spring Security hiện tại, response 401 từ lớp xác thực có thể không có JSON body. Khi đó, chụp status và header `WWW-Authenticate` nếu được trả về. Không tự điền thêm thông báo lỗi vào ảnh.

### Nếu dùng Swagger

1. Mở Swagger của backend triển khai đang kiểm tra.
2. Bấm Authorize và Logout/clear token đã nhập trước đó.
3. Chọn GET `/api/users/me` → Try it out → Execute.
4. Chụp request không có Bearer token, response code và body/header thực tế.

### Cách đọc kết quả

| Kết quả | Ý nghĩa và việc cần làm |
|---|---|
| 401 | Phù hợp ca thiếu xác thực; lưu ảnh nếu đúng endpoint và không gửi token. |
| 200 | Kiểm tra token có bị tự gắn vào request không. Nếu thật sự không có token mà vẫn 200, ghi nhận lỗi để BE kiểm tra. |
| 403 HTML từ CloudFront/WAF | Chưa chứng minh Spring Security trả 401. Kiểm tra request có tới backend không. |
| 404 | Kiểm tra base URL và endpoint; không dùng làm bằng chứng 401. |
| 502/503/504 hoặc không kết nối | Đây là vấn đề đường truyền/origin/dịch vụ; chưa có kết quả kiểm thử JWT cần chụp. |

**Ảnh đạt:** GET endpoint bảo vệ, No Auth và HTTP 401 thật. Không cần thử hàng loạt token sai hoặc nhập sai mật khẩu.

## 12. Ảnh 9 — Learner gọi API Admin bị trả 403

**Tên file:** `5.7.2-forbidden.png`

**Mục tiêu:** chứng minh một tài khoản đã xác thực nhưng có role Learner không được đọc chức năng chỉ dành cho Admin.

### Bước 1 — Chuẩn bị đúng tài khoản

1. Dùng tài khoản Learner minh họa đã đồng bộ, trạng thái ACTIVE của nhóm.
2. Đăng nhập bằng cách bình thường của dự án để lấy Access Token còn hạn. Không lấy ID Token thay Access Token.
3. Trong Postman, đặt token ở biến local/private phù hợp, không đưa token vào tài liệu hoặc ảnh. Nếu dùng biến môi trường của Postman, không export/chia sẻ giá trị token.
4. Gửi GET `/api/users/me` bằng token đó để đối chiếu tài khoản hiện tại. Response cần phản ánh role `learner`, status `ACTIVE` theo dữ liệu đang dùng.
5. Chụp vùng response role/status nếu cần, che tên/email. Không chụp response login có các token.

### Bước 2 — Gọi API Admin bằng chính token đó

1. Tạo request GET:

```text
https://dbnmkfeh4hw8u.cloudfront.net/api/admin/users
```

2. Authorization → Bearer Token → dùng cùng Access Token của Learner. Không chuyển sang token Admin khi thử request này.
3. Không có body. Bấm Send một lần.
4. Kết quả cần đối chiếu là HTTP **403 Forbidden**.
5. Theo source hiện tại, trường hợp role không phải Admin được service trả thông báo `Admin role is required`; nội dung thực tế cần khớp bản deploy.
6. Chụp method, endpoint, status và response. Chuyển khỏi tab chứa token hoặc che toàn bộ token trước khi lưu.
7. Có thể ghép thêm response `/api/users/me` đã che thông tin cá nhân ở bước 1, kèm nhãn “Cùng tài khoản Learner ACTIVE”.

### Cách đọc kết quả

| Kết quả | Ý nghĩa và việc cần làm |
|---|---|
| 403 do `Admin role is required` | Phù hợp ca Learner bị chặn truy cập Admin. |
| 401 | Token thiếu/hết hạn/sai loại hoặc user chưa đồng bộ; chưa chứng minh kiểm tra role. |
| 403 do BLOCKED/inactive | Đang kiểm tra trạng thái tài khoản, khác ca Learner ACTIVE thiếu quyền Admin. Chọn đúng tài khoản minh họa sẵn có. |
| 403 HTML từ WAF/CloudFront | Chưa chứng minh kiểm tra role của BE; cần xác định lớp nào trả lỗi. |
| 200 | Kiểm tra có dùng nhầm token Admin không. Nếu `/me` thật sự là Learner với cùng token mà API Admin vẫn 200, ghi nhận lỗi phân quyền. |

**Ảnh đạt:** có bằng chứng đúng Learner ACTIVE, đúng API Admin và HTTP 403 từ backend. Không cần đổi role, khóa/mở khóa tài khoản hoặc sửa Cognito để lấy ảnh này.

Hai ảnh 401 và 403 chứng minh hai điều kiện khác nhau: thiếu xác thực và thiếu quyền truy cập. Chúng không tự chứng minh toàn bộ luồng Admin BLOCKED hay Cognito Disable đã được kiểm thử.

## 13. Đưa ảnh vào report và kiểm tra hiển thị

### 13.1. Kiểm tra file

1. Mở `D:\AWS\report\static\img\workshop\`.
2. Bật hiển thị phần mở rộng file trong File Explorer để tránh tên như `.png.png`.
3. Đối chiếu các tên sau:

```text
5.4.1-schema.png
5.4.2-polly.png
5.5.3-callbacks.png
5.6.1-email.png
5.6.2-trail-s3.png
5.7.1-rds-data.png
5.7.1-admin-audit.png
5.7.2-unauthorised.png
5.7.2-forbidden.png
```

4. Mở từng ảnh kiểm tra chữ còn đọc được và đã che thông tin cần thiết.
5. Nếu ghép nhiều màn hình, xem ở kích thước hiển thị trên trang; tránh ghép nhỏ tới mức không đọc được URL, ID hoặc status.

### 13.2. Kiểm tra website Hugo

1. Mở terminal tại thư mục `D:\AWS\report`.
2. Nếu đang chạy Hugo server, dừng rồi chạy lại lệnh preview nhóm đang dùng, chẳng hạn `hugo server`. Nếu xuất bản tĩnh, build lại bằng `hugo` theo cấu hình hiện tại.
3. Mở các trang Workshop tương ứng trong cả hai ngôn ngữ.
4. Kiểm tra ảnh thay thế vị trí placeholder. Bộ ảnh được dùng chung cho tiếng Việt và tiếng Anh, không cần chép đôi.
5. Shortcode hiện tại kiểm tra file có tồn tại lúc render/build, nên chỉ refresh một bản HTML cũ có thể vẫn thấy placeholder.
6. Nếu đã có ảnh mà chưa hiện, kiểm tra sai tên, sai thư mục, chữ hoa/thường, file chỉ có trên máy member nhưng chưa được chép vào source hoặc chưa có trong bản build mới.

Thư mục nguồn là `static/img/workshop/`; khi build, Hugo đưa ảnh vào output tương ứng. Không chỉ chép ảnh vào `public/`, vì bản build sau có thể không lấy ảnh đó từ source.

## 14. Checklist bàn giao cho nhóm

- [ ] `5.4.1-schema.png`: schema/bảng thuộc RDS ứng dụng, không phải Supabase.
- [ ] `5.4.2-polly.png`: Joanna/Standard/MP3 trong source và icon của từ có audio.
- [ ] `5.5.3-callbacks.png`: domain FE, callback Cognito và allowlist BE đối chiếu được.
- [ ] `5.6.1-email.png`: thư cảnh báo đã nhận, không phải thư xác nhận subscription.
- [ ] `5.6.2-trail-s3.png`: Trail và bucket khớp, có object `.json.gz` thực tế.
- [ ] `5.7.1-rds-data.png`: cùng sessionId giữa lịch sử/API, phiên và attempts trên RDS.
- [ ] `5.7.1-admin-audit.png`: cùng audit ID, rõ before/after, actor và time.
- [ ] `5.7.2-unauthorised.png`: GET không token nhận 401.
- [ ] `5.7.2-forbidden.png`: Learner ACTIVE gọi GET Admin nhận 403 từ BE.
- [ ] Tất cả ảnh đặt đúng thư mục, không lộ token/mật khẩu, hiện được trên hai bản Workshop.

Nếu một minh chứng chưa có dữ liệu hoặc người giữ quyền chưa cung cấp được, để trạng thái chưa bổ sung và ghi rõ phần còn thiếu cho nhóm. Chỉ đánh dấu hoàn thành khi đã có ảnh thật phù hợp với nội dung đang trình bày.
