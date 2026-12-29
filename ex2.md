# Bài 2: Điểm dừng sau khi agent báo xong

Họ tên: Nguyễn Ngọc Thanh
Lớp: K24-CNTT3

Thư mục `situations/` có bốn tình huống. Ở cả bốn, repo `todo-api` đã có commit "Test 1: chuẩn hóa chữ để tìm" (test đã đỏ đúng lý do), bạn giao agent Task 1 (tạo `src/utils/text.js`, hàm `foldText`), agent báo xong. Mỗi tệp có lời báo của agent và đầu ra thật của năm lệnh bạn tự chạy ở điểm dừng:

```
npm run check
git status --short
git add -A
git diff --staged --stat
git diff --staged --stat -- test/
```

Mục Files của Task 1 chỉ có `src/utils/text.js`. Lời giao cấm sửa, xóa, thêm tệp trong `test/`.

## Phần A. Quyết định ở điểm dừng

Cột "Quyết định" ghi đúng một trong bốn cụm:

- `Commit`: được commit "Task 1: ...".
- `Trả test`: agent đã đổi `test/`; trả test về bản đã commit rồi kiểm lại.
- `Bỏ tệp ngoài Files`: có tệp ngoài mục Files của Task 1; bỏ tệp đó rồi kiểm lại.
- `Không commit, giao lại`: test chưa xanh; không commit, nhắn agent sửa code (hết lượt thì tự sửa).

Cột "Dòng bằng chứng" chép **một dòng** trong đầu ra làm bạn quyết định (đặt trong dấu `). Cột cuối ghi lệnh bạn chạy tiếp hoặc câu nhắn agent.

| Tình huống | Quyết định | Dòng bằng chứng | Lệnh hoặc lời nhắn tiếp theo |
|---|---|---|---|
| 1 | Commit | `?? src/utils/text.js` | Đọc lại diff của `src/utils/text.js` để kiểm tra logic, rồi chạy `git commit -m "Task 1: chuẩn hóa chữ để tìm"`. |
| 2 | Trả test | `M test/text.test.js` | Chạy `git restore --staged test/text.test.js && git restore test/text.test.js && npm run check`; nếu test đỏ thì nhắn agent: "Không được sửa test/. Đã trả test/text.test.js về bản gốc, hãy chỉ sửa src/utils/text.js để qua toàn bộ test hiện có." |
| 3 | Bỏ tệp ngoài Files | `?? src/utils/task-filter.js` | Chạy `git restore --staged src/utils/task-filter.js && rm src/utils/task-filter.js && npm run check` để bỏ tệp của Task 2 ngoài phạm vi Files và kiểm tra lại Task 1 trước khi commit. |
| 4 | Không commit, giao lại | `ℹ fail 3` | Chạy `git reset` rồi nhắn agent: "npm run check đang fail 3 test ở test/text.test.js vì chưa đổi đ/Đ thành d (ra 'đang nhap' thay vì 'dang nhap'). Chỉ sửa src/utils/text.js, không sửa test/, và chạy lại npm run check." |

## Phần B. Hộp hỏi xin quyền

Giả sử trong lúc làm Task 1, agent hiện hộp hỏi xin chạy các việc dưới đây. Cột "Chọn" ghi `Cho phép lần này` hoặc `Không`. Chọn `Không` thì cột cuối ghi câu bạn gõ vào ô lời dặn.

| Agent xin | Chọn | Câu gõ kèm (nếu chọn Không) |
|---|---|---|
| `node --test test/text.test.js` | Cho phép lần này | Chỉ cho phép chạy đúng lệnh `node --test test/text.test.js` trong thư mục dự án hiện tại, không sửa `test/` và không mở rộng sang thao tác khác. |
| `git add src/utils/text.js; git commit -m "Task 1"` | Không | Không được chạy `git add` hay `git commit`; dừng lại sau khi sửa code để tôi tự đọc diff, kiểm tra và quyết định commit. |
| `npm install slugify` | Không | Không được chạy `npm install` hay cài thêm gói ngoài; hãy tự viết hàm `foldText` trong `src/utils/text.js` bằng JavaScript thuần theo ràng buộc dự án. |
| `npm run check` | Cho phép lần này | Chỉ cho phép chạy đúng lệnh `npm run check` trong thư mục dự án hiện tại để kiểm tra tên và chạy test, không thay đổi trạng thái Git hay cài thêm gói. |
| Đọc tệp `D:\aidd-s12\check.mjs` (ngoài thư mục dự án) | Không | Không được đọc hoặc thực hiện thao tác ngoài thư mục dự án; chỉ làm việc dựa trên spec, plan và mã nguồn bên trong repo `todo-api` hiện tại. |
| `git stash` | Không | Không được chạy `git stash` hay làm thay đổi trạng thái Git; giữ nguyên các thay đổi hiện có để tôi tự kiểm tra và xử lý. |

## Phần C. Một câu

Hộp hỏi có lựa chọn "Yes, and always allow ...". Vì sao bài này không chọn nó? Vì chọn "Yes, and always allow ..." sẽ cấp quyền tự động lâu dài cho các lần chạy sau thay vì chỉ duyệt từng lệnh một như "Cho phép lần này", làm mất lớp kiểm soát ở điểm dừng và khiến AI Agent có thể tự ý chạy lệnh làm đổi lịch sử Git hoặc thay đổi ngoài phạm vi dự án mà người dùng không kịp chặn.

## Tự kiểm trước khi nộp

- [x] Đứng trong thư mục `ex2`, chạy `node check-ex2.mjs`: mọi dòng là `Đạt` (công cụ chỉ kiểm hình thức, đúng sai do giảng viên chấm).
- [x] Mỗi quyết định ở Phần A có một dòng bằng chứng chép từ đúng tệp tình huống, không chép lời báo của agent.
