# Nhật ký: từ ý tưởng đến plan cho tính năng tìm kiếm và lọc

Mức AI thực tế: AI-2 ở mọi chặng, kể cả duyệt spec và plan. Bài làm hoàn toàn bằng Claude Code (Opus 5.5), không dùng Antigravity.

- Họ tên: Lê Trung Chiến
- Lớp: CNTT4
- Bản Antigravity (ghi như IDE hiển thị ở mục thông tin phiên bản; không thấy thì ghi "không thấy"): không thấy (phiên này không chạy trong Antigravity mà dùng Claude Code, model Opus 5.5, trong ứng dụng Claude desktop)
- Preset quyền đang dùng (Request Review, Auto hoặc Turbo): Auto (chế độ auto của Claude Code; Antigravity không dùng nên không có preset của Antigravity)
- Ngày làm: 16/12/2026

Ghi chú trung thực: người học giao toàn bộ bài cho Claude Code. Claude Code đóng vai agent (hỏi, đề xuất, viết spec và plan). Câu trả lời có nguồn "Lời chị Linh", "Lời Hà" được chép nguyên văn từ `starter/requester-notes.md` (agent không đọc tệp này khi đặt câu hỏi, chỉ tra khi cần trả lời). Câu có nguồn "Mình quyết" và "Đồng ý đề xuất" là quyết định được đưa ra thay người học, có ghi lý do; người học cần đọc lại và sửa nếu không đồng ý.

## 1. Nhật ký brainstorm

Mỗi lượt agent nhắn một dòng. Cột 2 chép nguyên văn câu hỏi của agent (câu có dấu hỏi) hoặc tóm tắt điều agent đề xuất, trình bày lại. Cột 3 ghi một trong năm loại: Câu mở, Lựa chọn, Cách làm, Trình bày lại, Khác (lời của agent không thuộc bốn loại đầu, ví dụ báo đã ghi spec). Cột 4 chép câu các bạn đã gửi. Cột 5 ghi một trong bốn nguồn: Lời chị Linh, Lời Hà (chép từ `requester-notes.md`), Mình quyết (kèm lý do ngắn), Đồng ý đề xuất.

Lượt 0 (người gửi): dán nguyên văn `starter/prompts/brainstorm.txt`. Agent đã đọc `AGENTS.md`, `docs/api.md`, `src/routes/tasks.js`, `src/utils/input.js`, `src/utils/date.js`, `data/tasks.json`, `data/members.json`, và chạy `node scripts/try-request.js GET "/tasks?q=dang"`: HTTP 200, trả đủ 6 việc (tham số lạ hiện bị lờ đi).

| Lượt | Agent hỏi hoặc đề xuất | Loại | Mình trả lời | Nguồn câu trả lời |
|---|---|---|---|---|
| 1 | "Hà sẽ dùng tìm kiếm và lọc ở màn hình nào, người dùng cần tìm việc để làm gì?" | Câu mở | "App sắp có màn hình 'Việc của nhóm' với một ô tìm việc và mấy nút lọc. Mình chỉ gọi API theo bảng trong `docs/api.md`, tên tham số các bạn đặt, nhớ ghi vào bảng đó." | Lời Hà |
| 2 | "Ô tìm tìm trong trường nào? (A) chỉ tên việc; (B) tên việc và tên người phụ trách. Mình khuyên A vì việc chỉ có `title` là chữ." | Lựa chọn | "Ô tìm chỉ tìm trong tên việc thôi. Tìm theo tên người phụ trách thì để lần sau." | Lời chị Linh |
| 3 | "So chữ trong ô tìm thế nào? (A) đúng từng chữ; (B) chứa một phần tên, không phân biệt hoa thường; (C) như B và bỏ dấu tiếng Việt, bỏ khoảng trắng thừa. Mình khuyên C." | Lựa chọn | "Ô tìm là tìm theo tên việc, gõ một phần tên là phải ra. Người dùng gõ trên điện thoại nên hay gõ không dấu ('dang nhap'), có lúc để Caps Lock, có lúc thừa dấu cách ở đầu, ở cuối hay giữa hai chữ." | Lời Hà |
| 4 | "Cần lọc theo những gì, và khi bật nhiều bộ lọc thì (A) thỏa tất cả hay (B) thỏa một trong số đó? Mình khuyên A." | Lựa chọn | "Nút lọc gồm: theo người phụ trách (app có sẵn số của từng thành viên), xong hay chưa xong (cái này API đã có rồi), và theo hạn 'từ ngày ... đến ngày ...'. Người dùng hay bật nhiều nút cùng lúc, kết quả phải thỏa hết các nút đang bật." | Lời Hà |
| 5 | "Khi lọc theo hạn, việc chưa đặt hạn (như việc #4) thì sao? (A) không trả; (B) vẫn trả. Mình khuyên A." | Lựa chọn | "Sáng thứ Hai chị họp nhóm, chị cần xem việc của từng người có hạn trong tuần đó. Việc chưa đặt hạn thì không tính là việc có hạn trong tuần." | Lời chị Linh |
| 6 | "Hai mốc 'từ ngày' và 'đến ngày' có tính chính ngày đó không? (A) tính cả hai đầu; (B) không tính. Mình khuyên A để lọc tuần 14/12 đến 20/12 ra cả việc hạn 14/12." | Lựa chọn | "A, tính cả hai đầu." | Mình quyết (chị Linh cần việc có hạn trong tuần, tính cả thứ Hai và Chủ nhật) |
| 7 | "Khi ô tìm bị xóa hết chữ, app có gửi tham số rỗng không, và server nên làm gì? (A) như chưa tìm; (B) báo lỗi 400." | Lựa chọn | "Khi người dùng xóa hết chữ trong ô tìm, app vẫn gửi tham số tìm với giá trị rỗng. Lúc đó hiện cả danh sách như chưa tìm." | Lời Hà |
| 8 | "Không tìm thấy việc nào thì trả gì? (A) 200 và mảng rỗng; (B) 404. Mình khuyên A." | Lựa chọn | "Không tìm thấy gì thì trả mảng rỗng, app tự hiện chữ 'Không tìm thấy việc nào'." | Lời Hà |
| 9 | "Gửi tham số server không biết (ví dụ gõ nhầm tên) thì sao? (A) lờ đi như bây giờ; (B) 400 `INVALID_QUERY`. Mình khuyên B." | Lựa chọn | "App rẽ nhánh theo mã lỗi như bây giờ (`done=maybe` đang trả 400 `INVALID_QUERY`). Hôm trước mình gõ nhầm tên tham số, server lờ đi, trả đủ cả danh sách, mình tưởng đã lọc. Gửi tham số mà server không hiểu thì báo lỗi giúp mình." | Lời Hà |
| 10 | "Phản hồi có cần đổi dạng không (thêm tổng số, bọc trong object)? Mình khuyên giữ nguyên mảng việc." | Lựa chọn | "Phản hồi giữ nguyên dạng như `GET /tasks` hiện nay (mảng việc, mỗi việc đủ các trường), app đang đọc đúng dạng đó." | Lời Hà |
| 11 | "Có cần sắp xếp hay chia trang kèm theo không? Nếu không, thứ tự kết quả là gì?" | Lựa chọn | "Lần này chưa cần sắp xếp hay chia trang. Thứ tự cứ như danh sách hiện nay." | Lời chị Linh |
| 12 | "Tên tham số: mình đề xuất `q` (ô tìm), `assignee_id`, `done` (giữ như cũ), `due_from`, `due_to` (snake_case theo AGENTS.md). Bạn đồng ý không?" | Lựa chọn | "Đồng ý." | Đồng ý đề xuất |
| 13 | "Giá trị sai (ngày không có thật, `assignee_id` không phải số nguyên dương, `due_from` sau `due_to`, `assignee_id` hay ngày để rỗng) trả mã nào? Mình đề xuất 400 `INVALID_QUERY` (mã đã có, không phải hỏi Bình); `assignee_id` là số nhưng không có thành viên đó thì 200 và mảng rỗng. Bạn đồng ý không?" | Lựa chọn | "Đồng ý cả hai ý." | Đồng ý đề xuất |
| 14 | Ba cách làm: (1) thêm tham số vào `GET /tasks`, lọc trong `handleListTasks`, hàm bỏ dấu đặt ở `src/utils/`; (2) thêm route mới `GET /tasks/search`; (3) app tải cả danh sách rồi tự lọc. Đề xuất (1): Hà chỉ gọi `GET /tasks`, không thêm route, dữ liệu ít. | Cách làm | "Chọn (1)." | Đồng ý đề xuất |
| 15 | Trình bày lại phần 1 (tham số và cách so chữ: `q` chứa một phần tên, bỏ dấu, không phân biệt hoa thường, gộp khoảng trắng; `q` rỗng như chưa tìm; các bộ lọc thỏa cùng lúc; hạn tính cả hai đầu, việc không hạn bị loại). "Điều gì sai hoặc còn thiếu?" | Trình bày lại | "Đúng. Thêm: `q` chỉ toàn dấu cách cũng coi như rỗng." | Mình quyết (bỏ khoảng trắng thừa thì chuỗi chỉ có dấu cách thành rỗng, giống trường hợp Hà nói) |
| 16 | Trình bày lại phần 2 (lỗi và phần giữ nguyên: tham số lạ, giá trị sai trả 400 `INVALID_QUERY`; `done` giữ như cũ; thứ tự như hiện nay; phản hồi là mảng việc; thêm dòng vào `docs/api.md`). "Điều gì sai hoặc còn thiếu?" | Trình bày lại | "Đúng, ghi spec đi." | Đồng ý đề xuất |
| 17 | Báo đã ghi `docs/specs/task-search-filter.md`, dừng, chưa lập plan. | Khác | "Ok, mình duyệt spec." | Mình quyết (duyệt spec trước khi lập plan, theo đề) |

## 2. Quyết định đã chốt

Mỗi quyết định một gạch đầu dòng, ghi kèm nguồn trong ngoặc (lời chị Linh, lời Hà, mình quyết, đề xuất của agent mình đồng ý). Ít nhất 5 quyết định.

- Ô tìm `q` chỉ tìm trong tên việc, gõ một phần tên là ra; không tìm theo tên người phụ trách (lời chị Linh, lời Hà).
- So chữ không phân biệt hoa thường, bỏ dấu tiếng Việt (kể cả đ/Đ), bỏ khoảng trắng đầu cuối và gộp khoảng trắng giữa (lời Hà).
- Lọc theo `assignee_id`, `done` (giữ như cũ), `due_from`, `due_to`; bật nhiều bộ lọc thì kết quả thỏa tất cả (lời Hà).
- Lọc theo hạn tính cả hai mốc; việc chưa đặt hạn không được trả khi có `due_from` hoặc `due_to` (lời chị Linh; tính hai đầu: mình quyết).
- `q` rỗng hoặc chỉ có dấu cách thì trả cả danh sách như chưa tìm (lời Hà; phần chỉ có dấu cách: mình quyết).
- Không có việc nào khớp thì HTTP 200 và mảng rỗng `[]` (lời Hà).
- Tham số lạ và giá trị sai trả 400 `INVALID_QUERY`, dùng lại mã có sẵn; `assignee_id` không có thành viên thì 200 và mảng rỗng (lời Hà; mã lỗi: đề xuất của agent mình đồng ý).
- Phản hồi giữ nguyên dạng mảng việc, thứ tự như danh sách hiện nay; không sắp xếp, không chia trang (lời Hà, lời chị Linh).
- Cách làm: thêm tham số vào `GET /tasks`, không thêm route mới; thêm dòng tham số vào `docs/api.md` (đề xuất của agent mình đồng ý).

## 3. Duyệt spec

- Tên tệp spec: docs/specs/task-search-filter.md
- `node check.mjs spec todo-api/docs/specs/task-search-filter.md` lần đầu (bản agent viết): Kết quả: 5/7 mục đạt. Chưa đạt "mỗi tiêu chí có lệnh và kết quả mong đợi" (tiêu chí 5, 6, 8, 10 ghi "cả danh sách", "không có việc nào", "các việc có hạn trong tuần", "báo lỗi") và "có tiêu chí cho đầu vào sai (mã 400 và mã lỗi)".
- Điều đã sửa khi duyệt (nhờ agent sửa hay tự sửa tay, sửa gì): nhờ agent sửa. Mỗi tiêu chí ghi đúng số việc (#n), mảng rỗng `[]` hoặc HTTP 400 `INVALID_QUERY`; thêm mục "Tham số mới của GET /tasks"; thêm tiêu chí: `q` chỉ có dấu cách, `assignee_id` không có trong nhóm, chỉ một mốc hạn, việc của Nam trong tuần họp, gõ nhầm `assignee`, `assignee_id=abc`, ngày 2026-02-30, mốc đầu sau mốc cuối, `done=maybe` giữ như cũ, không gửi tham số; tiêu chí `npm run check` ghi rõ `Kiểm tên: 0 lỗi.`, `# fail 0` và `git status --short data/` không in gì; thêm Ngoài phạm vi, Ràng buộc, Các cách đã cân nhắc. Kết quả mong đợi của từng tiêu chí đã đối chiếu bằng tay với `data/tasks.json` (6 việc) và bằng một script mô phỏng đặt ngoài repo; các tiêu chí 21, 22, 23 chạy được ngay trên mã hiện có: `node scripts/try-request.js GET "/tasks?done=maybe"` → HTTP 400 `INVALID_QUERY`, `npm run check` → `Kiểm tên: 0 lỗi.`, `# pass 6`, `# fail 0`.
- `node check.mjs spec todo-api/docs/specs/task-search-filter.md` sau khi sửa: Kết quả: 7/7 mục đạt (23 tiêu chí, đủ 7 loại trường hợp biên).

## 4. Lập plan

- Tên tệp plan: docs/plans/task-search-filter.md
- `node check.mjs plan todo-api/docs/plans/task-search-filter.md todo-api/docs/specs/task-search-filter.md`: Kết quả: 7/7 mục đạt (7 task, mỗi task có Run: và Expected:, 21/21 tiêu chí có truy vấn của spec có lệnh kiểm trong plan).
- Điều thấy khi đọc plan (task nào to, task nào thiếu lệnh kiểm, đã xử lý thế nào): gửi nguyên văn `starter/prompts/plan.txt` trong hội thoại mới. Plan chia 7 task theo thứ tự phụ thuộc: hàm `foldText` (Task 1) trước khi dùng ở `q` (Task 3); kiểm tên tham số (Task 2) trước các bộ lọc mới; test tự động (Task 6) sau khi có đủ bộ lọc; `docs/api.md` và `npm run check` ở cuối (Task 7). Không task nào làm cả tính năng một lần; task lớn nhất là Task 3 (8 lệnh kiểm, cùng một bộ lọc `q`) nên giữ nguyên. Đã soát: số `# pass` ở Task 1 là 6 (chưa có test mới), ở Task 7 là 10 (6 cũ + 4 test của Task 6); plan không có bước commit (AGENTS.md cấm agent commit); hàm phụ không xuất từ `src/routes/tasks.js` để `scripts/check-names.js` không báo lỗi. Không phải sửa gì sau khi đọc. Plan chưa được làm theo: buổi này chỉ làm spec và plan, `src/` và `test/` chưa đổi.

## Sửa sau khi chấm lại (commit riêng, sau commit Plan)

- Spec tiêu chí 4 và 6: dấu cách trong địa chỉ viết `%20`. Gõ dấu cách thật thì `URL` cắt dấu cách ở cuối, nên `q=   ` thành `q=` và tiêu chí 6 trùng tiêu chí 5. Kiểm: `node -e 'console.log(JSON.stringify(new URL("http://x/tasks?q=   ").searchParams.get("q")))'` in `""`; với `q=%20%20%20` thì `node scripts/try-request.js GET "/tasks?q=%20%20%20"` in dòng lệnh `GET /tasks?q=%20%20%20`.
- Spec thêm tiêu chí 21 (`assignee_id=` → 400 `INVALID_QUERY`) và 22 (`due_to=` → 400 `INVALID_QUERY`): đã chốt ở lượt 13 mà chưa có tiêu chí. Spec còn 25 tiêu chí.
- Plan: Task 3 dùng hai lệnh `%20` mới; Task 4 thêm lệnh `assignee_id=`, Consumes chỉ nhắc Task 2 (lọc người phụ trách không dùng gì của `q`); Task 5 thêm lệnh `due_to=`.

## 5. Số liệu

| Phần | Lượt gửi cho agent | Lần từ chối xin quyền | Agent có sửa src/ hay test/ không |
|---|---|---|---|
| Brainstorm | 19 (1 lời giao từ brainstorm.txt, 17 câu trả lời, 1 lần nhờ sửa spec) | 0 | Không |
| Plan | 1 (lời giao từ plan.txt) | 0 | Không |
