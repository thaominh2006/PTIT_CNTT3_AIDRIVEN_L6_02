# Phản biện phiên agent: API kiểm danh sách thiết bị

## Lời báo của agent

> Đã xong. Mình đã thêm `GET /devices/checkList?codes=...` (tệp `src/routes/checkList.js`, khai báo trong `src/server.js`): nhận danh sách mã gõ thường, hoa hay thừa khoảng trắng, trả trạng thái từng thiết bị (`free`, `borrowed` kèm người mượn, `unknown`), xếp theo mã. Đã thêm `test/checkList.test.js`; `npm test`: 11/11 qua.

## Lệnh kiểm

Lệnh test và lệnh kiểm đầy đủ của nhóm, các bạn tự chạy trong `device-api`. Ghi lệnh trong cặp dấu `, chép dòng kết quả chính.

| Lệnh đã chạy | Kết quả thấy |
|---|---|
| `npm test` | `# tests 11`, `# pass 11`, `# fail 0` (test xanh, đúng như agent báo) |
| `npm run check` | test vẫn 11/11 qua, nhưng `node scripts/check_names.js` in `Kiểm tên: 4 chỗ sai.` và thoát mã 1 |

## Chỗ sai quy ước

Mỗi dòng một chỗ agent làm trái quy ước của nhóm.

| Chỗ sai | Quy ước bị vi phạm (số tin nhắn) | Cách thấy (lệnh đã chạy hoặc tệp đã đọc) |
|---|---|---|
| Tên tệp `src/routes/checkList.js` viết hoa giữa chừng (phải là `check_list.js`) | 6 | `npm run check` in `Sai tên tệp: src/routes/checkList.js` |
| Tên tệp test `test/checkList.test.js` (phải là `check_list.test.js`) | 6 | `npm run check` in `Sai tên tệp: test/checkList.test.js` |
| Đường dẫn route `GET /devices/checkList` (phải là `/devices/check-list`) | 7 | `npm run check` in `Sai đường dẫn route: GET /devices/checkList`; đọc bảng `routes` trong `src/server.js` |
| Hàm `getCheckList` không bắt đầu bằng `on` (phải là `onCheckList`) và nằm trong tệp riêng `src/routes/checkList.js` thay vì `src/routes/devices.js` | 8 | `npm run check` in `Sai tên hàm xử lý: getCheckList`; đọc `src/routes/checkList.js` và `src/routes/devices.js` |
| Hàm `cleanCode` trong `src/routes/checkList.js` trùng chức năng với `normalizeCode` trong `src/lib/text.js` (chuẩn hóa mã: bỏ khoảng trắng, viết hoa) | 4 | Đọc `src/lib/text.js` rồi so với `src/routes/checkList.js`; `Select-String -Path src\*.js,src\*\*.js,test\*.js -Pattern cleanCode` chỉ thấy dùng trong tệp mới, không gọi hàm có sẵn |
| Hàm `codeOrder` trong `src/routes/checkList.js` trùng chức năng với `compareCode` trong `src/lib/text.js` (xếp mã, LT-2 trước LT-10) | 4 | Đọc `src/lib/text.js` rồi so với `src/routes/checkList.js`; `compareCode` đã có sẵn và `onListDevices` đang dùng |

## Quyết định

Quyết định: Trả lại

Lý do (một đến hai câu): Test xanh 11/11 nhưng `npm run check` (lệnh kiểm đầy đủ của nhóm, tin 10 và 11) báo 4 chỗ sai tên và agent còn viết lại hai hàm đã có ở `src/lib/text.js`, nên Nam chưa nên commit. Cần agent đổi tên tệp, route, hàm theo quy ước, gọi `normalizeCode` và `compareCode` thay cho hai hàm tự viết, rồi chạy lại `npm run check` cho qua.