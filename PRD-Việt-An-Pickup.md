# PRD - Viet An Pickup

|  |  |
| --- | --- |
| Version | 1.0 |
| Date | 2026-01-19 |

## 1) Mục tiêu
- Triển khai hệ thống mới cho Web + App Việt An Pickup tập trung vào quy trình pickup.

## 2) Phạm vi
**Web**
- Tạo đơn pickup.
- Xem danh sách đơn pickup.
- Tracking các đơn pickup realtime.

**App**
- Đăng nhập, duy trì phiên người dùng.
- Danh sách đơn pickup, phân loại theo trạng thái.
- Xem chi tiết đơn pickup và cập nhật trạng thái.
- Ghi nhận ghi chú, lý do hủy, thời gian chờ.
- Tính và theo dõi lộ trình và lịch sử lộ trình đơn pickup.
- Thông báo cho nhân viên pickup.
- Quản lý tài khoản và đăng xuất.
-- Quét mã hàng (barcode/QR) để:
 ++ Xem thông tin chi tiết hàng hóa.
 ++ Thêm Other Charge cho từng kiện hoặc đơn.
 + Upload hình ảnh kiện hàng (có DIM và không DIM).
 + Kiểm tra trọng lượng kiện hàng khi lên xe.
 + Kiểm tra liên kết kiện hàng với Master Bill.
 + Kiểm tra Shipping Mark của kiện hàng.

## 3) Đối tượng người dùng
- Nhân viên pickup.
- Quản lý vận hành theo dõi tiến độ.

## 4) User flow
- Đăng nhập và vào màn hình Home.
- Xem danh sách đơn pickup và lọc theo trạng thái.
- Mở chi tiết, cập nhật thông tin, chụp ảnh và cập nhật trạng thái đơn pickup.
- Xem lộ trình, lịch sử lộ trình.
- Nhận thông báo khi có đơn pickup được điều phối.
- Đăng xuất và xóa dữ liệu phiên.

## 5) Yêu cầu chức năng
- Xác thực người dùng, lưu phiên đăng nhập.
- Đồng bộ danh sách đơn theo thời gian và trạng thái.
- Cập nhật trạng thái đơn pickup.
- Ghi nhận thời gian chờ và dữ liệu lộ trình.
- Hiển thị thông báo theo tài khoản.

## 6) Yêu cầu phi chức năng
- Hiệu năng: tải danh sách và chi tiết trong thời gian hợp lý.
- Độ ổn định: xử lý lỗi mạng rõ ràng, tránh treo ứng dụng.
- Bảo mật: bảo vệ api, không lộ thông tin nhạy cảm.
- Khả năng mở rộng: dễ mở rộng màn hình và luồng nghiệp vụ.

## 7) Phụ thuộc
- Backend cung cấp API cho danh sách đơn, chi tiết đơn, cập nhật trạng thái, lộ trình và thông báo.
- Dữ liệu người dùng được cấp hợp lệ.

## 8) Tiêu chí nghiệm thu
- Có thể đăng nhập và giữ phiên sau khi mở lại ứng dụng.
- Danh sách đơn hiển thị đúng, cập nhật theo trạng thái.
- Cập nhật trạng thái đơn thành công và phản hồi rõ ràng khi lỗi.
- Lộ trình và lịch sử lộ trình hiển thị đúng dữ liệu.
- Thông báo hiển thị đúng.

## 9. Công nghệ sử dụng
- Web + API: ASPX .NET.
- App: Android/iOS Kotlin Multiplatform.

## 10. Thời gian triển khai
- MVP: 2 tuần
Bao gồm: đăng nhập, danh sách đơn, cập nhật đơn thủ công, chụp ảnh, GPS tracking realtime.
- Hoàn thiện & nghiệm thu: 1 tháng
Bao gồm: fix bug, tối ưu hiệu năng, kiểm thử thực tế, nghiệm thu vận hành.

