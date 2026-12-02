# Checklist phạm vi ĐATN v1.0

**Đề tài** — Xây dựng hệ thống thương mại điện tử B2C trên nền tảng Flutter.

**Mục tiêu** — Xây dựng website bán thiết bị công nghệ để khách hàng tìm, xem và đặt mua sản phẩm. Quản trị viên quản lý danh mục, sản phẩm, giá, tồn kho và đơn hàng. Website demo cần truy cập được trên trình duyệt máy tính và điện thoại.

**Căn cứ** — `TomTatDeCuongDATN.docx`, các mục Tóm tắt đề tài, Các mục tiêu chính và Kết quả dự kiến. Các mức MoSCoW, phương án triển khai và tiêu chí nghiệm thu dưới đây là đề xuất cho nhóm.

**Quy ước** — Must là điều kiện nghiệm thu v1.0. Should được ưu tiên sau Must. Could thực hiện nếu còn thời gian. Won’t nằm ngoài phạm vi v1.0.

## 1. Công nghệ

- [ ] **Must** — Dùng Flutter Web và Dart cho frontend, PHP cho backend. Build được frontend và chạy được backend theo hướng dẫn của repo.
- [ ] **Must** — Dùng MySQL hoặc MariaDB để lưu tài khoản, danh mục, sản phẩm, giỏ hàng và đơn hàng. Dùng phpMyAdmin để quản trị dữ liệu. Bàn giao lược đồ và dữ liệu mẫu đủ cho luồng demo.
- [ ] **Must** — Triển khai website và API trên môi trường demo có HTTPS. Xác nhận mở được website từ một thiết bị khác và tải được dữ liệu sản phẩm qua API.
- [ ] **Should** — Tự động kiểm tra bản build frontend và cú pháp PHP khi cập nhật mã nguồn.
- [ ] **Could** — Có bộ dữ liệu demo mở rộng cho nhiều danh mục và trạng thái tồn kho.
- [ ] **Won’t** — Phát hành ứng dụng Android hoặc iOS riêng.

## 2. Hạ tầng API

- [ ] **Must** — API trả dữ liệu JSON và mã HTTP phù hợp. Ghi lại phương thức, đường dẫn, dữ liệu vào, dữ liệu trả về và lỗi cho các API chính. Cấu hình CORS nếu frontend và API khác origin.
- [ ] **Must** — Đăng ký, đăng nhập, đăng xuất và xem thông tin tài khoản. Băm mật khẩu, kiểm tra xác thực và phân quyền ở backend. Khách hàng chỉ truy cập dữ liệu của mình.
- [ ] **Must** — Lấy danh sách sản phẩm, tìm theo tên và xem chi tiết gồm ảnh, mô tả, thông số, giá và tình trạng còn hàng.
- [ ] **Must** — Thêm, đổi số lượng và xóa sản phẩm trong giỏ. Khi đặt hàng, máy chủ tính lại tổng tiền, kiểm tra tồn kho và lưu đơn cùng chi tiết đơn. Ghi đơn và cập nhật tồn kho trong cùng giao dịch để tránh bán vượt số lượng.
- [ ] **Must** — Hỗ trợ thanh toán khi nhận hàng (COD) cho luồng demo. Khách hàng xem được lịch sử và trạng thái đơn của mình.
- [ ] **Must** — Quản trị viên tạo, sửa và ẩn sản phẩm, quản lý danh mục, giá và tồn kho, xem và cập nhật trạng thái đơn. Thử gọi API quản trị bằng tài khoản khách và xác nhận bị từ chối.
- [ ] **Should** — Khách đã mua sản phẩm có thể gửi điểm và nhận xét. API trả các đánh giá đã lưu trên trang chi tiết.
- [ ] **Could** — Bổ sung lọc theo danh mục, khoảng giá và phân trang danh sách sản phẩm.
- [ ] **Won’t** — Tích hợp cổng thanh toán trực tuyến hoặc đồng bộ đơn với hãng vận chuyển.

## 3. Giao diện người dùng (UI)

- [ ] **Must** — Có danh sách, ô tìm kiếm và trang chi tiết sản phẩm. Khách nhìn thấy ảnh, mô tả, thông số, giá và tình trạng còn hàng trước khi thêm vào giỏ.
- [ ] **Must** — Có màn hình đăng ký, đăng nhập và tài khoản. Hiển thị lỗi nhập liệu và thông báo khi phiên đăng nhập hết hạn.
- [ ] **Must** — Có màn hình giỏ hàng, đặt hàng COD, xác nhận đơn và lịch sử đơn. Khách xem được tổng tiền trước khi xác nhận và thấy lỗi rõ ràng khi số lượng vượt tồn kho.
- [ ] **Must** — Có giao diện quản trị danh mục, sản phẩm, giá, tồn kho và đơn hàng. Xác nhận thay đổi đã lưu xuất hiện ở màn hình tương ứng.
- [ ] **Must** — Kiểm tra luồng mua hàng trên Chrome và Edge ở kích thước máy tính và điện thoại. Kiểm tra trạng thái tải, danh sách rỗng và lỗi API tại các màn hình chính.
- [ ] **Should** — Hiển thị điểm và nhận xét trên trang chi tiết. Hiển thị thông tin liên hệ hỗ trợ qua email hoặc điện thoại.
- [ ] **Could** — Thêm nút truy cập kênh chat hỗ trợ có sẵn của cửa hàng.
- [ ] **Won’t** — Xây dựng hệ thống chat thời gian thực riêng.

## Nghiệm thu và trình bày

- [ ] Chạy luồng khách hàng từ đăng ký, đăng nhập, tìm sản phẩm, xem chi tiết, thêm vào giỏ đến đặt hàng COD và xem trạng thái đơn.
- [ ] Chạy luồng quản trị từ cập nhật giá và tồn kho đến xử lý đơn. Kiểm tra khách hàng thấy trạng thái mới và tồn kho giảm đúng sau khi đặt hàng.
- [ ] Kiểm tra giỏ vượt tồn kho, truy cập đơn của tài khoản khác và gọi API quản trị bằng tài khoản khách.
- [ ] Khi trình bày, nêu mục tiêu đề tài, demo luồng mua và xử lý đơn, giải thích các quyết định về COD, đánh giá và hỗ trợ khách hàng theo MoSCoW.
- [ ] Nộp checklist Markdown trên GitHub và dùng liên kết đến tệp làm minh chứng nộp bài.

### Quyết định cần nhóm chốt

- Chọn MySQL hay MariaDB, môi trường triển khai demo và kênh hỗ trợ sẽ dùng.
- Xác nhận COD đủ cho phạm vi nghiệm thu v1.0. Đề cương có yêu cầu thanh toán và chưa chỉ định phương thức.
