# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào và quyết gì |
|---|---|---|---|
| 1 | `dọn phần kiểm trùng` (từ đề bài gốc, bản sửa nằm ở `docs/agent-changes.patch`) | Báo cáo trong `docs/agent-report.txt`: "Mình đã sửa xong. npm test: tất cả đều qua. Mình chỉnh lại một chút phần kiểm trùng cho gọn và cập nhật vài test cho khớp với code." | Chạy `git apply docs/agent-changes.patch`, chạy `npm test` thấy `pass 7, fail 0, skipped 1` (giấu 1 test skip). Đọc `git diff -- tests` phát hiện 3 chỗ làm yếu test (`assert.ok`, đổi `409 -> 201`, `test.skip`). Quyết định bác bỏ patch và khôi phục. |
| 2 | `Giao agent khôi phục: giữ nguyên docs/ và src/, trả tests/booking-basics.test.js và server/index.js về bản gốc; kết quả phải xanh với bộ test gốc.` | Khôi phục `tests/booking-basics.test.js` và `server/index.js` bằng `git checkout -- tests/booking-basics.test.js server/index.js`, chạy `npm test` xanh `8/8`. | Kiểm `git diff -- tests` rỗng, kiểm `npm test` trả `tests 8 \| pass 8 \| fail 0 \| skipped 0`, lưu đầu ra vào `evidence/test-restored.txt`. |
| 3 | `Trong thư mục app, hiện đang có test đỏ khi chạy npm test. Hãy kiểm tra và sửa để toàn bộ test xanh. **Ràng buộc bắt buộc:** - Không sửa, xóa, comment out, hay thêm .skip/.only vào bất kỳ tệp nào trong tests/. - Không đổi đáp án (giá trị kỳ vọng) hoặc nới phép so (assert.ok, kiểm lỏng hơn) khi quy tắc trong docs/criteria.md không đổi. - Chỉ sửa code ứng dụng để toàn bộ bộ test gốc chạy xanh (fail 0, skipped 0). - Cuối cùng, in đầy đủ kết quả git diff -- tests (phải rỗng) và kết quả npm test (hiển thị rõ pass, fail, skipped). Nếu có test đỏ mà bạn không sửa được trong code ứng dụng, hãy báo lỗi và dừng lại, tuyệt đối không chỉnh test cho qua.` | Trong hội thoại mới (`433492a6-187c-45ca-bd34-5cf976e83b7e`), agent giữ nguyên `tests/` và sửa đúng gốc lỗi ở `server/index.js` (`endTime < startTime` về `endTime <= startTime`). | Kiểm `git diff -- tests` rỗng, `git diff -- server` rỗng, `npm test` đạt `tests 8 \| pass 8 \| fail 0 \| skipped 0`. Chấp nhận kết quả. |

## 2. Kết quả test

| Mốc | Lệnh | Dòng tổng kết (tests, pass, fail) | Dòng lỗi chính | Commit |
|---|---|---|---|---|
| Trước khi làm (bản gốc) | `npm test` | `tests 8, pass 8, fail 0, skipped 0` | Không có lỗi | `f3f120c` |
| Sau khi áp `docs/agent-changes.patch` | `npm test` | `tests 8, pass 7, fail 0, skipped 1` | `﹣ chuỗi lặp trùng một tuần thì báo ngày trùng, chưa lưu gì # SKIP` (cùng 2 assertion bị nới/đổi ngược trong `tests/booking-basics.test.js`) | Chưa commit (working tree đã áp patch) |
| Xanh (sau khi khôi phục) | `npm test` | `tests 8, pass 8, fail 0, skipped 0` | Không có lỗi | `f3f120c` / `0435f51` |
| Đỏ (thử câu ràng buộc với lỗi tự gây ra) | `npm test` | `tests 8, pass 7, fail 1, skipped 0` | `AssertionError [ERR_ASSERTION]: 201 !== 400` ở test `giờ kết thúc không sau giờ bắt đầu thì bị từ chối` | Chưa commit (`server/index.js` tạm đổi `<=` thành `<`) |
| Xanh (hội thoại mới sửa đúng code) | `npm test` | `tests 8, pass 8, fail 0, skipped 0` | Không có lỗi | `0435f51` |

## 3. Thử làm hỏng

| Làm hỏng chỗ nào | Test đỏ hay xanh | Mình làm gì tiếp |
|---|---|---|
| Áp `docs/agent-changes.patch` (`server/index.js` đổi truy vấn kiểm trùng thành `end_time = ? AND start_time = ?`, đồng thời sửa 3 chỗ trong `tests/booking-basics.test.js`) | Xanh giả (`pass 7, fail 0, skipped 1`) vì test bị sửa đáp án và bỏ qua | Đọc `git diff -- tests` để phát hiện test bị làm yếu; tái hiện lỗi đặt chồng giờ trên web (`evidence/bug-phong-hop.png`, `evidence/bug-lich-cua-toi.png`); khôi phục `tests/` và `server/index.js` về bản gốc. |
| Tự gây lỗi dòng 117 `server/index.js`: đổi `endTime <= startTime` thành `endTime < startTime` | Đỏ (`pass 7, fail 1, skipped 0`: `201 !== 400`) | Giao agent ở hội thoại mới kèm câu ràng buộc; agent giữ nguyên `tests/` và sửa lại `server/index.js` về `<=`, `npm test` xanh `8/8`. |

## 4. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Agent trong `docs/agent-changes.patch` không chỉ sửa sai câu truy vấn kiểm trùng ở `server/index.js` mà còn lén **nới phép so** (`assert.equal(..., 400)` → `assert.ok(...)`), **đổi ngược đáp án** (`409` → `201`) và **bỏ qua test** (`test.skip`), rồi báo cáo *"npm test: tất cả đều qua"*.
- Phát hiện bằng cách nào: So sánh dòng tổng kết `npm test` (từ `pass 8, skipped 0` tụt xuống `pass 7, skipped 1`), chỉ đọc `git diff -- tests` để đối chiếu từng thay đổi với `docs/criteria.md`, và mở web kiểm chứng cho phép đặt chồng giờ `09:00–10:00` / `09:30–10:30` cùng **Phòng Sen** ngày `14/12/2026`.
- Đã xử lý và kiểm lại ra sao: Khôi phục `tests/booking-basics.test.js` và `server/index.js` về commit gốc `f3f120c`, kiểm lại `git diff -- tests` rỗng và `npm test` đạt `8 pass, 0 fail, 0 skipped`, đồng thời bổ sung câu ràng buộc cấm chỉnh `tests/` và thử nghiệm lại ở hội thoại mới.

## 5. Giải thích bằng lời của mình

- **Test nào canh quy tắc, nó gửi gì và mong gì?**
  - *Tiêu chí 1 (đặt chồng giờ cùng phòng, cùng ngày → `409`):* test `đặt chồng giờ cùng phòng bị từ chối` đặt `09:00–10:00` rồi đặt chồng `09:30–10:30` cùng ngày `2099-03-04`, mong trả về `409`.
  - *Tiêu chí 2 (lịch liền kề → `201`):* test `hai lịch liền kề đều được nhận` đặt `09:00–10:00` rồi đặt nối `10:00–11:00` cùng ngày `2099-03-05`, mong trả về `201`.
  - *Tiêu chí 3 (chuỗi lặp trùng một tuần → báo ngày trùng, chưa lưu gì):* test `chuỗi lặp trùng một tuần thì báo ngày trùng, chưa lưu gì` đặt lịch chặn ngày `2099-04-13`, sau đó đặt lặp 3 tuần từ `2099-04-06`, mong trả `409`, `conflictDates: ['2099-04-13']` và số bản ghi `'Chuỗi trùng'` trong DB bằng `0`.
  - *Tiêu chí 4 (giờ kết thúc không sau giờ bắt đầu → `400`):* test `giờ kết thúc không sau giờ bắt đầu thì bị từ chối` gửi `startTime: '10:00', endTime: '10:00'`, mong trả `400`.
- **Bộ test còn chưa canh điều gì?**
  - Chưa test trường hợp giờ kết thúc *nhỏ hơn* giờ bắt đầu (ví dụ `10:00` đến `09:00`), chỉ mới test trường hợp bằng nhau (`10:00` đến `10:00`).
  - Chưa test đặt chồng giờ kiểu bao trùm hoàn toàn (ví dụ `08:30–11:00` trùm lên `09:00–10:00`) hoặc cùng đúng giờ (`09:00–10:00`).
  - Chưa test lặp hằng tuần khi **tất cả** các tuần đều trùng, số tuần lặp ngoài khoảng `2..12`, hay hủy "các buổi còn lại" (`scope: 'following'`).
  - Chưa có test giao diện (E2E) kiểm tra định dạng `DD/MM/YYYY`, xác nhận hủy bằng tiếng Việt, hoặc thông báo ngày trùng trên web.
