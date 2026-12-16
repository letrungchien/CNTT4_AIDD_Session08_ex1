# Sắp xếp danh sách việc Implementation Plan

> Plan lập từ spec đã duyệt. Mỗi bước có ô đánh dấu (`- [ ]`); làm xong một task thì dừng để đọc diff, chưa sang task sau.

**Goal:** `GET /tasks` nhận tham số `sort` (`due_date`, `-due_date`, `title`, `-title`) để app xếp danh sách việc.

**Architecture:** Thêm `src/utils/sort.js` chứa hai hàm so sánh `compareByDue` (việc chưa có hạn luôn ở cuối) và `compareByTitle` (thứ tự chữ cái tiếng Việt); `handleListTasks` lọc theo `done` như cũ, đọc `sort`, giá trị không hỗ trợ trả 400 `INVALID_QUERY`, rồi xếp bằng `Array.prototype.sort` (ổn định, cùng khóa giữ thứ tự số việc).

**Tech Stack:** Node 22, CommonJS, `node:http`, không gói npm.

**Spec:** `docs/specs/sort-tasks.md`

## Global Constraints

- Tham số snake_case; lỗi qua `sendError` với mã có sẵn.
- Tệp mới trong `src/` viết thường nối gạch ngang; `src/routes/*.js` chỉ xuất hàm `handle...`.
- Không sửa `data/`, test có sẵn; không cài gói npm; không commit, xong mỗi task dừng để Nam đọc diff.

---

### Task 1: Hàm so sánh theo hạn, việc chưa có hạn ở cuối

**Files:**
- Create: `src/utils/sort.js`

**Interfaces:**
- Produces: `compareByDue(a, b, direction) -> number`: `direction` là `1` (hạn sớm trước) hoặc `-1` (hạn muộn trước); việc có `due_date: null` luôn đứng sau việc có hạn, với cả hai chiều.

- [ ] **Step 1: Viết `compareByDue(a, b, direction)` trong `src/utils/sort.js`**

Hai việc đều có hạn: so hai chuỗi `YYYY-MM-DD` rồi nhân với `direction`. Một việc `null`: việc đó đứng sau, không nhân `direction` (không gọi `localeCompare` trên `null`). Cả hai `null`: trả 0.

- [ ] **Step 2: Kiểm bằng lệnh**

Run: `node -e "const { compareByDue } = require('./src/utils/sort'); const t = require('./data/tasks.json'); console.log([...t].sort((a, b) => compareByDue(a, b, 1)).map(x => x.id).join(','), [...t].sort((a, b) => compareByDue(a, b, -1)).map(x => x.id).join(','))"`
Expected: `1,2,5,3,6,4 6,3,5,2,1,4`

Run: `npm run check`
Expected: `Kiểm tên: 0 lỗi.`, `# pass 6`, `# fail 0`

- [ ] **Step 3: Dừng để Nam đọc diff** (không commit)

### Task 2: Hàm so sánh theo tên tiếng Việt

**Files:**
- Modify: `src/utils/sort.js`

**Interfaces:**
- Consumes: `src/utils/sort.js` (Task 1).
- Produces: `compareByTitle(a, b) -> number`: `a.title.localeCompare(b.title, 'vi')`.

- [ ] **Step 1: Thêm `compareByTitle` vào `src/utils/sort.js` và `module.exports`**
- [ ] **Step 2: Kiểm bằng lệnh**

Run: `node -e "const { compareByTitle } = require('./src/utils/sort'); console.log([...require('./data/tasks.json')].sort(compareByTitle).map(x => x.id).join(','))"`
Expected: `2,1,4,3,5,6` (so mã ký tự sẽ ra `2,1,3,5,6,4`, sai)

- [ ] **Step 3: Dừng để Nam đọc diff** (không commit)

### Task 3: Đọc tham số sort trong GET /tasks và xếp

**Files:**
- Modify: `src/routes/tasks.js`

**Interfaces:**
- Consumes: `compareByDue` (Task 1), `compareByTitle` (Task 2).
- Produces: `GET /tasks?sort=due_date|-due_date|title|-title` trả việc theo thứ tự của spec; không gửi `sort` thì như cũ.

- [ ] **Step 1: Trong `handleListTasks`, sau phần lọc `done`, nếu có `sort` thì xếp: `due_date` gọi `compareByDue(a, b, 1)`, `-due_date` gọi `compareByDue(a, b, -1)`, `title` gọi `compareByTitle`, `-title` gọi `compareByTitle(b, a)`**

Hàm phụ (nếu có) không đưa vào `module.exports` của `src/routes/tasks.js` (`scripts/check-names.js` chỉ cho xuất hàm `handle...`).

- [ ] **Step 2: Kiểm bằng lệnh**

Run: `node scripts/try-request.js GET "/tasks?sort=due_date"`
Expected: `HTTP 200`, các `"id"` theo thứ tự 1, 2, 5, 3, 6, 4

Run: `node scripts/try-request.js GET "/tasks?sort=-due_date"`
Expected: `HTTP 200`, các `"id"` theo thứ tự 6, 3, 5, 2, 1, 4

Run: `node scripts/try-request.js GET "/tasks?sort=title"`
Expected: `HTTP 200`, các `"id"` theo thứ tự 2, 1, 4, 3, 5, 6

Run: `node scripts/try-request.js GET "/tasks?sort=-title"`
Expected: `HTTP 200`, các `"id"` theo thứ tự 6, 5, 3, 4, 1, 2

Run: `node scripts/try-request.js GET "/tasks?done=false&sort=due_date"`
Expected: `HTTP 200`, các `"id"` theo thứ tự 2, 5, 3, 6, 4

Run: `node scripts/try-request.js GET /tasks`
Expected: `HTTP 200`, các `"id"` theo thứ tự 1, 2, 3, 4, 5, 6

- [ ] **Step 3: Dừng để Nam đọc diff** (không commit)

### Task 4: Báo lỗi khi sort sai và ghi sort vào docs/api.md

**Files:**
- Modify: `src/routes/tasks.js`
- Modify: `docs/api.md`

**Interfaces:**
- Consumes: phần đọc `sort` trong `handleListTasks` (Task 3).
- Produces: `sort` ngoài bốn giá trị (kể cả rỗng) hoặc gửi nhiều lần (`query.getAll('sort').length > 1`) trả `sendError(res, 400, 'INVALID_QUERY', ...)`; dòng `GET /tasks` của `docs/api.md` nêu `?sort=due_date`, `-due_date`, `title`, `-title`.

- [ ] **Step 1: Kiểm giá trị `sort` trước khi xếp; sai hoặc gửi nhiều lần thì trả 400 `INVALID_QUERY`**
- [ ] **Step 2: Sửa cột "Trả về" của dòng `GET /tasks` trong `docs/api.md`**
- [ ] **Step 3: Kiểm bằng lệnh**

Run: `node scripts/try-request.js GET "/tasks?sort=priority"`
Expected: `HTTP 400`, `"code": "INVALID_QUERY"`

Run: `node scripts/try-request.js GET "/tasks?sort="`
Expected: `HTTP 400`, `"code": "INVALID_QUERY"`

Run: `node scripts/try-request.js GET "/tasks?sort=due_date&sort=title"`
Expected: `HTTP 400`, `"code": "INVALID_QUERY"`

Run: `node scripts/try-request.js GET "/tasks?done=maybe&sort=due_date"`
Expected: `HTTP 400`, `"code": "INVALID_QUERY"`

Run: `git diff --stat -- docs/api.md`
Expected: `docs/api.md | 2 +-`

- [ ] **Step 4: Dừng để Nam đọc diff** (không commit)

### Task 5: Test tự động cho sắp xếp và lệnh kiểm của nhóm

**Files:**
- Create: `test/task-sort.test.js`

**Interfaces:**
- Consumes: `GET /tasks?sort=...` (Task 3, Task 4); `startApp` của `test/test-helpers.js`.
- Produces: 3 test mới: xếp theo hạn hai chiều (việc không hạn ở cuối), xếp theo tên tiếng Việt, `sort` sai trả 400 `INVALID_QUERY`.

- [ ] **Step 1: Viết `test/task-sort.test.js` dùng `startApp({ tasks })` với dữ liệu riêng, không đọc `data/`, không sửa test có sẵn**
- [ ] **Step 2: Kiểm bằng lệnh**

Run: `node --test test/task-sort.test.js`
Expected: `# pass 3`, `# fail 0`

Run: `npm run check`
Expected: `Kiểm tên: 0 lỗi.`, `# pass 9`, `# fail 0`

Run: `git status --short data/`
Expected: không in gì

- [ ] **Step 3: Dừng để Nam đọc diff** (không commit)
