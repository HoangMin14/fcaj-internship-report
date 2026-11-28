# Danh sách ảnh và hướng dẫn bổ sung ảnh Event

## 1. Số lượng ảnh đã cấu hình

| Sự kiện | Tên sự kiện | Số ảnh |
|---|---|---:|
| 1 | CODE THE FUTURE WITH CMC GLOBAL | 1 |
| 2 | AWS Cloud & AI Day Hanoi – Watch Party: Ho Chi Minh City | 5 |
| 3 | Fireside Chat with Dr. Werner – Navigating the Future of Cloud & AI in Vietnam | 2 |
| 4 | From Prototype to Production | 4 |
| **Tổng** | Dùng chung cho bản tiếng Việt và tiếng Anh | **12** |

Mỗi ảnh chỉ cần lưu một lần. Hai bản ngôn ngữ đã được gắn cùng tên file và thứ tự hiển thị.

## 2. Lưu ảnh ở đâu?

Đưa cả 12 ảnh vào **một thư mục**:

```text
D:\AWS\report\static\img\events\
```

Không cần tạo thư mục riêng cho từng sự kiện. Không lưu ảnh nguồn trong `public/`, vì đây là thư mục kết quả build.

## 3. Tên chính xác của từng ảnh

| STT | Sự kiện | Ảnh thứ | Tên file cần lưu | Hiển thị tại |
|---|---:|---:|---|---|
| 1 | 1 | 1/1 | `event-01-01.png` | Cuối bài sự kiện 1, mục hình ảnh |
| 2 | 2 | 1/5 | `event-02-01.png` | Cuối bài sự kiện 2, mục hình ảnh |
| 3 | 2 | 2/5 | `event-02-02.png` | Cuối bài sự kiện 2, mục hình ảnh |
| 4 | 2 | 3/5 | `event-02-03.png` | Cuối bài sự kiện 2, mục hình ảnh |
| 5 | 2 | 4/5 | `event-02-04.png` | Cuối bài sự kiện 2, mục hình ảnh |
| 6 | 2 | 5/5 | `event-02-05.png` | Cuối bài sự kiện 2, mục hình ảnh |
| 7 | 3 | 1/2 | `event-03-01.png` | Cuối bài sự kiện 3, mục hình ảnh |
| 8 | 3 | 2/2 | `event-03-02.png` | Cuối bài sự kiện 3, mục hình ảnh |
| 9 | 4 | 1/4 | `event-04-01.png` | Cuối bài sự kiện 4, mục hình ảnh |
| 10 | 4 | 2/4 | `event-04-02.png` | Cuối bài sự kiện 4, mục hình ảnh |
| 11 | 4 | 3/4 | `event-04-03.png` | Cuối bài sự kiện 4, mục hình ảnh |
| 12 | 4 | 4/4 | `event-04-04.png` | Cuối bài sự kiện 4, mục hình ảnh |

Ví dụ đường dẫn đầy đủ của ảnh thứ ba trong sự kiện 2:

```text
D:\AWS\report\static\img\events\event-02-03.png
```

Cây thư mục sau khi bạn bổ sung ảnh:

```text
static/
└── img/
    └── events/
        ├── event-01-01.png
        ├── event-02-01.png
        ├── event-02-02.png
        ├── event-02-03.png
        ├── event-02-04.png
        ├── event-02-05.png
        ├── event-03-01.png
        ├── event-03-02.png
        ├── event-04-01.png
        ├── event-04-02.png
        ├── event-04-03.png
        └── event-04-04.png
```

## 4. Cách đưa ảnh vào để hiển thị

1. Chọn ảnh thật của từng sự kiện: 1 ảnh cho sự kiện 1, 5 ảnh cho sự kiện 2, 2 ảnh cho sự kiện 3 và 4 ảnh cho sự kiện 4.
2. Sắp xếp ảnh theo thứ tự bạn muốn trình bày; số cuối trong tên file quyết định vị trí đã gắn trong bài.
3. Lưu ảnh ở định dạng **PNG**, đặt đúng tên trong bảng. Nếu ảnh ban đầu là JPG/HEIC, hãy xuất hoặc lưu thành PNG thật; việc chỉ sửa đuôi file không chuyển đổi định dạng.
4. Chép ảnh vào `D:\AWS\report\static\img\events\`.
5. Khi đang chạy Hugo, tải lại trang sự kiện. Ảnh có đúng tên sẽ hiển thị; vị trí chưa có ảnh tiếp tục hiện khung chờ.
6. Kiểm tra cả bản Việt và Anh; hai trang sử dụng chung bộ ảnh, không cần nhân đôi hoặc sửa đường dẫn trong bài.

Bạn không cần chỉnh shortcode, thêm ảnh vào Markdown hoặc chạy lại backend. Phần hiển thị đã gắn sẵn đủ 12 vị trí. Khi muốn thay một ảnh, lưu ảnh mới với cùng tên rồi tải lại trang; nếu trình duyệt còn giữ ảnh cũ, dùng **Ctrl + F5**.

## 5. Trang xem từng sự kiện

| Sự kiện | Tiếng Việt trên máy | Tiếng Anh trên máy |
|---|---|---|
| 1 | [Sự kiện 1](http://localhost:1313/vi/4-eventparticipated/4.1-event1/) | [Event 1](http://localhost:1313/4-eventparticipated/4.1-event1/) |
| 2 | [Sự kiện 2](http://localhost:1313/vi/4-eventparticipated/4.2-event2/) | [Event 2](http://localhost:1313/4-eventparticipated/4.2-event2/) |
| 3 | [Sự kiện 3](http://localhost:1313/vi/4-eventparticipated/4.3-event3/) | [Event 3](http://localhost:1313/4-eventparticipated/4.3-event3/) |
| 4 | [Sự kiện 4](http://localhost:1313/vi/4-eventparticipated/4.4-event4/) | [Event 4](http://localhost:1313/4-eventparticipated/4.4-event4/) |

Các liên kết localhost dùng khi server Hugo đang chạy trên máy. Trên website đã triển khai, mở mục **4 – Các sự kiện đã tham gia** và chọn sự kiện tương ứng.

## 6. Chọn ảnh và chú thích

Dùng ảnh bạn đã có, chọn đúng sự kiện và sắp xếp theo thứ tự mong muốn. Các chú thích hiện ghi số sự kiện và thứ tự ảnh, không mặc định một ảnh cụ thể phải có diễn giả hay slide nào.

- Sự kiện 2: ảnh phù hợp với việc tham gia Watch Party tại Thành phố Hồ Chí Minh.
- Sự kiện 3: ảnh thuộc buổi Fireside Chat với Dr. Werner.
- Ảnh có thể là toàn cảnh, ảnh tham dự, phần trình bày hoặc ảnh kỷ niệm đúng sự kiện.
- Giữ tỷ lệ ảnh và độ rõ cần thiết để đọc. Che dữ liệu cá nhân/QR không cần đưa vào báo cáo.

## 7. Khi push lên GitHub

Đưa 12 ảnh trong `static/img/events/` lên repository cùng bản nội dung đã cập nhật. Bản website online cần được build/triển khai lại để nhận các file ảnh mới.

Việc chép ảnh vào thư mục trên máy chỉ cập nhật bản trên máy, chưa tự đưa ảnh lên GitHub.

## 8. Bản Markdown gửi nhóm

Hai file `EVENTS_PARTICIPATED_VI.md` và `EVENTS_PARTICIPATED_EN.md` đã cập nhật cùng 12 tên ảnh.

Nếu gửi để đọc độc lập, đặt các file và ảnh theo cấu trúc:

```text
bao-cao-event/
├── EVENTS_PARTICIPATED_VI.md
├── EVENTS_PARTICIPATED_EN.md
├── HUONG_DAN_ANH_EVENT.md
└── img/
    └── events/
        └── ...12 ảnh có tên đúng như bảng...
```

Bản Markdown dùng đường dẫn `img/events/ten-anh.png`; website Hugo dùng ảnh nguồn tại `static/img/events/`.
