# GENIE — PHẠM VI DỰ ÁN

**Giai đoạn:** Phase 1 — Nền tảng Workflow  
**Phiên bản:** 1.3\
**Trạng thái:** Bản dự thảo — Chờ nhóm duyệt

## 1. Phạm vi dự án

### 1.1. Trong phạm vi

**Quản lý tài khoản người dùng**

- Đăng ký, đăng nhập, đăng xuất, xem tài khoản hiện tại và đổi mật khẩu.
- Kiểm soát quyền sở hữu Workflow, Version và lịch sử thực thi theo tài khoản.

**Phân tích SOP**

- Sử dụng SOP từ Amazon SOP-Bench làm cơ sở phân tích và làm rõ yêu cầu.
- Lựa chọn, phân tích các SOP phù hợp với khả năng được hỗ trợ trong Phase 1; không giới hạn lĩnh vực nghiệp vụ và không bắt buộc bao phủ toàn bộ bộ dữ liệu.
- Xác định các bước nghiệp vụ và đối chiếu với khả năng biểu diễn, thực thi của hệ thống.

**Quản lý Workflow**

- Tạo, xem, chỉnh sửa, lưu và xóa Workflow.
- Sử dụng cấu trúc Workflow thống nhất cho Workflow tạo thủ công và Workflow do AI sinh.
- Sử dụng dữ liệu đầu vào khi chạy, trả kết quả từ Output Node và quản lý biến trong Workflow. Không khai báo schema đầu vào/đầu ra ở Workflow Definition.

**Quản lý phiên bản Workflow**

- Tạo, lưu trữ và quản lý các phiên bản Workflow.
- Tra cứu lịch sử và nội dung phiên bản.
- Khôi phục Workflow từ phiên bản trước và hỗ trợ thực thi theo phiên bản cụ thể.

**Hệ thống Node**

- Xây dựng hệ thống Node có cấu trúc và giao diện chung.
- Cung cấp danh mục Node phục vụ việc xây dựng Workflow thủ công và sinh Workflow bằng AI.
- Hỗ trợ 6 loại Node: Trigger, Output, Control, Loop, Action và Transform.

**Hệ thống Edge**

- Kết nối các Node trong Workflow.
- Biểu diễn luồng điều khiển và hỗ trợ ánh xạ dữ liệu giữa các Node.

**Trình soạn thảo Workflow trực quan**

- Xây dựng và chỉnh sửa Workflow thông qua giao diện trực quan.
- Thêm, xóa, kết nối và cấu hình các Node.

**Kiểm tra tính hợp lệ của Workflow**

- Kiểm tra tính hợp lệ của Workflow, Node, Edge và các cấu hình liên quan.
- Phát hiện, thông báo lỗi và ngăn thực thi khi Workflow không đáp ứng các điều kiện hợp lệ.

**Execution Engine**

- Thực thi các Workflow hợp lệ theo phiên bản được chọn.
- Điều phối Node, luồng điều khiển và dữ liệu trong quá trình thực thi.
- Quản lý trạng thái, kết quả và lỗi; xử lý lỗi ở cấp hệ thống, không yêu cầu Error Handling Node độc lập.

**Quản lý Tool**

- Đăng ký và quản lý các Tool được hệ thống hỗ trợ.
- Cung cấp giao diện chung để Workflow sử dụng các Tool đã đăng ký.

**AI sinh Workflow từ SOP và ngôn ngữ tự nhiên**

- Sinh Workflow từ nội dung SOP hoặc yêu cầu nghiệp vụ được mô tả bằng ngôn ngữ tự nhiên thông qua mô hình ngôn ngữ lớn (LLM).
- Sử dụng cấu trúc Workflow, danh mục Node, Tool và các giới hạn hiện hành của hệ thống làm cơ sở sinh Workflow.
- Cho phép người dùng xem xét, chỉnh sửa, kiểm tra và lưu Workflow được sinh trước khi chủ động yêu cầu thực thi.

**Theo dõi thực thi**

- Theo dõi quá trình thực thi Workflow và từng Node.
- Hiển thị dữ liệu, kết quả, trạng thái và lỗi trong quá trình thực thi.
- Tra cứu lịch sử thực thi và phiên bản Workflow tương ứng.

**Kiểm thử và đánh giá**

- Kiểm thử các chức năng thuộc Phase 1.
- Kiểm chứng khả năng biểu diễn và thực thi Workflow dựa trên các SOP được lựa chọn.
- Đánh giá khả năng AI sinh Workflow từ SOP và yêu cầu bằng ngôn ngữ tự nhiên theo kế hoạch kiểm thử và đánh giá của nhóm.

### 1.2. Ngoài phạm vi

- Thực thi mã tùy ý do người dùng, SOP hoặc AI cung cấp.
- Thực thi Workflow song song hoặc phân tán.
- Workflow lồng nhau (Sub-workflow).
- Quản lý phiên bản Workflow nâng cao như phân nhánh, hợp nhất và so sánh phiên bản.
- Tích hợp toàn diện với các nền tảng và dịch vụ bên ngoài.
- Hệ thống đa tác nhân (Multi-Agent) và tác nhân tự chủ nâng cao.
- Tự động sửa lỗi hoặc tối ưu hóa Workflow bằng AI.
- Huấn luyện hoặc tinh chỉnh mô hình ngôn ngữ lớn.
- Cộng tác thời gian thực và các chức năng quản lý doanh nghiệp nâng cao, bao gồm RBAC và chia sẻ Workflow giữa tài khoản.
- Triển khai và vận hành ở quy mô production.
- Đánh giá thực nghiệm toàn diện với các nền tảng cạnh tranh.
- Tải lên, đọc hoặc phân tích tệp tài liệu SOP bằng bộ xử lý tài liệu riêng.
- Gọi LLM trong lúc Workflow đang thực thi hoặc sử dụng LLM như một loại Node độc lập.
- Các loại Node độc lập ngoài 6 loại Node được xác định trong phạm vi Phase 1.

## 2. Sản phẩm bàn giao

### 2.1. Tài liệu

- **Tài liệu phân tích SOP:** Phân tích các SOP được lựa chọn và xác định yêu cầu.
- **Tài liệu đặc tả yêu cầu phần mềm (SRS):** Đặc tả các yêu cầu chức năng và phi chức năng của hệ thống; gồm bản chi tiết và bản danh sách tra cứu.
- **Tài liệu mô tả thiết kế phần mềm (SDD):** Mô tả kiến trúc và thiết kế hệ thống.
- **Sơ đồ thực thể và quan hệ (ERD):** Mô tả mô hình dữ liệu.
- **Đặc tả Workflow và Node:** Đặc tả cấu trúc Workflow, Node, Edge và Tool.
- **Đặc tả API:** Mô tả giao tiếp API của hệ thống.
- **Kế hoạch kiểm thử và các trường hợp kiểm thử:** Xác định cách thức và nội dung kiểm thử.
- **Báo cáo kết quả kiểm thử và đánh giá:** Tổng hợp kết quả kiểm thử, đánh giá Phase 1 và các giới hạn đã ghi nhận.
- **Hướng dẫn thiết lập và triển khai:** Hướng dẫn chuẩn bị môi trường và chạy hệ thống.

### 2.2. Sản phẩm phần mềm

- Chức năng quản lý tài khoản và kiểm soát quyền sở hữu Workflow.

- Trình soạn thảo Workflow trực quan.
- Chức năng quản lý Workflow và phiên bản.
- Hệ thống Node và Edge.
- Chức năng quản lý Tool.
- Bộ kiểm tra tính hợp lệ của Workflow.
- Execution Engine.
- Chức năng theo dõi thực thi.
- Chức năng **AI sinh Workflow từ SOP và ngôn ngữ tự nhiên**.
- Các Workflow mẫu được xây dựng từ SOP đã lựa chọn.
- Mã nguồn và kiểm thử tự động.
- Bản thử nghiệm có thể thực thi.

---

**Nguyên tắc đồng bộ tài liệu:** Scope này xác định ranh giới và các nhóm tính năng của Phase 1. [`SRS_Detail.md`](SRS_Detail.md) là tài liệu chuẩn mô tả yêu cầu phần mềm chi tiết; [`SRS_List.md`](SRS_List.md) phục vụ tra cứu nhanh. Các tài liệu thiết kế và kiểm thử phải thống nhất với phạm vi và yêu cầu đã được nhóm duyệt.
