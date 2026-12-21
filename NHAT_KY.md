# Nhật ký Bài 3: giao yêu cầu `undone` cho agent

- Họ tên: Lê Thành Cường
- Lớp: RiKKEI_AID
- Chế độ đã dùng trong Antigravity (Fast hay Planning): Fast
- Cài đặt hỏi trước đã bật: Hỏi trước khi chạy lệnh terminal và trước khi sửa tệp (duyệt từng thay đổi)
- Ngày làm: 21/12/2026

## 1. Các lệnh đã chạy, kết quả đọc được

| Bước | Lệnh | Kết quả |
|---|---|---|
| Trước khi giao: bản lưu | `node todo.js add "Đặt phòng họp"; node todo.js add "Gửi lịch demo"; node todo.js done 1; node todo.js list > ../ban_luu.txt` | `#1 [x] Đặt phòng họp`, `#2 [ ] Gửi lịch demo` |
| Sau khi agent xong: bộ kiểm tra | `node kiem_tra.js` | `8/8 tình huống đạt.` |
| Sau khi agent xong: bản sau | `node todo.js done 1; node todo.js list > ../ban_sau.txt` | `#1 [x] Đặt phòng họp`, `#2 [ ] Gửi lịch demo` |
| So sánh | `git diff --no-index ../ban_luu.txt ../ban_sau.txt` | Không in gì (mã thoát 0, hai bản giống hệt nhau) |
| Xem agent đã sửa gì | `git diff --stat` | Chỉ sửa `todo.js` (`1 file changed, 14 insertions(+), 2 deletions(-)`) |

## 2. Ba nguồn bằng chứng

| Nguồn | Em đã làm gì | Em thấy gì |
|---|---|---|
| Bộ kiểm tra (`kiem_tra.js`) | Chạy `node kiem_tra.js` trước và sau khi thêm `undone` | Trước: `5/8` đạt (3 tình huống `undone` hỏng). Sau: `8/8 tình huống đạt.` |
| Diff (tệp nào bị đổi) | Chạy `git status --short` và `git diff --stat` | Chỉ có `todo.js` thay đổi (+14/-2 dòng); không thêm tệp lạ, không sửa `HOP_DONG.md` hay `kiem_tra.js`, không đổi lệnh cũ |
| Tự chạy app | Chạy `node todo.js undone 1`, `node todo.js list`, `node todo.js undone 99` | `undone 1` in `Đã mở lại #1: Đặt phòng họp`, `list` hiện `#1 [ ] Đặt phòng họp`; `undone 99` in `Không có việc #99.` và thoát mã 1 |

## 3. Quyết định

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| Không thấy chỗ hỏng trong `todo.js` | Giữ | Diff chỉ thêm hàm `undone` theo đúng mẫu `done` và cập nhật `commands` + chuỗi `Cách dùng`; `node kiem_tra.js` đạt `8/8` |
| Ba lệnh cũ `add`, `list`, `done` và dữ liệu cũ | Giữ | `git diff --no-index ../ban_luu.txt ../ban_sau.txt` không in gì, lệnh cũ hoạt động y như trước |

## 4. Số liệu

- Số lượt em gửi cho agent: 1
- Bộ kiểm tra ngay khi agent báo xong: 8/8
- Bộ kiểm tra sau khi em xử lý: 8/8
- Agent có sửa tệp nào ngoài `todo.js` không: Không (chỉ sửa `todo.js`, cộng `NHAT_KY.md` do em điền)

## Lịch sử commit (trước commit cuối)

```text
47cdab1 Yêu cầu: lệnh undone
a3e1cc2 Điểm xuất phát
```
