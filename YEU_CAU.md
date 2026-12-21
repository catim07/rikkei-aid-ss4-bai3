# Yêu cầu cho lệnh `undone`

- Họ tên: Lê Thành Cường
- Lớp: RiKKEI_AID

```text
Mục tiêu: Thêm lệnh `undone <số>` vào app Todo để mở lại một việc đã đánh dấu xong, chuyển nó về trạng thái chưa xong.
Bối cảnh: App Todo chạy bằng Node 22 trong terminal. Tệp chính là `todo.js` ở thư mục gốc, đang có ba lệnh `add`, `list`, `done`. Dữ liệu lưu trong `todos.json` cùng thư mục. Mỗi việc khi in có dạng `#<số> [ ] <tên>` hoặc `#<số> [x] <tên>`.
Ràng buộc: Chỉ sửa `todo.js`. Không cài gói npm. Không đổi tên hay đổi cấu trúc lưu của `todos.json`. Ba lệnh cũ `add`, `list`, `done` phải chạy y như trước. Chỉ sửa đúng việc được chỉ định, các việc khác giữ nguyên.
Tiêu chí hoàn thành:
- Có việc #1 đã xong: `node todo.js undone 1` in `Đã mở lại #1: <tên việc>`, thoát mã 0, và `node todo.js list` hiện `#1 [ ] <tên việc>`.
- Có việc #1 và #2 đều đã xong: `node todo.js undone 2` chỉ đổi #2 thành `[ ]`, còn #1 vẫn giữ `[x]` khi chạy `node todo.js list`.
- Việc #2 đang chưa xong: `node todo.js undone 2` in một dòng nêu lý do ra stderr, thoát mã 1 và giữ nguyên `todos.json`.
- Thiếu số hoặc số không hợp lệ: `node todo.js undone` và `node todo.js undone abc` mỗi lệnh in một dòng nêu lý do, thoát mã 1 và giữ nguyên `todos.json`.
- Số không tồn tại: `node todo.js undone 99` in một dòng nêu lý do, thoát mã 1 và giữ nguyên `todos.json`.
- Ba lệnh cũ: `node todo.js add "A"`, `node todo.js list`, `node todo.js done 1` chạy và in kết quả y như trước.
```
