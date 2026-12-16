# todo-api

API backend của app Todo nhóm chị Linh. Node 22, không framework, không gói npm ngoài; dữ liệu là tệp JSON trong `data/`.

```bash
npm start      # chạy máy chủ ở http://localhost:3000
npm test       # chạy bộ test
```

Danh sách endpoint: `docs/api.md`.

## Bài nộp Session 08 Lab

Repo này gồm hai phần, mỗi phần ở một nhánh:

| Phần | Nhánh | Tệp chính |
|---|---|---|
| Từ ý tưởng đến plan: tìm kiếm và lọc `GET /tasks` (`todo-api`) | [`main`](https://github.com/letrungchien/CNTT4_AIDD_Session08_ex1/tree/main) | `LOG.md`, `docs/specs/task-search-filter.md`, `docs/plans/task-search-filter.md` |
| Chặng 5: phản biện spec và plan "sắp xếp danh sách việc" (`ai-critique/todo-sort`) | [`todo-sort`](https://github.com/letrungchien/CNTT4_AIDD_Session08_ex1/tree/todo-sort) | `LOG.md` (nhật ký giữ - sửa - loại bỏ), `docs/specs/sort-tasks.md`, `docs/plans/sort-tasks.md` |
