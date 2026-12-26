---
name: vle-course-completion
description: |
  Dùng khi người dùng yêu cầu đăng nhập VLE HCMUE (vle.hcmue.edu.vn) và hoàn thành
  một khóa học trực tuyến bất kỳ: đọc tiến độ, đánh dấu hoàn thành video/tài liệu,
  làm bài kiểm tra từng phần và bài đánh giá cuối khóa, rồi xác minh hoàn tất.
  Không hardcode câu hỏi hay đáp án; nội dung bài kiểm tra phải được đọc và tra cứu
  theo từng khóa học.
---

# VLE HCMUE · Hoàn thành khóa học trực tuyến

Repo này đóng gói **quy trình thao tác**, không chứa nội dung câu hỏi hay đáp án của bất kỳ khóa học cụ thể nào. Mọi khóa học/bài kiểm tra đều phải được khám phá động từ trang hiện tại.

## 1. Nguyên tắc an toàn

- Chỉ dùng tài khoản/credentials do người dùng cung cấp. Không lưu mật khẩu vào repo, file tạm, log hay phản hồi.
- Sau khi đăng nhập, xác minh đúng tên người dùng ở sidebar/dashboard.
- Khi đổi tài khoản, logout trước để tránh dùng nhầm session.
- Không hardcode `userId`, `courseId`, `quizId`, `activityId`, thứ tự câu hỏi hay đáp án. Luôn đọc từ DOM/URL hiện tại.
- Không bịa đáp án cho câu hỏi cần kiến thức. Phải đọc tài liệu khóa học, tra cứu nguồn chính thống, rồi đối chiếu lại.
- Nếu gặp bài tự luận/upload file cần nội dung do người dùng cung cấp, dừng lại và hỏi người dùng thay vì tự bịa.
- Đóng các tab do agent mở (theo group của browse) khi hoàn tất.

## 2. Đăng nhập

1. Mở tab mới vào `https://vle.hcmue.edu.vn/users/users/logout` nếu cần đổi tài khoản.
2. Vào `https://vle.hcmue.edu.vn/users/users/login`.
3. Điền `input[name='login']`, `input[name='password']` rồi submit form.
   Nếu extension autofill/popup chặn thao tác click/fill, gán giá trị và submit bằng main-world eval:

```js
(() => {
  const login = document.querySelector("input[name='login']");
  const password = document.querySelector("input[name='password']");
  login.value = "<username>";
  password.value = "<password>";
  login.dispatchEvent(new Event("input", { bubbles: true }));
  password.dispatchEvent(new Event("input", { bubbles: true }));
  login.closest("form").submit();
})()
```

4. Chờ chuyển tới `/dashboard/student`; kiểm tra tên tài khoản hiển thị để chắc chắn đã đăng nhập đúng người.

## 3. Đọc cấu trúc và tiến độ khóa học

- Mở URL khóa học do người dùng cung cấp (dạng `https://vle.hcmue.edu.vn/courses/student-view/<courseId>`).
- Đọc tiêu đề từng accordion: `a.card-header-change`.
- Đọc trạng thái từng hoạt động: `.course-status[data-progress]`. Giá trị `4` nghĩa là hoàn thành; giá trị khác là chưa xong.
- Với mỗi hoạt động chưa xong, lấy `data-id` từ link tương ứng trên trang. Không tự đoán cấu trúc ID; dùng nguyên chuỗi `data-id` hiện có (thường có dạng `<userId>-<courseId>-<activityId>-<offeringId>`).
- Phân loại hoạt động theo class và loại bài:

| Class / loại | Cách xử lý |
|---|---|
| `.update-media-progress` (video/audio) | Đánh dấu hoàn thành bằng endpoint media |
| `.update-single-progress` (pdf/image/html/khảo sát) | Đánh dấu hoàn thành bằng endpoint single |
| `.update-assessment-progress` (quiz/bài kiểm tra) | Mở quiz, làm đúng và xác nhận hoàn thành |

- Luôn bỏ qua hoạt động đã có `data-progress="4"`.
- Lấy CSRF token hiện tại từ `input[name='_csrfToken']`.

## 4. Hoàn thành hoạt động không phải bài kiểm tra

Chạy trong **main world** của trang khóa học để dùng đúng cookie + CSRF. Script dưới đây tự quét DOM, không hardcode danh sách ID:

```js
(async () => {
  const csrf = document.querySelector("input[name='_csrfToken']").value;
  const base = "https://vle.hcmue.edu.vn/";
  const result = [];

  const links = Array.from(document.querySelectorAll(
    "a.update-media-progress, a.update-single-progress"
  ));

  for (const a of links) {
    const dataId = a.getAttribute("data-id");
    if (!dataId) continue;

    // data-id dạng ...-<activityId>-...; tra status tương ứng để bỏ qua việc đã xong
    const activityId = dataId.split("-")[2];
    const status = document.querySelector("#status_" + activityId);
    if (status && status.getAttribute("data-progress") === "4") continue;

    const isMedia = a.classList.contains("update-media-progress");
    const fd = new URLSearchParams({
      course_data: dataId,
      version_number: "3",
      _csrfToken: csrf,
    });

    let url;
    if (isMedia) {
      fd.set("duration_data", "");
      fd.set("position_data", "0");
      fd.set("completed_data", "1");
      url = base + "courses/update-media-progress";
    } else {
      url = base + "courses/update-single-progress";
    }

    const res = await fetch(url, {
      method: "POST",
      headers: {
        "Content-Type": "application/x-www-form-urlencoded; charset=UTF-8",
        "X-Requested-With": "XMLHttpRequest",
      },
      body: fd,
    });
    result.push({ dataId, status: res.status, body: await res.text() });
  }

  return result;
})()
```

Sau khi chạy, reload trang khóa học để đối chiếu tiến độ. Nếu API đổi endpoint, mở DevTools/network hoặc đọc inline script của trang để tìm endpoint mới thay vì đoán.

## 5. Làm bài kiểm tra

Mở link quiz từ trang khóa học (hoặc URL `https://vle.hcmue.edu.vn/quizzes/actuals/assess_question/<quizId>/<offeringId>`).

### Trước khi bấm giờ

- Nếu bài có giới hạn thời gian, chuẩn bị tài liệu trước khi mở quiz: tải PDF/tài liệu, trích xuất nội dung, ghi chú các ý chính.
- Có thể mở tab tài liệu song song để tra cứu nhanh.

### Đọc đề

- Đọc toàn bộ câu hỏi và phương án từ DOM (`document.body.innerText` hoặc snapshot).
- Ghi lại mapping giữa **nội dung câu hỏi** và **tên input**:
  - Trắc nghiệm: `input[type=radio][name=...]` hoặc checkbox.
  - Điền chỗ trống: `input[type=text][name=...]`.
- Thứ tự câu hỏi có thể bị xáo trộn giữa các tài khoản/lần làm. **Không dựa vào thứ tự**; luôn đối chiếu nội dung câu hỏi với input name/value.

### Tìm đáp án

1. **Ưu tiên tài liệu của khóa học**: video bài giảng, PDF, infographic, văn bản hướng dẫn.
2. Tải tài liệu về `/tmp/opencode/...` bằng `curl -sk` (site có thể chậm; đặt `--max-time` hợp lý).
3. Trích xuất chữ từ PDF: `pdftotext -layout file.pdf out.txt`.
4. PDF scan/ảnh: OCR bằng `tesseract` với `vie+eng`; ảnh infographic cũng có thể OCR hoặc xem ảnh.
5. Video: nếu cần, tải video và trích frame/slide định kỳ để OCR, hoặc dùng nội dung có sẵn.
6. **Dùng websearch khi cần kiến thức ngoài tài liệu** (văn bản pháp luật, thông tư, nghị quyết, quy định...):
   - Tra cứu nguồn chính thống (cơ quan nhà nước, trang văn bản pháp luật, website trường).
   - Kiểm tra ngày ban hành, ngày hiệu lực, số hiệu văn bản, định nghĩa, thuật ngữ.
   - Đối chiếu nhiều nguồn nếu thông tin mâu thuẫn.
7. Chú ý định dạng đáp án điền chỗ trống: dấu, hoa/thường, khoảng trắng, định dạng ngày (`dd/mm/yyyy` hay `d/m/yyyy`), giữ nguyên thuật ngữ tiếng Anh nếu đề yêu cầu.

### Điền và nộp

- Trắc nghiệm: chọn radio/checkbox theo đúng tên input và value tương ứng với phương án đúng.
- Điền chỗ trống: dùng `browse.fill` hoặc gán value + dispatch `input`/`change`.
- Bấm `Submit` lần 1 → trang review → bấm `Submit` lần 2 → accept dialog xác nhận.
- Đọc kết quả ở trang `Assessment Result`: tên bài, điểm.
- Nếu chưa đạt/điểm thấp và được làm lại:
  - Xem điểm để suy ra số câu đúng/sai.
  - Nếu nghi ngờ một câu, chỉ đổi **một biến duy nhất** mỗi lần thử để xác định đáp án đúng; tránh thử mù hàng loạt.
  - Tôn trọng giới hạn thời gian và số lần làm bài của hệ thống.

### Xác nhận hoàn thành bài kiểm tra

- Quay lại trang khóa học, reload, kiểm tra `.course-status` của hoạt động assessment đã chuyển `data-progress="4"`.
- Nếu bài đã đạt nhưng trạng thái chưa cập nhật, thử reload hoặc mở lại link quiz/result; nếu vẫn chưa cập nhật, kiểm tra cơ chế `courses/update-assessment-progress` từ trang khóa học.

## 6. Xác minh toàn khóa

Reload trang khóa học và kiểm tra:

- Tất cả tiêu đề accordion hiển thị đủ số hoạt động hoàn thành.
- Tất cả `.course-status` có `data-progress="4"`.

Nếu còn hoạt động chưa xong, lặp lại các bước trên cho đúng loại hoạt động. Xong thì đóng tab browse đã mở.
