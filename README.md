# CNTT4 – AIDD Session 08 Lab (Bài tập 1)

Họ tên: Lê Trung Chiến · Lớp: CNTT4

| Thư mục | Nội dung | Tệp chính |
|---|---|---|
| [`todo-api`](todo-api) | Chặng 1–4: brainstorm → spec → plan cho tìm kiếm và lọc `GET /tasks` | `LOG.md`, `docs/specs/task-search-filter.md`, `docs/plans/task-search-filter.md` |
| [`ai-critique/todo-sort`](ai-critique/todo-sort) | Chặng 5: phản biện spec và plan "sắp xếp danh sách việc" | `LOG.md` (nhật ký giữ - sửa - loại bỏ), `docs/specs/sort-tasks.md`, `docs/plans/sort-tasks.md` |

Lịch sử commit của từng thư mục được giữ nguyên (gộp bằng `git subtree`), xem bằng `git log -- todo-api` hoặc `git log -- ai-critique/todo-sort`.

Kết quả tự kiểm trên hai repo gốc: `node check.mjs todo-api` → 31/31 mục đạt; `node check.mjs critique ai-critique/todo-sort` → 24/24 mục đạt.
