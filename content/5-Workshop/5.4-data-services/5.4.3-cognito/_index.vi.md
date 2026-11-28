---
title: "Cognito và đăng nhập Google"
date: 2026-11-26
weight: 3
chapter: false
pre: " <b> 5.4.3. </b> "
translationKey: "workshop-5-4-3"
---

### Danh tính đã triển khai
Cognito User Pool quản lý xác thực tài khoản. Ứng dụng có đăng nhập email/mật khẩu và Google liên kết qua Cognito. Backend xác thực access JWT; role **learner/admin** và status **ACTIVE/BLOCKED** được quản lý trong bảng users của ứng dụng.

### App Client và OAuth
Mở **Cognito → User pools → App clients → App client của dự án**. Xem cấu hình managed login/Hosted UI: callback URL, sign-out URL, Authorization code grant và scopes đã cấu hình. Đối chiếu domain Amplify đang chạy với callback của FE và allowlist của BE trong hồ sơ cấu hình đã che bí mật.

{{< workshop-image file="5.4.3-app-client.png" alt="App Client và OAuth của dự án" caption="Hình 5.4.3.1. App Client và OAuth của dự án" >}}

### Google identity provider
Mở phần **Social and external providers / Identity providers → Google** để chụp provider và attribute mapping, cùng danh sách provider được gắn vào App Client. Che client secret và các giá trị nhạy cảm.

{{< workshop-image file="5.4.3-google-provider.png" alt="Google provider đã liên kết" caption="Hình 5.4.3.2. Google provider đã liên kết" >}}

### Luồng của dự án
Trình duyệt chuyển tới Cognito và Google, sau đó nhận authorization code tại callback. FE chuyển code, redirectUri và PKCE codeVerifier tới **POST /api/auth/google** để BE đổi token với Cognito. FE dùng access token gọi **POST /api/auth/sync**, sau đó sử dụng các API được bảo vệ.

Ảnh cấu hình ghi nhận phần đã tích hợp; không cần tạo lại User Pool, App Client hay Google OAuth client để minh chứng.
