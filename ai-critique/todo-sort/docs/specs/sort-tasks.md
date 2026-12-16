# Spec: sắp xếp danh sách việc (GET /tasks)

Ngày: 16/12/2026 · Người viết: agent (Antigravity, sau buổi hỏi đáp) · Người duyệt: Nam · Trạng thái: đã soát, sửa (chờ Nam duyệt lại)
Yêu cầu gốc của chị Linh: "Danh sách việc trên app nên xếp được theo hạn, việc gần hạn lên đầu; cho chọn xếp theo tên nữa. Thêm sắp xếp cho GET /tasks."

## User story
Là người dùng app di động của nhóm, mình muốn xếp danh sách việc theo hạn hoặc theo tên, để thấy việc gấp lên đầu và tìm việc theo tên cho nhanh.

## Tiêu chí chấp nhận
Chạy ở thư mục repo, dữ liệu là `data/tasks.json` hiện có (việc #1 đến #6). Mỗi tiêu chí: lệnh → mã HTTP → các việc trả về theo thứ tự (hoặc mã lỗi).
1. Xếp theo hạn, hạn sớm trước: `node scripts/try-request.js GET "/tasks?sort=due_date"` → HTTP 200, đủ 6 việc theo thứ tự #1, #2, #5, #3, #6, #4 (việc #4 chưa đặt hạn ở cuối).
2. Xếp theo hạn, hạn muộn trước: `node scripts/try-request.js GET "/tasks?sort=-due_date"` → HTTP 200, đủ 6 việc theo thứ tự #6, #3, #5, #2, #1, #4 (việc chưa đặt hạn vẫn ở cuối; đề xuất của người soát, chờ chị Linh duyệt).
3. Xếp theo tên: `node scripts/try-request.js GET "/tasks?sort=title"` → HTTP 200, đủ 6 việc theo thứ tự #2, #1, #4, #3, #5, #6 (theo bảng chữ cái tiếng Việt: "Đặt" đứng sau "Duyệt", trước "Gửi").
4. Xếp theo hạn kèm `done=false` như app hay gọi: `node scripts/try-request.js GET "/tasks?done=false&sort=due_date"` → HTTP 200, đúng 5 việc theo thứ tự #2, #5, #3, #6, #4.
5. Không gửi `sort`: `node scripts/try-request.js GET /tasks` → HTTP 200, như hiện nay, việc #1 đến #6 theo số việc.
6. Giá trị `sort` không hỗ trợ: `node scripts/try-request.js GET "/tasks?sort=priority"` → HTTP 400, mã lỗi `INVALID_QUERY` (như `done=maybe`).
7. `sort` rỗng: `node scripts/try-request.js GET "/tasks?sort="` → HTTP 400, mã lỗi `INVALID_QUERY`.
8. `done` sai vẫn báo lỗi khi có `sort`: `node scripts/try-request.js GET "/tasks?done=maybe&sort=due_date"` → HTTP 400, mã lỗi `INVALID_QUERY`.
9. Xếp theo tên ngược (Hà: "dấu trừ là xếp ngược"): `node scripts/try-request.js GET "/tasks?sort=-title"` → HTTP 200, đủ 6 việc theo thứ tự #6, #5, #3, #4, #1, #2 (đề xuất của người soát, chờ chị Linh duyệt).
10. Gửi `sort` hai lần: `node scripts/try-request.js GET "/tasks?sort=due_date&sort=title"` → HTTP 400, mã lỗi `INVALID_QUERY` (không đoán app muốn giá trị nào; đề xuất của người soát, chờ chị Linh duyệt).
11. Không ảnh hưởng phần cũ: `npm run check` → `Kiểm tên: 0 lỗi.`, test qua hết; `git status --short data/` không in gì.

## Ngoài phạm vi
- Chia trang danh sách.
- Xếp theo nhiều trường cùng lúc, theo người phụ trách.
- Lưu lựa chọn xếp của từng người dùng.
- Giao diện nút xếp trên app (việc của Hà).

## Cách xếp đã chốt
- Tham số `sort` nhận bốn giá trị: `due_date`, `-due_date`, `title`, `-title` (dấu trừ là xếp ngược, lời Hà; `-title` là đề xuất của người soát, chờ chị Linh duyệt).
- Gửi `sort` nhiều lần thì trả 400 `INVALID_QUERY` (đề xuất của người soát, chờ chị Linh duyệt).
- Không gửi `sort` thì giữ thứ tự như hiện nay (lời chị Linh).
- `sort` có giá trị khác bốn giá trị trên (kể cả rỗng) thì trả 400 `INVALID_QUERY`, như `done=maybe` (lời Hà: "Gửi sort sai thì báo lỗi như done=maybe giúp mình").
- Việc chưa đặt hạn (`due_date: null`) luôn đứng cuối khi xếp theo hạn, cả khi xếp ngược: việc không có hạn không phải việc gấp (đề xuất của người soát, chờ chị Linh duyệt).
- Hai việc cùng hạn hoặc cùng tên giữ thứ tự theo số việc (xếp ổn định).
- Xếp theo tên dùng thứ tự chữ cái tiếng Việt (`localeCompare` với `'vi'`), không so mã ký tự: so mã ký tự đặt "Đ" sau "V".
- `sort` dùng chung với `done`: lọc theo `done` trước rồi xếp.

## Ràng buộc (từ AGENTS.md)
Tham số viết snake_case; lỗi trả bằng `sendError` với mã có sẵn; dùng hàm có sẵn trong `src/utils/`; cập nhật dòng `GET /tasks` trong `docs/api.md`; không sửa `data/`, test có sẵn; không cài gói npm.

## Các cách đã cân nhắc
- Chọn: thêm tham số `sort` vào `GET /tasks`. App đang gọi đúng đường này.
- Bỏ: app tự xếp sau khi tải danh sách. Mỗi màn hình phải tự viết lại cách xếp.
