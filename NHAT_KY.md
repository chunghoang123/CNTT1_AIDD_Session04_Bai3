# Nhật ký Bài 3: giao yêu cầu `undone` cho agent

(Xem `../VI_DU_NHAT_KY.md` để biết mức chi tiết mong đợi.)

- Họ tên: Hoang Van Chung
- Lớp: CNTT1
- Chế độ đã dùng trong Antigravity (Fast hay Planning): Fast
- Cài đặt hỏi trước đã bật: Có (hỏi duyệt từng lệnh terminal và thay đổi tệp)
- Ngày làm: 10/12/2026

## 1. Các lệnh đã chạy, kết quả đọc được

Ghi theo thứ tự thực hiện. Cột "Lệnh" chép nguyên lệnh trong dấu backtick, cột "Kết quả" chép dòng quan trọng nhất.

| Bước | Lệnh | Kết quả |
|---|---|---|
| Trước khi giao: bản lưu | `node todo.js add "Đặt phòng họp"`, `node todo.js add "Gửi lịch demo"`, `node todo.js done 1`, `node todo.js list > ../ban_luu.txt` | `ban_luu.txt` có 2 dòng: `#1 [x] Đặt phòng họp` và `#2 [ ] Gửi lịch demo` |
| Sau khi agent xong: bộ kiểm tra | `node kiem_tra.js` | `8/8 tình huống đạt.` |
| Chạy thật (thành công và lỗi) | `node todo.js undone 1`, `node todo.js list`, `node todo.js undone 2` | `Đã mở lại #1: Đặt phòng họp`; list in `#1 [ ] Đặt phòng họp`, `#2 [ ] Gửi lịch demo`; `undone 2` in `Việc #2 chưa xong.` (mã thoát 1) |
| Sau khi agent xong: bản sau | `node todo.js done 1`, `node todo.js list > ../ban_sau.txt` | `Đã xong #1: Đặt phòng họp`; lưu `ban_sau.txt` |
| So sánh | `git diff --no-index ../ban_luu.txt ../ban_sau.txt` | Không in khác biệt nào (mã thoát 0), hai bản giống hệt nhau |
| Xem agent đã sửa gì | `git status --short` và `git diff --stat` | `M todo.js`; `1 file changed, 15 insertions(+), 2 deletions(-)` |

## 2. Ba nguồn bằng chứng

| Nguồn | Em đã làm gì | Em thấy gì |
|---|---|---|
| Bộ kiểm tra (`kiem_tra.js`) | Chạy `node kiem_tra.js` ngay sau khi agent báo xong | Đạt 8/8 tình huống: 3 lệnh cũ giữ nguyên, `undone` mở lại đúng việc, `list` hiện lại `[ ]`, giữ nguyên việc khác, và đủ 4 trường hợp lỗi (không có số, không phải số, thiếu số, việc chưa xong) đều trả mã thoát 1 và giữ nguyên dữ liệu |
| Diff (tệp nào bị đổi) | Chạy `git status --short` và `git diff --stat` | Chỉ sửa đúng 1 tệp `todo.js` (+15, -2 dòng), không tạo tệp thừa, không có dòng `console.log` debug thừa, không đụng `HOP_DONG.md` hay `kiem_tra.js` |
| Tự chạy app | Chạy `node todo.js undone 1`, `node todo.js list`, `node todo.js undone 2`, sau đó `node todo.js done 1` rồi lưu `../ban_sau.txt` và so với `../ban_luu.txt` | `undone 1` in đúng `Đã mở lại #1: Đặt phòng họp`; `list` đổi `#1` thành `[ ]` và giữ nguyên `#2`; `undone 2` báo đúng `Việc #2 chưa xong.` và thoát mã 1; so sánh `ban_luu.txt` với `ban_sau.txt` không có khác biệt |

## 3. Quyết định

Mỗi chỗ đáng chú ý một dòng. Cột "Quyết định" chỉ ghi một trong ba chữ: Giữ, Sửa, Loại bỏ.

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| Hàm `undone(args)` mới thêm trong `todo.js` | Giữ | Đạt 8/8 tình huống ở `kiem_tra.js`, đúng định dạng đầu ra và xử lý đủ 4 trường hợp lỗi theo khung yêu cầu |
| Cập nhật bảng `commands` và dòng hướng dẫn `Cách dùng` trong `todo.js` | Giữ | Đăng ký lệnh `undone` gọn gàng, không ảnh hưởng ba lệnh cũ `add`, `list`, `done` |
| Không thấy chỗ hỏng hay tệp/dòng thừa nào trong `git diff` | Giữ | `git status --short` chỉ hiện `M todo.js`, không có tệp thừa hay dòng debug, `ban_luu.txt` và `ban_sau.txt` khớp hoàn toàn |

## 4. Số liệu

- Số lượt em gửi cho agent: 1
- Bộ kiểm tra ngay khi agent báo xong: 8/8
- Bộ kiểm tra sau khi em xử lý: 8/8
- Agent có sửa tệp nào ngoài `todo.js` không: không
