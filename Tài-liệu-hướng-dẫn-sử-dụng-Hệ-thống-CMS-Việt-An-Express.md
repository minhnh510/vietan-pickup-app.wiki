Chào mừng bạn đến với **Hệ thống Quản lý Vận chuyển & Lấy hàng (Pickup)** của Việt An Express. Tài liệu này cung cấp hướng dẫn chi tiết cách sử dụng các chức năng trên phiên bản Web (CMS) dành cho Quản lý, Điều phối viên và Nhân viên.

---

## 1. Tổng quan các vai trò (Role)
Hệ thống phân quyền người dùng thành các vai trò chính:
- **Admin (Quản trị viên)**: Toàn quyền truy cập hệ thống, quản lý người dùng, khách hàng, thống kê và cấu hình hệ thống.
- **FWD / Sale**: Có thể tạo mới yêu cầu lấy hàng (Pickup), theo dõi tiến độ các đơn hàng liên quan nhưng bị giới hạn quyền quản trị hệ thống.
- **Pickup & OPS (Nhân viên lấy hàng / Điều phối)**: Quản lý danh sách Pickup, nhận phân công, theo dõi bản đồ và thao tác các tác vụ vận hành.

---

## 2. Đăng nhập & Giao diện Trang chủ (Dashboard)
- **Đăng nhập**: Truy cập đường dẫn http://cms2.vietanexpress.com/, nhập **Tên đăng nhập** và **Mật khẩu**.
- **Trang chủ (`Home.aspx`)**: 
  - Hiển thị thống kê nhanh theo ngày (Tổng đơn, Đang chờ, Đang xử lý, Hoàn thành).
  - Khối **Thao tác nhanh** giúp truy cập nhanh vào Tạo đơn mới, Danh sách, Bản đồ hoặc Thống kê.
  - Theo dõi tức thời **Pickup gần đây** và **Hoạt động mới nhất**.

---

## 3. Quản lý Pickup (Lấy hàng)

### 3.1 Tạo Pickup mới (`CreatePickup.aspx`)
- Truy cập menu **Quản lý Pickup > Tạo Pickup mới**.
- Nhập thông tin khách hàng (Hệ thống có hỗ trợ tự động điền Tên, Số điện thoại, Địa chỉ khi chọn khách hàng đã có trong kho dữ liệu).
- Chọn **Thời gian lấy hàng**.
- Nhập thông tin hàng hóa (Số kiện, Trọng lượng sơ bộ). 
  - *Lưu ý*: Hệ thống có cảnh báo quá tải (vd: Xe máy không chở quá 40kg).
- Ghi chú thêm (nếu có) và nhấn **Tạo yêu cầu**.

### 3.2 Danh sách Pickup (`ListPickup.aspx`)
- Truy cập menu **Quản lý Pickup > Danh sách Pickup**.
- Tại đây, bạn có thể:
  - **Lọc và tìm kiếm**: Theo khoảng thời gian, theo Mã đơn, Tên khách hàng hoặc Địa chỉ.
  - **Phân công**: Nếu bạn có quyền, cột "Phân công" cho phép bạn chỉ định Nhân viên Pickup cụ thể cho từng đơn hàng (Chỉ định được khi đơn đang ở trạng thái *Pending*).
  - **Thao tác**: Hủy đơn hoặc Đánh dấu hoàn thành.
  - **Xem hình ảnh**: Nhấp vào hình thu nhỏ để xem album ảnh thực tế do nhân viên Pickup chụp tại chỗ.

---

## 4. Theo dõi & Thống kê

### 4.1 Theo dõi vị trí Bản đồ (`MapTracking.aspx`)
- Dành cho Điều phối viên / Admin để theo dõi vị trí thực tế của nhân viên.
- Bản đồ trực quan hiển thị các điểm nhân viên đang online.
- Nhấp vào biểu tượng nhân viên trên bản đồ để xem chi tiết thông tin nhân viên, trạng thái (Online / Offline) và các đơn Pickup mà nhân viên đó đang thực hiện.

### 4.2 Thống kê hiệu suất (`ListUserPickup.aspx`)
- Chức năng đánh giá tổng quan thời gian làm việc của nhân viên Pickup.
- Có thể lọc theo thời gian (Từ ngày - Đến ngày).
- Hiển thị các chỉ số:
  - **Tổng đơn hàng** đã nhận.
  - **Tổng thời gian pickup** (Thời gian di chuyển lấy hàng).
  - **Tổng thời gian chờ** (Thời gian dừng chờ tại điểm lấy hàng).
  - **Tổng chặng đường** di chuyển ước tính.

---

## 5. Công cụ Quản trị (Admin Tools)
*Lưu ý: Chỉ tài khoản Admin mới có thể nhìn thấy và truy cập khu vực này.*

### 5.1 Quản lý Khách hàng (`CustomerManagement.aspx`)
- Danh bạ lưu trữ thông tin Khách hàng thường xuyên.
- **Thêm mới/Sửa**: Mã khách hàng (Tự tạo nếu để trống), Tên, Địa chỉ, Nhân viên phụ trách và Trạng thái (Active / Inactive).
- Việc quản lý khách hàng tốt giúp thao tác "Tạo Pickup mới" diễn ra nhanh chóng hơn nhờ tính năng gợi ý và tự động điền (Autofill).

### 5.2 Quản lý User (`UserManagement.aspx`)
- Giám sát toàn bộ tài khoản đăng nhập vào hệ thống (Bao gồm cả App Mobile và Web).
- **Thêm mới/Sửa**: Cấp phát tài khoản, Mật khẩu, Chi nhánh công tác và **phân quyền (Role)**.
- Thay đổi trạng thái tài khoản (Khóa / Mở Khóa) hoặc Xóa người dùng.

---

## 6. Trải nghiệm nâng cao (UX/UI) trên Di động
- **Thiết kế thân thiện (Responsive)**: Phần mềm tương thích 100% khi sử dụng trên Mobile hay Máy tính bảng.
  - Menu (Sidebar) ở chế độ thu gọn, linh hoạt chuyển đổi ở góc màn hình.
  - Giao diện dạng thẻ (Card) chia rõ ràng nội dung, dễ đọc.
  - Tất cả các bảng dữ liệu (Danh sách Pickup, Thống kê, Danh sách User) đều được thiết kế để có thể **vuốt cuộn ngang** độc lập, thông báo và dropdown cũng sẽ tự động thu hẹp nhằm tối ưu diện tích trên màn hình điện thoại.

---

## 7. Các tính năng mở rộng & Tích hợp (Dự kiến)
- **TODO: API Order Pickup** - Hỗ trợ tích hợp đẩy đơn tự động từ hệ thống bên ngoài.

---
*Mọi thắc mắc kỹ thuật hoặc yếu cầu hỗ trợ bổ sung, vui lòng liên hệ Bộ phận Kỹ thuật XMT Solutions.*
