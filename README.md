# Báo cáo thực tập Nguyễn Hoàng Minh

Báo cáo First Cloud AI Journey cho dự án Alphabet Universe, viết bằng Markdown và build bằng **Hugo 0.170.1**. Website có bản tiếng Anh và tiếng Việt.

## Cấu trúc repository

Đưa **nội dung bên trong thư mục report** lên thư mục gốc của repository:

```text
.github/
  workflows/
    hugo.yml
content/
layouts/
static/
themes/
.gitignore
config.toml
README.md
```

`config.toml` phải nằm cùng cấp với `.github/`, `content/` và `themes/`. Theme đã được lưu trong `themes/hugo-theme-learn/`; đưa đầy đủ thư mục này lên repository.

## Chạy thử trên máy

Yêu cầu Hugo **0.170.1** để khớp phiên bản của workflow. Mở PowerShell:

```powershell
cd D:\AWS\report
hugo server
```

Mở địa chỉ do Hugo hiển thị trong terminal. Tiếng Anh ở trang gốc; tiếng Việt ở `/vi/`.

## Xuất bản bằng GitHub Pages

1. Tạo repository GitHub cho báo cáo, hoặc dùng repository đã chuẩn bị.
2. Đưa source theo cấu trúc ở trên lên nhánh mặc định của repository, thường là `main`. Bao gồm cả `.github/workflows/hugo.yml` và ảnh trong `static/`.
3. Mở repository trên GitHub → **Settings → Pages**.
4. Trong **Build and deployment → Source**, chọn **GitHub Actions**.
5. Mở tab **Actions** → chọn **Build and deploy Hugo to GitHub Pages**. Nếu lần push đầu đã thất bại vì Pages chưa bật, chọn **Run workflow**, chọn nhánh mặc định và chạy lại.
6. Chờ cả job **build** và **deploy** thành công. Lấy URL tại **Settings → Pages** hoặc environment **github-pages** của lần chạy.
7. Mở website và kiểm tra hai ngôn ngữ, ảnh, menu, liên kết blog và các trang Workshop.

Các lần push tiếp theo lên nhánh mặc định sẽ tự build/deploy. Workflow cũng có thể được chạy thủ công trên nhánh mặc định. Các nhánh khác không được xuất bản bởi workflow này.

Workflow dùng các action GitHub Pages chính thức và `GITHUB_TOKEN` do GitHub cấp cho lần chạy. Repository cần cho phép GitHub Actions hoạt động.

## Đường dẫn website và baseURL

Trong `config.toml`, `baseURL = "/"` phục vụ mặc định khi chạy local. Khi triển khai, workflow lấy URL thật từ `actions/configure-pages` rồi truyền vào lệnh Hugo bằng `--baseURL`.

Cách này hỗ trợ website ở gốc, dưới đường dẫn repository hoặc dùng domain riêng đã được cấu hình trong GitHub Pages. Bạn không cần sửa URL thủ công mỗi khi đổi tên repository.

Ví dụ website dự án có địa chỉ `https://<username>.github.io/<repository>/`, ảnh và CSS sẽ được sinh dưới đường dẫn `/<repository>/`. Logo quay về trang chủ tương ứng với ngôn ngữ đang xem.

## Build sạch

Để xuất bản tĩnh trên máy, chạy tại thư mục báo cáo:

```powershell
hugo --environment production --minify --cleanDestinationDir
```

Lệnh này dọn file cũ trong thư mục output `public/` rồi xuất lại từ source hiện tại. Các trang đã bỏ khỏi `content/`, như tuần 12 hoặc mục Workshop cũ, sẽ không còn trong output.

`public/` là kết quả build; `.gitignore` đã loại thư mục này khỏi source. Workflow tự tạo lại `public/` và tải nó lên GitHub Pages dưới dạng artifact. Nội dung Markdown được chỉnh ở `content/`, ảnh được thêm ở `static/`.

## Tài liệu chính thức

- [Hugo: Deploy to GitHub Pages](https://gohugo.io/host-and-deploy/deploy-to-github-pages/).
- [GitHub: Using custom workflows with GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages).
- [GitHub configure-pages: các output URL](https://github.com/actions/configure-pages).
- [Hugo: Các tùy chọn build, baseURL và cleanDestinationDir](https://gohugo.io/commands/hugo/).
