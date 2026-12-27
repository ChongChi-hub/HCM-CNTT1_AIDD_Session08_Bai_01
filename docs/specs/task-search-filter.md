# Spec: Tìm kiếm và lọc danh sách việc (`GET /tasks`)

Ngày: 27/12/2026 · Người viết: Agent & Đào Trọng Trí · Người duyệt: Đào Trọng Trí · Trạng thái: Đã duyệt
Yêu cầu gốc của chị Linh: "Hà cần tìm kiếm và lọc danh sách việc trên app. Thêm tìm kiếm và lọc cho GET /tasks."

## User story
Là Hà (lập trình viên app di động), mình muốn tìm kiếm và lọc danh sách việc qua `GET /tasks`, để màn hình "Việc của nhóm" tìm đúng việc theo từ khóa và nhiều bộ lọc cùng lúc.

## Tiêu chí chấp nhận
Chạy ở thư mục repo, dữ liệu là `data/tasks.json` hiện có (việc #1 đến #6). Mỗi tiêu chí: lệnh → mã HTTP → các việc trả về (hoặc mã lỗi).
1. `node scripts/try-request.js GET "/tasks?q=đăng nhập"` → HTTP 200 → trả về 2 việc: #1, #5.
2. `node scripts/try-request.js GET "/tasks?q=DANG%20NHAP"` → HTTP 200 → hỗ trợ chữ hoa, chữ thường và gõ không dấu, trả về 2 việc: #1, #5.
3. `node scripts/try-request.js GET "/tasks?q=%20%20bao%20%20cao%20"` → HTTP 200 → chuẩn hóa khoảng trắng thừa và bỏ dấu, trả về 1 việc: #3.
4. `node scripts/try-request.js GET "/tasks?q="` → HTTP 200 → tham số tìm rỗng trả đủ 6 việc: #1, #2, #3, #4, #5, #6.
5. `node scripts/try-request.js GET "/tasks?assignee_id=2"` → HTTP 200 → trả về 2 việc của thành viên #2: #2, #3.
6. `node scripts/try-request.js GET "/tasks?due_from=2026-12-10&due_to=2026-12-14"` → HTTP 200 → trả về 3 việc: #2, #3, #5 (loại #4 có `due_date: null`).
7. `node scripts/try-request.js GET "/tasks?assignee_id=2&done=false&due_from=2026-12-12&due_to=2026-12-16"` → HTTP 200 → kết hợp nhiều bộ lọc, trả về 1 việc: #3.
8. `node scripts/try-request.js GET "/tasks?q=khongtontai"` → HTTP 200 → không có kết quả, trả mảng rỗng `[]`.
9. `node scripts/try-request.js GET "/tasks?foo=1"` → HTTP 400 → từ chối tham số lạ không hỗ trợ với mã lỗi `INVALID_QUERY`.
10. `node scripts/try-request.js GET "/tasks?due_from=2026-02-30"` → HTTP 400 → ngày sai lịch trả mã lỗi `INVALID_QUERY`.
11. `npm run check` → 0 lỗi kiểm tên, 6/6 test cũ qua hết.

## Ngoài phạm vi
- Tìm kiếm theo tên người phụ trách (chỉ tìm trong trường `title`).
- Sắp xếp hoặc chia trang kết quả trả về (giữ nguyên thứ tự hiện tại).
- Sửa đổi dữ liệu `data/tasks.json` hoặc thay đổi cấu trúc object của từng việc trả về.
