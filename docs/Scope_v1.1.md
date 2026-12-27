# GENIE — PROJECT SCOPE

**Phase:** Phase 1 — Workflow Foundation  
**Version:** 1.1  
**Status:** Draft — Pending Team Review (cập nhật từ v1.0 đã Approved)

## 1. Project Scope

### 1.1. In Scope

**SOP Analysis**

- Sử dụng SOP từ Amazon SOP-Bench làm cơ sở thu thập và phân tích yêu cầu.
- Lựa chọn và phân tích các SOP phù hợp với khả năng được hỗ trợ trong Phase 1, không giới hạn domain và không bắt buộc bao phủ toàn bộ benchmark.
- Xác định các thành phần và chức năng cần thiết để xây dựng workflow từ SOP.

**Workflow Management**

- Tạo, xem, chỉnh sửa, lưu và xóa workflow.
- Xây dựng cấu trúc biểu diễn workflow thống nhất.
- Quản lý dữ liệu đầu vào, đầu ra và biến trong workflow.

**Workflow Version Management**

- Tạo và quản lý các phiên bản của workflow.
- Lưu trữ và tra cứu lịch sử phiên bản.
- Khôi phục workflow về phiên bản trước đó.
- Hỗ trợ thực thi workflow theo phiên bản cụ thể.

**Node System**

- Xây dựng hệ thống node có cấu trúc và interface chung.
- Cung cấp Node Catalog phục vụ việc xây dựng workflow thủ công và sinh workflow bằng LLM.
- Hỗ trợ các loại node:
  - **Trigger / Start:** Khởi động workflow.
  - **Output:** Trả về kết quả của workflow.
  - **Conditional / Control:** Phân nhánh theo điều kiện.
  - **Loop:** Thực hiện tác vụ lặp.
  - **Tool / Action:** Thực hiện hành động hoặc tính toán thông qua tool.
  - **Transformation / Mapping:** Chuyển đổi, ánh xạ dữ liệu và gán/cập nhật biến workflow.

**Edge System**

- Kết nối các node trong workflow.
- Biểu diễn Control Flow và Data Flow giữa các node; hỗ trợ Data Binding để truy xuất dữ liệu.

**Visual Workflow Builder**

- Xây dựng và chỉnh sửa workflow thông qua giao diện trực quan.
- Thêm, xóa, kết nối và cấu hình các node.

**Workflow Validation**

- Kiểm tra tính hợp lệ của workflow, node, edge và các cấu hình liên quan.
- Phát hiện và thông báo lỗi trước khi thực thi.

**Workflow Execution Engine**

- Thực thi các workflow hợp lệ.
- Điều phối các node và quản lý luồng dữ liệu, luồng thực thi.
- Quản lý trạng thái, kết quả và lỗi trong quá trình thực thi; xử lý lỗi ở cấp hệ thống, không cần Error Handling Node độc lập.

**Tool Management**

- Đăng ký và quản lý các tool được hỗ trợ.
- Cung cấp interface chung để workflow sử dụng tool.

**LLM Integration**

- Cung cấp cấu trúc workflow, node và tool để LLM có thể sử dụng.
- Thử nghiệm sinh workflow từ SOP và yêu cầu bằng ngôn ngữ tự nhiên.
- Hỗ trợ kiểm tra, chỉnh sửa và thực thi workflow được sinh bởi LLM.

**Execution Monitoring**

- Theo dõi quá trình thực thi workflow và từng node.
- Hiển thị dữ liệu, kết quả và lỗi trong quá trình thực thi.
- Theo dõi phiên bản workflow tương ứng với mỗi lần thực thi.

**Testing & Evaluation**

- Kiểm thử các chức năng thuộc Phase 1.
- Kiểm chứng khả năng biểu diễn và thực thi workflow dựa trên các SOP được lựa chọn.
- Đánh giá sơ bộ khả năng sinh workflow bằng LLM.

### 1.2. Out of Scope

- Thực thi code tùy ý do người dùng hoặc LLM cung cấp.
- Distributed và Parallel Workflow Execution.
- Sub-workflow.
- Workflow Version Management nâng cao (Branching, Merging, Version Comparison).
- Tích hợp toàn diện với các nền tảng và dịch vụ bên ngoài.
- Multi-Agent và Autonomous Agent nâng cao.
- Tự động sửa lỗi và tối ưu hóa workflow bằng AI.
- Fine-tuning và huấn luyện LLM.
- Real-time Collaboration và các tính năng quản lý doanh nghiệp nâng cao.
- Triển khai và vận hành ở quy mô production.
- Đánh giá thực nghiệm toàn diện với các nền tảng cạnh tranh.

## 2. Project Deliverables

### 2.1. Documentation

- **SOP Analysis Document:** Phân tích các SOP được lựa chọn và xác định yêu cầu.
- **Software Requirements Specification (SRS):** Đặc tả yêu cầu phần mềm chính thức sau khi được duyệt; kèm bản Overview chỉ để tham khảo nhanh.
- **Software Design Description (SDD):** Mô tả thiết kế và kiến trúc hệ thống.
- **ERD:** Sơ đồ mô hình dữ liệu.
- **Workflow & Node Specification:** Đặc tả cấu trúc workflow, node, edge và tool.
- **API Specification:** Đặc tả giao tiếp API.
- **Test Plan & Test Cases:** Kế hoạch và các trường hợp kiểm thử; phương pháp đánh giá SOP do nhóm phụ trách OI-11 xác định trong kế hoạch đánh giá (có thể tích hợp vào Test Plan).
- **Test Results & Evaluation Report:** Kết quả kiểm thử và đánh giá Phase 1.
- **Deployment Guide:** Hướng dẫn thiết lập và triển khai hệ thống.

### 2.2. Software Deliverables

- Visual Workflow Builder.
- Workflow Management (Edit workflow).
- Workflow Version Management.
- Node & Edge System.
- Tool Management.
- Workflow Validator.
- Workflow Execution Engine.
- Execution Monitoring.
- SOP-based Reference Workflows.
- Source Code & Automated Tests.
- Executable Prototype.