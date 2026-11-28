---
title: "Frontend Amplify và tích hợp đăng nhập"
date: 2026-11-26
weight: 3
chapter: false
pre: " <b> 5.5.3. </b> "
translationKey: "workshop-5-5-3"
---

### Frontend đã triển khai
Amplify app **english-learn-game-FE** được quản lý ở **ap-southeast-2 (Sydney)**, kết nối GitHub branch **main** để tự build/deploy. Backend và RDS thuộc **us-east-1**.

Mở **Amplify → ứng dụng → main → Deployment history**. Chụp domain, commit/branch và deployment đã hoàn thành. Không cần redeploy để có ảnh mới.

{{< workshop-image file="5.5.3-amplify.png" alt="Amplify deployment từ GitHub main" caption="Hình 5.5.3.1. Amplify deployment từ GitHub main" >}}

### Kết nối FE, BE và Cognito
Giao diện HTTPS gọi domain HTTPS của CloudFront cho API. Origin FE được đưa vào cấu hình CORS của backend. Google login quay về callback của FE rồi sử dụng API đổi code và sync.

Đối chiếu ba phần: domain của deployment Amplify, callback/sign-out trong Cognito và allowlist tương ứng của backend. Ảnh cấu hình backend chỉ thể hiện những giá trị không bí mật; không chụp toàn bộ file môi trường.

{{< workshop-image file="5.5.3-callbacks.png" alt="Đối chiếu domain và callback đăng nhập" caption="Hình 5.5.3.2. Đối chiếu domain và callback đăng nhập" >}}

### Minh chứng trên sản phẩm
Mở ứng dụng đang triển khai và màn hình đăng nhập/callback đã hoàn thành. Dùng ảnh hoặc bản ghi kiểm thử Google login mà nhóm đã có để đối chiếu luồng. Các ảnh cấu hình không thay thế cho kết quả kiểm thử; nếu chưa có ảnh kết quả thì bổ sung từ lần sử dụng hoặc kiểm thử đã được nhóm thống nhất.
