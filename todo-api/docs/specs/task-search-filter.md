# Spec: tìm kiếm và lọc danh sách việc (GET /tasks)

Ngày: 16/12/2026 · Người viết: agent (Claude Code, sau buổi hỏi đáp) · Người duyệt: người học · Trạng thái: đã duyệt
Yêu cầu gốc của chị Linh: "Hà cần tìm kiếm và lọc danh sách việc trên app. Thêm tìm kiếm và lọc cho GET /tasks."

## User story
Là Hà, người làm app di động của nhóm, mình muốn `GET /tasks` tìm được việc theo một phần tên (gõ không dấu, sai hoa thường, thừa dấu cách vẫn ra) và lọc theo người phụ trách, trạng thái xong và khoảng hạn, để màn hình "Việc của nhóm" hiện đúng những việc người dùng cần và chị Linh xem được việc của từng người có hạn trong tuần khi họp sáng thứ Hai.

## Tham số mới của GET /tasks
- `q`: một phần tên việc. So không phân biệt hoa thường, bỏ dấu tiếng Việt (đ/Đ thành d), bỏ khoảng trắng đầu cuối và gộp khoảng trắng giữa; `q` rỗng hoặc chỉ có dấu cách thì như không gửi.
- `assignee_id`: số nguyên dương, số của thành viên phụ trách.
- `done`: `true` hoặc `false`, giữ như hiện nay.
- `due_from`, `due_to`: ngày dạng `YYYY-MM-DD`, tính cả hai mốc; khi có một trong hai, việc chưa đặt hạn (`due_date: null`) không được trả.
- Gửi nhiều tham số thì việc trả về thỏa tất cả. Thứ tự như danh sách hiện nay (theo số việc). Phản hồi vẫn là mảng việc đủ các trường.

## Tiêu chí chấp nhận
Chạy ở thư mục repo, dữ liệu là `data/tasks.json` hiện có (việc #1 đến #6). Mỗi tiêu chí: lệnh → mã HTTP → các việc trả về (hoặc mã lỗi).
1. Tìm một phần tên có dấu: `node scripts/try-request.js GET "/tasks?q=báo cáo"` → HTTP 200, đúng việc #3.
2. Tìm gõ không dấu: `node scripts/try-request.js GET "/tasks?q=dang nhap"` → HTTP 200, đúng việc #1, #5.
3. Tìm chữ hoa (Caps Lock): `node scripts/try-request.js GET "/tasks?q=ĐĂNG NHẬP"` → HTTP 200, đúng việc #1, #5.
4. Thừa khoảng trắng ở đầu, cuối và giữa: `node scripts/try-request.js GET "/tasks?q=%20%20dang%20%20%20nhap%20"` (dấu cách viết `%20`: dấu cách thật ở cuối địa chỉ bị `URL` cắt mất) → HTTP 200, đúng việc #1, #5.
5. Tham số `q` rỗng: `node scripts/try-request.js GET "/tasks?q="` → HTTP 200, đủ 6 việc #1, #2, #3, #4, #5, #6 như không tìm.
6. Tham số `q` chỉ có dấu cách: `node scripts/try-request.js GET "/tasks?q=%20%20%20"` (ba dấu cách viết `%20`; gõ `q=   ` thì `URL` cắt thành `q=`, trùng tiêu chí 5) → HTTP 200, đủ 6 việc #1 đến #6.
7. Không có kết quả: `node scripts/try-request.js GET "/tasks?q=xyz"` → HTTP 200, mảng rỗng `[]`.
8. Lọc theo người phụ trách: `node scripts/try-request.js GET "/tasks?assignee_id=3"` → HTTP 200, đúng việc #1, #5.
9. Người phụ trách không có trong nhóm: `node scripts/try-request.js GET "/tasks?assignee_id=9"` → HTTP 200, mảng rỗng `[]`.
10. Lọc theo hạn trong tuần họp (thứ Hai 14/12 đến Chủ nhật 20/12, tính cả hai mốc, việc #4 không có hạn bị loại): `node scripts/try-request.js GET "/tasks?due_from=2026-12-14&due_to=2026-12-20"` → HTTP 200, đúng việc #3, #6.
11. Chỉ có mốc đầu: `node scripts/try-request.js GET "/tasks?due_from=2026-12-13"` → HTTP 200, đúng việc #3, #5, #6.
12. Chỉ có mốc cuối: `node scripts/try-request.js GET "/tasks?due_to=2026-12-10"` → HTTP 200, đúng việc #1, #2.
13. Kết hợp người phụ trách và hạn trong tuần (việc của Nam cho buổi họp): `node scripts/try-request.js GET "/tasks?assignee_id=2&due_from=2026-12-14&due_to=2026-12-20"` → HTTP 200, đúng việc #3.
14. Kết hợp tìm và trạng thái: `node scripts/try-request.js GET "/tasks?q=dang nhap&done=false"` → HTTP 200, đúng việc #5.
15. Kết hợp người phụ trách và trạng thái: `node scripts/try-request.js GET "/tasks?assignee_id=2&done=false"` → HTTP 200, đúng việc #2, #3.
16. Tham số lạ (không hỗ trợ, gõ nhầm tên): `node scripts/try-request.js GET "/tasks?search=demo"` → HTTP 400, mã lỗi `INVALID_QUERY`.
17. Tham số lạ gõ nhầm tên bộ lọc: `node scripts/try-request.js GET "/tasks?assignee=2"` → HTTP 400, mã lỗi `INVALID_QUERY`.
18. `assignee_id` không phải số nguyên dương: `node scripts/try-request.js GET "/tasks?assignee_id=abc"` → HTTP 400, mã lỗi `INVALID_QUERY`.
19. Ngày không có thật: `node scripts/try-request.js GET "/tasks?due_from=2026-02-30"` → HTTP 400, mã lỗi `INVALID_QUERY`.
20. Mốc đầu sau mốc cuối: `node scripts/try-request.js GET "/tasks?due_from=2026-12-20&due_to=2026-12-14"` → HTTP 400, mã lỗi `INVALID_QUERY`.
21. `assignee_id` rỗng: `node scripts/try-request.js GET "/tasks?assignee_id="` → HTTP 400, mã lỗi `INVALID_QUERY`.
22. Ngày rỗng: `node scripts/try-request.js GET "/tasks?due_to="` → HTTP 400, mã lỗi `INVALID_QUERY`.
23. Phần cũ của `done` không đổi: `node scripts/try-request.js GET "/tasks?done=maybe"` → HTTP 400, mã lỗi `INVALID_QUERY`.
24. Không gửi tham số: `node scripts/try-request.js GET /tasks` → HTTP 200, đủ 6 việc #1 đến #6 theo số việc, như hiện nay.
25. Không ảnh hưởng phần cũ: `npm run check` → in `Kiểm tên: 0 lỗi.`, test qua hết (`# fail 0`); `git status --short data/` không in gì.

## Ngoài phạm vi
- Tìm theo tên người phụ trách (lời chị Linh: để lần sau).
- Sắp xếp và chia trang danh sách (lời chị Linh: lần này chưa cần).
- Tìm trong trường khác ngoài tên việc.
- Mã lỗi mới (dùng lại `INVALID_QUERY`; mã mới phải hỏi Bình).
- Giao diện ô tìm và nút lọc trên app (việc của Hà).

## Ràng buộc (từ AGENTS.md)
Tham số viết snake_case; lỗi trả bằng `sendError` với mã có sẵn; tìm trong `src/utils/` trước khi viết hàm mới (`isValidDate`, `parseFlag`, `parseId` đã có); thêm tham số vào dòng `GET /tasks` của `docs/api.md`; không sửa `data/`, `scripts/`, test có sẵn (test mới tạo tệp mới trong `test/`); không cài gói npm.

## Các cách đã cân nhắc
- Chọn: thêm tham số vào `GET /tasks`, lọc trong `handleListTasks`. App đang gọi đúng đường này.
- Bỏ: route mới `GET /tasks/search`. Thêm một dòng hợp đồng với app mà không được gì.
- Bỏ: app tải cả danh sách rồi tự lọc. Mỗi màn hình phải tự viết lại cách bỏ dấu, lọc hạn.
