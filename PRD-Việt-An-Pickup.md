PRD - App Việt An Pickup (Không bao gồm Scan)
Phiên bản: 1.0
Ngày: 2026-01-19

1) Mục tiêu
- Triển khai hệ thống mới cho App Việt An Pickup tập trung vào quy trình pickup.
- Đơn giản hóa phạm vi bằng cách loại bỏ toàn bộ tính năng scan liên quan warehouse.

2) Phạm vi
Trong phạm vi:
- Đăng nhập, duy trì phiên người dùng.
- Danh sách đơn pickup, phân loại theo trạng thái.
- Xem chi tiết đơn pickup và cập nhật trạng thái.
- Ghi nhận ghi chú, lý do hủy, thời gian chờ.
- Theo dõi lộ trình và lịch sử lộ trình.
- Thông báo và chi tiết thông báo.
- Quản lý tài khoản và đăng xuất.

Ngoài phạm vi:
- Quét mã vạch/QR.
- Scan warehouse và các luồng liên quan package scan.
- Chụp ảnh phục vụ scan warehouse.
- Xử lý dữ liệu scan và cập nhật scan warehouse.

3) Đối tượng người dùng
- Nhân viên pickup.
- Quản lý vận hành theo dõi tiến độ.

4) Hành trình người dùng chính
- Đăng nhập và vào màn hình chính.
- Xem danh sách đơn và lọc theo trạng thái.
- Mở chi tiết đơn, cập nhật trạng thái và ghi chú.
- Xem lộ trình, lịch sử lộ trình.
- Nhận thông báo và mở chi tiết.
- Đăng xuất và xóa dữ liệu phiên.

5) Yêu cầu chức năng
- Xác thực người dùng, lưu phiên đăng nhập.
- Đồng bộ danh sách đơn theo thời gian và trạng thái.
- Cập nhật trạng thái đơn với các trường bổ sung cần thiết.
- Ghi nhận thời gian chờ và dữ liệu lộ trình.
- Hiển thị thông báo theo tài khoản.
- Quản lý ngôn ngữ hiển thị.

6) Yêu cầu phi chức năng
- Hiệu năng: tải danh sách và chi tiết trong thời gian hợp lý.
- Độ ổn định: xử lý lỗi mạng rõ ràng, tránh treo ứng dụng.
- Bảo mật: bảo vệ token, không lộ thông tin nhạy cảm.
- Khả năng mở rộng: dễ mở rộng màn hình và luồng nghiệp vụ.

7) Phụ thuộc và giả định
- Backend cung cấp API cho danh sách đơn, chi tiết đơn, cập nhật trạng thái, lộ trình và thông báo.
- Dữ liệu người dùng và token được cấp hợp lệ.

8) Tiêu chí nghiệm thu
- Có thể đăng nhập và giữ phiên sau khi mở lại ứng dụng.
- Danh sách đơn hiển thị đúng, cập nhật theo trạng thái.
- Cập nhật trạng thái đơn thành công và phản hồi rõ ràng khi lỗi.
- Lộ trình và lịch sử lộ trình hiển thị đúng dữ liệu.
- Thông báo hiển thị đúng và mở chi tiết được.
- Không có bất kỳ luồng hoặc màn hình scan warehouse hoặc quét mã vạch.
