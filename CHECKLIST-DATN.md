# Checklist Phạm Vi Đồ Án Tốt Nghiệp (v1.0)

## 1. Thông tin đề tài

- **Tên đề tài:** Xây dựng hệ thống Thương mại Điện tử B2C trên nền tảng Flutter
- **Đơn vị:** Trường Đại học Thuỷ Lợi – Khoa Công nghệ Thông tin
- **Giáo viên hướng dẫn:** TS. Đỗ Oanh Cương
- **Nền tảng sản phẩm:** Ứng dụng Web thương mại điện tử B2C chuyên cung cấp sản phẩm công nghệ (điện thoại thông minh, máy tính, thiết bị gia dụng thông minh và phụ kiện đi kèm).

---

## 2. Tóm tắt bài toán & Mục tiêu cốt lõi

### Bài toán cần giải quyết
Xây dựng một website thương mại điện tử hoàn chỉnh cho phép doanh nghiệp/nhà cung cấp trưng bày, quản lý sản phẩm công nghệ và giúp khách hàng dễ dàng tìm kiếm, xem thông số kỹ thuật, đánh giá, đặt mua và thanh toán trực tuyến một cách thuận tiện, an toàn trên nhiều thiết bị và trình duyệt.

### Mục tiêu cốt lõi (5 mục tiêu)
1. **Giao diện Web chuyên nghiệp, thân thiện:** Thiết kế giao diện trực quan, hấp dẫn, dễ sử dụng, dễ tìm kiếm thông tin và tương thích đa thiết bị, đa trình duyệt.
2. **Hệ thống quản lý sản phẩm & đơn hàng hiệu quả:** Xây dựng hệ thống quản lý đầy đủ thông tin sản phẩm, danh mục, giá cả, số lượng hàng tồn kho và đơn hàng.
3. **Trải nghiệm mua sắm trực tuyến thuận tiện, an toàn:** Đáp ứng trọn vẹn luồng đăng ký/đăng nhập, tìm kiếm, xem chi tiết, đánh giá, quản lý giỏ hàng và thanh toán.
4. **Kênh tương tác và hỗ trợ khách hàng:** Xây dựng các kênh tương tác gồm chat trực tuyến, hỗ trợ qua email và điện thoại.
5. **Hoàn thiện và triển khai website hoạt động thực tế:** Kết nối đồng bộ Frontend (Flutter/Dart), Backend (PHP) và CSDL (phpMyAdmin), triển khai website truy cập được trực tuyến.

---

## 3. Checklist Phạm Vi 3 Trụ Cột

### Trụ cột 1: Công nghệ (Tech Stack & Nền tảng)
- [ ] **Ngôn ngữ lập trình Dart & Framework Flutter (Flutter Web):** Xây dựng mã nguồn Frontend và biên dịch thành ứng dụng Web chạy trên trình duyệt.
- [ ] **Ngôn ngữ Backend PHP:** Xử lý nghiệp vụ máy chủ, xác thực và trao đổi dữ liệu giữa Frontend với cơ sở dữ liệu.
- [ ] **Cơ sở dữ liệu MySQL/MariaDB qua phpMyAdmin:** Thiết kế, lưu trữ và quản trị dữ liệu sản phẩm, người dùng, giỏ hàng, đơn hàng và đánh giá.
- [ ] **Thư viện & công cụ phát triển Flutter/PHP:** Sử dụng các thư viện UI, gọi HTTP/REST API và quản lý trạng thái phục vụ xây dựng giao diện trực quan.
- [ ] **Tương thích đa thiết bị & đa trình duyệt:** Đảm bảo giao diện Flutter Web hiển thị ổn định trên desktop, tablet, mobile và các trình duyệt phổ biến.
- [ ] **Triển khai (Deploy) Website hoạt động:** Đóng gói và đưa hệ thống Frontend, Backend và CSDL lên môi trường web để truy cập được trực tuyến.

### Trụ cột 2: Hạ tầng và API (Cơ sở dữ liệu, Backend PHP & Kênh vận hành)
- [ ] **CSDL Người dùng & Tài khoản:** Lưu trữ thông tin đăng ký, đăng nhập, hồ sơ khách hàng và phân quyền quản trị/người dùng.
- [ ] **CSDL Danh mục & Sản phẩm công nghệ:** Lưu trữ danh mục (điện thoại, máy tính, gia dụng thông minh, phụ kiện), tên, hình ảnh, mô tả, thông số kỹ thuật, giá cả và số lượng tồn kho.
- [ ] **CSDL Giỏ hàng, Đơn hàng & Đánh giá:** Lưu trữ giỏ hàng, chi tiết đơn hàng, trạng thái đơn hàng và dữ liệu đánh giá sản phẩm từ người dùng.
- [ ] **API Đăng ký, Đăng nhập & Quản lý tài khoản:** Cung cấp các endpoint PHP xác thực người dùng và xem/cập nhật thông tin tài khoản cá nhân.
- [ ] **API Sản phẩm, Danh mục & Tìm kiếm:** Cung cấp dữ liệu danh sách sản phẩm theo danh mục, chi tiết sản phẩm (ảnh, mô tả, thông số kỹ thuật) và truy vấn tìm kiếm theo từ khóa.
- [ ] **API Quản lý sản phẩm & Tồn kho (Admin):** Cho phép thêm, sửa, xóa sản phẩm, cập nhật danh mục, giá bán và điều chỉnh số lượng hàng tồn kho.
- [ ] **API Giỏ hàng & Thanh toán/Đặt hàng:** Hỗ trợ thêm/sửa/xóa sản phẩm trong giỏ hàng, tạo đơn hàng, xử lý thanh toán và cập nhật tồn kho.
- [ ] **API Quản lý đơn hàng:** Cho phép khách hàng theo dõi đơn hàng và quản trị viên xem, cập nhật trạng thái xử lý đơn hàng.
- [ ] **API Đánh giá sản phẩm:** Tiếp nhận và trả về danh sách đánh giá/nhận xét của khách hàng theo từng sản phẩm.
- [ ] **Hạ tầng kênh hỗ trợ qua Email & Điện thoại:** Thiết lập cơ chế gửi email thông báo/hỗ trợ và lưu trữ thông tin liên hệ hotline cho khách hàng.
- [ ] **Hạ tầng kênh Chat trực tuyến:** Thiết lập dịch vụ hoặc widget nhắn tin hỗ trợ khách hàng trực tiếp trên website.
- [ ] **Hạ tầng Hosting / Web Server triển khai:** Cấu hình máy chủ web hỗ trợ PHP, cơ sở dữ liệu MySQL/phpMyAdmin và phục vụ tệp tĩnh Flutter Web.

### Trụ cột 3: UI (Giao diện người dùng)
- [ ] **Giao diện tổng thể trực quan & Responsive:** Thiết kế bố cục thống nhất, đẹp mắt, dễ dùng và tự co giãn theo kích thước màn hình thiết bị.
- [ ] **Trang chủ & Trưng bày danh mục sản phẩm:** Hiển thị banner giới thiệu và các nhóm sản phẩm công nghệ (điện thoại thông minh, máy tính, gia dụng thông minh, phụ kiện).
- [ ] **Thanh tìm kiếm & Trang danh sách sản phẩm:** Hỗ trợ nhập từ khóa tìm kiếm, hiển thị danh sách sản phẩm kèm ảnh, tên, giá và bộ lọc theo danh mục.
- [ ] **Trang chi tiết sản phẩm:** Hiển thị đầy đủ hình ảnh, mô tả, bảng thông số kỹ thuật, giá cả, số lượng tồn kho và nút thêm vào giỏ hàng.
- [ ] **Khu vực đánh giá sản phẩm trên UI:** Hiển thị nhận xét/đánh giá từ người mua và biểu mẫu gửi đánh giá mới.
- [ ] **Màn hình Đăng ký & Đăng nhập:** Giao diện nhập thông tin tài khoản, kiểm tra dữ liệu đầu vào và điều hướng sau đăng nhập.
- [ ] **Trang quản lý tài khoản người dùng:** Cho phép người dùng xem/chỉnh sửa thông tin cá nhân và xem lại lịch sử đơn hàng đã mua.
- [ ] **Trang Giỏ hàng (Quản lý giỏ hàng):** Hiển thị các sản phẩm đã chọn, cho phép tăng/giảm số lượng, xóa sản phẩm và xem tổng tiền tạm tính.
- [ ] **Trang Thanh toán (Checkout):** Giao diện xác nhận địa chỉ giao hàng, chọn phương thức thanh toán và hoàn tất đặt hàng.
- [ ] **Giao diện Quản lý sản phẩm, danh mục & tồn kho (Admin):** Bảng điều khiển giúp nhà cung cấp/quản trị viên thêm, sửa, xóa sản phẩm và cập nhật tồn kho.
- [ ] **Giao diện Quản lý đơn hàng (Admin):** Màn hình theo dõi danh sách đơn đặt hàng, chi tiết đơn và cập nhật trạng thái giao hàng.
- [ ] **Giao diện kênh hỗ trợ Email & Điện thoại:** Trang/khu vực liên hệ với biểu mẫu gửi email hỗ trợ và thông tin đường dây nóng.
- [ ] **Giao diện Chat trực tuyến:** Nút hoặc khung chat nổi cho phép khách hàng gửi tin nhắn tương tác trực tiếp với bộ phận hỗ trợ.

---

## 4. Bảng Tổng Hợp Phân Loại MoSCoW (Phiên bản v1.0)

> **Quy ước phân loại cho v1.0:** Tập trung hoàn thiện luồng mua sắm B2C cốt lõi (xem – tìm kiếm – giỏ hàng – đặt hàng – quản lý sản phẩm/đơn hàng) chạy ổn định trên nền tảng Flutter Web + PHP + phpMyAdmin, trước khi mở rộng các tính năng tương tác nâng cao hoặc tích hợp bên thứ ba.

| STT | Trụ cột | Hạng mục | Phân loại MoSCoW | Lý do ngắn gọn |
| :-: | :--- | :--- | :---: | :--- |
| 1 | Công nghệ | Ngôn ngữ Dart & Framework Flutter (Flutter Web) | **Must** | Nền tảng Frontend bắt buộc được xác định trong tên đề tài và hướng giải quyết. |
| 2 | Công nghệ | Ngôn ngữ Backend PHP | **Must** | Công nghệ Backend lõi để xử lý dữ liệu và nghiệp vụ theo đề cương. |
| 3 | Công nghệ | Cơ sở dữ liệu MySQL/MariaDB qua phpMyAdmin | **Must** | Hệ thống lưu trữ dữ liệu bắt buộc cho sản phẩm, người dùng và đơn hàng. |
| 4 | Công nghệ | Thư viện & công cụ phát triển Flutter/PHP | **Must** | Cần thiết để xây dựng UI và kết nối HTTP API giữa Flutter Web và PHP. |
| 5 | Công nghệ | Tương thích đa thiết bị & đa trình duyệt | **Should** | Đảm bảo yêu cầu kết quả dự kiến về hiển thị tốt trên các màn hình/trình duyệt khác nhau. |
| 6 | Công nghệ | Triển khai (Deploy) Website hoạt động | **Should** | Mục tiêu kết quả dự kiến là website truy cập được, có thể thực hiện ở giai đoạn hoàn thiện cuối v1.0. |
| 7 | Hạ tầng & API | CSDL Người dùng & Tài khoản | **Must** | Dữ liệu nền tảng cho tính năng đăng ký, đăng nhập và quản lý người dùng. |
| 8 | Hạ tầng & API | CSDL Danh mục & Sản phẩm công nghệ | **Must** | Cốt lõi để lưu thông tin, hình ảnh, thông số kỹ thuật, giá và tồn kho sản phẩm. |
| 9 | Hạ tầng & API | CSDL Giỏ hàng, Đơn hàng & Đánh giá | **Must** | Lưu trữ luồng mua hàng, đơn hàng (Must) và bảng đánh giá chuẩn bị cho tính năng đánh giá. |
| 10 | Hạ tầng & API | API Đăng ký, Đăng nhập & Quản lý tài khoản | **Must** | Chức năng xác thực và quản lý tài khoản người dùng cốt lõi của hệ thống B2C. |
| 11 | Hạ tầng & API | API Sản phẩm, Danh mục & Tìm kiếm | **Must** | Phục vụ hiển thị sản phẩm, thông số kỹ thuật và tìm kiếm sản phẩm trên web. |
| 12 | Hạ tầng & API | API Quản lý sản phẩm & Tồn kho (Admin) | **Must** | Đáp ứng mục tiêu hệ thống quản lý sản phẩm, danh mục, giá cả và số lượng tồn kho. |
| 13 | Hạ tầng & API | API Giỏ hàng & Thanh toán/Đặt hàng | **Must** | Hoàn thiện luồng mua hàng cốt lõi (thêm giỏ hàng, tạo đơn, thanh toán cơ bản/COD). |
| 14 | Hạ tầng & API | API Quản lý đơn hàng | **Must** | Bắt buộc để theo dõi và xử lý đơn hàng ở cả phía khách hàng và quản trị. |
| 15 | Hạ tầng & API | API Đánh giá sản phẩm | **Should** | Có trong bài toán cần giải quyết, nhưng không chặn luồng mua hàng chính khi ra mắt v1.0. |
| 16 | Hạ tầng & API | Hạ tầng kênh hỗ trợ Email & Điện thoại | **Should** | Đáp ứng mục tiêu hỗ trợ khách hàng với chi phí triển khai đơn giản (form mail/hotline). |
| 17 | Hạ tầng & API | Hạ tầng kênh Chat trực tuyến | **Could** | Giúp tăng tương tác khách hàng theo mục tiêu 4, có thể tích hợp widget nhẹ nếu kịp tiến độ. |
| 18 | Hạ tầng & API | Hạ tầng Hosting / Web Server triển khai | **Should** | Cần thiết để đưa hệ thống từ localhost lên môi trường truy cập trực tuyến khi nghiệm thu. |
| 19 | UI | Giao diện tổng thể trực quan & Responsive | **Should** | Thiết kế trực quan là Must, nhưng tối ưu responsive chi tiết trên mọi thiết bị hoàn thiện dần ở mức Should. |
| 20 | UI | Trang chủ & Trưng bày danh mục sản phẩm | **Must** | Cửa ngõ chính trưng bày sản phẩm công nghệ và điều hướng người dùng. |
| 21 | UI | Thanh tìm kiếm & Trang danh sách sản phẩm | **Must** | Giúp người dùng tìm kiếm và duyệt sản phẩm nhanh chóng ngay từ v1.0. |
| 22 | UI | Trang chi tiết sản phẩm (ảnh, mô tả, thông số, giá) | **Must** | Trực tiếp phục vụ quyết định mua hàng và nút thêm vào giỏ hàng của khách. |
| 23 | UI | Khu vực đánh giá sản phẩm trên UI | **Should** | Hỗ trợ tham khảo và gửi nhận xét sản phẩm, triển khai ngay sau luồng mua hàng lõi. |
| 24 | UI | Màn hình Đăng ký & Đăng nhập | **Must** | Bắt buộc để định danh khách hàng trước khi đặt hàng và quản lý tài khoản. |
| 25 | UI | Trang quản lý tài khoản người dùng | **Should** | Cho phép cập nhật hồ sơ và xem lại đơn hàng thuận tiện sau khi đã có luồng đặt hàng. |
| 26 | UI | Trang Giỏ hàng (Quản lý giỏ hàng) | **Must** | Chức năng mua sắm bắt buộc để điều chỉnh số lượng và tổng hợp sản phẩm trước khi thanh toán. |
| 27 | UI | Trang Thanh toán (Checkout) | **Must** | Bước cuối cùng không thể thiếu để hoàn tất quy trình đặt mua sản phẩm. |
| 28 | UI | Giao diện Quản lý sản phẩm, danh mục & tồn kho (Admin) | **Must** | Cần thiết để nhập/cập nhật dữ liệu sản phẩm và tồn kho phục vụ vận hành hệ thống. |
| 29 | UI | Giao diện Quản lý đơn hàng (Admin) | **Must** | Giúp quản trị viên tiếp nhận và cập nhật trạng thái đơn hàng của khách. |
| 30 | UI | Giao diện kênh hỗ trợ Email & Điện thoại | **Should** | Cung cấp thông tin liên hệ và form gửi yêu cầu hỗ trợ nhanh gọn cho khách hàng. |
| 31 | UI | Giao diện Chat trực tuyến | **Could** | Tăng tính tương tác trên UI, ưu tiên làm bổ sung sau khi các màn hình mua bán lõi ổn định. |
| 32 | Mở rộng (Ngoài v1.0) | Tích hợp cổng thanh toán trực tuyến thực tế (VNPay, MoMo, thẻ) | **Won't** | Để phiên bản sau; v1.0 dùng thanh toán khi nhận hàng (COD) hoặc giả lập thanh toán an toàn để tránh thủ tục merchant phức tạp. |
| 33 | Mở rộng (Ngoài v1.0) | Hệ thống Live Chat real-time tự dựng bằng WebSocket đa nhân viên | **Won't** | Không phù hợp kiến trúc PHP cơ bản ở v1.0; chuyển sang giai đoạn sau hoặc thay bằng widget chat/email. |
| 34 | Mở rộng (Ngoài v1.0) | Phát hành ứng dụng Mobile Native riêng (Android/iOS) | **Won't** | Đề cương tập trung vào nền tảng Web (Flutter Web); bản mobile app trên store để dành cho phiên bản kế tiếp. |