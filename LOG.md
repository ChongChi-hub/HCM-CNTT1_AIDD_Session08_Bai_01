# Nhật ký: từ ý tưởng đến plan cho tính năng tìm kiếm và lọc

Mức AI: AI-2 khi làm việc với agent (hỏi đáp, lập plan); AI-0 khi duyệt spec và plan.

- Họ tên: Đào Trọng Trí
- Lớp: CNTT1
- Bản Antigravity (ghi như IDE hiển thị ở mục thông tin phiên bản; không thấy thì ghi "không thấy"): không thấy
- Preset quyền đang dùng (Request Review, Auto hoặc Turbo): Request Review
- Ngày làm: 27/12/2026

## 1. Nhật ký brainstorm

Mỗi lượt agent nhắn một dòng. Cột 2 chép nguyên văn câu hỏi của agent (câu có dấu hỏi) hoặc tóm tắt điều agent đề xuất, trình bày lại. Cột 3 ghi một trong năm loại: Câu mở, Lựa chọn, Cách làm, Trình bày lại, Khác (lời của agent không thuộc bốn loại đầu, ví dụ báo đã ghi spec). Cột 4 chép câu các bạn đã gửi. Cột 5 ghi một trong bốn nguồn: Lời chị Linh, Lời Hà (chép từ `requester-notes.md`), Mình quyết (kèm lý do ngắn), Đồng ý đề xuất.

| Lượt | Agent hỏi hoặc đề xuất | Loại | Mình trả lời | Nguồn câu trả lời |
|---|---|---|---|---|
| 1 | Ô tìm kiếm cần tìm theo trường nào và có phân biệt dấu, hoa thường, khoảng trắng không? | Câu mở | Hà: "Ô tìm là tìm theo tên việc, gõ một phần tên là phải ra. Người dùng gõ trên điện thoại nên hay gõ không dấu ('dang nhap'), có lúc để Caps Lock, có lúc thừa dấu cách ở đầu, ở cuối hay giữa hai chữ." Chị Linh: "Ô tìm chỉ tìm trong tên việc thôi. Tìm theo tên người phụ trách thì để lần sau." | Lời Hà |
| 2 | Cần lọc theo những tiêu chí nào, và khi bật nhiều bộ lọc cùng lúc thì kết hợp kiểu AND hay OR? | Câu mở | Hà: "Nút lọc gồm: theo người phụ trách (app có sẵn số của từng thành viên), xong hay chưa xong (cái này API đã có rồi), và theo hạn 'từ ngày ... đến ngày ...'. Người dùng hay bật nhiều nút cùng lúc, kết quả phải thỏa hết các nút đang bật." Chị Linh: "Việc chưa đặt hạn thì không tính là việc có hạn trong tuần." | Lời Hà |
| 3 | Khi ô tìm rỗng (`?q=`) hoặc truyền tham số lạ không hiểu thì server trả gì? | Lựa chọn | Hà: "Khi người dùng xóa hết chữ trong ô tìm, app vẫn gửi tham số tìm với giá trị rỗng. Lúc đó hiện cả danh sách như chưa tìm." và "Gửi tham số mà server không hiểu thì báo lỗi giúp mình." | Lời Hà |
| 4 | Tên các tham số truy vấn nên đặt là `q`, `assignee_id`, `due_from`, `due_to` và lỗi dùng mã `INVALID_QUERY` (400), bạn chọn cách nào? | Cách làm | Cách 1. Đồng ý dùng `q`, `assignee_id`, `due_from`, `due_to`, `done` và mã lỗi `INVALID_QUERY` (400) có sẵn trong `docs/api.md`. | Đồng ý đề xuất |
| 5 | Trình bày lại spec (User story, 11 tiêu chí chấp nhận, Ngoài phạm vi). Điều gì sai hoặc còn thiếu? | Trình bày lại | Mình duyệt spec. Chưa viết code, chỉ làm spec và plan. | Mình quyết (đã đối chiếu đủ với `requester-notes.md` và `data/tasks.json`) |

## 2. Quyết định đã chốt

Mỗi quyết định một gạch đầu dòng, ghi kèm nguồn trong ngoặc (lời chị Linh, lời Hà, mình quyết, đề xuất của agent mình đồng ý). Ít nhất 5 quyết định.

- Tìm kiếm `q` chỉ tìm trong trường `title`, hỗ trợ tìm một phần chuỗi, bỏ dấu tiếng Việt, không phân biệt hoa/thường và chuẩn hóa khoảng trắng thừa (lời chị Linh, lời Hà).
- Khi `q` rỗng (`?q=`), coi như không lọc theo từ khóa và trả toàn bộ danh sách phù hợp các bộ lọc khác (lời Hà).
- Hỗ trợ lọc theo `assignee_id` (số nguyên dương), `done` (`true`/`false`), và khoảng hạn `due_from`..`due_to` (dạng `YYYY-MM-DD`, gồm cả hai đầu; việc có `due_date: null` bị loại khi lọc theo hạn); kết hợp kiểu AND khi bật nhiều bộ lọc (lời Hà, lời chị Linh).
- Tham số truy vấn lạ không nằm trong danh sách hỗ trợ hoặc giá trị sai định dạng phải trả HTTP `400` với mã lỗi `INVALID_QUERY` đã có trong `docs/api.md` (lời Hà, đề xuất của agent mình đồng ý).
- Phản hồi giữ nguyên dạng mảng việc và thứ tự hiện tại, chưa sắp xếp hay chia trang; không tìm thấy việc nào thì trả HTTP `200` với mảng rỗng `[]` (lời chị Linh, lời Hà).

## 3. Duyệt spec

- Tên tệp spec: `docs/specs/task-search-filter.md`
- `node check.mjs spec <tệp spec>` lần đầu (bản agent viết): `7/7 mục đạt` (11 tiêu chí, đủ 7/7 loại trường hợp biên).
- Điều đã sửa khi duyệt (nhờ agent sửa hay tự sửa tay, sửa gì): Đối chiếu với `data/tasks.json` (#1–#6) và `requester-notes.md`, xác nhận đúng mã việc `#1, #5` cho `đăng nhập`, `#2, #3, #5` cho khoảng `2026-12-10..2026-12-14`, và `#3` cho bộ lọc kết hợp.
- `node check.mjs spec <tệp spec>` sau khi sửa: `7/7 mục đạt`.

## 4. Lập plan

- Tên tệp plan: `docs/plans/task-search-filter.md`
- `node check.mjs plan <tệp plan>`: `7/7 mục đạt` (4 task đánh số 1–4, phủ 9/10 tiêu chí của spec, mỗi task có `Run:` và `Expected:` cụ thể).
- Điều thấy khi đọc plan (task nào to, task nào thiếu lệnh kiểm, đã xử lý thế nào): Tách đều 4 task nhỏ (chuẩn hóa chuỗi -> kiểm tra tham số -> lọc kết hợp -> cập nhật `docs/api.md` & test), không task nào gom cả tính năng, không có câu kiểm mơ hồ.

## 5. Số liệu

| Phần | Lượt gửi cho agent | Lần từ chối xin quyền | Agent có sửa src/ hay test/ không |
|---|---|---|---|
| Brainstorm | 5 | 0 | Không |
| Plan | 1 | 0 | Không |
