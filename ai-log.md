# Nhật ký giao việc — Session 05 Bài 08

## 1. Bảng số lịch đối chiếu trước khi giao việc (`npm run show:bookings`)

Dữ liệu gốc từ `npm run show:bookings`:
- `id=1`: `Phòng Sen` (`room_id=1`), `2026-12-14`, `09:00–10:00`, `cancelled_at = null`
- `id=2`: `Phòng Mai` (`room_id=3`), `2026-12-15`, `14:00–15:30`, `cancelled_at = null`
- `id=3`: `Phòng Trúc` (`room_id=2`), `2026-12-14`, `13:30–14:30`, `cancelled_at = null`

| Phòng | Ngày `14/12/2026` (`2026-12-14`) | Ngày `15/12/2026` (`2026-12-15`) |
|---|---|---|
| Phòng Sen (`room_id=1`) | 1 | 0 |
| Phòng Trúc (`room_id=2`) | 1 | 0 |
| Phòng Mai (`room_id=3`) | 0 | 1 |

## 2. Lời giao có phạm vi đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Chỉ sửa màn "Phòng họp" (`src/Rooms.jsx` và `src/styles.css`) trong `starter-booking-app`: (1) thêm ô chọn ngày `<input type="date">` mặc định `2026-12-14`; (2) trên mỗi thẻ phòng hiện nhãn số lịch chưa hủy của ngày đang chọn dạng `N lịch`, kể cả `0`; (3) lấy dữ liệu thật từ API `/api/rooms` và `/api/bookings` (đã lọc `cancelled_at IS NULL` ở server); (4) không thêm ảnh, bộ lọc khác, và không đụng `BookingForm.jsx`, `MyBookings.jsx`, `server/`. Hãy nêu ngắn gọn cách làm dự kiến trước khi sửa. | Agent đề xuất giữ nguyên backend (vì `GET /api/bookings` đã trả toàn bộ lịch chưa hủy kèm `roomId` và `date`), tải song song `/api/rooms` + `/api/bookings` trong `Rooms.jsx`, đếm theo `selectedDate` mặc định `'2026-12-14'`, và hiển thị badge `.room-booking-badge` cạnh tên phòng. Sau khi chốt, agent sửa `src/Rooms.jsx` và `src/styles.css`. | Chạy `npm run build` (thành công), mở `http://localhost:5190` kiểm ngày mặc định `2026-12-14` (`1, 1, 0`), đổi sang `2026-12-15` (`0, 0, 1`), hủy 1 lịch ở `Phòng Sen` (`2026-12-14`) và đặt thêm 1 lịch ở `Phòng Mai` (`2026-12-14`), quay lại màn `"Phòng họp"` kiểm tra ra `0, 1, 1`. |

## 3. Kết quả đối chiếu & kiểm thử

- **Ngày `2026-12-14` (mặc định):** `Phòng Sen: 1 lịch`, `Phòng Trúc: 1 lịch`, `Phòng Mai: 0 lịch` — khớp bảng (`evidence/01-rooms-2026-12-14.png`).
- **Ngày `2026-12-15`:** `Phòng Sen: 0 lịch`, `Phòng Trúc: 0 lịch`, `Phòng Mai: 1 lịch` — khớp bảng (`evidence/02-rooms-2026-12-15.png`).
- **Hủy lịch `id=1` (`Phòng Sen`, `2026-12-14`) + đặt thêm lịch mới (`Phòng Mai`, `2026-12-14`):** `Phòng Sen` giảm về `0 lịch`, `Phòng Mai` tăng lên `1 lịch`, `Phòng Trúc` giữ `1 lịch` (`evidence/03-rooms-after-cancel-and-book.png`).
- **Phạm vi giữ sạch:** Không có ảnh (`<img>`), không có bộ lọc dư (`<select>`), chỉ có duy nhất 1 ô chọn ngày.

## 4. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Không phát hiện chỗ lệch — agent chỉ chạm `src/Rooms.jsx` và `src/styles.css`, số đếm khớp hoàn toàn dữ liệu thực từ `/api/bookings`.
- Phát hiện bằng cách nào: Đối chiếu trực tiếp từng thẻ trên `http://localhost:5190` với bảng tính tay từ `npm run show:bookings` trước và sau khi hủy/đặt thêm lịch.
- Đã xử lý và kiểm lại ra sao: Mọi kịch bản đều đạt ngay lần kiểm đầu.
