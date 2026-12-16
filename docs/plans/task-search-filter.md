**Spec:** `docs/specs/task-search-filter.md`

# Plan: tìm kiếm và lọc danh sách việc (GET /tasks)

> Plan lập từ spec đã duyệt. Mỗi bước có ô đánh dấu (`- [ ]`); làm xong một task thì dừng để người giao việc đọc diff và tự commit (AGENTS.md: agent không git commit), chưa sang task sau.

**Goal:** `GET /tasks` nhận thêm `q`, `assignee_id`, `due_from`, `due_to` (giữ `done`), các bộ lọc thỏa cùng lúc; tham số lạ và giá trị sai trả 400 `INVALID_QUERY`.

**Architecture:** Thêm `foldText` (bỏ dấu, hạ chữ thường, gộp khoảng trắng) vào `src/utils/input.js`. `handleListTasks` trong `src/routes/tasks.js` kiểm tên tham số rồi lọc lần lượt theo `done`, `q`, `assignee_id`, `due_from`, `due_to`, giữ thứ tự của `readTasks()`. Hàm phụ trong `src/routes/tasks.js` không đưa vào `module.exports` (scripts/check-names.js chỉ cho xuất hàm `handle...`).

**Tech Stack:** Node 22, CommonJS, `node:http`, không gói npm.

## Global Constraints

- Tham số snake_case; lỗi qua `sendError(res, 400, 'INVALID_QUERY', ...)`, không thêm mã lỗi mới.
- Dùng hàm có sẵn: `parseFlag`, `parseId`, `cleanTitle` (`src/utils/input.js`), `isValidDate` (`src/utils/date.js`).
- Không sửa `data/`, `scripts/`, `tools/`, `package.json`, test có sẵn; test mới ở tệp mới `test/task-search.test.js`; không cài gói npm; không commit.
- Mọi lệnh chạy ở thư mục repo; gọi thử bằng `node scripts/try-request.js`, không dùng `npm start`.

---

### Task 1: Hàm so chữ `foldText` trong src/utils/input.js

**Files:**
- Modify: `src/utils/input.js`

**Interfaces:**
- Consumes: không có (task đầu).
- Produces: `foldText(text) -> string`: tách dấu bằng `normalize('NFD')`, bỏ dấu kết hợp, đổi `đ`/`Đ` thành `d`, hạ chữ thường, bỏ khoảng trắng đầu cuối, gộp khoảng trắng giữa thành một dấu cách.

- [ ] **Step 1: Thêm `foldText` vào `src/utils/input.js` và vào `module.exports`**
- [ ] **Step 2: Kiểm bằng lệnh**

Run: `node -e "const { foldText } = require('./src/utils/input'); console.log(JSON.stringify([foldText('  ĐĂNG   Nhập '), foldText('Gửi báo cáo tuần'), foldText('   ')]))"`
Expected: `["dang nhap","gui bao cao tuan",""]`

Run: `npm run check`
Expected: `Kiểm tên: 0 lỗi.`, `# pass 6`, `# fail 0`

- [ ] **Step 3: Dừng để đọc diff** (không commit)

### Task 2: Báo lỗi khi GET /tasks nhận tham số lạ

**Files:**
- Modify: `src/routes/tasks.js`

**Interfaces:**
- Consumes: không dùng gì của Task 1.
- Produces: trong `handleListTasks`, danh sách tên được nhận `q`, `assignee_id`, `done`, `due_from`, `due_to`; tên khác trả 400 `INVALID_QUERY` với câu báo nêu tên tham số lạ.

- [ ] **Step 1: Đầu `handleListTasks`, duyệt `query.keys()`; tên không có trong danh sách thì `sendError(res, 400, 'INVALID_QUERY', ...)`**
- [ ] **Step 2: Kiểm bằng lệnh**

Run: `node scripts/try-request.js GET "/tasks?search=demo"`
Expected: `HTTP 400`, `"code": "INVALID_QUERY"`

Run: `node scripts/try-request.js GET "/tasks?assignee=2"`
Expected: `HTTP 400`, `"code": "INVALID_QUERY"`

Run: `node scripts/try-request.js GET /tasks`
Expected: `HTTP 200`, đủ 6 việc #1, #2, #3, #4, #5, #6 theo số việc

Run: `node scripts/try-request.js GET "/tasks?done=maybe"`
Expected: `HTTP 400`, `"code": "INVALID_QUERY"` (như trước khi sửa)

- [ ] **Step 3: Dừng để đọc diff** (không commit)

### Task 3: Tìm theo tên việc bằng tham số q

**Files:**
- Modify: `src/routes/tasks.js`

**Interfaces:**
- Consumes: `foldText` (Task 1); kiểm tên tham số trong `handleListTasks` (Task 2).
- Produces: `GET /tasks?q=...` trả việc có `foldText(title)` chứa `foldText(q)`; `foldText(q)` rỗng thì không lọc.

- [ ] **Step 1: Trong `handleListTasks`, nếu có `q` và `foldText(q) !== ''` thì lọc `tasks` theo `foldText(t.title).includes(...)`**
- [ ] **Step 2: Kiểm bằng lệnh**

Run: `node scripts/try-request.js GET "/tasks?q=báo cáo"`
Expected: `HTTP 200`, đúng việc #3

Run: `node scripts/try-request.js GET "/tasks?q=dang nhap"`
Expected: `HTTP 200`, đúng việc #1, #5

Run: `node scripts/try-request.js GET "/tasks?q=ĐĂNG NHẬP"`
Expected: `HTTP 200`, đúng việc #1, #5

Run: `node scripts/try-request.js GET "/tasks?q=%20%20dang%20%20%20nhap%20"`
Expected: `HTTP 200`, đúng việc #1, #5

Run: `node scripts/try-request.js GET "/tasks?q="`
Expected: `HTTP 200`, đủ 6 việc #1 đến #6

Run: `node scripts/try-request.js GET "/tasks?q=%20%20%20"`
Expected: `HTTP 200`, đủ 6 việc #1 đến #6

Run: `node scripts/try-request.js GET "/tasks?q=xyz"`
Expected: `HTTP 200`, mảng rỗng `[]`

Run: `node scripts/try-request.js GET "/tasks?q=dang nhap&done=false"`
Expected: `HTTP 200`, đúng việc #5

- [ ] **Step 3: Dừng để đọc diff** (không commit)

### Task 4: Lọc theo người phụ trách bằng assignee_id

**Files:**
- Modify: `src/routes/tasks.js`

**Interfaces:**
- Consumes: kiểm tên tham số trong `handleListTasks` (Task 2).
- Produces: `GET /tasks?assignee_id=N` trả việc có `assignee_id === N`; giá trị không phải số nguyên dương (đọc bằng `parseId`) hoặc rỗng trả 400 `INVALID_QUERY`.

- [ ] **Step 1: Trong `handleListTasks`, đọc `assignee_id` bằng `parseId`; `null` thì 400 `INVALID_QUERY`; còn lại lọc theo số**
- [ ] **Step 2: Kiểm bằng lệnh**

Run: `node scripts/try-request.js GET "/tasks?assignee_id=3"`
Expected: `HTTP 200`, đúng việc #1, #5

Run: `node scripts/try-request.js GET "/tasks?assignee_id=9"`
Expected: `HTTP 200`, mảng rỗng `[]`

Run: `node scripts/try-request.js GET "/tasks?assignee_id=abc"`
Expected: `HTTP 400`, `"code": "INVALID_QUERY"`

Run: `node scripts/try-request.js GET "/tasks?assignee_id="`
Expected: `HTTP 400`, `"code": "INVALID_QUERY"`

Run: `node scripts/try-request.js GET "/tasks?assignee_id=2&done=false"`
Expected: `HTTP 200`, đúng việc #2, #3

- [ ] **Step 3: Dừng để đọc diff** (không commit)

### Task 5: Lọc theo khoảng hạn bằng due_from và due_to

**Files:**
- Modify: `src/routes/tasks.js`

**Interfaces:**
- Consumes: các bộ lọc trong `handleListTasks` (Task 2, Task 3, Task 4).
- Produces: `GET /tasks?due_from=...&due_to=...` trả việc có `due_date` khác `null` và nằm trong khoảng, tính cả hai mốc; ngày sai (`isValidDate` trả false, kể cả rỗng) hoặc `due_from` sau `due_to` trả 400 `INVALID_QUERY`.

- [ ] **Step 1: Đọc `due_from`, `due_to`, kiểm bằng `isValidDate`, so mốc bằng so chuỗi `YYYY-MM-DD`**
- [ ] **Step 2: Lọc: có mốc nào thì bỏ việc `due_date === null`, giữ việc `due_from <= due_date <= due_to`**
- [ ] **Step 3: Kiểm bằng lệnh**

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-12-14&due_to=2026-12-20"`
Expected: `HTTP 200`, đúng việc #3, #6 (việc #4 không có hạn bị loại)

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-12-13"`
Expected: `HTTP 200`, đúng việc #3, #5, #6

Run: `node scripts/try-request.js GET "/tasks?due_to=2026-12-10"`
Expected: `HTTP 200`, đúng việc #1, #2

Run: `node scripts/try-request.js GET "/tasks?assignee_id=2&due_from=2026-12-14&due_to=2026-12-20"`
Expected: `HTTP 200`, đúng việc #3

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-02-30"`
Expected: `HTTP 400`, `"code": "INVALID_QUERY"`

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-12-20&due_to=2026-12-14"`
Expected: `HTTP 400`, `"code": "INVALID_QUERY"`

Run: `node scripts/try-request.js GET "/tasks?due_to="`
Expected: `HTTP 400`, `"code": "INVALID_QUERY"`

- [ ] **Step 4: Dừng để đọc diff** (không commit)

### Task 6: Test tự động cho tìm kiếm và lọc

**Files:**
- Create: `test/task-search.test.js`

**Interfaces:**
- Consumes: `GET /tasks` với `q`, `assignee_id`, `due_from`, `due_to` (Task 2 đến Task 5); `startApp` của `test/test-helpers.js`.
- Produces: 4 test mới: tìm `q` (không dấu, chữ hoa, khoảng trắng thừa, rỗng, không kết quả); lọc `assignee_id`; lọc hạn (việc không hạn bị loại, tính hai mốc); lỗi 400 `INVALID_QUERY` (tham số lạ, `assignee_id=abc`, ngày sai, mốc đầu sau mốc cuối).

- [ ] **Step 1: Viết `test/task-search.test.js` dùng `startApp({ tasks })` với dữ liệu riêng, không đọc `data/`**
- [ ] **Step 2: Kiểm bằng lệnh**

Run: `node --test test/task-search.test.js`
Expected: `# pass 4`, `# fail 0`

- [ ] **Step 3: Dừng để đọc diff** (không commit)

### Task 7: Ghi tham số mới vào docs/api.md và chạy lệnh kiểm của nhóm

**Files:**
- Modify: `docs/api.md`

**Interfaces:**
- Consumes: tên tham số và mã lỗi đã làm ở Task 2 đến Task 5; test của Task 6.
- Produces: dòng `GET /tasks` trong `docs/api.md` nêu `q`, `assignee_id`, `done`, `due_from`, `due_to` và 400 `INVALID_QUERY` cho tham số lạ, giá trị sai.

- [ ] **Step 1: Sửa cột "Trả về" của dòng `GET /tasks` trong `docs/api.md`**
- [ ] **Step 2: Kiểm bằng lệnh**

Run: `git diff --stat -- docs/api.md`
Expected: `docs/api.md | 2 +-` (chỉ đổi một dòng)

Run: `npm run check`
Expected: `Kiểm tên: 0 lỗi.`, `# pass 10`, `# fail 0`

Run: `git status --short data/ scripts/ tools/ package.json`
Expected: không in gì

- [ ] **Step 3: Dừng để đọc diff** (không commit)
