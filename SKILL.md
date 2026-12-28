---
name: vle-autocompletion
description: >-
  Automate student course progress on VLE HCMUE (vle.hcmue.edu.vn): inspect
  course modules, mark non-quiz activities (video, audio, PDF, HTML, survey)
  complete, extract course materials, and assist with quizzes plus end-to-end
  verification. Also covers reading HCMUE academic marks on
  online.hcmue.edu.vn when the UI hides them behind course evaluation surveys
  (reading the user's own marks via the site API only). Trigger when the user
  provides a vle.hcmue.edu.vn course/quiz URL, asks to complete HCMUE VLE
  coursework, or asks about HCMUE marks blocked by a "Khảo sát" survey link on
  online.hcmue.edu.vn/student/marks. Do NOT trigger for other LMS platforms,
  teacher/admin workflows, essay/file-upload assignments without user-supplied
  content, or submitting course evaluation survey answers for the user.
---

# VLE HCMUE Autocompletion

## 1. Nguyên tắc an toàn & ranh giới

- **Bảo mật thông tin đăng nhập**: Chỉ dùng tài khoản người dùng cung cấp. Tuyệt đối không lưu mật khẩu vào repo, file tạm, log, screenshot hay phản hồi.
- **Không hardcode**: Không cố định `userId`, `courseId`, `quizId`, `activityId`, thứ tự câu hỏi hay đáp án; luôn đọc động từ DOM/URL hiện tại. Không lưu token phiên (`authorizationData`) hay `apiKey`/`clientId` của cổng trường vào repo — đọc động từ trang hoặc bundle JS.
- **Khảo sát đánh giá**: Không tự điền hoặc giả mạo câu trả lời khảo sát KTE thay người dùng; chỉ đọc/hiển thị điểm của chính tài khoản, không sửa dữ liệu phía server.
- **Xác thực & dọn dẹp**: Luôn đối chiếu đúng tên sinh viên sau khi đăng nhập; đóng toàn bộ tab do agent mở và xóa file tạm `/tmp/opencode/vle-*` khi hoàn tất.
- **Dừng hỏi người dùng (Human-in-the-loop)** khi gặp:
  - Bài tự luận, nộp file, hoặc hoạt động yêu cầu nội dung cá nhân.
  - Bài kiểm tra chỉ cho **1 lần làm** hoặc có câu độ tin cậy thấp chưa đủ căn cứ.
  - Captcha, 2FA, hoặc lỗi khóa học yêu cầu thao tác thủ công.
- **Không bịa kiến thức**: Mọi đáp án phải dựa trên tài liệu khóa học hoặc nguồn chính thống đã đối chiếu.

## 2. Kiểm tra đầu vào (Pre-flight)

Trước khi thao tác, xác nhận đủ 3 thông tin (nếu thiếu thì hỏi gọn trong 1 lượt):

1. URL khóa học (`https://vle.hcmue.edu.vn/courses/student-view/<courseId>`) hoặc URL quiz.
2. Trạng thái phiên hiện tại: nếu trình duyệt đã đăng nhập đúng sinh viên thì **không cần logout**; chỉ đăng xuất khi đổi tài khoản.
3. Chế độ nộp quiz (mặc định: **hỏi xác nhận trước khi nộp** nếu quiz giới hạn 1 lượt hoặc còn câu chưa chắc chắn).

## 3. Đăng nhập & xác minh phiên

1. Nếu cần đổi tài khoản, mở `https://vle.hcmue.edu.vn/users/users/logout` trước.
2. Mở `https://vle.hcmue.edu.vn/users/users/login`.
3. Ưu tiên điền bằng `browse.fill` vào `input[name='login']` và `input[name='password']`, rồi bấm nút đăng nhập.
4. Chỉ dùng fallback main-world eval khi bị autofill/overlay chặn (tránh ghi raw string dễ lỗi ký tự đặc biệt; truyền qua biến/JSON escape):

```js
((creds) => {
  const login = document.querySelector("input[name='login']");
  const password = document.querySelector("input[name='password']");
  if (!login || !password) throw new Error("Login inputs not found");
  for (const [el, val] of [[login, creds.u], [password, creds.p]]) {
    el.value = val;
    el.dispatchEvent(new Event("input", { bubbles: true }));
    el.dispatchEvent(new Event("change", { bubbles: true }));
  }
  login.closest("form").submit();
})({ u: "<escaped_username>", p: "<escaped_password>" });
```

5. Chờ chuyển hướng sang `/dashboard/student` và xác nhận tên hiển thị ở sidebar/dashboard khớp đúng sinh viên.

## 4. Quét cấu trúc khóa học & phân loại

Mở URL khóa học và kiểm tra nhanh toàn bộ tiến độ trước khi thực thi:

- Tiêu đề chương/accordion: `a.card-header-change`
- Trạng thái hoạt động: `.course-status[data-progress]` (`"4"` = hoàn thành; giá trị khác = chưa xong)
- Định danh hoạt động: đọc nguyên chuỗi `data-id` trên thẻ `<a>` (thường dạng `<userId>-<courseId>-<activityId>-<offeringId>`).
- CSRF token: đọc từ `input[name='_csrfToken']` (fallback: `meta[name='csrfToken']`).

| Selector / Loại hoạt động                          | Cách xử lý                                                               |
| -------------------------------------------------- | ------------------------------------------------------------------------ |
| `a.update-media-progress` (video/audio)            | Gọi `POST courses/update-media-progress` hoặc tua nhanh cuối (Mục 5.2)   |
| `a.update-single-progress` (PDF/ảnh/HTML/khảo sát) | Gọi `POST courses/update-single-progress`                                |
| `a.update-assessment-progress` (quiz/bài kiểm tra) | Thực hiện theo Mục 6                                                     |
| Tự luận / nộp file / H5P / SCORM / link ngoài      | Báo người dùng, không tự bịa hoặc ép trạng thái                          |

## 5. Hoàn thành hoạt động không phải bài kiểm tra

### 5.1 Đánh dấu hàng loạt qua API (ưu tiên)

Chạy trong **main world** của trang khóa học. Script tự quét DOM, bỏ qua mục đã xong, giãn cách request để tránh quá tải server, và kiểm tra phiên hết hạn:

```js
(async () => {
  const csrf =
    document.querySelector("input[name='_csrfToken']")?.value ||
    document.querySelector("meta[name='csrfToken']")?.content;
  if (!csrf) return { error: "CSRF token not found" };

  const base = location.origin + "/";
  const sleep = (ms) => new Promise((r) => setTimeout(r, ms));
  const links = [...document.querySelectorAll("a.update-media-progress, a.update-single-progress")];
  const summary = { total: links.length, skipped: 0, succeeded: 0, failed: [] };

  for (const a of links) {
    const dataId = a.getAttribute("data-id");
    if (!dataId) continue;

    const localStatus =
      a.closest("li, tr, .card-body, .row")?.querySelector(".course-status[data-progress]") ||
      document.querySelector("#status_" + dataId.split("-")[2]);
    if (localStatus?.getAttribute("data-progress") === "4") {
      summary.skipped++;
      continue;
    }

    const isMedia = a.classList.contains("update-media-progress");
    const fd = new URLSearchParams({
      course_data: dataId,
      version_number: "3",
      _csrfToken: csrf,
    });
    if (isMedia) {
      fd.set("duration_data", "");
      fd.set("position_data", "0");
      fd.set("completed_data", "1");
    }

    const url = base + (isMedia ? "courses/update-media-progress" : "courses/update-single-progress");
    try {
      const res = await fetch(url, {
        method: "POST",
        credentials: "same-origin",
        headers: {
          "Content-Type": "application/x-www-form-urlencoded; charset=UTF-8",
          "X-Requested-With": "XMLHttpRequest",
        },
        body: fd,
      });
      if (!res.ok || res.redirected) {
        summary.failed.push({ dataId, status: res.status, redirected: res.redirected });
      } else {
        summary.succeeded++;
      }
    } catch (err) {
      summary.failed.push({ dataId, error: String(err) });
    }
    await sleep(350 + Math.floor(Math.random() * 250));
  }
  return summary;
})();
```

Sau khi chạy xong, **reload** trang khóa học để xác nhận tiến độ thực tế. Nếu endpoint thay đổi hoặc trả lỗi 403/404, kiểm tra Network tab / inline script của trang thay vì đoán.

### 5.2 Hoàn thành video trực tiếp trên player (tua nhanh đến cuối)

Áp dụng cho task xem video khi thao tác trực tiếp trên UI hoặc khi `POST courses/update-media-progress` chưa cập nhật tiến độ:

- Mở video, chờ trình phát tải metadata (`duration > 0`), sau đó tua nhanh playhead đến sát cuối (kéo thanh seek hoặc chạy snippet dưới đây) để kích hoạt kết thúc video.
- **Lưu ý hành vi web**: Khi chạm cuối, playhead của trang sẽ **tự nhảy ngược về ban đầu (`0:00`)** — đây là hành vi bình thường. Lúc này task đã được đánh dấu hoàn thành, **không cần phát lại**; tắt/đóng video ngay và chuyển sang task tiếp theo.

```js
(async () => {
  const v = document.querySelector("video");
  if (!v) return { error: "Video element not found" };
  if (!Number.isFinite(v.duration) || v.duration <= 0) {
    await new Promise((r) => v.addEventListener("loadedmetadata", r, { once: true }));
  }
  v.muted = true;
  v.currentTime = Math.max(0, v.duration - 0.5);
  await v.play().catch(() => {});
  return { duration: v.duration, seekedTo: v.currentTime };
})();
```

## 6. Quy trình làm bài kiểm tra (Quiz)

Mở link quiz từ trang khóa học (dạng `/quizzes/actuals/assess_question/<quizId>/<offeringId>`).

### 6.1 Chuẩn bị trước khi bấm giờ

- Kiểm tra giới hạn thời gian, điểm đạt và số lần làm bài trước khi bắt đầu.
- Nếu có giới hạn thời gian: tải và trích xuất sẵn tài liệu khóa học vào `/tmp/opencode/vle-<courseId>/` trước khi mở quiz.

### 6.2 Trích xuất đề có cấu trúc từ DOM

Không dựa vào thứ tự câu hỏi (câu hỏi và phương án có thể bị xáo trộn). Dùng snippet chỉ-đọc sau để ánh xạ chính xác nội dung ↔ `name`/`value`:

```js
(() => {
  const blocks = [...document.querySelectorAll(".question, .quiz-question, fieldset, .card")];
  const inputs = [...document.querySelectorAll("input[type='radio'], input[type='checkbox'], input[type='text'], textarea, select")];
  const byName = new Map();
  for (const el of inputs) {
    if (!el.name || el.name === "_csrfToken") continue;
    if (!byName.has(el.name)) byName.set(el.name, []);
    const label = el.closest("label")?.innerText?.trim() ||
      (el.id && document.querySelector(`label[for="${CSS.escape(el.id)}"]`)?.innerText?.trim()) || "";
    byName.get(el.name).push({ type: el.type || el.tagName.toLowerCase(), value: el.value, label });
  }
  return {
    questionContainers: blocks.length,
    bodyText: document.body.innerText.trim(),
    fields: Object.fromEntries(byName),
  };
})();
```

### 6.3 Tra cứu & trích xuất tài liệu

1. **Ưu tiên tài liệu trong khóa học** (PDF, slide, infographic, HTML, video).
2. Tải tài liệu bằng `curl -skL --connect-timeout 15 --max-time 60` (kèm cookie phiên nếu link yêu cầu đăng nhập; sau khi tải, chạy `file <path>` để chắc chắn không tải nhầm trang HTML login).
3. Trích xuất nội dung:
   - PDF có lớp text: `pdftotext -layout file.pdf out.txt`
   - PDF scan/ảnh: `pdftoppm -png file.pdf page` rồi `tesseract page-1.png stdout -l vie+eng`
   - Video: dùng `ffmpeg` trích frame định kỳ hoặc tại mốc chuyển cảnh để OCR slide.
4. **Kiến thức ngoài tài liệu** (luật, thông tư, nghị quyết, quy chế trường): dùng websearch từ nguồn chính thống, đối chiếu số hiệu, ngày ban hành, hiệu lực và thuật ngữ nguyên văn.
5. **Kiểm tra định dạng điền chỗ trống**: dấu tiếng Việt, chữ hoa/thường, khoảng trắng thừa, định dạng ngày (`dd/mm/yyyy` vs `d/m/yyyy`), thuật ngữ tiếng Anh nếu đề yêu cầu.

### 6.4 Kiểm duyệt, điền & nộp bài

- Lập bảng đối chiếu nội bộ: `Câu hỏi → Đáp án → Căn cứ → Độ tin cậy`. Nếu quiz chỉ có 1 lượt hoặc còn câu chưa chắc chắn, **dừng và hỏi người dùng xác nhận**.
- Điền đáp án theo đúng `name`/`value`:
  - `radio` / `checkbox`: chọn và kiểm tra lại `.checked === true`.
  - `text` / `textarea` / `select`: gán giá trị, bắn `input` + `change`, xác nhận lại `.value`.
- Nộp bài: bấm `Submit` lần 1 → kiểm tra trang review (không bỏ sót câu) → bấm `Submit` lần 2 → xác nhận dialog.
- Ghi nhận kết quả ở `Assessment Result` (tên bài, điểm số, trạng thái đạt/chưa đạt).

### 6.5 Chiến lược làm lại (khi chưa đạt & còn lượt)

- Lưu nhật ký mỗi lượt làm (`câu hỏi → phương án đã thử → điểm đạt được`).
- Chỉ thay đổi **1 câu nghi ngờ duy nhất** mỗi lượt để cô lập đáp án đúng; tránh đổi hàng loạt gây nhiễu.
- Tôn trọng giới hạn thời gian/số lượt; nếu chỉ còn **1 lượt cuối**, dừng lại hỏi người dùng trước khi nộp.

## 7. Xử lý sự cố thường gặp

| Triệu chứng                                   | Cách xử lý                                                                                                 |
| --------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `fetch` trả 403 hoặc `redirected: true`       | Phiên hết hạn hoặc CSRF cũ → reload trang, đăng nhập lại rồi chạy lại.                                     |
| Video gọi API không đổi trạng thái            | Mở trực tiếp player và tua nhanh đến cuối theo Mục 5.2 (bỏ qua việc playhead tự nhảy về `0:00`).           |
| Quiz bị khóa chưa mở được                     | Hoàn thành các hoạt động điều kiện tiên quyết ở chương trước rồi reload.                                   |
| Điểm bị thay bằng link "Khảo sát" (`online.hcmue.edu.vn`) | Điểm vẫn có trong API marks; xem Mục 9 để đọc trực tiếp. Không tự làm khảo sát thay người dùng. |
| Đạt quiz nhưng `data-progress` vẫn khác `"4"` | Reload trang khóa học → mở lại trang kết quả → kiểm tra endpoint `courses/update-assessment-progress`.     |
| Server chậm / timeout / HTTP 5xx              | Đợi 3–5 giây rồi thử lại tối đa 2 lần; báo người dùng nếu lỗi kéo dài.                                     |

## 8. Xác minh toàn khóa & dọn dẹp

1. Reload trang khóa học và kiểm tra:
   - Toàn bộ tiêu đề accordion (`a.card-header-change`) hiển thị đủ số hoạt động hoàn thành.
   - Tất cả `.course-status` có `data-progress="4"` (trừ các mục đã báo người dùng xử lý thủ công).
2. Nếu còn mục chưa đạt, lặp lại đúng Mục 5 hoặc Mục 6 cho mục đó.
3. Đóng toàn bộ tab trình duyệt đã mở và xóa `/tmp/opencode/vle-*`.
4. Báo cáo ngắn gọn cho người dùng: danh sách hoạt động đã xong, điểm từng bài kiểm tra, và các mục cần người dùng tự hoàn thành (nếu có).

## 9. Xem điểm bị ẩn bởi khảo sát (`online.hcmue.edu.vn/student/marks`)

Trang kết quả học tập thay các cột Điểm 10 / Điểm 4 / Điểm chữ / Kết quả bằng link **"Khảo sát"** khi học phần có khảo sát đánh giá (KTE) chưa hoàn thành:

- Frontend chỉ hiện điểm khi `KTESurvey == "0"` **hoặc** `DGKS == "1"`; còn lại hiện link `https://khaosat.hcmue.edu.vn/VoteIndex/<MD5>/<StudentID>/<ScheduleStudyUnitID>/<SurveyClassID>/SV`.
- Điểm đã có vẫn nằm trong response API `student/marks` (chỉ bị UI ẩn). Trường `DiemTK_10 = null` nghĩa là **chưa công bố điểm**, không phải bị khảo sát che.
- Muốn bảng điểm chính thức tự mở thì người dùng phải tự làm khảo sát; agent không tự điền thay. Để xem điểm ngay, gọi API marks bằng chính token phiên hiện tại (chỉ `GET`, không sửa dữ liệu).

Cách gọi: mở tab `https://online.hcmue.edu.vn/student/marks` khi đã đăng nhập, chạy snippet dưới đây trong main world. Snippet đọc `baseURL`/`apiKey`/`clientId` công khai từ bundle JS của trang (không hardcode), dùng `localStorage.authorizationData.Token`, và trả về toàn bộ điểm kể cả mục đang bị che:

```js
(async () => {
  const ad = JSON.parse(localStorage.getItem("authorizationData") || "{}");
  if (!ad.Token) return { error: "Chưa đăng nhập online.hcmue.edu.vn" };

  // Đọc cấu hình API công khai từ bundle JS của trang (không hardcode).
  let cfg = null;
  for (const s of document.scripts) {
    if (!s.src || !/\/static\/js\/main\.[^/]+\.js$/.test(s.src)) continue;
    const js = await (await fetch(s.src)).text();
    const baseURL = js.match(/baseURL:"([^"]+)"/)?.[1];
    const apiKey = js.match(/apiKey:"([^"]+)"/)?.[1];
    const clientId = js.match(/clientId:"([^"]+)"/)?.[1];
    if (baseURL && apiKey && clientId) { cfg = { baseURL, apiKey, clientId }; break; }
  }
  if (!cfg) return { error: "Không đọc được cấu hình API từ bundle JS" };

  const res = await fetch(cfg.baseURL + "student/marks?loai=SV", {
    headers: { apiKey: cfg.apiKey, clientId: cfg.clientId, Authorization: "Bearer " + ad.Token },
  });
  if (!res.ok) return { error: "HTTP " + res.status };

  const data = await res.json();
  const rows = data.flatMap((year) =>
    (year.DanhSachDiem || []).flatMap((hk) =>
      (hk.DanhSachDiemHK || []).map((r) => ({
        NamHoc: year.NamHoc,
        HocKy: r.HocKy,
        MaHP: r.CurriculumID,
        TenHP: r.CurriculumName,
        TC: r.Credits,
        Diem10: r.DiemTK_10,
        Diem4: r.DiemTK_4,
        DiemChu: r.DiemTK_Chu,
        Dat: r.IsPass,
        GhiChu: r.Note,
        KTESurvey: r.KTESurvey,
        DGKS: r.DGKS,
      }))
    )
  );
  console.table(rows);
  return rows;
})();
```

Lưu ý:

- Response API là mảng `{ NamHoc, DanhSachDiem: [{ HocKy, DanhSachDiemHK: [...] }] }`; `HocKy` trong `DanhSachDiemHK` là tên kỳ (`"Học kỳ 1"`), còn `hk.HocKy` chỉ là mã kỳ (`HK01`).
- API có thể trả cả học kỳ tương lai đã đăng ký trước với điểm `null`; chọn kỳ mong muốn hoặc kỳ gần nhất có `DiemTK_10 != null` / `KTESurvey != "0"` thay vì mặc định lấy phần tử cuối.
- App thật gọi `student/marks?ctdt=<StudyProgramID>&&loai=SV`; nếu tài khoản có nhiều chương trình, thêm `ctdt` để lọc đúng chương trình.
- Nếu endpoint/định dạng đổi, kiểm tra Network tab của trang marks thay vì đoán; token hết hạn thì đăng nhập lại rồi chạy lại.
