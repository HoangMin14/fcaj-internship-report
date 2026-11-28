---
title: "IAM Role của backend"
date: 2026-11-26
weight: 2
chapter: false
pre: " <b> 5.3.2. </b> "
translationKey: "workshop-5-3-2"
---

### Quyền workload đã cấu hình
EC2 sử dụng **AlphabetUniverseEc2BackendRole** qua instance profile. Quyền được ghi nhận gồm:
- S3 GetObject/PutObject cho **topic-images/** và **vocabulary-audio/**.
- **polly:SynthesizeSpeech**.
- Cognito **AdminDisableUser** và **AdminEnableUser** trên User Pool của ứng dụng.
- **AmazonSSMManagedInstanceCore** và **CloudWatchAgentServerPolicy** cho quản trị/agent.

### Ảnh cần chụp
Mở **IAM → Roles → AlphabetUniverseEc2BackendRole → Permissions**. Chụp danh sách policy và phần Action/Resource của policy ứng dụng; có thể ghép hai view nếu cần. Xem role đang gắn ở EC2 để đối chiếu instance profile.

{{< workshop-image file="5.3.2-role-policy.png" alt="Quyền IAM đã cấp cho backend" caption="Hình 5.3.2.1. Quyền IAM đã cấp cho backend" >}}

### Ý nghĩa trong dự án
Role cung cấp credentials tạm thời cho workload trên EC2. Đây là quyền truy cập tài nguyên AWS; vai trò Learner/Admin của website được quản lý trong dữ liệu nghiệp vụ.
