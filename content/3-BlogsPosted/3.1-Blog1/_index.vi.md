---
title: "Blog 1"
menuTitle: "AWS KMS"
date: "2026-11-28"
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
translationKey: "blog-report-3-1"
---

# AWS KMS cho người mới: Ai được dùng khóa và dữ liệu lớn được mã hóa thế nào?

Bài viết làm rõ hai hiểu nhầm khi bắt đầu với AWS Key Management Service: cho rằng mọi trường hợp đều phải được cấp quyền riêng ở cả IAM policy lẫn key policy, và gọi API Encrypt để mã hóa mọi loại dữ liệu. Nội dung giúp người mới hiểu quyền sử dụng khóa, envelope encryption và cách theo dõi hoạt động KMS.

### Các điểm chính

- Key policy là cơ chế chính kiểm soát truy cập KMS key; dùng IAM Allow cần có sự cho phép phù hợp từ key policy.
- Trong cùng account, key policy có thể trực tiếp cấp quyền cho principal; khi dùng IAM policy, cần kiểm tra cách key policy cho phép ủy quyền.
- `Encrypt` hỗ trợ tối đa 4.096 byte với symmetric encryption key; giới hạn của asymmetric key phụ thuộc thuật toán.
- Với dữ liệu lớn, dùng data key để mã hóa dữ liệu bên ngoài KMS và lưu bản data key đã mã hóa cùng ciphertext.
- Xoay khóa, alias và CloudTrail hỗ trợ quản lý vòng đời khóa và theo dõi việc sử dụng.

### Hình minh họa

{{< blog-image file="blog-01-kms.png" alt="Sơ đồ AWS KMS với ứng dụng, dữ liệu mã hóa, key policy, IAM và CloudTrail" caption="Hình 3.1.1. AWS KMS và các thành phần liên quan đến mã hóa dữ liệu" >}}

### Liên kết bài đăng

[Xem bài viết trong AWS Study Group VN trên Facebook](https://www.facebook.com/groups/awsstudygroupfcj/?multi_permalinks=2350072532424372).

### Hướng dẫn đọc hiểu

#### 1. Vai trò của KMS

KMS quản lý khóa và cung cấp các thao tác mật mã. Trong envelope encryption, ứng dụng dùng một **data key** để mã hóa dữ liệu, còn KMS key bảo vệ data key. Phân biệt hai loại khóa này giúp hiểu vì sao ứng dụng không cần gửi toàn bộ tệp lớn đến API Encrypt.

#### 2. Mã hóa dữ liệu lớn bằng envelope encryption

Luồng xử lý gồm các bước:

1. Ứng dụng gọi `GenerateDataKey` với symmetric encryption KMS key phù hợp.
2. KMS trả về một data key ở dạng plaintext và một bản data key đã mã hóa.
3. Ứng dụng dùng plaintext data key để mã hóa dữ liệu bên ngoài KMS, sau đó loại bỏ plaintext key khỏi bộ nhớ khi không còn cần.
4. Lưu dữ liệu đã mã hóa cùng bản data key đã mã hóa. Không lưu plaintext data key cạnh dữ liệu.
5. Khi đọc, gọi KMS để giải mã data key, rồi dùng data key đó giải mã dữ liệu.

`GenerateDataKey` đã trả sẵn bản data key được mã hóa, nên không cần gọi `Encrypt` thêm cho chính data key đó. [AWS: GenerateDataKey](https://docs.aws.amazon.com/kms/latest/APIReference/API_GenerateDataKey.html).

API Encrypt phù hợp cho lượng dữ liệu nhỏ. Mức 4.096 byte áp dụng cho symmetric encryption key; một số thuật toán asymmetric có giới hạn thấp hơn. [AWS: Encrypt](https://docs.aws.amazon.com/kms/latest/APIReference/API_Encrypt.html).

#### 3. Quyền truy cập khóa

Key policy là resource policy gắn với KMS key. IAM policy có thể cho phép sử dụng khóa khi key policy cho phép cơ chế đó; nếu thiếu sự cho phép này, IAM Allow không tự mở quyền dùng khóa. IAM Deny vẫn có thể từ chối thao tác.

Trong cùng account, có trường hợp key policy trực tiếp cấp quyền cho principal mà không cần một IAM Allow riêng. Khi kiểm tra lỗi AccessDenied, cần xem principal, action, resource, key policy và các lớp Deny/giới hạn liên quan thay vì chỉ nhìn một IAM policy. [AWS: Key policies in AWS KMS](https://docs.aws.amazon.com/kms/latest/developerguide/key-policies.html).

#### 4. Xoay khóa

Automatic rotation hỗ trợ customer managed symmetric encryption key có vật liệu khóa do KMS tạo, tức origin `AWS_KMS`. Khi bật, chu kỳ mặc định là 365 ngày; có thể chọn từ 90 đến 2.560 ngày. Key ID, ARN và policy được giữ nguyên khi vật liệu khóa thay đổi. [AWS: Enable automatic key rotation](https://docs.aws.amazon.com/kms/latest/developerguide/rotating-keys-enable.html).

Cần phân biệt automatic, on-demand và manual rotation. Symmetric key dùng vật liệu nhập vào có thể hỗ trợ on-demand rotation theo điều kiện AWS; asymmetric key, HMAC key và key trong custom key store cần phương án manual phù hợp. Với key có origin `AWS_KMS`, KMS giữ vật liệu cũ để giải mã ciphertext tương ứng. Xoay KMS key không tự mã hóa lại toàn bộ dữ liệu hoặc xoay các data key. [AWS: Rotate AWS KMS keys](https://docs.aws.amazon.com/kms/latest/developerguide/rotate-keys.html).

#### 5. Alias

Alias là tên dễ nhớ cho khóa, có dạng `alias/ten-khoa` trong API và là một tài nguyên độc lập. Có thể thay khóa mà alias trỏ tới trong phạm vi AWS hỗ trợ. Alias có thể xuất hiện ở dạng plaintext trong log, nên tên alias không nên chứa thông tin bí mật. [AWS: Aliases in AWS KMS](https://docs.aws.amazon.com/kms/latest/developerguide/kms-alias.html).

Đổi khóa đích của alias và đổi tên alias là hai việc khác nhau. `UpdateAlias` thay đổi khóa đích; để có tên khác cần tạo alias mới. Việc đổi khóa đích cần giữ khả năng giải mã dữ liệu cũ bằng khóa đã dùng trước đó. [AWS: Update aliases](https://docs.aws.amazon.com/kms/latest/developerguide/alias-update.html).

#### 6. Theo dõi bằng CloudTrail

CloudTrail ghi nhận các thao tác KMS để hỗ trợ điều tra ai đã dùng hoặc thay đổi khóa. Khi kiểm tra Trail, cần xem cấu hình có loại trừ KMS events không. CloudTrail không ghi plaintext hoặc phản hồi mật mã nhạy cảm vào log. [AWS: Logging AWS KMS API calls](https://docs.aws.amazon.com/kms/latest/developerguide/logging-using-cloudtrail.html).

### Ý chính cần nhớ

Phân biệt KMS key với data key; kiểm tra key policy khi cấp quyền; lựa chọn cách xoay khóa theo đúng loại key; dùng CloudTrail để theo dõi hoạt động. Những kiến thức này là nền tảng khi làm việc với dữ liệu được mã hóa trên AWS.
