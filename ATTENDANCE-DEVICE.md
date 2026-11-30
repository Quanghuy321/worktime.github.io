# Tích hợp máy chấm công WorkTime

WorkTime đã có khung nhận sự kiện chấm công qua Firebase HTTPS Function `receiveAttendanceDeviceEvent`. Khung này **tắt mặc định** (`ATTENDANCE_DEVICE_ENABLED=false`) và không ảnh hưởng luồng demo hiện có: nhân viên vẫn có thể chấm công như trước, quản trị viên vẫn xem báo cáo như trước. Chưa triển khai hay kết nối thiết bị thật.

## Khi sẵn sàng kết nối thiết bị thật

1. Xác định model máy và cách lấy sự kiện từ API/SDK/giao thức của hãng; viết relay/adapter chuyển dữ liệu sang payload chuẩn bên dưới.
2. Trong trang Quản lý nhân viên, đặt **Mã nhân viên / mã máy** đúng với mã trên thiết bị. Mã được lưu chữ hoa ở `users/{uid}/employeeCode` và cần duy nhất.
3. Tạo token riêng cho máy/relay và lưu vào Firebase Functions Secret:

   ```sh
   firebase functions:secrets:set ATTENDANCE_DEVICE_TOKEN
   ```

4. Bật endpoint trong cấu hình môi trường triển khai bằng `ATTENDANCE_DEVICE_ENABLED=true`, sau đó triển khai backend và rules:

   ```sh
   firebase deploy --only functions:receiveAttendanceDeviceEvent,database
   ```

5. Cấu hình URL `https://us-central1-chamcong1-57c90.cloudfunctions.net/receiveAttendanceDeviceEvent` và header `X-Device-Token: <token>` ở relay. Giới hạn token cho thiết bị/relay và thay token nếu bị lộ.

## Payload chuẩn

```json
{
  "employeeCode": "NV001",
  "eventTime": "2026-11-26T08:02:15+07:00",
  "eventType": "in",
  "deviceId": "FACE-GATE-01",
  "eventId": "FACE-GATE-01-938172"
}
```

Có thể gửi nhiều sự kiện cùng lúc bằng `{ "events": [ ... ] }` (tối đa 100). `employeeCode` cũng nhận alias `employeeId` hoặc `userId`; thời gian nhận `eventTime`, `timestamp` hoặc `time` ở epoch milliseconds/seconds hoặc ISO-8601 kèm múi giờ. Nên gửi `eventType` (`in`/`out`) và `eventId` duy nhất. Nếu thiết bị chỉ phát một lượt quét không phân biệt vào/ra, bỏ `eventType`; WorkTime tự chuyển lượt đầu thành vào, lượt kế tiếp thành ra. Hành vi tự chuyển dựa trên trạng thái ca hiện tại, nên webhook có phân biệt sự kiện sẽ đáng tin cậy hơn khi máy gửi lại dữ liệu.

## Quy tắc ghi nhận

- Ca ngày: 06:00–17:59; ca đêm: từ 18:00 đến trước 06:00 hôm sau. Ca đêm sau nửa đêm gắn với ngày bắt đầu ca.
- Đi trễ/về sớm tính theo mốc 06:00/18:00 và dung sai 10 phút, cùng quy tắc báo cáo WorkTime.
- Dữ liệu ghi vào `attendance/{uid}/{yyyy-MM-dd}_{day|night}` bằng Firebase Admin SDK, nên hiện trong lịch sử/bảng chấm công và báo cáo sẵn có.
- Webhook dùng mã máy, không gửi ảnh khuôn mặt hay dữ liệu sinh trắc học vào WorkTime. Chỉ gửi mã nhân viên, thời điểm và loại sự kiện.
- Định dạng/API riêng của hãng phải được chuyển đổi tại relay sang payload trên. Cần model thiết bị/tài liệu giao thức để cấu hình bước chuyển đổi cụ thể.
