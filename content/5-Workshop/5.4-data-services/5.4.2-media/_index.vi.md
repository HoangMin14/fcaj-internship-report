---
title: "Ảnh, âm thanh S3 và Polly"
date: 2026-11-26
weight: 2
chapter: false
pre: " <b> 5.4.2. </b> "
translationKey: "workshop-5-4-2"
---

### Media của ứng dụng
S3 bucket **wordmotion-topic-images** lưu ảnh ở prefix **topic-images/** và MP3 ở **vocabulary-audio/**. Backend cấp đường dẫn tải ký sẵn có hiệu lực **15 phút**; trình duyệt tải media trực tiếp từ S3.

Mở **S3 → Buckets → wordmotion-topic-images → Objects**. Chụp object thật trong hai prefix ứng dụng và thông tin định dạng/kích thước phù hợp. Prefix **audio/** chứa file thử không được dùng làm bằng chứng cho luồng audio của ứng dụng.

{{< workshop-image file="5.4.2-s3-objects.png" alt="Ảnh và MP3 ứng dụng trên S3" caption="Hình 5.4.2.1. Ảnh và MP3 ứng dụng trên S3" >}}

Backend upload ảnh/MP3 tới S3 cùng Region qua **alphabet-lab-s3-gateway**, theo route prefix list S3 của **alphabet-lab-public-rt**. Trình duyệt nhận presigned URL rồi tải file trực tiếp từ S3; không đi qua gateway endpoint của VPC.

### Phát âm đã tích hợp
Backend sử dụng Polly **Joanna**, engine **Standard**, định dạng **MP3** để tạo phát âm tiếng Anh. MP3 được lưu trên S3 và dùng lại khi người học nhấn icon âm thanh.

Minh chứng phần này gồm cấu hình giọng/engine trong code đang bàn giao và màn hình học/game đang có icon audio. Có thể đối chiếu Network của một file MP3 đã có; che query ký sẵn và không chia sẻ URL còn hiệu lực.

{{< workshop-image file="5.4.2-polly.png" alt="Cấu hình Polly và phát âm trong sản phẩm" caption="Hình 5.4.2.2. Cấu hình Polly và phát âm trong sản phẩm" >}}

### Ý nghĩa trong dự án
Polly cung cấp phát âm; S3 phân phối file đã tạo. Mỗi lần nghe sử dụng media của đúng từ vựng. Ảnh chụp chứng minh tích hợp và vị trí lưu file; việc nghe thực tế được ghi nhận theo kết quả kiểm thử của nhóm.
