# device-api: quy ước cho agent

## Lệnh
- Chạy API: `npm start` (mở http://localhost:3000/devices xem thiết bị)
- Chạy test: `npm test`
- Kiểm đầy đủ trước khi báo xong (test rồi kiểm tên): `npm run check`
- Chỉ kiểm tên tệp, đường dẫn, tên hàm route: `node scripts/check_names.js`

## Cấu trúc thư mục
- `src/server.js`: bảng `routes`, đường dẫn cố định đặt trước đường dẫn có tham số
- `src/routes/devices.js`: hàm xử lý route, ví dụ `onListDevices`
- `src/lib/reply.js`: `reply`, `replyError`, `readBody`
- `src/lib/text.js`: `normalizeCode`, `compareCode`, `sameName`
- `src/store/device_store.js`: `readDevices`, `writeDevices` đọc ghi dữ liệu
- `scripts/check_names.js`: kiểm tên theo quy ước của nhóm
- `test/start_server.js`: mở API cho test trên bản sao dữ liệu
- `data/devices.json`: sổ mượn thật của nhóm

## Quy ước code
- Tên tệp, kể cả tệp test: chữ thường, nối bằng dấu gạch dưới: `device_store.js`, `devices.test.js`
- Đường dẫn API: chữ thường, nối bằng dấu gạch ngang, không viết hoa giữa chừng: `/devices/:code/borrow`
- Hàm xử lý route: tên `on` + việc (`onBorrowDevice`), viết trong `src/routes/devices.js`, khai báo trong bảng `routes` của `src/server.js`
- Trả kết quả bằng `reply`, trả lỗi bằng `replyError`: thành công `{ "ok": true, "data": ... }`, lỗi `{ "ok": false, "code", "message" }`
- Chuẩn hóa mã thiết bị bằng `normalizeCode`, xếp mã bằng `compareCode` (LT-2 trước LT-10)
- Test dùng `startServer` trong `test/start_server.js`, không mở API trên dữ liệu thật

## Không được làm
- Không sửa tay `data/devices.json`, không để code hay test ghi vào đó: đây là sổ mượn thật, test đã có bản sao tạm
- Không viết lại hàm đã có ở `src/lib/text.js`: hàm trùng chức năng dễ lệch hành vi với bản gốc
- Không sửa `scripts/check_names.js` cho qua: sai tên thì sửa tên
- Không cài thêm gói npm: API chạy bằng Node thuần
- Không `git commit`: Nam đọc diff rồi mới commit