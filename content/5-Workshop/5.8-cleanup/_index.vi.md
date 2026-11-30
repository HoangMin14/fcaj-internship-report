---
title: "Clean up tài nguyên"
date: 2026-11-27
weight: 8
chapter: false
pre: " <b> 5.8. </b> "
translationKey: "workshop-5-8"
---

### Phạm vi: chỉ chụp vị trí xóa

**CHỈ CHỤP ẢNH — KHÔNG XÓA TÀI NGUYÊN.**

Mục Clean up ghi lại nơi quản lý thao tác xóa các tài nguyên của Alphabet Universe. Công việc của member là mở trang danh sách/chi tiết, tìm vị trí nút hoặc mục menu xóa và chụp ảnh. Hệ thống của nhóm vẫn được giữ nguyên.

**Không bấm Delete, Delete app, Delete user pool, Delete volume, Delete VPC, Terminate hoặc biểu tượng thùng rác — kể cả nút đầu tiên dùng để mở hộp xác nhận. Không nhấn Enter/Space khi con trỏ đang ở nút xóa.**

Nếu hộp xác nhận đã mở ngoài ý muốn, không nhập tên tài nguyên/cụm xác nhận, không đánh dấu ô đồng ý; chọn **Cancel** hoặc đóng hộp bằng **X**.

### Quy trình chụp áp dụng cho mọi ảnh

1. Xác nhận đúng tài khoản, Region và tên/ID tài nguyên của dự án.
2. Mở trang danh sách hoặc chi tiết; chỉ chọn checkbox của đúng tài nguyên khi cần hiển thị thanh thao tác.
3. Nếu nút nằm trong menu Actions hoặc Instance state, chỉ mở menu, không chọn mục Delete/Terminate.
4. Chụp cùng lúc tên/ID, trạng thái tài nguyên và vị trí nút/menu xóa. Có thể ghép hai view cùng tài nguyên nếu cần.
5. Nếu nút bị mờ, không có quyền hoặc không thấy nút, chụp trạng thái hiện tại và ghi rõ lý do quan sát được. Không thay quyền, bảo vệ hoặc cấu hình để làm nút khả dụng.
6. Sau khi chụp, đóng menu hoặc quay về danh sách bằng điều hướng thông thường. Giữ nguyên tài nguyên.

Thứ tự dưới đây là **thứ tự chụp ảnh**, không phải quy trình xóa thật. Tài liệu AWS được liên kết để đối chiếu vị trí điều khiển; không thực hiện các bước xóa trong tài liệu đó.

### Vị trí cần chụp theo từng dịch vụ

#### 1. AWS Amplify

**Tài nguyên:** english-learn-game-FE. **Region:** ap-southeast-2.

**Đường mở trang/menu:** Amplify → app → App settings → General settings.

**Điểm dừng:** Mở trang General settings của app và chụp tên app cùng khu vực Delete app. Chỉ nhìn nút, không nhấn.

Đối chiếu vị trí chức năng trong [AWS Amplify — AWS](https://docs.aws.amazon.com/hands-on/latest/deploy-webapp-amplify/module-five.html).

{{< workshop-image file="5.8-cleanup-amplify.png" alt="Hình 5.8.1. AWS Amplify: vị trí xóa — chưa thực thi" caption="Hình 5.8.1. AWS Amplify: vị trí xóa — chưa thực thi" >}}

#### 2. Amazon CloudFront

**Tài nguyên:** Distribution API SignLy. **Region:** Global.

**Đường mở trang/menu:** CloudFront → Distributions → chọn distribution.

**Điểm dừng:** Chọn đúng distribution để chụp tên/ID, trạng thái và nút Delete. Nếu Delete bị mờ, giữ nguyên. Không nhấn Disable để mở khóa Delete.

Đối chiếu vị trí chức năng trong [Amazon CloudFront — AWS](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/HowToDeleteDistribution.html).

{{< workshop-image file="5.8-cleanup-cloudfront.png" alt="Hình 5.8.2. Amazon CloudFront: vị trí xóa — chưa thực thi" caption="Hình 5.8.2. Amazon CloudFront: vị trí xóa — chưa thực thi" >}}

#### 3. AWS WAF

**Tài nguyên:** Web ACL gắn CloudFront. **Region:** Global (CloudFront).

**Đường mở trang/menu:** WAF → Resources & protection packs (web ACLs) / Web ACLs → chọn Web ACL.

**Điểm dừng:** Chụp Web ACL, association và vị trí Delete/thùng rác nếu Console hiển thị. Không bấm biểu tượng và không Disassociate tài nguyên để chuẩn bị xóa.

Đối chiếu vị trí chức năng trong [AWS WAF — AWS](https://docs.aws.amazon.com/waf/latest/developerguide/web-acl-deleting.html).

{{< workshop-image file="5.8-cleanup-waf.png" alt="Hình 5.8.3. AWS WAF: vị trí xóa — chưa thực thi" caption="Hình 5.8.3. AWS WAF: vị trí xóa — chưa thực thi" >}}

#### 4. Amazon EC2

**Tài nguyên:** alphabet-lab-backend-ec2. **Region:** us-east-1.

**Đường mở trang/menu:** EC2 → Instances → chọn instance → mở menu Instance state.

**Điểm dừng:** Chỉ mở menu Instance state, chụp tên/ID, state và dòng Terminate (delete) instance. Không chọn dòng đó; không Stop hoặc Reboot instance.

Đối chiếu vị trí chức năng trong [Amazon EC2 — AWS](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/terminating-instances.html).

{{< workshop-image file="5.8-cleanup-ec2.png" alt="Hình 5.8.4. Amazon EC2: vị trí xóa — chưa thực thi" caption="Hình 5.8.4. Amazon EC2: vị trí xóa — chưa thực thi" >}}

#### 5. Amazon EBS

**Tài nguyên:** Root volume của EC2. **Region:** us-east-1.

**Đường mở trang/menu:** EC2 → Volumes → chọn volume → mở menu Actions.

**Điểm dừng:** Đối chiếu volume ID với EC2 rồi chụp state/attachment và dòng Delete volume. Volume đang gắn có thể làm nút bị mờ; không Detach để chụp.

Đối chiếu vị trí chức năng trong [Amazon EBS — AWS](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-deleting-volume.html).

{{< workshop-image file="5.8-cleanup-ebs.png" alt="Hình 5.8.5. Amazon EBS: vị trí xóa — chưa thực thi" caption="Hình 5.8.5. Amazon EBS: vị trí xóa — chưa thực thi" >}}

#### 6. Amazon RDS

**Tài nguyên:** alphabet-lab-postgres. **Region:** us-east-1.

**Đường mở trang/menu:** RDS → Databases → chọn DB → mở menu Actions.

**Điểm dừng:** Chụp DB identifier/status và vị trí Delete. Giữ nguyên Deletion protection. Không vào Modify để tắt bảo vệ, không tạo snapshot và không nhập xác nhận xóa.

Đối chiếu vị trí chức năng trong [Amazon RDS — AWS](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_DeleteInstance.html).

{{< workshop-image file="5.8-cleanup-rds.png" alt="Hình 5.8.6. Amazon RDS: vị trí xóa — chưa thực thi" caption="Hình 5.8.6. Amazon RDS: vị trí xóa — chưa thực thi" >}}

#### 7. Amazon S3 — media

**Tài nguyên:** wordmotion-topic-images. **Region:** Region của bucket.

**Đường mở trang/menu:** S3 → Buckets → chọn bucket media.

**Điểm dừng:** Chụp bucket name và nút Delete trên trang danh sách. Không bấm Delete, không Empty bucket và không xóa object/version bên trong.

Đối chiếu vị trí chức năng trong [Amazon S3 — media — AWS](https://docs.aws.amazon.com/AmazonS3/latest/userguide/delete-bucket.html).

{{< workshop-image file="5.8-cleanup-s3-media.png" alt="Hình 5.8.7. Amazon S3 — media: vị trí xóa — chưa thực thi" caption="Hình 5.8.7. Amazon S3 — media: vị trí xóa — chưa thực thi" >}}

#### 8. Amazon S3 — CloudTrail logs

**Tài nguyên:** aws-cloudtrail-logs-… (đúng bucket của Trail). **Region:** Region của bucket.

**Đường mở trang/menu:** S3 → Buckets → chọn bucket log.

**Điểm dừng:** Đối chiếu tên bucket với Trail trước khi chụp nút Delete. Giữ toàn bộ log; không Empty, không thay lifecycle và không xóa bucket.

Đối chiếu vị trí chức năng trong [Amazon S3 — CloudTrail logs — AWS](https://docs.aws.amazon.com/AmazonS3/latest/userguide/delete-bucket.html).

{{< workshop-image file="5.8-cleanup-s3-logs.png" alt="Hình 5.8.8. Amazon S3 — CloudTrail logs: vị trí xóa — chưa thực thi" caption="Hình 5.8.8. Amazon S3 — CloudTrail logs: vị trí xóa — chưa thực thi" >}}

#### 9. Amazon Cognito

**Tài nguyên:** User Pool của Alphabet Universe. **Region:** us-east-1.

**Đường mở trang/menu:** Cognito → User pools → pool của dự án → Settings / User pool security.

**Điểm dừng:** Chụp nhận diện User Pool, vị trí Delete user pool nếu có và trạng thái bảo vệ hiện tại. Không bấm Delete, không tắt Deletion protection, không xóa user hoặc App Client.

Đối chiếu vị trí chức năng trong [Amazon Cognito — AWS](https://docs.aws.amazon.com/cognito/latest/developerguide/user-pool-settings-deletion-protection.html).

{{< workshop-image file="5.8-cleanup-cognito.png" alt="Hình 5.8.9. Amazon Cognito: vị trí xóa — chưa thực thi" caption="Hình 5.8.9. Amazon Cognito: vị trí xóa — chưa thực thi" >}}

#### 10. Amazon CloudWatch

**Tài nguyên:** AU-LAB-EC2-CPU-High / RAM-High / Disk-High. **Region:** us-east-1.

**Đường mở trang/menu:** CloudWatch → Alarms → All alarms → chọn alarm → mở menu Actions.

**Điểm dừng:** Chụp tên alarm, state và dòng Delete. Không chọn Delete, không Disable actions, không đổi ngưỡng hoặc ép trạng thái alarm.

Đối chiếu vị trí chức năng trong [Amazon CloudWatch — AWS](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/Edit-CloudWatch-Alarm.html).

{{< workshop-image file="5.8-cleanup-cloudwatch.png" alt="Hình 5.8.10. Amazon CloudWatch: vị trí xóa — chưa thực thi" caption="Hình 5.8.10. Amazon CloudWatch: vị trí xóa — chưa thực thi" >}}

#### 11. Amazon SNS

**Tài nguyên:** AU-LAB-EC2-Alerts. **Region:** us-east-1.

**Đường mở trang/menu:** SNS → Topics → chọn topic.

**Điểm dừng:** Chụp topic name/ARN và nút Delete. Không nhấn Delete topic/subscription và không Publish tin nhắn để lấy ảnh.

Đối chiếu vị trí chức năng trong [Amazon SNS — AWS](https://docs.aws.amazon.com/sns/latest/dg/sns-delete-subscription-topic.html).

{{< workshop-image file="5.8-cleanup-sns.png" alt="Hình 5.8.11. Amazon SNS: vị trí xóa — chưa thực thi" caption="Hình 5.8.11. Amazon SNS: vị trí xóa — chưa thực thi" >}}

#### 12. AWS CloudTrail

**Tài nguyên:** alphabetuniverse-audit-trail. **Region:** Home Region của Trail.

**Đường mở trang/menu:** CloudTrail → Trails → mở Trail.

**Điểm dừng:** Chụp tên Trail, trạng thái logging và vị trí nút Delete. Không bấm Delete, không Stop logging, không sửa event selectors.

Đối chiếu vị trí chức năng trong [AWS CloudTrail — AWS](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-delete-trails-console.html).

{{< workshop-image file="5.8-cleanup-cloudtrail.png" alt="Hình 5.8.12. AWS CloudTrail: vị trí xóa — chưa thực thi" caption="Hình 5.8.12. AWS CloudTrail: vị trí xóa — chưa thực thi" >}}

#### 13. AWS IAM

**Tài nguyên:** AlphabetUniverseEc2BackendRole. **Region:** Global.

**Đường mở trang/menu:** IAM → Roles → tìm và chọn role.

**Điểm dừng:** Chụp role name và nút Delete trong danh sách Roles. Không bấm Delete, không gỡ policy/instance profile và không revoke session.

Đối chiếu vị trí chức năng trong [AWS IAM — AWS](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_manage_delete.html).

{{< workshop-image file="5.8-cleanup-iam.png" alt="Hình 5.8.13. AWS IAM: vị trí xóa — chưa thực thi" caption="Hình 5.8.13. AWS IAM: vị trí xóa — chưa thực thi" >}}

#### 14. S3 Gateway Endpoint

**Tài nguyên:** alphabet-lab-s3-gateway (`vpce-01b53ae0f9f90ca02`), VPC alphabet-lab-vpc. **Region:** us-east-1.

**Đường mở trang/menu:** VPC → Endpoints → chọn endpoint → mở menu Actions.

**Điểm dừng:** Chụp tên/ID endpoint và vị trí mục **Delete VPC endpoints** trong menu. Chỉ mở menu; không chọn mục xóa, không mở hộp xác nhận và không gỡ liên kết route table. Thứ tự mục là thứ tự chụp ảnh.

{{< workshop-image file="5.8-cleanup-vpc-endpoint.png" alt="Hình 5.8.14. S3 Gateway Endpoint: vị trí xóa — chưa thực thi" caption="Hình 5.8.14. S3 Gateway Endpoint: vị trí xóa — chưa thực thi" >}}

#### 15. Amazon VPC

**Tài nguyên:** alphabet-lab-vpc. **Region:** us-east-1.

**Đường mở trang/menu:** VPC → Your VPCs → chọn VPC → mở menu Actions.

**Điểm dừng:** Chụp VPC name/ID, CIDR và dòng Delete VPC. Không chọn Delete VPC; không xóa subnet, SG, route table, ENI hoặc tháo Internet Gateway.

Đối chiếu vị trí chức năng trong [Amazon VPC — AWS](https://docs.aws.amazon.com/vpc/latest/userguide/delete-vpc.html).

{{< workshop-image file="5.8-cleanup-vpc.png" alt="Hình 5.8.15. Amazon VPC: vị trí xóa — chưa thực thi" caption="Hình 5.8.15. Amazon VPC: vị trí xóa — chưa thực thi" >}}

