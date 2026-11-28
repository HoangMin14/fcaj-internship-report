---
title: "CloudFront, HTTPS và phạm vi WAF"
date: 2026-11-26
weight: 2
chapter: false
pre: " <b> 5.5.2. </b> "
translationKey: "workshop-5-5-2"
---

### Đường gọi API đã tích hợp
Trình duyệt gọi API bằng HTTPS qua CloudFront. Distribution **SignLy** chuyển tiếp tới EC2 bằng **HTTP, port 8080**. HTTPS phía trình duyệt và giao thức tới origin là hai đoạn kết nối khác nhau.

Mở **CloudFront → Distributions → distribution của API → Origins**. Chụp origin domain, protocol và port đang cấu hình.

{{< workshop-image file="5.5.2-origin.png" alt="CloudFront origin của API" caption="Hình 5.5.2.1. CloudFront origin của API" >}}

### Cache behavior
Behavior API sử dụng **CachingDisabled** và origin request policy **AllViewer** theo cấu hình được ghi nhận. Ảnh cần thể hiện viewer protocol policy, allowed methods, cache policy và origin request policy thực tế.

{{< workshop-image file="5.5.2-behavior.png" alt="Behavior API không cache" caption="Hình 5.5.2.2. Behavior API không cache" >}}

### WAF đang áp dụng
Web ACL được gắn vào CloudFront; các biện pháp bảo vệ được ghi nhận ở chế độ **Monitor/Count**. Mở **WAF → Web ACL/protection pack → Rules / Associated resources / Sampled requests** để chụp association và rule action.

{{< workshop-image file="5.5.2-waf.png" alt="WAF association và chế độ Monitor" caption="Hình 5.5.2.3. WAF association và chế độ Monitor" >}}

### Phạm vi của minh chứng
WAF quan sát request đi qua distribution được gắn. Security group EC2 đã được ghi nhận mở **8080 từ 0.0.0.0/0**, nên đường gọi trực tiếp EC2 còn nằm ngoài phạm vi WAF. Báo cáo ghi rõ cấu hình này; ảnh Monitor không được chú thích thành kết quả chặn tấn công.

Các ảnh tại đây ghi nhận cấu hình đang dùng, không yêu cầu đổi origin request policy, bật rule Block hay đóng port để phục vụ chụp ảnh.
