# auto-vle

Repository chứa skill `SKILL.md` mô tả quy trình làm việc với hệ thống học trực tuyến VLE của Trường Đại học Sư phạm TP.HCM (`vle.hcmue.edu.vn`).

> [!NOTE]
> Repository này chỉ đóng gói tài liệu quy trình (`SKILL.md`), không chứa thông tin tài khoản, dữ liệu khóa học, câu hỏi hay đáp án cố định.

## Cấu trúc repository

```text
auto-vle/
├── README.md
└── SKILL.md
```

## Nội dung chính trong `SKILL.md`

`SKILL.md` được chia thành 6 phần:

1. **Nguyên tắc an toàn** — Quy tắc bảo mật tài khoản, phiên đăng nhập và không hardcode dữ liệu khóa học.
2. **Đăng nhập** — Quy trình đăng xuất phiên cũ, đăng nhập vào `vle.hcmue.edu.vn` và xác minh tài khoản.
3. **Đọc cấu trúc và tiến độ** — Cách đọc danh sách học phần, trạng thái hoàn thành (`data-progress`) và phân loại hoạt động từ DOM.
4. **Hoạt động không phải bài kiểm tra** — Xử lý tiến độ đối với các hoạt động dạng media/tài liệu.
5. **Bài kiểm tra** — Quy trình đọc đề, chuẩn bị/trích xuất tài liệu (PDF, ảnh, OCR) và đối chiếu kết quả.
6. **Xác minh toàn khóa** — Kiểm tra lại tiến độ toàn bộ hoạt động trên trang khóa học và dọn dẹp tab.

## Yêu cầu môi trường

Tùy vào các bước bạn sử dụng trong `SKILL.md`, môi trường có thể cần:

- Trình duyệt hoặc agent hỗ trợ thao tác web.
- Công cụ dòng lệnh hỗ trợ đọc tài liệu (nếu cần xử lý PDF/ảnh):
  - `curl`
  - `pdftotext` (`poppler-utils`)
  - `tesseract` (kèm gói ngôn ngữ `vie` và `eng`)

## Lưu ý bảo mật & sử dụng

- **Không bao giờ** commit tên đăng nhập, mật khẩu, cookie hoặc CSRF token vào repository.
- Chỉ sử dụng trên tài khoản của chính bạn và tuân thủ quy định học vụ, liêm chính học thuật của nhà trường.
