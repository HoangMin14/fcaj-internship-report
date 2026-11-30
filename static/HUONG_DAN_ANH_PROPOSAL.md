# Hướng dẫn ảnh Proposal Alphabet Universe

## 1. Giữ nguyên kiến trúc, bổ sung ba ảnh chi phí

Proposal sử dụng **4 ảnh**: **1 ảnh kiến trúc hiện có + 3 ảnh AWS Pricing Calculator**. Dùng chung ảnh cho bản Việt và bản Anh.

| Vị trí | Nội dung | Tên file |
|---|---|---|
| Mục 3 — Kiến trúc giải pháp | Sơ đồ kiến trúc cập nhật, có S3 Gateway Endpoint | `architecture-overview.png` |
| Mục 6 — Hình 2 | Tổng estimate và các dòng dịch vụ đầu trang 1 | `budget-estimate-01.png` |
| Mục 6 — Hình 3 | Phần còn lại của danh sách trang 1 | `budget-estimate-02.png` |
| Mục 6 — Hình 4 | Trang 2: CloudTrail, CloudWatch dòng 2 và SNS | `budget-estimate-03.png` |

Không thay thế hoặc đổi tên file kiến trúc hiện tại. Hai trang Proposal đã gắn sẵn đủ ba vị trí ảnh cost.

## 2. Thư mục cần lưu ảnh

Lưu ảnh vào:

```text
D:\AWS\report\static\img\proposal\
```

Cấu trúc:

```text
report/
├── content/
│   └── 2-Proposal/
│       ├── _index.md
│       └── _index.vi.md
└── static/
    ├── PROPOSAL_ALPHABET_UNIVERSE_VI.md
    ├── PROPOSAL_ALPHABET_UNIVERSE_EN.md
    ├── HUONG_DAN_ANH_PROPOSAL.md
    └── img/
        └── proposal/
            ├── architecture-overview.png
            ├── budget-estimate-01.png
            ├── budget-estimate-02.png
            └── budget-estimate-03.png
```

- `_index.md` là tiếng Anh, `_index.vi.md` là tiếng Việt.
- Đặt tên chữ thường, đúng dấu gạch nối, đúng `.png`.
- File phải là PNG thực sự; nếu ảnh hiện là JPG/WebP thì xuất/chuyển định dạng, không chỉ đổi đuôi.
- Bật hiển thị phần mở rộng trên Windows để tránh `.png.png`.
- Không đặt ảnh vào `public/` hoặc `content/2-Proposal/`.
- Không cần sửa `config.toml` hoặc shortcode; lưu đúng file là Hugo có thể phục vụ ảnh sau rebuild.
- File cũ `budget-estimate.png` không còn được tham chiếu; không cần đặt ảnh mới bằng tên đó.

## 3. Số liệu cần giữ đúng theo Calculator

| Khoản | Monthly cost |
|---|---:|
| Amazon EC2 — đã gồm EBS 16 GB | 16,46 USD |
| Amazon VPC — 1 public IPv4 | 3,65 USD |
| Amazon RDS for PostgreSQL | 13,98 USD |
| AWS Amplify | 1,77 USD |
| Amazon CloudFront | 0,00 USD |
| AWS WAF | 8,06 USD |
| Amazon S3 | 0,19 USD |
| Amazon Cognito | 0,00 USD |
| Amazon Polly — Neural | 0,16 USD |
| Amazon CloudWatch — dòng 1 | 0,60 USD |
| AWS CloudTrail | 0,10 USD |
| Amazon CloudWatch — dòng 2 | 1,40 USD |
| Amazon SNS | 0,00 USD |
| **Tổng tháng** | **46,37 USD** |

- **Upfront cost: 0,00 USD.**
- **Monthly cost: 46,37 USD.**
- **Total 12 months cost: 556,44 USD**, đã gồm upfront.
- Giữ hai dòng CloudWatch đúng estimate được nhóm gửi; không xóa dòng, đổi engine Polly hoặc tự trừ Free Tier khi chụp bộ ảnh của phiên bản Proposal này.
- Đây là ảnh dự toán, không phải hóa đơn đã thanh toán.
- Thông số Calculator được ghi rõ trong mục ngân sách; không dùng ảnh để khẳng định mã nguồn đã đổi từ Standard sang Neural hoặc đã triển khai hai hệ thống CloudWatch.

## 4. Chụp ảnh thứ nhất — budget-estimate-01.png

1. Mở [AWS Pricing Calculator](https://calculator.aws/) và estimate của nhóm.
2. Chọn **My Estimate** để thấy **Estimate summary**.
3. Giữ tổng **0.00 USD upfront**, **46.37 USD monthly**, **556.44 USD total 12 months** rõ trên ảnh.
4. Chụp cùng phần đầu danh sách trang 1, ưu tiên EC2, VPC và RDS.
5. Giữ tên dịch vụ, Region, Monthly cost và Config Summary đọc được.
6. Không cần chụp đủ mọi dòng trong một ảnh; hai ảnh tiếp theo dùng cho phần còn lại.
7. Lưu thành:

```text
D:\AWS\report\static\img\proposal\budget-estimate-01.png
```

## 5. Chụp ảnh thứ hai — budget-estimate-02.png

1. Giữ nguyên estimate và vẫn ở trang 1.
2. Cuộn xuống phần dịch vụ chưa đọc được ở ảnh đầu.
3. Chụp Amplify, CloudFront, WAF, S3, Cognito, Polly và CloudWatch dòng đầu theo thứ tự giao diện.
4. Có thể để lặp một dòng cuối ảnh 1 để người đọc nhận biết phần nối tiếp.
5. Nếu nhiều dòng quá dài, thu gọn phần không cần thiết hoặc điều chỉnh zoom hợp lý; không thu nhỏ tới mức không đọc được giá/cấu hình.
6. Lưu thành:

```text
D:\AWS\report\static\img\proposal\budget-estimate-02.png
```

## 6. Chụp ảnh thứ ba — budget-estimate-03.png

1. Nhấn phân trang **2** trong cùng estimate.
2. Chụp ba dòng **AWS CloudTrail — 0.10 USD**, **Amazon CloudWatch — 1.40 USD** và **Amazon SNS — 0.00 USD**.
3. Giữ Monthly cost và Config Summary:
   - CloudTrail: 0,1 triệu S3 operations/tháng, một S3 Trail.
   - CloudWatch: 2 metrics, 1 GB Standard Logs, 3 standard alarm metrics.
   - SNS: Requests 100 per month, EMAIL 100 per month.
4. Đây là phần chứng minh 1,50 USD còn lại ngoài mười dòng trang 1; mười dòng trang 1 cộng 44,87 USD.
5. Lưu thành:

```text
D:\AWS\report\static\img\proposal\budget-estimate-03.png
```

Nếu ảnh đã được chụp sẵn, chỉ cần lưu/đổi tên theo đúng ba vị trí trên, miễn là tất cả ảnh cùng một estimate và không che mất số liệu quan trọng.

## 7. Để ảnh tự hiện trên website

1. Chép ba file PNG vào `static/img/proposal/`.
2. Thay nội dung ảnh bằng sơ đồ cập nhật; giữ tên `architecture-overview.png`. Dùng cùng sơ đồ cho `static/img/workshop/5.1-architecture.png`.
3. Mở trang Proposal bằng menu báo cáo ở cả hai ngôn ngữ.
4. Nếu dùng Hugo server, đợi rebuild rồi tải lại trang; dùng Ctrl+F5 nếu trình duyệt còn giữ ảnh cũ.
5. Nếu site đã deploy, commit/push ảnh cùng báo cáo và chờ build/deploy.
6. Kiểm tra mục 3 vẫn có hình kiến trúc, mục 6 có đủ hình 2, 3 và 4.

Hugo xuất ảnh tại:

```text
/img/proposal/architecture-overview.png
/img/proposal/budget-estimate-01.png
/img/proposal/budget-estimate-02.png
/img/proposal/budget-estimate-03.png
```

Có thể mở từng URL trên cùng host để kiểm tra. Nếu site được deploy trong đường dẫn con, dùng URL ảnh sinh ra trên trang để giữ đúng tiền tố đường dẫn.

Nếu còn khung chờ ảnh, kiểm tra tên file, phần mở rộng, PNG thực, vị trí `static/img/proposal/` và trạng thái build/deploy. Không sửa trực tiếp thư mục `public/` để chữa đường dẫn vì Hugo có thể ghi đè khi build.

## 8. Gửi bộ Proposal cho nhóm

```text
AlphabetUniverse-Proposal/
├── PROPOSAL_ALPHABET_UNIVERSE_VI.md
├── PROPOSAL_ALPHABET_UNIVERSE_EN.md
├── HUONG_DAN_ANH_PROPOSAL.md
└── img/
    └── proposal/
        ├── architecture-overview.png
        ├── budget-estimate-01.png
        ├── budget-estimate-02.png
        └── budget-estimate-03.png
```

Hai bản gửi nhóm dùng Markdown thông thường và ảnh tương đối, không cần Hugo shortcode. Chép thư mục ảnh đi cùng khi gửi cả gói.

## 9. Kiểm tra trước khi nộp

- Đủ tám mục Proposal, gồm ngân sách, đánh giá rủi ro và kết quả kỳ vọng.
- Bản Việt/Anh cùng cấu hình, giá từng dòng và ba tổng AWS.
- Không cộng EBS thêm ngoài dòng EC2 16,46 USD.
- Hai dòng CloudWatch được thể hiện đúng là hai dòng estimate.
- Polly trong phần chi phí ghi Neural 0,16 USD đúng ảnh.
- Đủ một ảnh kiến trúc và ba ảnh cost, đúng tên và đọc được.
- Không lộ password, token, access key hoặc thông tin thanh toán trong ảnh.
- Nếu sau này estimate thay đổi, cập nhật đồng thời ba ảnh, hai trang Hugo và hai bản Markdown gửi nhóm.
