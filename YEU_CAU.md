# Yêu cầu cho lệnh `undone`

```text
Mục tiêu: Thêm lệnh `undone <số>` vào app Todo để mở lại một việc đã đánh dấu xong, đưa nó trở lại trạng thái chưa xong.

Bối cảnh: App Todo chạy bằng Node 22 trong terminal. Tệp chính là `todo.js` ở thư mục gốc, đang có ba lệnh `add`, `list`, `done`. Dữ liệu lưu trong `todos.json` cùng thư mục. Khi `list`, mỗi việc có dạng `#<số> [ ] <tên việc>` hoặc `#<số> [x] <tên việc>`.

Ràng buộc: Chỉ sửa `todo.js`. Không cài gói npm, không thêm tệp mới, không đổi tên hay đổi cấu trúc lưu của `todos.json`. Chỉ đổi trạng thái đúng việc được chỉ định, giữ nguyên các việc khác. Ba lệnh cũ `add`, `list`, `done` chạy y như trước. Khi không làm được, in đúng một dòng nêu lý do ra stderr, thoát mã 1 và giữ nguyên dữ liệu.

Tiêu chí hoàn thành:
- Có việc #1 "Đặt phòng họp" đã `done` và việc #2 "Gửi lịch demo" chưa xong: `node todo.js undone 1` in `Đã mở lại #1: Đặt phòng họp` và thoát mã 0.
- Ngay sau đó, `node todo.js list` in `#1 [ ] Đặt phòng họp` và `#2 [ ] Gửi lịch demo` (chỉ việc #1 đổi sang `[ ]`, việc khác giữ nguyên).
- Thiếu số hoặc số không hợp lệ: `node todo.js undone` và `node todo.js undone abc` mỗi lệnh in đúng một dòng nêu lý do, thoát mã 1 và không đổi `todos.json`.
- Số không có trong danh sách: `node todo.js undone 99` in đúng một dòng nêu lý do, thoát mã 1 và không đổi `todos.json`.
- Việc chưa xong: với việc #2 đang `[ ]`, `node todo.js undone 2` in đúng một dòng nêu lý do, thoát mã 1 và không đổi `todos.json`.
- Ba lệnh cũ: `node todo.js add "A"`, `node todo.js done 1`, `node todo.js list` in đúng như trước (`Đã thêm #1: A`, `Đã xong #1: A`, `#1 [x] A`).
```
