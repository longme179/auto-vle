# auto-vle

Repository chứa skill `SKILL.md` mô tả quy trình làm việc với hệ thống học trực tuyến VLE của Trường Đại học Sư phạm TP.HCM (`vle.hcmue.edu.vn`) và cách đọc điểm học tập trên cổng thông tin đào tạo (`online.hcmue.edu.vn`).

> [!NOTE]
> Repository này chỉ đóng gói tài liệu quy trình (`SKILL.md`), không chứa thông tin tài khoản, dữ liệu khóa học, câu hỏi, đáp án hay khóa API cố định.

## Cấu trúc repository

```text
auto-vle/
├── README.md
└── SKILL.md
```

## Nội dung chính trong `SKILL.md`

`SKILL.md` hiện gồm 9 mục:

1. **Nguyên tắc an toàn & ranh giới** — Quy tắc bảo mật tài khoản, không hardcode dữ liệu khóa học và điểm dừng hỏi người dùng.
2. **Kiểm tra đầu vào (Pre-flight)** — Xác nhận URL khóa học/quiz, trạng thái phiên đăng nhập và chế độ xác nhận.
3. **Đăng nhập & xác minh phiên** — Quy trình đăng xuất phiên cũ, đăng nhập vào `vle.hcmue.edu.vn` và đối chiếu tài khoản.
4. **Quét cấu trúc khóa học & phân loại** — Đọc danh sách học phần, trạng thái hoàn thành (`data-progress`) và phân loại hoạt động từ DOM.
5. **Hoàn thành hoạt động không phải bài kiểm tra** — Quy trình xử lý các hoạt động dạng media/tài liệu.
6. **Quy trình làm bài kiểm tra (Quiz)** — Trích xuất đề từ DOM, chuẩn bị/trích xuất tài liệu và đối chiếu kết quả.
7. **Xử lý sự cố thường gặp** — Bảng xử lý các lỗi phiên, trạng thái và kết nối.
8. **Xác minh toàn khóa & dọn dẹp** — Kiểm tra lại tiến độ toàn khóa, đóng tab và xóa file tạm.
9. **Xem điểm bị ẩn bởi khảo sát (`online.hcmue.edu.vn`)** — Cơ chế "survey wall" trên trang kết quả học tập và cách đọc điểm của chính tài khoản qua API marks khi giao diện thay điểm bằng link "Khảo sát" (không tự điền khảo sát).

## Yêu cầu môi trường

Tùy vào các bước bạn sử dụng trong `SKILL.md`, môi trường có thể cần:

- Trình duyệt hoặc agent hỗ trợ thao tác web.
- Công cụ dòng lệnh hỗ trợ tải và trích xuất tài liệu (PDF, ảnh, video):
  - `curl`
  - `file`
  - `pdftotext` và `pdftoppm` (`poppler-utils`)
  - `tesseract` (kèm gói ngôn ngữ `vie` và `eng`)
  - `ffmpeg`

## Lưu ý bảo mật & sử dụng

- **Không bao giờ** commit tên đăng nhập, mật khẩu, cookie, token phiên (`authorizationData`) hoặc CSRF token vào repository.
- Chỉ sử dụng trên tài khoản của chính bạn và tuân thủ quy định học vụ, liêm chính học thuật của nhà trường.
