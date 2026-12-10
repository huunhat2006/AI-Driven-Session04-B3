# Yêu cầu: lệnh `undone`

```text
Mục tiêu: Thêm lệnh `undone <số>` vào app Todo để mở lại một việc đã đánh dấu xong về trạng thái chưa xong.

Bối cảnh: App Todo chạy bằng Node 22 trong terminal. Tệp chạy chính là `todo.js` ở thư mục gốc của dự án, hiện đang có ba lệnh `add`, `list`, `done` theo `HOP_DONG.md`. Dữ liệu lưu trong tệp `todos.json` cùng thư mục với cấu trúc `{ nextId, tasks: [{ id, title, done }] }`. Khi chạy `list`, mỗi việc được in theo dạng `#<số> [ ] <tên việc>` (chưa xong) hoặc `#<số> [x] <tên việc>` (đã xong).

Ràng buộc: Chỉ sửa tệp `todo.js`, không sửa hay tạo thêm tệp khác. Không cài thêm gói npm, chỉ dùng mô-đun có sẵn của Node. Không đổi tên hay cấu trúc lưu trữ của `todos.json`. Giữ nguyên hoàn toàn hành vi và câu chữ in ra của ba lệnh cũ `add`, `list`, `done`. Khi `undone` không làm được, chỉ in đúng một dòng nêu lý do ra stderr, không in ra stdout, thoát với mã 1 và giữ nguyên nội dung `todos.json`.

Tiêu chí hoàn thành:
- Có việc #1 "Đặt phòng họp" đã xong (`[x]`): chạy `node todo.js undone 1` in đúng `Đã mở lại #1: Đặt phòng họp` và thoát mã 0; sau đó `node todo.js list` in `#1 [ ] Đặt phòng họp`.
- Có việc #1 "A" và #2 "B" đều đã xong: chạy `node todo.js undone 2` chỉ đổi việc #2, sau đó `node todo.js list` in đúng hai dòng `#1 [x] A` và `#2 [ ] B`.
- Thiếu số hoặc số không hợp lệ: chạy `node todo.js undone` và `node todo.js undone abc` đều in một dòng nêu lý do ra stderr, thoát mã 1 và giữ nguyên `todos.json`.
- Số không có trong danh sách: chạy `node todo.js undone 99` in một dòng nêu lý do ra stderr, thoát mã 1 và giữ nguyên `todos.json`.
- Việc đang ở trạng thái chưa xong (#2 đang `[ ]`): chạy `node todo.js undone 2` in một dòng nêu lý do ra stderr, thoát mã 1 và giữ nguyên `todos.json`.
- Ba lệnh cũ giữ nguyên: chạy `node todo.js add "Đặt phòng họp"`, `node todo.js done 1`, `node todo.js list` lần lượt in `Đã thêm #1: Đặt phòng họp`, `Đã xong #1: Đặt phòng họp` và `#1 [x] Đặt phòng họp`.
```
