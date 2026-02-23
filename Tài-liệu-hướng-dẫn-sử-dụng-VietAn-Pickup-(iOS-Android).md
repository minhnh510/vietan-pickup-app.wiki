## MỤC LỤC
1. [Giới thiệu](#giới-thiệu)
2. [Đăng nhập](#đăng-nhập)
3. [Hướng dẫn cho Admin/Sales](#hướng-dẫn-cho-nhân-viên-sales)
4. [Hướng dẫn cho Nhân viên Giao nhận](#hướng-dẫn-cho-nhân-viên-giao-nhận)
5. [Các tính năng chung](#các-tính-năng-chung)
6. [Xử lý sự cố](#xử-lý-sự-cố)

---

## GIỚI THIỆU

Ứng dụng VietAn Pickup là công cụ quản lý và theo dõi giao nhận đơn hàng, hỗ trợ:
- Quản lý đơn hàng pickup
- Theo dõi GPS và quãng đường di chuyển
- Chụp ảnh xác nhận giao hàng
- Nhận thông báo real-time
- Thống kê thời gian đợi và lấy đơn hàng

---

## ĐĂNG NHẬP

### Bước 1: Mở ứng dụng
- Tải ứng dụng thông qua Apple TestFlight: **https://testflight.apple.com/join/gEmY1V1N**
- Mở ứng dụng **VietAn Pickup** 

### Bước 2: Nhập thông tin đăng nhập
- **Email**: Nhập email đã được cấp bởi quản trị viên
- **Mật khẩu**: Nhập mật khẩu của bạn
- Nhấn nút **"Tiếp tục"** để đăng nhập

### Lưu ý:
- Nếu quên mật khẩu, liên hệ quản trị viên để reset

---

## HƯỚNG DẪN TỔNG QUAN

### 1. TRANG CHỦ

#### 1.1. Xem thông tin tổng quan
- **Đơn hàng hiện tại**: Hiển thị đơn hàng đang đi lấy
- **Quãng đường**: Tổng quãng đường đã di chuyển
- **Hoạt động gần đây**: 
  - Chờ xác nhận: Số đơn hàng đang chờ
  - Đang lấy: Số đơn hàng đang đi lấy
  - Hoàn thành: Số đơn hàng đã hoàn thành

#### 1.2. Thống kê
- **Tổng quãng đường**: Quãng đường tổng cộng đã di chuyển
- **Tổng thời gian hoàn thành**: Thời gian tổng cộng để hoàn thành các đơn hàng
- **Tổng thời gian chờ**: Thời gian chờ tổng cộng lấy đơn hàng

#### 1.3. Các thao tác trên trang chủ
- **Kéo xuống để làm mới**: Kéo màn hình xuống để cập nhật dữ liệu mới nhất
- **Nhấn vào icon thông báo**: Xem danh sách thông báo
- **Nhấn vào icon tài khoản**: Xem thông tin tài khoản

---

### 2. QUẢN LÝ ĐƠN HÀNG

#### 2.1. Các tab đơn hàng
Ứng dụng có 6 tab để lọc đơn hàng:
- **Tất cả**: Hiển thị tất cả đơn hàng
- **Chờ xác nhận**: Đơn hàng mới, chưa được xác nhận
- **Đã xác nhận**: Đơn hàng đã được xác nhận, chờ bắt đầu
- **Đang lấy**: Đơn hàng đang được đi lấy
- **Hoàn thành**: Đơn hàng đã hoàn thành
- **Đã huỷ**: Đơn hàng đã bị huỷ

#### 2.2. Tìm kiếm đơn hàng
1. Nhấn vào icon **🔍 (Tìm kiếm)** ở góc trên bên phải
2. Nhập thông tin cần tìm:
   - Mã đơn hàng
   - Mã Bill
   - Địa chỉ
   - Tên người liên hệ
   - Số điện thoại
3. Kết quả sẽ được lọc tự động

#### 2.3. Lọc theo ngày
1. Nhấn vào icon **⚙️ (Bộ lọc)** ở góc trên bên phải
2. Chọn khoảng thời gian:
   - **Hôm nay**: Chỉ hiển thị đơn hàng hôm nay
   - **7 ngày**: Hiển thị đơn hàng trong 7 ngày gần nhất
   - **14 ngày**: Hiển thị đơn hàng trong 14 ngày gần nhất
3. Hoặc nhập thủ công:
   - **Từ ngày**: Nhập ngày bắt đầu (định dạng: YYYY-MM-DD)
   - **Đến ngày**: Nhập ngày kết thúc (định dạng: YYYY-MM-DD)
4. Nhấn **"Áp dụng"** để lọc

#### 2.4. Xác nhận đơn hàng (Chờ xác nhận → Đã xác nhận)
1. Vào tab **"Chờ xác nhận"**
2. Chọn đơn hàng cần xác nhận
3. Nhấn nút **"Xác nhận"** (màu cam)
4. Đơn hàng sẽ chuyển sang trạng thái **"Đã xác nhận"**

#### 2.5. Xác nhận nhiều đơn hàng cùng lúc
1. Vào tab **"Chờ xác nhận"**
2. Chọn các đơn hàng cần xác nhận (checkbox sẽ xuất hiện)
3. Nhấn nút **"Xác nhận X"** (X là số đơn đã chọn) ở góc dưới bên phải
4. Tất cả đơn hàng đã chọn sẽ được xác nhận cùng lúc

#### 2.6. Xem chi tiết đơn hàng
1. Nhấn vào bất kỳ đơn hàng nào trong danh sách
2. Màn hình chi tiết hiển thị:
   - Trạng thái đơn hàng
   - Thời gian dự kiến đến
   - Địa chỉ giao hàng
   - Thông tin liên hệ
   - Thời gian lấy hàng
   - Khối lượng
   - Ghi chú (nếu có)
   - Toạ độ GPS

---

### 3. THÔNG BÁO

#### 3.1. Xem thông báo
1. Nhấn vào icon **🔔 (Thông báo)** ở trang chủ hoặc thanh điều hướng
2. Danh sách thông báo hiển thị

#### 3.2. Xem chi tiết thông báo
- Nhấn vào thông báo để xem nội dung chi tiết

---

### 4. TÀI KHOẢN

#### 4.1. Xem thông tin tài khoản
1. Nhấn vào tab **"Tài khoản"** ở thanh điều hướng dưới
2. Thông tin hiển thị:
   - Họ tên
   - Số điện thoại
   - Địa chỉ
   - Email
   - Thông tin công ty
   - Chi nhánh
   - Mã nhân viên

#### 4.2. Đổi ngôn ngữ
1. Vào màn hình **"Tài khoản"**
2. Tìm phần **"Ngôn ngữ"**
3. Nhấn vào dropdown và chọn:
   - **Tiếng Việt** (vi)
   - **English** (en)
4. Ứng dụng sẽ tự động đổi ngôn ngữ (có thể cần khởi động lại app)

#### 4.3. Đăng xuất
1. Vào màn hình **"Tài khoản"**
2. Nhấn nút **"Đăng xuất"** (màu đỏ)
3. Xác nhận đăng xuất
4. Ứng dụng sẽ quay về màn hình đăng nhập

---

## HƯỚNG DẪN CHO NHÂN VIÊN GIAO NHẬN

### 1. BẮT ĐẦU ĐƠN HÀNG (Đã xác nhận → Đang lấy)

#### 1.1. Từ danh sách đơn hàng
1. Vào tab **"Đã xác nhận"**
2. Chọn đơn hàng cần bắt đầu
3. Nhấn nút **"Bắt đầu"** (màu xanh)
4. Hệ thống sẽ:
   - Chuyển đơn hàng sang trạng thái **"Đang lấy"**
   - Tự động bật GPS tracking
   - Ghi nhận thời gian bắt đầu

#### 1.2. Từ màn hình chi tiết đơn hàng
1. Mở chi tiết đơn hàng có trạng thái **"Đã xác nhận"**
2. Nhấn nút **"Bắt đầu"** ở cuối màn hình
3. Hệ thống sẽ tự động:
   - Bật GPS tracking
   - Mở Google Maps để điều hướng (nếu cần)

---

### 2. THEO DÕI GPS VÀ QUÃNG ĐƯỜNG

#### 2.1. Màn hình Lộ trình
1. Nhấn vào tab **"Lộ trình"** ở thanh điều hướng
2. Thông tin hiển thị:
   - **Trạng thái tracking**: Đang theo dõi / Chưa theo dõi
   - **Quãng đường đã đi**: Hiển thị theo mét (m) hoặc kilomet (km)
   - **Vị trí hiện tại**: Tọa độ GPS (Lat, Lng)

#### 2.2. Bật/Tắt GPS Tracking
1. Vào màn hình **"Lộ trình"**
2. Nhấn nút **"Bắt đầu theo dõi"** hoặc **"Dừng theo dõi"**
3. Khi bật tracking:
   - Hệ thống sẽ tự động ghi nhận vị trí
   - Quãng đường sẽ được tính tự động
   - Thông báo real-time sẽ hiển thị quãng đường

#### 2.3. Lưu ý về GPS
- **Cấp quyền GPS**: Ứng dụng sẽ yêu cầu quyền truy cập vị trí
- **Quyền vị trí**: Bạn có thể chọn "Khi sử dụng" (When In Use) hoặc "Luôn luôn" (Always)
  - **"Khi sử dụng"**: Đủ để tracking khi app đang mở hoặc đang điều hướng (giống Google Maps)
  - **"Luôn luôn"**: Cho phép tracking ngay cả khi app ở background hoặc màn hình bị khóa
- **Độ chính xác**: GPS có độ chính xác ≤15m
- **Lọc khoảng cách**: Hệ thống chỉ ghi nhận di chuyển từ 0.5m - 2km (giống Strava)

---

### 3. ĐIỀU HƯỚNG ĐẾN ĐỊA CHỈ

#### 3.1. Mở Google Maps
1. Vào chi tiết đơn hàng
2. Nhấn nút **"Mở lộ trình Google Maps"**
3. Google Maps sẽ mở với điểm đến là địa chỉ đơn hàng

---

### 4. CHỤP ẢNH XÁC NHẬN

#### 4.1. Chụp ảnh khi đang lấy hàng
1. Vào chi tiết đơn hàng có trạng thái **"Đang lấy"**
2. Cuộn xuống phần **"Thông tin kiện hàng"**
3. Nhập thông tin:
   - **Số kiện**: Số lượng kiện hàng
   - **Khối lượng (kg)**: Trọng lượng hàng hóa
   - **Dim Convert Weight**: Kích thước (DxRxC) - tùy chọn
4. Nhấn vào icon **📷 (Camera)** để chụp ảnh
5. Chụp ảnh hàng hóa để xác nhận
6. Ảnh sẽ được tự động upload và hiển thị trong danh sách

#### 4.2. Lưu ý về camera
- **Cấp quyền camera**: Ứng dụng sẽ yêu cầu quyền truy cập camera
- **Cấp quyền lưu trữ**: Ứng dụng cần quyền lưu ảnh
- **Chụp nhiều ảnh**: Có thể chụp nhiều ảnh cho một đơn hàng
- **Xem lại ảnh**: Nhấn vào ảnh đã chụp để xem lại

---

### 5. HOÀN THÀNH ĐƠN HÀNG

#### 5.1. Hoàn thành đơn hàng
1. Đảm bảo đã:
   - Chụp ít nhất 1 ảnh xác nhận
   - Nhập đầy đủ thông tin kiện hàng (nếu cần)
2. Vào chi tiết đơn hàng có trạng thái **"Đang lấy"**
3. Nhấn nút **"Hoàn thành"** (màu xanh lá) ở cuối màn hình
4. Hệ thống sẽ:
   - Chuyển đơn hàng sang trạng thái **"Hoàn thành"**
   - Tự động tắt GPS tracking
   - Ghi nhận thời gian hoàn thành
   - Lưu tổng quãng đường đã di chuyển

#### 5.2. Thông tin được ghi nhận khi hoàn thành
- Thời gian bắt đầu
- Thời gian chờ - khi đến địa chỉ
- Thời gian hoàn thành
- Tổng quãng đường
- Số kiện hàng
- Khối lượng
- Kích thước (DxRxC)
- Ảnh xác nhận

---

### 6. HỦY ĐƠN HÀNG

#### 6.1. Hủy đơn hàng đang lấy
1. Vào chi tiết đơn hàng có trạng thái **"Đang lấy"**
2. Nhấn nút **"Huỷ"** (màu đỏ)
3. Nhập lý do hủy (bắt buộc)
4. Nhấn **"Xác nhận huỷ"**
5. Đơn hàng sẽ chuyển sang trạng thái **"Đã huỷ"**

#### 6.2. Lưu ý khi hủy
- Phải nhập lý do hủy
- GPS tracking sẽ tự động tắt
- Quãng đường đã di chuyển vẫn được ghi nhận

---

### 7. XEM THỐNG KÊ

#### 7.1. Trang chủ
- **Tổng quãng đường**: Tổng quãng đường đã di chuyển
- **Tổng thời gian hoàn thành**: Tổng thời gian để hoàn thành các đơn hàng
- **Tổng thời gian chờ**: Tổng thời gian chờ tại các điểm lấy hàng

#### 7.2. Chi tiết đơn hàng
- **Quãng đường đã di chuyển**: Quãng đường cho đơn hàng cụ thể
- **Thời gian bắt đầu/chờ/kết thúc**: Các mốc thời gian quan trọng

---

## CÁC TÍNH NĂNG CHUNG

### 1. Làm mới dữ liệu (Pull to Refresh)
- **Kéo xuống** ở đầu màn hình để làm mới dữ liệu
- Áp dụng cho: Trang chủ, Danh sách đơn hàng, Chi tiết đơn hàng

### 2. Thông báo Real-time
- Ứng dụng sẽ hiển thị thông báo khi:
  - Có đơn hàng mới được gán
  - Có cập nhật về đơn hàng
  - Quãng đường di chuyển được cập nhật

### 3. Tối ưu lộ trình
- Hệ thống có thể tự động sắp xếp đơn hàng theo khoảng cách
- Hiển thị khoảng cách từ vị trí hiện tại đến địa chỉ đơn hàng

### 4. Đa ngôn ngữ
- Hỗ trợ Tiếng Việt và English
- Đổi ngôn ngữ trong màn hình Tài khoản

---

## XỬ LÝ SỰ CỐ

### 1. Không đăng nhập được
- **Kiểm tra email và mật khẩu**: Đảm bảo nhập đúng
- **Kiểm tra kết nối mạng**: Đảm bảo có kết nối Internet
- **Liên hệ quản trị viên**: Nếu vẫn không được

### 2. GPS không hoạt động
- **Cấp quyền vị trí**: Vào Settings > Ứng dụng > VietAn Pickup > Quyền > Vị trí > Chọn "Khi sử dụng" hoặc "Luôn luôn"
  - **"Khi sử dụng"**: Đủ cho tracking khi app đang mở (giống Google Maps)
  - **"Luôn luôn"**: Cho phép tracking khi app ở background hoặc màn hình khóa
- **Bật GPS trên điện thoại**: Đảm bảo GPS đã được bật
- **Kiểm tra kết nối mạng**: GPS cần Internet để hoạt động tốt

### 3. Camera không hoạt động
- **Cấp quyền camera**: Vào Settings > Ứng dụng > VietAn Pickup > Quyền > Camera > Cho phép
- **Cấp quyền lưu trữ**: Vào Settings > Ứng dụng > VietAn Pickup > Quyền > Lưu trữ > Cho phép

### 4. Ảnh không upload được
- **Kiểm tra kết nối mạng**: Đảm bảo có Internet
- **Thử lại**: Chụp lại ảnh và upload
- **Kiểm tra dung lượng**: Đảm bảo còn đủ dung lượng lưu trữ

### 5. Ứng dụng chạy chậm
- **Đóng và mở lại app**: Khởi động lại ứng dụng
- **Xóa cache**: Vào Settings > Ứng dụng > VietAn Pickup > Xóa cache
- **Khởi động lại điện thoại**: Nếu vẫn chậm

### 6. Dữ liệu không cập nhật
- **Kéo xuống để làm mới**: Pull to refresh
- **Kiểm tra kết nối mạng**: Đảm bảo có Internet
- **Đăng xuất và đăng nhập lại**: Nếu vẫn không được

---

## LIÊN HỆ HỖ TRỢ

Nếu gặp vấn đề không thể tự xử lý, vui lòng liên hệ:
- **Email hỗ trợ**: xmtg11@gmail.com
- **Hotline**: +84828545322
- **Giờ làm việc**: 8:00 - 17:30 (Thứ 2 - Thứ 6)

---

## PHỤ LỤC

### A. Các trạng thái đơn hàng
- **Chờ xác nhận (Pending)**: Đơn hàng mới, chưa được xác nhận
- **Đã xác nhận (Confirmed)**: Đơn hàng đã được xác nhận, sẵn sàng bắt đầu
- **Đang lấy (InProgress)**: Đơn hàng đang được xử lý, GPS đang tracking
- **Hoàn thành (Completed)**: Đơn hàng đã hoàn thành, đã chụp ảnh và ghi nhận đầy đủ
- **Đã huỷ (Cancelled)**: Đơn hàng đã bị hủy

### B. Các icon và nút bấm
- **🔍**: Tìm kiếm
- **⚙️**: Bộ lọc
- **📷**: Camera / Chụp ảnh
- **🔔**: Thông báo
- **👤**: Tài khoản
- **🏠**: Trang chủ
- **📦**: Đơn hàng
- **📍**: Lộ trình

### C. Mẹo sử dụng
1. **Luôn bật GPS tracking** khi bắt đầu đơn hàng để ghi nhận quãng đường chính xác
2. **Chụp ảnh rõ ràng** để làm bằng chứng lấy hàng
3. **Kiểm tra thông báo thường xuyên** để không bỏ lỡ đơn hàng mới
4. **Sử dụng tính năng tìm kiếm** để nhanh chóng tìm đơn hàng cần xử lý
5. **Lọc theo ngày** để quản lý đơn hàng hiệu quả hơn

---

**Phiên bản tài liệu**: 1.0.4  
**Ngày cập nhật**: 2025  
**Tác giả**: XMT Solutions Development Team






