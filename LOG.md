# Nhật ký phản biện: spec và plan "sắp xếp danh sách việc"

Mức AI: AI-0 (tự làm, không hỏi AI, không mở Antigravity).

Ghi chú trung thực: người học giao bài này cho Claude Code (Opus 5.5). Phần soát, sửa và nhật ký dưới đây do Claude Code làm, nên thực tế đây không phải mức AI-0; người học cần đọc lại từng dòng trước khi nộp.

- Họ tên: (người học tự điền)
- Lớp: CNTT4 (người học kiểm lại)
- Agent báo (chép một câu từ `agent-session.txt`): "Plan có 3 task, đã đối chiếu spec: mọi tiêu chí đều có task làm."
- Số tiêu chí của spec trước khi sửa: 5
- Số task của plan trước khi sửa: 3
- `node ../../check.mjs critique .` trước khi sửa (dòng "Kết quả"): Kết quả: 12/18 mục đạt.
- `node ../../check.mjs critique .` sau khi sửa (dòng "Kết quả"): Kết quả: 24/24 mục đạt.

Mỗi dòng là một chỗ trong spec hoặc plan của agent mà bạn đã soát. Ít nhất 6 dòng, trong đó ít nhất 2 dòng "Giữ".
Cột "Nguồn" ghi điều đã cho bạn thấy chỗ này, một trong bốn chữ: Dữ liệu (đọc `data/tasks.json` hoặc chạy `try-request.js` trên mã hiện có), Mã (đọc mã có sẵn trong `src/`, `git grep`), Yêu cầu (lời chị Linh, Hà trong `linh-request.txt`, `agent-session.txt`), Đối chiếu (so spec với plan, so plan với chính nó). Phải có đủ ba nguồn Dữ liệu, Mã, Đối chiếu.
Cột "Quyết định" ghi một trong ba chữ: Giữ, Sửa, Loại bỏ. Cột "Bằng chứng" ghi lệnh đã chạy (trong dấu backtick) và kết quả đọc được.

Số dòng ở cột 1 là số dòng trong bản của agent (commit `f476d44`).

| Chỗ trong tài liệu (tệp, dòng) | Nguồn | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|---|
| spec dòng 7 (User story) | Yêu cầu | Giữ | Đủ ba ý: ai, muốn gì, để làm gì; khớp lời chị Linh "việc gần hạn lên đầu" | `sed -n 7p docs/specs/sort-tasks.md` |
| spec dòng 11 và 12 (tiêu chí 1, 2: xếp theo hạn) | Dữ liệu | Sửa | Tiêu chí chỉ kể 5 việc, bỏ sót việc #4 có `due_date: null`; API vẫn trả đủ 6 việc nên không biết #4 đứng đâu. Đã ghi: việc chưa có hạn luôn ở cuối, cả khi xếp ngược; danh sách đủ 6 việc | `node -e "const t=require('./data/tasks.json');console.log(t.filter(x=>x.due_date===null).map(x=>x.id))"` in `[ 4 ]`; `node scripts/try-request.js GET "/tasks?sort=due_date"` trên mã hiện có trả 6 việc (id 1 đến 6) |
| spec dòng 13 (tiêu chí 3: xếp theo tên) | Dữ liệu | Sửa | Thứ tự #2, #1, #3, #5, #6, #4 là so mã ký tự ("Đ" U+0110 đứng sau "V"), không phải "tên từ A đến Z" như tiêu chí tự ghi. Theo chữ cái tiếng Việt, "Đặt phòng họp" đứng sau "Duyệt", trước "Gửi": #2, #1, #4, #3, #5, #6 | `node -e "const t=require('./data/tasks.json');console.log([...t].sort((a,b)=>a.title<b.title?-1:1).map(x=>x.id).join(','),[...t].sort((a,b)=>a.title.localeCompare(b.title,'vi')).map(x=>x.id).join(','))"` in `2,1,3,5,6,4 2,1,4,3,5,6` (so mã ký tự, rồi theo tiếng Việt) |
| spec mục Tiêu chí chấp nhận (thiếu tiêu chí `sort` sai) | Mã | Sửa | Hà dặn "Gửi sort sai thì báo lỗi như done=maybe" nhưng spec không có tiêu chí nào cho lỗi. Mã hiện có chỉ báo `INVALID_QUERY` cho `done`, còn `sort` lạ bị lờ đi. Thêm tiêu chí 6 (`sort=priority`), 7 (`sort=` rỗng), 8 (`done=maybe&sort=due_date`), đều 400 `INVALID_QUERY` | `git grep -n "INVALID_QUERY" -- src` chỉ ra `src/routes/tasks.js:11` (tham số done); `node scripts/try-request.js GET "/tasks?sort=xyz"` in `HTTP 200` |
| spec mục Tiêu chí chấp nhận (thiếu `done=false` kèm `sort`) | Yêu cầu | Sửa | Hà nói "App hay gọi kèm done=false" mà không tiêu chí nào gọi kèm. Thêm tiêu chí 4: `done=false&sort=due_date` → #2, #5, #3, #6, #4 | `grep -n "done=false" ../agent-session.txt` in dòng 9 |
| spec dòng 14 (tiêu chí 4 cũ: không gửi `sort`) | Dữ liệu | Giữ | Đúng với mã hiện có: không gửi `sort` thì thứ tự theo số việc | `node scripts/try-request.js GET /tasks` in `HTTP 200` và `"id"` 1, 2, 3, 4, 5, 6 theo thứ tự |
| spec dòng 15 (tiêu chí 5 cũ: `npm run check`) | Mã | Giữ | Lệnh có thật trong `package.json`, kết quả hiện tại khớp: kiểm tên 0 lỗi, 6 test qua | `npm run check` in `Kiểm tên: 0 lỗi.`, `# pass 6`, `# fail 0` |
| plan dòng 29 đến 36 (Task 1: `compareByDue` dùng `localeCompare`) | Mã | Sửa | `compareByDue` gọi `localeCompare` trên `due_date`, gặp việc #4 (`null`) sẽ lỗi; lệnh kiểm của Task 1 lọc `x.due_date` trước nên không lộ lỗi. Sửa: việc `null` luôn ở cuối, có tham số chiều xếp; lệnh kiểm chạy trên đủ 6 việc, mong đợi `1,2,5,3,6,4 6,3,5,2,1,4` | `node -e "try{null.localeCompare('2026-12-10')}catch(e){console.log(e.message)}"` in `Cannot read properties of null (reading 'localeCompare')` |
| plan dòng 54 (Task 2 Step 1: "xếp theo tên bằng phép so sánh chuỗi, xử lý các giá trị khác") | Đối chiếu | Sửa | So chuỗi ra thứ tự sai như dòng tiêu chí 3; "xử lý các giá trị khác" không nói trả gì. Tách thành Task 2 (`compareByTitle` dùng `localeCompare(..., 'vi')`), Task 3 (đọc `sort` và xếp), Task 4 (`sort` sai trả 400 `INVALID_QUERY`, sửa `docs/api.md`) | `git grep -n "phép so sánh chuỗi" f476d44 -- docs/plans/sort-tasks.md` in dòng 54 |
| plan dòng 58, 59 (Task 2: Expected "chạy ổn là xong") | Đối chiếu | Sửa | Expected mơ hồ, không so được; chỉ kiểm `sort=due_date`. Mỗi Run giờ có thứ tự id cụ thể cho cả 5 tiêu chí trả 200 và mã lỗi cho 3 tiêu chí 400 | `node ../../check.mjs critique .` trước khi sửa: Chưa đạt "không task nào kiểm bằng câu mơ hồ" |
| plan dòng 63 đến 68 (Task 3: "Kiểm tra lại toàn bộ") | Đối chiếu | Loại bỏ | Task không có lệnh Run, chỉ có "đảm bảo mọi thứ hoạt động đúng"; kiểm cả tính năng một lần. Thay bằng Task 5: test mới `test/task-sort.test.js` và `npm run check` có số `# pass 9` | `git grep -c "Run:" f476d44 -- docs/plans/sort-tasks.md` in `3` (hai ở Task 1, một ở Task 2; Task 3 không có dòng Run nào) |
| agent-session.txt (lời agent "mọi tiêu chí đều có task làm") so với plan | Đối chiếu | Sửa | Plan của agent chỉ có một lệnh `try-request.js` (`sort=due_date`); tiêu chí 2, 3, 4 không có lệnh kiểm nào. Bản sửa: 7/7 tiêu chí có truy vấn đều có lệnh kiểm trong plan | `node ../../check.mjs plan docs/plans/sort-tasks.md docs/specs/sort-tasks.md` sau khi sửa: Kết quả: 7/7 mục đạt (7/7 tiêu chí) |
| plan dòng 24 (Task 1 Files: Create `src/utils/sort.js`) | Mã | Giữ | Tên tệp hợp với luật đặt tên của nhóm trong `scripts/check-names.js` | `git grep -n "FILE = " scripts/check-names.js` in `/^[a-z]+(-[a-z]+)*\.js$/` |
| spec mục Tiêu chí chấp nhận (thiếu `-title`) | Yêu cầu | Sửa | Hà nói "dấu trừ là xếp ngược" cho cả tham số, mà spec chỉ có `-due_date`. Thêm tiêu chí 9: `sort=-title` → #6, #5, #3, #4, #1, #2; ghi "chờ chị Linh duyệt" vì chị Linh chưa nói có cần không | `node -e "const t=require('./data/tasks.json');console.log([...t].sort((a,b)=>-a.title.localeCompare(b.title,'vi')).map(x=>x.id).join(','))"` in `6,5,3,4,1,2` |
| spec mục Tiêu chí chấp nhận (gửi `sort` hai lần) | Mã | Sửa | `query.get('sort')` chỉ lấy giá trị đầu, gửi trùng sẽ bị lờ đi phần sau, đúng kiểu lỗi Hà than. Thêm tiêu chí 10: `sort=due_date&sort=title` → 400 `INVALID_QUERY`, chờ chị Linh duyệt; plan Task 4 thêm lệnh kiểm | `node -e "console.log(new URLSearchParams('sort=due_date&sort=title').get('sort'))"` in `due_date` |

Việc chờ chị Linh duyệt (đã ghi rõ trong spec): việc chưa có hạn đứng cuối khi xếp ngược (tiêu chí 2), `sort=-title` (tiêu chí 9), gửi `sort` hai lần trả 400 (tiêu chí 10).
