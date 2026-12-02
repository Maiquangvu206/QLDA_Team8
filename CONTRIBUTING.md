# Quy ước phát triển Team 8

Áp dụng cho toàn bộ dự án thương mại điện tử B2C dùng Flutter Web, Dart và PHP. Mỗi nhánh và pull request (PR) tập trung vào một hạng mục trong [checklist v1.0](CHECKLIST-DATN.md) hoặc một lỗi cụ thể.

## Viết code

- **Flutter/Dart** — Dùng `snake_case` cho tên tệp, `UpperCamelCase` cho kiểu và widget, `lowerCamelCase` cho biến và hàm. Đặt logic gọi API ngoài widget hiển thị. Xử lý trạng thái đang tải, dữ liệu rỗng và lỗi ở các màn hình có gọi API.
- **PHP/API** — Dùng PSR-12, kiểm tra dữ liệu đầu vào và quyền truy cập ở backend, dùng truy vấn có tham số. Trả JSON và mã HTTP phù hợp. Khi sửa hợp đồng API, cập nhật tài liệu API và phần Flutter gọi API trong cùng thay đổi hoặc ghi rõ PR phụ thuộc.
- **Cơ sở dữ liệu** — Lưu thay đổi lược đồ bằng tập lệnh SQL có thể chạy theo thứ tự. Khi sửa luồng đặt hàng, kiểm tra giỏ vượt tồn kho và tính nhất quán giữa đơn hàng với số lượng tồn kho.
- **Cấu hình** — Dùng cấu hình môi trường cho mật khẩu và khóa. Tệp mẫu như `.env.example` chỉ chứa giá trị minh họa. Loại tệp cấu hình cục bộ, đầu ra build và dữ liệu thật khỏi commit.
- **Trước khi commit** — Chạy `dart format .` và `flutter analyze` trong thư mục dự án Flutter, `flutter test` nếu có bộ test, và `php -l <tep-php>` cho từng tệp PHP đã sửa. Chạy thử luồng bị ảnh hưởng và ghi kết quả vào PR.

## Pull và tạo nhánh

Kiểm tra `git status` trước khi chuyển nhánh. Nếu còn thay đổi đang làm, lưu chúng bằng commit trên nhánh hiện tại hoặc stash trước khi tiếp tục.

```bash
git switch main
git pull --ff-only origin main
git switch -c feat/cart-quantity
```

Dùng tiền tố `feat/`, `fix/`, `docs/` hoặc `chore/`, theo sau là tên ngắn như `fix/order-stock`. Để đồng bộ nhánh đang làm với `main`, đứng trên nhánh công việc, lưu thay đổi đang làm rồi chạy:

```bash
git fetch origin
git merge origin/main
```

Nếu có xung đột, dùng `git status` để xác định tệp, thống nhất với người cùng sửa khi cần, rồi chạy lại kiểm tra. Dùng `git add -- <tep-da-giai-quyet>` và `git commit` để hoàn tất merge, hoặc `git merge --abort` để hủy. Nếu nhánh công việc được dùng chung, đồng bộ các commit mới trên chính nhánh đó trước khi push.

## Commit, push và mở PR

Dùng dạng `feat(cart): support quantity updates`, `fix(order): validate stock` hoặc `docs: update API examples`. Kiểm tra nội dung đã stage trước khi commit.

```bash
git status --short
git add -- <tep-can-commit>
git diff --cached
git commit -m "feat(cart): support quantity updates"
git push -u origin feat/cart-quantity
```

- Những lần sau trên cùng nhánh dùng `git push`. Nếu bị từ chối vì nhánh GitHub có commit mới, chạy `git fetch origin`, xem thay đổi và hợp nhất nhánh tương ứng trước khi thử lại. Tránh force push.
- Push lên nhánh công việc và mở PR vào `main`. Trong PR, ghi thay đổi, hạng mục liên quan, cách kiểm tra và kết quả. Đính kèm ảnh khi sửa giao diện.
- Nhờ ít nhất một thành viên khác review. Merge qua GitHub sau khi xử lý góp ý và các kiểm tra được cấu hình đã đạt. Sau khi merge, cập nhật `main` cục bộ bằng `git pull --ff-only origin main`.
