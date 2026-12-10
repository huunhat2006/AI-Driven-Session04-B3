# Nhật ký Bài 3: giao yêu cầu `undone` cho agent

(Xem `../VI_DU_NHAT_KY.md` để biết mức chi tiết mong đợi.)

- Họ tên: [Điền họ tên của bạn]
- Lớp: [Điền lớp của bạn]
- Chế độ đã dùng trong Antigravity (Fast hay Planning): Fast
- Cài đặt hỏi trước đã bật: Có (đặt chạy lệnh terminal và thay đổi tệp ở mức hỏi trước)
- Ngày làm: 10/12/2026

## 1. Các lệnh đã chạy, kết quả đọc được

Ghi theo thứ tự thực hiện. Cột "Lệnh" chép nguyên lệnh trong dấu backtick, cột "Kết quả" chép dòng quan trọng nhất.

| Bước | Lệnh | Kết quả |
|---|---|---|
| Kiểm tra môi trường | `node kiem_moi_truong.js` | `4/4 ĐẠT` (Node 22.18.0, Git 2.45.1, đã có `user.name` và `user.email`) |
| Điểm xuất phát | `git init && git add . && git commit -m "Điểm xuất phát"` | `[master c4e51fe] Điểm xuất phát` (5 tệp) |
| Commit khung yêu cầu | `git add YEU_CAU.md && git commit -m "Yêu cầu: lệnh undone"` | `[master daa1562] Yêu cầu: lệnh undone` (đã kiểm hình thức bằng `kiem_khung.js`: mọi dòng `ĐẠT`) |
| Trước khi giao: bản lưu | `node todo.js add "Đặt phòng họp"`, `node todo.js add "Gửi lịch demo"`, `node todo.js done 1`, `node todo.js list > ../ban_luu.txt` | Lưu thành công 2 dòng: `#1 [x] Đặt phòng họp` và `#2 [ ] Gửi lịch demo` |
| Trước khi giao: kiểm tra gốc | `node kiem_tra.js` | `5/8 tình huống đạt.` (3 tình huống dùng `undone` bị HỎNG đúng như dự kiến) |
| Sau khi agent xong: bộ kiểm tra | `node kiem_tra.js` | `8/8 tình huống đạt.` (mã thoát 0) |
| Sau khi agent xong: xem diff | `git status --short` và `git diff --stat` | `M todo.js` — `todo.js \| 17 +++++++++++++++--` (`1 file changed, 15 insertions(+), 2 deletions(-)`) |
| Sau khi agent xong: chạy thật | `node todo.js undone 1`, `node todo.js list`, `node todo.js undone 2`, `node todo.js undone 99`, `node todo.js undone abc`, `node todo.js undone` | `undone 1` in `Đã mở lại #1: Đặt phòng họp`; `list` hiện `#1 [ ] Đặt phòng họp` và `#2 [ ] Gửi lịch demo`; cả 4 trường hợp lỗi đều in 1 dòng lý do và thoát mã 1 |
| Sau khi agent xong: bản sau | `node todo.js done 1` rồi `node todo.js list > ../ban_sau.txt` | `Đã xong #1: Đặt phòng họp`, lưu danh sách vào `../ban_sau.txt` |
| So sánh | `git diff --no-index ../ban_luu.txt ../ban_sau.txt` | Không in gì (mã thoát 0) — hai bản giống nhau hoàn toàn |

## 2. Ba nguồn bằng chứng

| Nguồn | Em đã làm gì | Em thấy gì |
|---|---|---|
| Bộ kiểm tra (`kiem_tra.js`) | Chạy `node kiem_tra.js` trước và ngay sau khi agent sửa `todo.js` | Trước khi sửa đạt 5/8; ngay sau khi agent sửa đạt `8/8 tình huống đạt.` (lệnh cũ giữ nguyên, `undone` mở lại đúng việc, chỉ đụng việc được chỉ định, đủ 4 tình huống lỗi đều in 1 dòng lý do, mã thoát 1 và giữ nguyên dữ liệu) |
| Diff (tệp nào bị đổi) | Chạy `git status --short` và `git diff --stat`, đọc từng dòng thay đổi trong `todo.js` | Agent chỉ sửa đúng 1 tệp `todo.js` (+15/-2 dòng): thêm hàm `undone(args)`, đăng ký `undone` vào đối tượng `commands` và bổ sung `\| undone <số>` vào dòng hướng dẫn cách dùng. Không tạo tệp lạ, không sửa tệp ngoài `todo.js`, không có `console.log` debug, không sửa câu chữ của `add`, `list`, `done` |
| Tự chạy app | Chạy `node todo.js undone 1`, `node todo.js list`; chạy đủ 4 ca lỗi (`undone 2`, `undone 99`, `undone abc`, `undone`); chạy lại `node todo.js done 1`, xuất `../ban_sau.txt` và so bằng `git diff --no-index ../ban_luu.txt ../ban_sau.txt` | `undone 1` in `Đã mở lại #1: Đặt phòng họp`, `list` đổi `#1` từ `[x]` về `[ ]` và giữ nguyên `#2`; 4 ca lỗi lần lượt in `Việc #2 chưa được đánh dấu xong.`, `Không có việc #99.`, `Số việc không hợp lệ: "abc".`, `Thiếu số việc cần mở lại.` (đều thoát mã 1); `git diff --no-index` giữa `ban_luu.txt` và `ban_sau.txt` không có khác biệt |

## 3. Quyết định

Mỗi chỗ đáng chú ý một dòng. Cột "Quyết định" chỉ ghi một trong ba chữ: Giữ, Sửa, Loại bỏ.

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| Hàm `undone(args)` mới thêm trong `todo.js` xử lý đủ trường hợp thành công và 4 ca lỗi | Giữ | Đạt 8/8 tình huống trong `kiem_tra.js`, chạy thật đúng câu chữ `Đã mở lại #<số>: <tên việc>` và giữ nguyên `todos.json` khi lỗi |
| Bổ sung `\| undone <số>` vào chuỗi thông báo `Cách dùng:` ở dòng 69 của `todo.js` | Giữ | Chỉ cập nhật hướng dẫn khi nhập sai tên lệnh, không ảnh hưởng tới đầu ra của `add`, `list`, `done` (đã kiểm chứng bằng `ban_luu.txt` vs `ban_sau.txt` giống hệt nhau) |
| Kiểm tra phạm vi thay đổi (`git status --short`, `git diff --stat`): không thấy chỗ hỏng hay tệp lạ | Giữ | Chỉ duy nhất `todo.js` được chỉnh sửa (+15/-2 dòng), không cài gói npm, không đổi cấu trúc `todos.json`, không để lại dòng debug |

## 4. Số liệu

- Số lượt em gửi cho agent: 1
- Bộ kiểm tra ngay khi agent báo xong: 8/8
- Bộ kiểm tra sau khi em xử lý: 8/8
- Agent có sửa tệp nào ngoài `todo.js` không: Không (chỉ sửa `todo.js`)
