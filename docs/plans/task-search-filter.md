# Plan: Tìm kiếm và lọc danh sách việc (`GET /tasks`)

**Spec:** `docs/specs/task-search-filter.md`

### Task 1: Thêm hàm chuẩn hóa chuỗi tìm kiếm tiếng Việt

**Files:**
- Modify: `src/utils/input.js`

**Interfaces:**
- Consumes: Không có (dùng chuẩn Unicode có sẵn của Node).
- Produces: `normalizeSearchText(value)` trong `src/utils/input.js` (bỏ dấu tiếng Việt kể cả `đ`/`Đ`, chuyển chữ thường, gộp khoảng trắng thừa thành 1 dấu cách và `trim()`).

- [ ] **Step 1:** Thêm `normalizeSearchText(value)` vào `src/utils/input.js` và xuất qua `module.exports`.
- [ ] **Step 2:** Kiểm tra hàm chuẩn hóa với các chuỗi có dấu, hoa thường và khoảng trắng thừa.

Run: `node -e "const { normalizeSearchText } = require('./src/utils/input'); console.log(normalizeSearchText('  ĐẶNG   NHẬP  '), normalizeSearchText('DANG NHAP'));"`
Expected: In ra `dang nhap dang nhap`.

### Task 2: Kiểm tra tham số truy vấn và từ chối tham số lạ trong `handleListTasks`

**Files:**
- Modify: `src/routes/tasks.js`

**Interfaces:**
- Consumes: `normalizeSearchText` từ Task 1; `parseId`, `parseFlag` từ `src/utils/input.js`; `isValidDate` từ `src/utils/date.js`; `sendJson`, `sendError` từ `src/utils/http.js`.
- Produces: Danh sách tham số hợp lệ (`q`, `done`, `assignee_id`, `due_from`, `due_to`), kiểm tra tham số lạ và đầu vào sai trả HTTP 400 `INVALID_QUERY`.

- [ ] **Step 1:** Kiểm tra mọi khóa trong `query.keys()`; nếu có khóa ngoài `['q', 'done', 'assignee_id', 'due_from', 'due_to']` thì gọi `sendError(res, 400, 'INVALID_QUERY', ...)`.
- [ ] **Step 2:** Kiểm tra `assignee_id` bằng `parseId`, `due_from` và `due_to` bằng `isValidDate`; nếu sai thì trả HTTP 400 `INVALID_QUERY`.
- [ ] **Step 3:** Chạy thử tham số lạ và ngày sai lịch bằng `scripts/try-request.js`.

Run: `node scripts/try-request.js GET "/tasks?foo=1" && node scripts/try-request.js GET "/tasks?due_from=2026-02-30"`
Expected: Cả hai lệnh trả về HTTP 400 với mã lỗi `INVALID_QUERY`.

### Task 3: Lọc kết hợp theo `q`, `assignee_id`, `done`, `due_from`, `due_to` trong `handleListTasks`

**Files:**
- Modify: `src/routes/tasks.js`

**Interfaces:**
- Consumes: Kiểm tra tham số hợp lệ từ Task 2 và `normalizeSearchText` từ Task 1.
- Produces: `handleListTasks` trả về mảng việc thỏa mãn đồng thời mọi bộ lọc đang bật, giữ nguyên thứ tự gốc.

- [ ] **Step 1:** Nếu `q` sau chuẩn hóa khác rỗng, lọc `normalizeSearchText(t.title).includes(normalizedQ)`; nếu `q` rỗng thì bỏ qua bộ lọc từ khóa.
- [ ] **Step 2:** Lọc kết hợp `assignee_id`, `done`, và khoảng `due_from`..`due_to` (loại việc có `due_date === null` khi lọc theo hạn).
- [ ] **Step 3:** Kiểm tra tất cả các trường hợp tìm kiếm, lọc và trường hợp biên.

Run: `node scripts/try-request.js GET "/tasks?q=DANG%20NHAP" && node scripts/try-request.js GET "/tasks?q=%20%20bao%20%20cao%20" && node scripts/try-request.js GET "/tasks?q=" && node scripts/try-request.js GET "/tasks?assignee_id=2" && node scripts/try-request.js GET "/tasks?due_from=2026-12-10&due_to=2026-12-14" && node scripts/try-request.js GET "/tasks?assignee_id=2&done=false&due_from=2026-12-12&due_to=2026-12-16" && node scripts/try-request.js GET "/tasks?q=khongtontai"`
Expected: Lần lượt trả HTTP 200 với: việc `#1, #5`; việc `#3`; đủ 6 việc `#1..#6`; việc `#2, #3`; việc `#2, #3, #5`; việc `#3`; và mảng rỗng `[]`.

### Task 4: Cập nhật `docs/api.md` và thêm test tự động cho tìm kiếm & lọc

**Files:**
- Modify: `docs/api.md`
- Create: `test/search-filter.test.js`

**Interfaces:**
- Consumes: `handleListTasks` đã hoàn chỉnh từ Task 3; `startApp` từ `test/test-helpers.js`.
- Produces: Tài liệu `docs/api.md` cập nhật đủ tham số mới của `GET /tasks` và bộ test mới `test/search-filter.test.js`.

- [ ] **Step 1:** Cập nhật dòng `GET /tasks` trong `docs/api.md` liệt kê đủ `q`, `done`, `assignee_id`, `due_from`, `due_to` và lỗi `400 INVALID_QUERY`.
- [ ] **Step 2:** Viết `test/search-filter.test.js` kiểm tra tìm kiếm không dấu/hoa thường/khoảng trắng, `q` rỗng, lọc ngày, kết hợp nhiều bộ lọc, không kết quả và tham số lạ.
- [ ] **Step 3:** Chạy `npm run check` để kiểm tra tên và toàn bộ test.

Run: `npm run check`
Expected: `Kiểm tên: 0 lỗi.` và toàn bộ test cũ (6/6) cùng test mới đều qua, `# fail 0`.
