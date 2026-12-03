# Tài Liệu Phân Tích Phạm Vi Dự Án Và Phân Loại Yêu Cầu Theo Phương Pháp MoSCoW

**Môn học:** Quản lý dự án phần mềm  
**Đề tài:** Ứng dụng hỗ trợ lập kế hoạch học tập cá nhân hóa cho sinh viên bằng AI (*AI Study Planner*)  
**Vai trò thực hiện:** Chuyên viên Phân tích nghiệp vụ (*Business Analyst*)

---

## I. Tổng quan đề tài

### 1.1. Tên đề tài
**Ứng dụng hỗ trợ lập kế hoạch học tập cá nhân hóa cho sinh viên bằng AI (AI Study Planner).**

### 1.2. Lý do lựa chọn đề tài
Trong môi trường đại học, sinh viên phải tự chủ gần như hoàn toàn việc sắp xếp thời gian giữa lịch học trên lớp, lịch thi, bài tập cá nhân, đồ án nhóm và các hoạt động ngoại khóa. Khác với bậc phổ thông có thời khóa biểu cố định cả ngày, quỹ thời gian của sinh viên phân mảnh theo từng buổi học, môn học và từng giai đoạn trong học kỳ.

Việc quản lý kế hoạch học tập bằng sổ tay, bảng tính hoặc các ứng dụng ghi chú rời rạc thường dẫn đến tình trạng quên hạn nộp bài tập (*deadline*), phân bổ thời gian chưa cân đối giữa các môn có mức độ quan trọng khác nhau hoặc dồn việc vào sát kỳ thi. Sự phát triển của các mô hình trí tuệ nhân tạo tạo sinh (*Generative AI*) thông qua API cho phép phân tích đồng thời nhiều ràng buộc (lịch cố định, thời gian rảnh, độ ưu tiên, khối lượng ước tính) để đề xuất lịch tự học sát với nhu cầu từng cá nhân. Vì vậy, việc lựa chọn đề tài này vừa mang tính thực tiễn cao đối với đời sống học đường, vừa có quy mô hợp lý để một nhóm sinh viên phân tích, quản lý phạm vi và triển khai hoàn chỉnh trong thời gian đồ án môn học.

### 1.3. Thực trạng và vấn đề cần giải quyết
Qua quá trình quan sát thói quen học tập phổ biến của sinh viên, có thể nhận diện một số vấn đề cốt lõi sau:

- **Dữ liệu học tập phân tán:** Thời khóa biểu, lịch thi, danh sách bài tập và ghi chú thường nằm ở nhiều nơi khác nhau (cổng đào tạo, nhóm lớp, ứng dụng ghi chú, tin nhắn), gây khó khăn khi cần cái nhìn tổng thể trong ngày hoặc trong tuần.
- **Khó khăn trong việc ưu tiên công việc:** Sinh viên thường xử lý bài tập theo cảm tính hoặc theo thứ tự nhớ ra, chưa cân nhắc đồng thời giữa thời hạn hoàn thành, thời lượng cần thiết và mức độ quan trọng của từng môn học.
- **Kế hoạch học tập thiếu tính khả thi:** Khi tự lập thời gian biểu, người học dễ ước lượng quá mức hoặc xếp lịch tự học trùng vào khung giờ bận, dẫn đến nhanh bỏ cuộc giữa chừng.
- **Thiếu cơ chế điều chỉnh linh hoạt:** Khi phát sinh việc đột xuất làm lỡ một buổi tự học hoặc trễ tiến độ một nhiệm vụ, việc sắp xếp lại toàn bộ lịch trình cho những ngày còn lại tốn nhiều công sức.

### 1.4. Mục tiêu đề tài
- **Mục tiêu tổng quát:** Xây dựng một ứng dụng web giúp sinh viên quản lý tập trung thông tin học tập cá nhân và ứng dụng AI để lập, xem trước, điều chỉnh kế hoạch tự học phù hợp với từng người dùng.
- **Mục tiêu cụ thể:**
  1. Cung cấp công cụ quản lý thống nhất môn học, thời khóa biểu, lịch thi, nhiệm vụ/deadline, mục tiêu học tập và thời gian rảnh theo từng tài khoản riêng biệt.
  2. Xây dựng luồng xử lý AI hỗ trợ tạo kế hoạch học tập cá nhân hóa theo ngày và khung giờ, tuân thủ ràng buộc không trùng lịch học cố định, ưu tiên deadline gần và chia nhỏ nhiệm vụ dài.
  3. Bảo đảm tính ổn định thông qua cơ chế kiểm tra dữ liệu đầu ra của AI và phương án lập lịch dự phòng khi dịch vụ AI không khả dụng.
  4. Hỗ trợ theo dõi tiến độ, nhắc nhở hạn nộp, thống kê kết quả học tập và cung cấp các tiện ích bổ trợ gọn nhẹ phù hợp với sinh viên.

### 1.5. Đối tượng sử dụng
- **Đối tượng chính:** Sinh viên các trường đại học, cao đẳng có nhu cầu quản lý lịch học, bài tập cá nhân và tối ưu hóa thời gian tự học trong học kỳ.
- **Phạm vi người dùng trong phiên bản đầu tiên:** Người dùng cá nhân tự đăng ký tài khoản và quản lý dữ liệu học tập của riêng mình (không bao gồm vai trò giảng viên, cố vấn học tập hay quản trị viên nhà trường).

---

## II. Phân tích phạm vi đề tài

### 2.1. Phạm vi nghiệp vụ
Ứng dụng tập trung giải quyết quy trình quản lý kế hoạch tự học cá nhân của một sinh viên theo chu trình khép kín gồm 5 bước:

1. **Thiết lập hồ sơ và ngữ cảnh học tập:** Sinh viên khai báo thông tin cá nhân, danh sách môn học, thời khóa biểu cố định, lịch thi, mục tiêu và các khung giờ rảnh.
2. **Ghi nhận và phân loại nhiệm vụ:** Sinh viên tạo danh sách bài tập, đồ án, nội dung ôn tập kèm thời hạn hoàn thành, thời lượng dự kiến và mức độ ưu tiên.
3. **Lập kế hoạch học tập cá nhân hóa:** Hệ thống tổng hợp các ràng buộc gửi tới mô-đun AI (hoặc thuật toán dự phòng) để tạo lịch tự học chi tiết theo ngày và khung giờ, có xen kẽ thời gian nghỉ.
4. **Xem xét, điều chỉnh và xác nhận:** Sinh viên rà soát bản đề xuất, chỉnh sửa các phiên học chưa phù hợp trước khi xác nhận áp dụng.
5. **Thực hiện, theo dõi và tái lập lịch:** Sinh viên cập nhật trạng thái hoàn thành nhiệm vụ, theo dõi nhắc nhở deadline, thống kê tiến độ và yêu cầu AI đề xuất điều chỉnh lại kế hoạch khi có nhiệm vụ bị trễ.

### 2.2. Phạm vi chức năng
Các nhóm chức năng nằm trong ranh giới nghiên cứu và triển khai của dự án bao gồm:

- Quản lý tài khoản cá nhân (đăng ký, đăng nhập, đăng xuất, cập nhật hồ sơ, đổi mật khẩu) và phân tách dữ liệu theo từng sinh viên.
- Quản lý môn học (thêm, sửa, xóa, gán màu sắc và thông tin giảng viên/tín chỉ).
- Quản lý thời khóa biểu định kỳ và lịch thi cụ thể.
- Quản lý bài tập/nhiệm vụ, mức độ ưu tiên, trạng thái thực hiện, tìm kiếm và lọc nhiệm vụ.
- Quản lý mục tiêu học tập và các khung thời gian rảnh.
- Tạo kế hoạch học tập cá nhân hóa bằng AI, kiểm tra xung đột lịch, cho phép chỉnh sửa/xác nhận và đề xuất điều chỉnh lại khi chưa hoàn thành.
- Bảng tổng quan (*Dashboard*) theo ngày, thông báo nhắc nhở hạn nộp và thống kê tiến độ học tập.
- Các tiện ích hỗ trợ học tập cá nhân ở mức vừa phải (đồng hồ Pomodoro, ghi chú cá nhân, giao diện sáng/tối, xuất PDF, chatbot tư vấn phương pháp học tập, xuất lịch sang Google Calendar) được cân nhắc triển khai theo thứ tự ưu tiên MoSCoW.

### 2.3. Phạm vi không thực hiện (*Out of Scope*)
Để tránh phình to phạm vi (*scope creep*) và giữ dự án phù hợp với quy mô đồ án nhóm sinh viên, các hạng mục sau **không** thực hiện trong phiên bản hiện tại:

- **Mạng xã hội học tập:** Không xây dựng chức năng kết bạn, nhắn tin giữa các sinh viên, bảng tin chia sẻ tài liệu hay diễn đàn hỏi đáp cộng đồng.
- **Hệ thống học và thi trực tuyến (LMS):** Không lưu trữ video bài giảng, không tổ chức thi trắc nghiệm trực tuyến hay chấm bài tự động.
- **Tích hợp hệ thống đào tạo của nhà trường:** Không kết nối trực tiếp cơ sở dữ liệu hay API cổng thông tin sinh viên của từng trường đại học do rào cản phân quyền, bảo mật và sự khác biệt cấu trúc giữa các trường.
- **AI tự động giải bài tập:** Không cung cấp chức năng để AI làm hộ bài tập, viết luận văn hay giải đề thi; AI chỉ đóng vai trò lập kế hoạch và gợi ý phương pháp học tập.
- **Huấn luyện mô hình AI riêng:** Không tự thu thập dữ liệu huấn luyện hoặc *fine-tune* mô hình học máy riêng, mà tích hợp các mô hình AI sẵn có thông qua API kết hợp thuật toán lập lịch xác định ở máy chủ.

### 2.4. Kết quả dự kiến
Sau khi hoàn thành dự án theo đúng phạm vi đã phân tích, sản phẩm bàn giao dự kiến đạt được:

- Tài liệu phân tích nghiệp vụ, thiết kế hệ thống và cơ sở dữ liệu đầy đủ, nhất quán.
- Ứng dụng web hoàn chỉnh vận hành ổn định các chức năng cốt lõi phục vụ quản lý học tập và lập kế hoạch bằng AI cho sinh viên.
- Dữ liệu của từng tài khoản được lưu trữ lâu dài trong cơ sở dữ liệu, bảo đảm tính riêng tư và kiểm tra ràng buộc đầu vào chặt chẽ.
- Bộ dữ liệu mẫu phục vụ kiểm thử và tài liệu hướng dẫn cài đặt, cấu hình, vận hành hệ thống.

### 2.5. Các giới hạn và ràng buộc của dự án
- **Ràng buộc về thời gian và nhân lực:** Dự án được thực hiện trong khuôn khổ một học phần môn Quản lý dự án phần mềm bởi nhóm sinh viên, nên cần ưu tiên hoàn thiện chắc chắn các chức năng thiết yếu (*MVP*) trước khi bổ sung tiện ích mở rộng.
- **Ràng buộc về dịch vụ AI bên thứ ba:** Việc gọi API AI (như Gemini API hoặc OpenAI API) phụ thuộc vào kết nối mạng, hạn mức sử dụng (*quota*) và chi phí khóa API; do đó hệ thống bắt buộc phải có cơ chế dự phòng không phụ thuộc AI.
- **Ràng buộc về bảo mật thông tin:** Khóa API của dịch vụ AI chỉ được lưu trữ và gọi từ phía máy chủ (*Backend*), tuyệt đối không nhúng vào mã nguồn giao diện người dùng (*Frontend*).
- **Ràng buộc về độ chính xác dữ liệu đầu vào:** Chất lượng kế hoạch học tập phụ thuộc trực tiếp vào tính đầy đủ và trung thực của thời khóa biểu, thời gian rảnh và ước lượng thời gian làm bài do sinh viên nhập vào.

---

## III. Liệt kê các yêu cầu

### 3.1. Yêu cầu chức năng (*Functional Requirements*)

#### 3.1.1. Quản lý tài khoản và thông tin cá nhân
- **FR-01 — Đăng ký, đăng nhập và đăng xuất tài khoản:** Hệ thống cho phép sinh viên đăng ký tài khoản mới bằng địa chỉ email và mật khẩu, đăng nhập vào không gian làm việc riêng và đăng xuất khi kết thúc phiên sử dụng.
- **FR-02 — Quản lý thông tin cá nhân:** Sinh viên có thể xem, cập nhật thông tin hồ sơ (họ tên, trường, chuyên ngành, năm học, mục tiêu chung) và thay đổi mật khẩu đăng nhập.

#### 3.1.2. Quản lý môn học
- **FR-03 — Quản lý danh sách môn học:** Sinh viên có thể thêm mới, xem danh sách, chỉnh sửa và xóa các môn học trong học kỳ (bao gồm tên môn, mã môn, số tín chỉ, giảng viên, màu sắc nhận diện và mô tả).

#### 3.1.3. Quản lý thời khóa biểu và lịch thi
- **FR-04 — Quản lý thời khóa biểu cố định:** Cho phép thêm, sửa, xóa các buổi học định kỳ theo thứ trong tuần, giờ bắt đầu, giờ kết thúc, phòng học và môn học tương ứng.
- **FR-05 — Quản lý lịch thi:** Cho phép ghi nhận, chỉnh sửa và xóa lịch thi theo ngày thi cụ thể, khung giờ và địa điểm để đánh dấu khoảng thời gian bận cố định.

#### 3.1.4. Quản lý bài tập, nhiệm vụ và deadline
- **FR-06 — Quản lý bài tập và nhiệm vụ học tập:** Sinh viên có thể tạo, xem, chỉnh sửa và xóa nhiệm vụ với đầy đủ thông tin: tên nhiệm vụ, môn học liên kết, mô tả, hạn nộp (*deadline*) và thời gian dự kiến hoàn thành.
- **FR-07 — Thiết lập mức độ ưu tiên nhiệm vụ:** Mỗi nhiệm vụ được gán một mức độ ưu tiên gồm ba cấp: Thấp, Trung bình hoặc Cao.
- **FR-08 — Tìm kiếm và lọc danh sách nhiệm vụ:** Hỗ trợ tìm kiếm nhanh theo từ khóa và lọc nhiệm vụ theo môn học, mức độ ưu tiên, trạng thái thực hiện hoặc khoảng thời gian đến hạn.

#### 3.1.5. Quản lý thời gian rảnh và mục tiêu học tập
- **FR-09 — Thiết lập khung thời gian rảnh:** Sinh viên khai báo các khung giờ rảnh trong tuần hoặc theo ngày cụ thể (có thể bật/tắt trạng thái áp dụng) để làm quỹ thời gian hợp lệ cho việc tự học.
- **FR-10 — Thiết lập mục tiêu học tập:** Cho phép tạo, cập nhật và theo dõi các mục tiêu học tập (theo môn học hoặc tổng quát, số giờ học mục tiêu mỗi tuần và thời hạn dự kiến).

#### 3.1.6. AI đề xuất kế hoạch học tập cá nhân hóa
- **FR-11 — Tạo kế hoạch học tập cá nhân hóa bằng AI:** Người dùng chọn khoảng ngày lập kế hoạch, thời gian rảnh, mục tiêu, thời lượng mỗi phiên học mong muốn, các môn cần ưu tiên và danh sách nhiệm vụ chưa hoàn thành; hệ thống gọi AI phân tích và trả về lịch học chi tiết theo từng ngày, từng khung giờ.
- **FR-12 — Kiểm tra ràng buộc lịch và thuật toán dự phòng:** Máy chủ kiểm tra cấu trúc JSON trả về từ AI, bảo đảm không xếp trùng thời khóa biểu hoặc lịch thi, không vượt ra ngoài thời gian rảnh, có chia nhỏ nhiệm vụ lớn và chèn thời gian nghỉ; nếu chưa cấu hình khóa API hoặc AI gặp lỗi, hệ thống tự động chạy thuật toán lập lịch theo deadline, mức độ ưu tiên và thời gian rảnh.
- **FR-13 — AI đề xuất điều chỉnh kế hoạch khi chưa hoàn thành nhiệm vụ:** Khi có nhiệm vụ quá hạn hoặc phiên học bị bỏ lỡ, sinh viên có thể yêu cầu hệ thống đề xuất phân bổ lại phần việc còn tồn đọng vào các khung giờ rảnh sắp tới.

#### 3.1.7. Xem và điều chỉnh kế hoạch học tập
- **FR-14 — Xem trước, chỉnh sửa và xác nhận kế hoạch:** Giao diện hiển thị bản nháp kế hoạch do AI đề xuất; sinh viên có thể chỉnh sửa thời gian/nội dung từng phiên học, thêm hoặc xóa phiên, yêu cầu tạo lại hoặc xác nhận lưu vào cơ sở dữ liệu.
- **FR-15 — Xem lịch học tập tổng hợp:** Hiển thị trực quan thời khóa biểu cố định, lịch thi và các phiên tự học từ kế hoạch đã xác nhận trên cùng một giao diện lịch theo ngày hoặc tuần.

#### 3.1.8. Theo dõi tiến độ học tập
- **FR-16 — Cập nhật trạng thái hoàn thành nhiệm vụ:** Cho phép sinh viên chuyển đổi nhanh trạng thái nhiệm vụ giữa *Chưa thực hiện*, *Đang thực hiện*, *Hoàn thành*, đồng thời cập nhật trạng thái hoàn thành cho từng phiên trong kế hoạch học tập.
- **FR-17 — Bảng tổng quan (*Dashboard*) theo dõi hằng ngày:** Hiển thị lời chào cá nhân hóa, tổng số môn học, tổng số nhiệm vụ, số nhiệm vụ đã hoàn thành, số nhiệm vụ sắp đến hạn, lịch học hôm nay, danh sách việc cần làm trong ngày và nút truy cập nhanh chức năng tạo kế hoạch bằng AI.

#### 3.1.9. Thông báo và nhắc nhở
- **FR-18 — Nhắc nhở deadline sắp đến hạn và quá hạn:** Hệ thống tự động phát hiện các nhiệm vụ sắp đến hạn hoặc đã quá hạn để tạo thông báo trong khu vực chuông thông báo, cho phép đánh dấu đã đọc.

#### 3.1.10. Thống kê kết quả học tập
- **FR-19 — Thống kê tiến độ học tập:** Hiển thị các biểu đồ và chỉ số về tỷ lệ hoàn thành nhiệm vụ, phân bổ nhiệm vụ theo trạng thái/ưu tiên, tiến độ theo từng môn học và tổng thời lượng học đã thực hiện.

#### 3.1.11. Đồng hồ Pomodoro
- **FR-20 — Đồng hồ Pomodoro và ghi nhận phiên học:** Cung cấp bộ đếm giờ tập trung – nghỉ ngắn – nghỉ dài (có thể gắn với môn học và nhiệm vụ cụ thể) và lưu lại lịch sử các phiên tập trung đã hoàn thành.

#### 3.1.12. Ghi chú cá nhân
- **FR-21 — Quản lý ghi chú cá nhân:** Cho phép sinh viên viết, chỉnh sửa, xóa, tìm kiếm và ghim các ghi chú học tập gắn với từng môn học.

#### 3.1.13. Các tiện ích hỗ trợ khác và hạng mục ngoài phạm vi
- **FR-22 — Chuyển đổi giao diện sáng / tối:** Cho phép bật/tắt chế độ sáng (*Light mode*) hoặc tối (*Dark mode*) và ghi nhớ tùy chọn cho người dùng.
- **FR-23 — Xuất kế hoạch học tập ra PDF:** Cho phép định dạng kế hoạch học tập theo bố cục in rõ ràng để xuất tệp PDF phục vụ lưu trữ ngoại tuyến.
- **FR-24 — Chatbot tư vấn phương pháp học tập:** Cung cấp hộp thoại hỏi đáp ngắn gọn gợi ý phương pháp học, ghi nhớ và phân bổ thời gian (tuyệt đối không giải bài tập hộ).
- **FR-25 — Đồng bộ Google Calendar:** Hỗ trợ xuất lịch học tập ra tệp chuẩn iCalendar (`.ics`) hoặc mở liên kết tạo sự kiện nhanh trên Google Calendar.
- **FR-26 — Mạng xã hội học tập và kết bạn:** Kết bạn, bảng tin chia sẻ bài viết, bình luận và xếp hạng giữa nhiều sinh viên.
- **FR-27 — Hệ thống học và thi trực tuyến:** Lưu trữ khóa học video, tổ chức kiểm tra trắc nghiệm và chấm điểm trực tuyến.
- **FR-28 — Tích hợp hệ thống đào tạo của trường đại học:** Kết nối trực tiếp vào hệ thống đào tạo của các trường để đồng bộ bảng điểm và lịch học tự động.
- **FR-29 — AI tự động giải bài tập:** Sử dụng AI để làm hộ bài tập, viết tiểu luận hoặc trả lời câu hỏi đề thi cho sinh viên.
- **FR-30 — Huấn luyện mô hình AI riêng:** Tự xây dựng tập dữ liệu và huấn luyện mô hình AI độc lập thay vì sử dụng API thương mại hoặc thuật toán quy tắc.

### 3.2. Yêu cầu phi chức năng (*Non-Functional Requirements*)

- **NFR-01 — Bảo mật tài khoản và phân tách dữ liệu:** Mật khẩu người dùng phải được băm bằng thuật toán an toàn trước khi lưu trữ; mọi API nghiệp vụ đều phải xác thực phiên đăng nhập và kiểm tra quyền sở hữu dữ liệu theo mã người dùng để ngăn truy cập chéo giữa các tài khoản.
- **NFR-02 — Kiểm tra tính hợp lệ dữ liệu đầu vào:** Tất cả biểu mẫu nhập liệu phải được kiểm tra định dạng và ràng buộc logic ở cả giao diện và máy chủ (ví dụ: giờ kết thúc phải sau giờ bắt đầu, thời lượng dự kiến hợp lệ); hệ thống phải hiển thị thông báo thành công hoặc lỗi rõ ràng.
- **NFR-03 — Tính dễ sử dụng và tương thích đa thiết bị:** Giao diện sử dụng tiếng Việt đồng nhất, bố cục hiện đại với thanh điều hướng bên trái, thanh tiêu đề phía trên và vùng nội dung chính; tự động co giãn (*responsive*) trên màn hình máy tính và điện thoại.
- **NFR-04 — Độ tin cậy và khả năng chịu lỗi:** Không lưu khóa API AI trong mã nguồn giao diện; có trạng thái chờ (*loading*) khi xử lý tác vụ bất đồng bộ và luôn có phương án lập lịch dự phòng khi kết nối AI gián đoạn.
- **NFR-05 — Hiệu năng phản hồi:** Các thao tác thêm, sửa, xóa và truy vấn dữ liệu học tập phản hồi nhanh chóng; yêu cầu gọi AI có cơ chế giới hạn thời gian chờ (*timeout*) hợp lý để tránh treo phiên làm việc.
- **NFR-06 — Tính dễ bảo trì:** Mã nguồn phân chia rõ ràng theo từng tầng (giao diện, máy chủ API, dịch vụ AI, cơ sở dữ liệu), đi kèm dữ liệu mẫu và tài liệu hướng dẫn cài đặt.

---

## IV. Phân loại yêu cầu theo phương pháp MoSCoW

### 4.1. Ý nghĩa của bốn nhóm trong phương pháp MoSCoW
Phương pháp **MoSCoW** giúp đội ngũ dự án và các bên liên quan thống nhất mức độ ưu tiên của từng yêu cầu dựa trên giá trị mang lại và nguồn lực thực tế:

- **Must have (Bắt buộc phải có):** Tập hợp các yêu cầu cốt lõi nhất định phải hoàn thành trong phiên bản hiện tại. Nếu thiếu bất kỳ hạng mục nào trong nhóm này, sản phẩm sẽ không thể vận hành đúng mục tiêu hoặc không bảo đảm an toàn dữ liệu.
- **Should have (Nên có):** Các yêu cầu có giá trị thiết thực cao đối với trải nghiệm sinh viên, nhưng hệ thống vẫn có thể hoạt động được các luồng chính nếu tạm hoãn sang đợt hoàn thiện tiếp theo trong kế hoạch dự án.
- **Could have (Có thể có):** Các tiện ích bổ sung giúp nâng cao sự tiện lợi và hấp dẫn cho ứng dụng; chỉ triển khai khi toàn bộ nhóm *Must have* và phần lớn nhóm *Should have* đã ổn định.
- **Won't have (Không thực hiện trong phiên bản hiện tại):** Các yêu cầu được thống nhất loại trừ khỏi phạm vi hiện tại nhằm kiểm soát rủi ro tiến độ, chi phí và giữ vững trọng tâm đề tài.

### 4.2. Bảng phân loại yêu cầu theo MoSCoW

| STT | Mã yêu cầu | Tên yêu cầu | Mô tả | Phân loại MoSCoW | Lý do phân loại |
| :-: | :--- | :--- | :--- | :---: | :--- |
| 1 | `FR-01` | Đăng ký, đăng nhập và đăng xuất tài khoản | Tạo tài khoản, xác thực đăng nhập và đăng xuất khỏi hệ thống. | **Must have** | Điều kiện tiên quyết để định danh sinh viên và tách biệt dữ liệu cá nhân. |
| 2 | `FR-02` | Quản lý thông tin cá nhân | Xem, sửa hồ sơ sinh viên (họ tên, trường, ngành, năm học) và đổi mật khẩu. | **Must have** | Cần thiết cho quản trị tài khoản cơ bản và cá nhân hóa trải nghiệm. |
| 3 | `FR-03` | Quản lý danh sách môn học | Thêm, xem, sửa, xóa môn học kèm mã môn, tín chỉ, giảng viên và màu sắc. | **Must have** | Dữ liệu nền tảng để gắn kết với thời khóa biểu, nhiệm vụ và kế hoạch học tập. |
| 4 | `FR-04` | Quản lý thời khóa biểu cố định | Thêm, sửa, xóa lịch học định kỳ theo thứ, khung giờ và phòng học. | **Must have** | Dữ liệu đầu vào bắt buộc để AI không xếp lịch tự học trùng giờ lên lớp. |
| 5 | `FR-05` | Quản lý lịch thi | Thêm, sửa, xóa lịch thi theo ngày cụ thể và khung giờ thi. | **Must have** | Bảo đảm lịch ôn tập không chồng chéo với lịch thi chính thức. |
| 6 | `FR-06` | Quản lý bài tập và nhiệm vụ học tập | Thêm, sửa, xóa nhiệm vụ kèm môn học, mô tả, deadline và thời lượng dự kiến. | **Must have** | Đối tượng trung tâm mà hệ thống cần lập lịch và theo dõi tiến độ. |
| 7 | `FR-07` | Thiết lập mức độ ưu tiên nhiệm vụ | Gán mức độ ưu tiên (Thấp, Trung bình, Cao) cho từng nhiệm vụ. | **Must have** | Tiêu chí bắt buộc để AI và thuật toán sắp xếp thứ tự học tập hợp lý. |
| 8 | `FR-08` | Tìm kiếm và lọc danh sách nhiệm vụ | Tìm kiếm theo từ khóa và lọc theo môn học, ưu tiên, trạng thái, hạn nộp. | **Should have** | Rất hữu ích khi số lượng bài tập tăng lên, nhưng không chặn luồng tạo/xem nhiệm vụ cốt lõi. |
| 9 | `FR-09` | Thiết lập khung thời gian rảnh | Khai báo các khung giờ rảnh theo thứ hoặc ngày cụ thể. | **Must have** | Ràng buộc bắt buộc xác định khoảng thời gian hợp lệ để AI phân bổ phiên học. |
| 10 | `FR-10` | Thiết lập mục tiêu học tập | Khai báo và cập nhật mục tiêu học tập theo môn học hoặc theo tuần. | **Must have** | Định hướng trọng tâm phân bổ thời lượng học tập của kế hoạch AI. |
| 11 | `FR-11` | Tạo kế hoạch học tập cá nhân hóa bằng AI | Tiếp nhận dữ liệu đầu vào và gọi AI sinh lịch học chi tiết theo ngày và khung giờ. | **Must have** | Giá trị cốt lõi gắn liền với tên và mục tiêu chính của đề tài. |
| 12 | `FR-12` | Kiểm tra ràng buộc lịch và thuật toán dự phòng | Xác thực JSON đầu ra của AI, chống trùng lịch và chuyển thuật toán dự phòng khi AI lỗi/thiếu key. | **Must have** | Bảo đảm tính đúng đắn của lịch học và giúp ứng dụng luôn hoạt động ổn định. |
| 13 | `FR-13` | AI đề xuất điều chỉnh kế hoạch khi trễ tiến độ | Phân tích nhiệm vụ chưa hoàn thành để gợi ý sắp xếp lại vào khung giờ rảnh tiếp theo. | **Should have** | Nâng cao tính thích ứng của kế hoạch sau khi đã có tính năng tạo kế hoạch ban đầu. |
| 14 | `FR-14` | Xem trước, chỉnh sửa và xác nhận kế hoạch | Cho phép rà soát, sửa khung giờ, tạo lại hoặc xác nhận lưu kế hoạch từ AI. | **Must have** | Đảm bảo sinh viên giữ quyền chủ động kiểm soát trước khi lưu kế hoạch chính thức. |
| 15 | `FR-15` | Xem lịch học tập tổng hợp | Hiển thị thời khóa biểu, lịch thi và kế hoạch tự học đã xác nhận trên cùng lịch tuần/ngày. | **Should have** | Giúp quan sát trực quan toàn cảnh thời gian biểu, triển khai sau khi lưu được kế hoạch. |
| 16 | `FR-16` | Cập nhật trạng thái hoàn thành nhiệm vụ | Cập nhật trạng thái nhiệm vụ (*Chưa làm*, *Đang làm*, *Hoàn thành*) và phiên học. | **Must have** | Hoàn thiện vòng đời theo dõi việc học và làm dữ liệu cho thống kê, tái lập lịch. |
| 17 | `FR-17` | Bảng tổng quan (*Dashboard*) theo dõi trong ngày | Hiển thị lời chào, thống kê nhanh, lịch học hôm nay, việc cần làm và nút tạo kế hoạch AI. | **Must have** | Màn hình trung tâm giúp sinh viên nắm bắt nhanh tình hình học tập mỗi ngày. |
| 18 | `FR-18` | Nhắc nhở deadline sắp đến hạn và quá hạn | Tự động tạo thông báo cảnh báo các nhiệm vụ sắp đến hạn hoặc trễ hạn. | **Should have** | Giúp hạn chế quên hạn nộp, nhưng hệ thống vẫn vận hành bình thường trước khi có thông báo tự động. |
| 19 | `FR-19` | Thống kê tiến độ học tập | Biểu đồ tỷ lệ hoàn thành, giờ học dự kiến/thực tế và phân tích theo môn học. | **Should have** | Hỗ trợ sinh viên tự đánh giá hiệu quả học tập sau khi đã có dữ liệu nhiệm vụ và kế hoạch. |
| 20 | `FR-20` | Đồng hồ Pomodoro và ghi nhận phiên học | Bộ đếm giờ tập trung/nghỉ gắn nhiệm vụ hoặc môn học và lưu lịch sử phiên học. | **Could have** | Tiện ích hỗ trợ thực thi phiên học tập trung, bổ sung khi luồng lập lịch đã hoàn chỉnh. |
| 21 | `FR-21` | Quản lý ghi chú cá nhân | Tạo, sửa, xóa, tìm kiếm và ghim ghi chú nhanh theo môn học. | **Could have** | Tiện ích ghi chép bổ trợ thuận tiện, không ảnh hưởng tới chức năng lập kế hoạch chính. |
| 22 | `FR-22` | Chuyển đổi giao diện sáng / tối | Tùy chọn chế độ hiển thị sáng hoặc tối theo sở thích cá nhân. | **Could have** | Cải thiện trải nghiệm thị giác khi học buổi tối nhưng không phải yêu cầu nghiệp vụ cốt lõi. |
| 23 | `FR-23` | Xuất kế hoạch học tập ra PDF | Xuất bản kế hoạch học tập đã xác nhận thành tệp PDF phục vụ in ấn/lưu trữ. | **Could have** | Tiện ích mở rộng giúp sử dụng ngoại tuyến sau khi đã xem và lưu kế hoạch trên web. |
| 24 | `FR-24` | Chatbot tư vấn phương pháp học tập | Hỏi đáp gợi ý kỹ năng ghi nhớ, quản lý thời gian và ôn thi (không giải bài tập). | **Could have** | Giá trị gia tăng từ AI giúp hỗ trợ phương pháp học, ưu tiên thấp hơn việc lập kế hoạch. |
| 25 | `FR-25` | Đồng bộ Google Calendar | Xuất tệp `.ics` hoặc mở liên kết thêm phiên học vào Google Calendar. | **Could have** | Tiện ích liên kết lịch ngoài, chỉ triển khai nếu tiến độ các nhóm trên còn dư thời gian. |
| 26 | `FR-26` | Mạng xã hội học tập và kết bạn | Kết bạn, bảng tin chia sẻ bài viết, bình luận và tương tác cộng đồng. | **Won't have** | Nằm ngoài mục tiêu quản lý cá nhân; làm tăng mạnh độ phức tạp kiểm duyệt và dữ liệu. |
| 27 | `FR-27` | Hệ thống học và thi trực tuyến | Lưu trữ bài giảng video, tổ chức thi trắc nghiệm và chấm điểm trực tuyến. | **Won't have** | Thuộc phạm vi hệ thống LMS, không phù hợp với định hướng ứng dụng lập kế hoạch. |
| 28 | `FR-28` | Tích hợp hệ thống đào tạo của trường đại học | Kết nối API trực tiếp vào cổng đào tạo của trường để tự động lấy lịch và điểm. | **Won't have** | Thiếu chuẩn API chung giữa các trường và gặp rào cản quyền truy cập bảo mật. |
| 29 | `FR-29` | AI tự động giải bài tập | Dùng AI làm hộ bài tập, viết tiểu luận hoặc giải đề thi cho sinh viên. | **Won't have** | Đi ngược mục tiêu hỗ trợ tự học chủ động và dễ phát sinh vấn đề liêm chính học thuật. |
| 30 | `FR-30` | Huấn luyện mô hình AI riêng | Tự thu thập dữ liệu quy mô lớn và huấn luyện mô hình AI độc lập. | **Won't have** | Vượt quá nguồn lực phần cứng, dữ liệu và thời gian của một đồ án sinh viên. |
| 31 | `NFR-01` | Bảo mật tài khoản và phân tách dữ liệu | Băm mật khẩu an toàn; kiểm tra xác thực và quyền sở hữu theo tài khoản trên mọi API. | **Must have** | Yêu cầu bắt buộc để bảo vệ quyền riêng tư dữ liệu học tập giữa các sinh viên. |
| 32 | `NFR-02` | Kiểm tra tính hợp lệ dữ liệu đầu vào | Kiểm tra ràng buộc dữ liệu ở cả Frontend và Backend kèm thông báo phản hồi rõ ràng. | **Must have** | Ngăn ngừa dữ liệu sai lệch (giờ kết thúc trước giờ bắt đầu, thiếu deadline) làm hỏng logic lập lịch. |
| 33 | `NFR-03` | Giao diện tiếng Việt trực quan, responsive | Thiết kế hiện đại, đồng nhất tiếng Việt và hiển thị tốt trên máy tính lẫn điện thoại. | **Must have** | Bảo đảm đối tượng sinh viên có thể sử dụng thuận tiện ngay trên cả laptop và smartphone. |
| 34 | `NFR-04` | Độ tin cậy và bảo mật khóa API AI | Giấu khóa API AI ở phía Backend; hiển thị loading và dùng thuật toán dự phòng khi AI lỗi. | **Must have** | Tránh lộ khóa bí mật trên trình duyệt và bảo đảm hệ thống không gián đoạn khi AI gặp sự cố. |
| 35 | `NFR-05` | Hiệu năng phản hồi hệ thống | Thao tác CRUD phản hồi nhanh và đặt giới hạn thời gian chờ hợp lý cho các yêu cầu AI. | **Should have** | Cải thiện cảm nhận mượt mà khi sử dụng, có thể tối ưu dần sau khi hoàn thiện nghiệp vụ. |
| 36 | `NFR-06` | Tính dễ bảo trì và tài liệu hướng dẫn | Tổ chức mã nguồn rõ ràng, có dữ liệu mẫu kiểm thử và hướng dẫn cài đặt đầy đủ. | **Should have** | Giúp các thành viên nhóm phối hợp thuận lợi, dễ kiểm thử và bàn giao đồ án. |

---

## V. Tổng hợp kết quả

### 5.1. Thống kê số lượng yêu cầu theo từng nhóm MoSCoW

| Nhóm MoSCoW | Yêu cầu chức năng (FR) | Yêu cầu phi chức năng (NFR) | Tổng số yêu cầu | Tỷ lệ (%) |
| :--- | :---: | :---: | :---: | :---: |
| **Must have** | 14 | 4 | **18** | 50,0% |
| **Should have** | 5 | 2 | **7** | 19,4% |
| **Could have** | 6 | 0 | **6** | 16,7% |
| **Won't have** | 5 | 0 | **5** | 13,9% |
| **Tổng cộng** | **30** | **6** | **36** | **100,0%** |

### 5.2. Xác định các chức năng cốt lõi của phiên bản đầu tiên (MVP)
Phiên bản khả dụng tối thiểu (**MVP — Minimum Viable Product**) của ứng dụng *AI Study Planner* bao gồm trọn vẹn **18 yêu cầu thuộc nhóm Must have**, tạo thành một sản phẩm hoàn chỉnh ở mức cốt lõi:

1. **Xác thực và bảo mật người dùng (`FR-01`, `FR-02`, `NFR-01`):** Đăng ký, đăng nhập, đăng xuất, quản lý hồ sơ cá nhân và cô lập dữ liệu hoàn toàn giữa các tài khoản.
2. **Quản lý dữ liệu học tập đầu vào (`FR-03`, `FR-04`, `FR-05`, `FR-06`, `FR-07`, `FR-09`, `FR-10`, `NFR-02`):** Quản lý môn học, thời khóa biểu, lịch thi, bài tập kèm mức độ ưu tiên, khung thời gian rảnh và mục tiêu học tập với cơ chế kiểm tra tính hợp lệ chặt chẽ.
3. **Lập kế hoạch bằng AI và điều chỉnh (`FR-11`, `FR-12`, `FR-14`, `NFR-04`):** AI đề xuất kế hoạch cá nhân hóa dưới dạng JSON có kiểm tra xung đột lịch học/lịch thi, kèm thuật toán dự phòng và giao diện cho phép xem trước, chỉnh sửa, xác nhận lưu.
4. **Theo dõi thực hiện hằng ngày (`FR-16`, `FR-17`, `NFR-03`):** Bảng tổng quan hiển thị thông tin học tập trong ngày, cập nhật trạng thái hoàn thành nhiệm vụ trên giao diện tiếng Việt tương thích đa thiết bị.

### 5.3. Đề xuất thứ tự ưu tiên triển khai
Để nhóm phát triển làm việc tuần tự, kiểm soát tiến độ và luôn có sản phẩm chạy được ở mỗi mốc, thứ tự triển khai được đề xuất theo 4 giai đoạn:

- **Giai đoạn 1 — Nền tảng và Quản lý dữ liệu cốt lõi (*Must have* phần 1):**
  - Thiết lập kiến trúc dự án, mô hình dữ liệu và cơ chế xác thực người dùng (`FR-01`, `FR-02`, `NFR-01`).
  - Xây dựng các chức năng quản lý môn học, thời khóa biểu, lịch thi, nhiệm vụ, mục tiêu và thời gian rảnh (`FR-03` → `FR-07`, `FR-09`, `FR-10`, `NFR-02`, `NFR-03`).
- **Giai đoạn 2 — Lõi AI lập kế hoạch và Theo dõi tiến độ (*Must have* phần 2 — Hoàn tất MVP):**
  - Tích hợp AI lập kế hoạch học tập, bộ kiểm tra xung đột lịch và thuật toán lập lịch dự phòng (`FR-11`, `FR-12`, `NFR-04`).
  - Hoàn thiện màn hình xem trước/chỉnh sửa/xác nhận kế hoạch, cập nhật trạng thái nhiệm vụ và Dashboard tổng quan (`FR-14`, `FR-16`, `FR-17`).
- **Giai đoạn 3 — Nâng cao trải nghiệm và Phân tích (*Should have*):**
  - Bổ sung tìm kiếm và lọc nhiệm vụ (`FR-08`), giao diện lịch học tập tổng hợp (`FR-15`), nhắc nhở deadline (`FR-18`), AI đề xuất điều chỉnh kế hoạch khi trễ tiến độ (`FR-13`) và trang thống kê tiến độ (`FR-19`).
  - Rà soát hiệu năng, hoàn thiện dữ liệu mẫu và tài liệu hướng dẫn (`NFR-05`, `NFR-06`).
- **Giai đoạn 4 — Tiện ích bổ sung (*Could have*):**
  - Khi các giai đoạn 1–3 đã kiểm thử ổn định, lần lượt bổ sung đồng hồ Pomodoro (`FR-20`), ghi chú cá nhân (`FR-21`), chế độ sáng/tối (`FR-22`), xuất PDF (`FR-23`), chatbot tư vấn phương pháp học tập (`FR-24`) và xuất lịch Google Calendar (`FR-25`).

### 5.4. Đánh giá tính khả thi của phạm vi đã xác định
- **Tính khả thi về nghiệp vụ:** Quy trình từ nhập lịch học – nhiệm vụ đến lập kế hoạch tự học và cập nhật tiến độ phản ánh đúng nhu cầu thực tế của sinh viên, không phụ thuộc dữ liệu từ phía nhà trường nên có thể sử dụng độc lập ngay.
- **Tính khả thi về kỹ thuật:** Kiến trúc ứng dụng web sử dụng các công nghệ phổ biến (ReactJS, Node.js/Express, MySQL) phù hợp với năng lực tiếp cận của sinh viên ngành Công nghệ thông tin. Việc kết nối AI thông qua REST API ở máy chủ kết hợp kiểm tra JSON và thuật toán dự phòng giúp giảm thiểu rủi ro phụ thuộc vào dịch vụ bên ngoài.
- **Tính khả thi về thời gian và nguồn lực:** Nhóm *Must have* chỉ chiếm 50,0% tổng số yêu cầu (18/36 yêu cầu) với ranh giới chức năng rõ ràng; các hạng mục dễ gây quá tải như mạng xã hội, LMS hay huấn luyện mô hình AI riêng đã được đưa vào nhóm *Won't have*. Nhờ vậy, phạm vi dự án có tính khả thi cao để hoàn thành đúng tiến độ học phần.

---

## VI. Kết luận

Tài liệu đã thực hiện phân tích tổng quan, xác định rõ ranh giới phạm vi và hệ thống hóa **36 yêu cầu** (gồm 30 yêu cầu chức năng và 6 yêu cầu phi chức năng) cho đề tài **Ứng dụng hỗ trợ lập kế hoạch học tập cá nhân hóa cho sinh viên bằng AI**. Qua quá trình phân loại theo phương pháp MoSCoW, nhóm dự án đã tách bạch rõ ràng **18 yêu cầu Must have** cấu thành phiên bản MVP, **7 yêu cầu Should have** nhằm hoàn thiện trải nghiệm theo dõi và điều chỉnh kế hoạch, **6 yêu cầu Could have** đóng vai trò tiện ích bổ trợ và **5 yêu cầu Won't have** nằm ngoài phạm vi hiện tại.

Việc áp dụng phương pháp **MoSCoW** trong quản lý dự án phần mềm mang lại ba ý nghĩa thiết thực:
1. **Kiểm soát phạm vi và ngăn ngừa dàn trải:** Giúp các thành viên thống nhất đâu là phần việc bắt buộc và đâu là tính năng không làm trong phiên bản hiện tại.
2. **Tối ưu hóa phân bổ thời gian và nguồn lực:** Tập trung công sức vào luồng giá trị cốt lõi (quản lý học tập và lập kế hoạch bằng AI) để bảo đảm có sản phẩm hoạt động ổn định trước hạn nộp đồ án.
3. **Tạo cơ sở minh bạch cho lập kế hoạch và nghiệm thu:** Bảng phân loại MoSCoW trở thành căn cứ rõ ràng để phân chia công việc theo từng giai đoạn, theo dõi tiến độ và đánh giá mức độ hoàn thành của dự án.
