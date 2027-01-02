# GENIE --- PHẠM VI DỰ ÁN

**Giai đoạn:** Phase 1 --- Nền tảng Workflow\
**Phiên bản:** 1.4\
**Trạng thái:** Bản dự thảo --- Chờ nhóm duyệt

## 1. Phạm vi dự án

### 1.1. Trong phạm vi

**Quản lý tài khoản người dùng**

-   Đăng ký, đăng nhập, đăng xuất, xem tài khoản hiện tại và đổi mật
    khẩu.
-   Kiểm soát quyền sở hữu Workflow, phiên bản và lịch sử thực thi theo
    tài khoản.

**Phân tích SOP**

-   Sử dụng SOP từ Amazon SOP-Bench làm cơ sở phân tích và làm rõ yêu
    cầu.
-   Lựa chọn, phân tích các SOP phù hợp với khả năng được hỗ trợ trong
    Phase 1; không giới hạn lĩnh vực nghiệp vụ và không bắt buộc bao phủ
    toàn bộ bộ dữ liệu.
-   Xác định các bước nghiệp vụ và đối chiếu với khả năng biểu diễn,
    thực thi của hệ thống.

**Quản lý Workflow**

-   Tạo, xem, chỉnh sửa, lưu và xóa Workflow.
-   Sử dụng cấu trúc Workflow thống nhất cho Workflow tạo thủ công và
    Workflow do AI sinh.
-   Sử dụng Trigger Node để tiếp nhận dữ liệu đầu vào, Output Node để
    xác định kết quả đầu ra và biến để quản lý dữ liệu dùng chung trong
    Workflow.
-   Không khai báo lược đồ đầu vào và đầu ra ở cấp định nghĩa Workflow.
-   Lưu mã nguồn của Action Node cùng với định nghĩa Workflow và phiên
    bản tương ứng.

**Quản lý phiên bản Workflow**

-   Tạo, lưu trữ và quản lý các phiên bản Workflow.
-   Tra cứu lịch sử và nội dung phiên bản.
-   Khôi phục Workflow từ phiên bản trước và hỗ trợ thực thi theo phiên
    bản cụ thể.
-   Bảo toàn mã nguồn của từng Action Node trong phiên bản tương ứng.
    Việc chỉnh sửa mã nguồn ở phiên bản mới không làm thay đổi mã nguồn
    của phiên bản cũ.

**Hệ thống Node**

-   Xây dựng hệ thống Node có cấu trúc và giao diện chung.
-   Cung cấp danh mục Node phục vụ việc xây dựng Workflow thủ công và
    sinh Workflow bằng AI.
-   Hỗ trợ 6 loại Node: Trigger, Output, Control, Loop, Action và
    Transform.
-   Action Node là loại Node tổng quát do Genie cung cấp. Người dùng có
    thể tự viết hoặc chỉnh sửa mã nguồn thực thi bên trong Action Node;
    AI cũng có thể sinh mã nguồn này khi tạo Workflow.
-   Việc tùy chỉnh Action Node không đồng nghĩa với việc người dùng tự
    tạo một loại Node mới.

**Hệ thống Edge**

-   Kết nối các Node trong Workflow.
-   Biểu diễn luồng điều khiển và hỗ trợ ánh xạ dữ liệu giữa các Node.

**Trình soạn thảo Workflow trực quan**

-   Xây dựng và chỉnh sửa Workflow thông qua giao diện trực quan.
-   Thêm, xóa, kết nối và cấu hình các Node.
-   Cho phép người dùng nhập, xem và chỉnh sửa mã nguồn bên trong Action
    Node.
-   Cho phép người dùng xem và chỉnh sửa mã nguồn do AI sinh trước khi
    lưu hoặc yêu cầu thực thi Workflow.

**Kiểm tra tính hợp lệ của Workflow**

-   Kiểm tra tính hợp lệ của Workflow, Node, Edge và các cấu hình liên
    quan.
-   Kiểm tra cú pháp mã nguồn trong Action Node trước khi thực thi.
-   Kiểm tra các liên kết dữ liệu (Data Binding) và cấu hình dữ liệu
    liên quan theo hợp đồng của Workflow.
-   Phát hiện, thông báo lỗi và ngăn thực thi khi Workflow hoặc mã nguồn
    không đáp ứng các điều kiện hợp lệ.
-   Không yêu cầu người dùng khai báo riêng `inputSchema` và
    `outputSchema` cho từng Action Node.

**Bộ máy thực thi (Execution Engine) và thực thi mã nguồn**

-   Thực thi các Workflow hợp lệ theo phiên bản được chọn.
-   Điều phối Node, luồng điều khiển và dữ liệu trong quá trình thực
    thi.
-   Cung cấp dữ liệu đầu vào cho Action Node thông qua liên kết dữ liệu
    (Data Binding); Action Node không tự truy cập hoặc thay đổi trực
    tiếp Execution Context.
-   Thực thi mã nguồn của Action Node trong môi trường cách ly và giới
    hạn tài nguyên.
-   Ngôn ngữ lập trình và công nghệ cách ly thực thi cụ thể được xác
    định trong tài liệu thiết kế; Scope chỉ xác định năng lực và giới
    hạn cần đáp ứng.
-   Sử dụng giá trị mà mã nguồn trả về làm kết quả của Action Node để
    các Node tiếp theo có thể sử dụng.
-   Yêu cầu kết quả trả về có thể biểu diễn dưới dạng dữ liệu JSON để hệ
    thống kiểm tra, lưu trữ và truyền cho các Node tiếp theo.
-   Trong Phase 1, Action Node chỉ xử lý dữ liệu và logic nội bộ của
    Workflow; không gọi API bên ngoài.
-   Xử lý lỗi cú pháp, lỗi thực thi, hết thời gian và vượt giới hạn tài
    nguyên; trả thông tin lỗi để Bộ máy thực thi (Execution Engine) quản
    lý trạng thái thực thi.
-   Quản lý trạng thái, kết quả và lỗi; xử lý lỗi ở cấp hệ thống, không
    yêu cầu Node xử lý lỗi độc lập.

**AI sinh Workflow từ SOP và ngôn ngữ tự nhiên**

-   Sinh Workflow từ nội dung SOP hoặc yêu cầu nghiệp vụ được mô tả bằng
    ngôn ngữ tự nhiên thông qua mô hình ngôn ngữ lớn (LLM).
-   Sử dụng cấu trúc Workflow, danh mục Node, hợp đồng Action Node và
    các giới hạn hiện hành của hệ thống làm cơ sở sinh Workflow.
-   Có khả năng sinh mã nguồn thực thi bên trong Action Node phù hợp với
    yêu cầu nghiệp vụ và dữ liệu được cung cấp.
-   Sinh cấu trúc Workflow và mã nguồn Action Node theo cùng hợp đồng mà
    Workflow tạo thủ công sử dụng.
-   Cho phép người dùng xem xét, chỉnh sửa mã nguồn do AI sinh, kiểm tra
    và lưu Workflow trước khi chủ động yêu cầu thực thi.
-   Không gọi LLM để sinh hoặc thay đổi mã nguồn trong lúc Workflow đang
    thực thi.

**Theo dõi thực thi**

-   Theo dõi quá trình thực thi Workflow và từng Node.
-   Hiển thị dữ liệu, kết quả, trạng thái và lỗi trong quá trình thực
    thi.
-   Hiển thị lỗi phát sinh trong Action Node, bao gồm lỗi thực thi và
    lỗi do vượt giới hạn thời gian hoặc tài nguyên.
-   Tra cứu lịch sử thực thi và phiên bản Workflow tương ứng.

**Kiểm thử và đánh giá**

-   Kiểm thử các chức năng thuộc Phase 1.
-   Kiểm chứng khả năng biểu diễn và thực thi Workflow dựa trên các SOP
    được lựa chọn.
-   Kiểm thử Action Node với mã nguồn do người dùng viết và mã nguồn do
    AI sinh.
-   Kiểm thử việc truyền dữ liệu vào Action Node, sử dụng kết quả trả
    về, xử lý lỗi và áp dụng giới hạn thực thi.
-   Đánh giá khả năng AI sinh Workflow từ SOP và yêu cầu bằng ngôn ngữ
    tự nhiên theo kế hoạch kiểm thử và đánh giá của nhóm.

### 1.2. Ngoài phạm vi

-   Cho phép Action Node gọi API bên ngoài hoặc trực tiếp tích hợp với
    các dịch vụ bên ngoài trong Phase 1.
-   Thực thi mã nguồn không qua kiểm tra, không được cách ly hoặc không
    bị giới hạn quyền truy cập và tài nguyên.
-   Thực thi Workflow song song hoặc phân tán.
-   Workflow lồng nhau (Workflow con (Sub-workflow)).
-   Quản lý phiên bản Workflow nâng cao như phân nhánh, hợp nhất và so
    sánh phiên bản.
-   Tích hợp toàn diện với các nền tảng và dịch vụ bên ngoài.
-   Hệ thống đa tác nhân (Multi-Agent) và tác nhân tự chủ nâng cao.
-   Tự động sửa lỗi hoặc tối ưu hóa Workflow bằng AI.
-   Huấn luyện hoặc tinh chỉnh mô hình ngôn ngữ lớn.
-   Cộng tác thời gian thực và các chức năng quản lý doanh nghiệp nâng
    cao, bao gồm kiểm soát truy cập dựa trên vai trò (RBAC) và chia sẻ
    Workflow giữa tài khoản.
-   Triển khai và vận hành ở quy mô vận hành thực tế lớn.
-   Đánh giá thực nghiệm toàn diện với các nền tảng cạnh tranh.
-   Tải lên, đọc hoặc phân tích tệp tài liệu SOP bằng bộ xử lý tài liệu
    riêng.
-   Gọi LLM trong lúc Workflow đang thực thi hoặc sử dụng LLM như một
    loại Node độc lập.
-   Các loại Node độc lập ngoài 6 loại Node được xác định trong phạm vi
    Phase 1.

## 2. Sản phẩm bàn giao

### 2.1. Tài liệu

-   **Tài liệu phân tích SOP:** Phân tích các SOP được lựa chọn và xác
    định yêu cầu.
-   **Tài liệu đặc tả yêu cầu phần mềm (SRS):** Đặc tả các yêu cầu chức
    năng và phi chức năng của hệ thống; gồm bản chi tiết và bản danh
    sách tra cứu.
-   **Tài liệu mô tả thiết kế phần mềm (SDD):** Mô tả kiến trúc và thiết
    kế hệ thống.
-   **Sơ đồ thực thể và quan hệ (ERD):** Mô tả mô hình dữ liệu.
-   **Đặc tả Workflow và Node:** Đặc tả cấu trúc Workflow, Node, Edge,
    liên kết dữ liệu (Data Binding), hợp đồng mã nguồn của Action Node
    và các giới hạn thực thi.
-   **Đặc tả API:** Mô tả giao tiếp API của hệ thống.
-   **Kế hoạch kiểm thử và các trường hợp kiểm thử:** Xác định cách thức
    và nội dung kiểm thử.
-   **Báo cáo kết quả kiểm thử và đánh giá:** Tổng hợp kết quả kiểm thử,
    đánh giá Phase 1 và các giới hạn đã ghi nhận.
-   **Hướng dẫn thiết lập và triển khai:** Hướng dẫn chuẩn bị môi trường
    và chạy hệ thống.

### 2.2. Sản phẩm phần mềm

-   Chức năng quản lý tài khoản và kiểm soát quyền sở hữu Workflow.
-   Trình soạn thảo Workflow trực quan.
-   Chức năng quản lý Workflow và phiên bản.
-   Hệ thống Node và Edge.
-   Action Node hỗ trợ người dùng viết, chỉnh sửa và thực thi mã nguồn
    tùy chỉnh.
-   Chức năng AI sinh Workflow từ SOP và ngôn ngữ tự nhiên, bao gồm khả
    năng sinh mã nguồn cho Action Node.
-   Bộ kiểm tra tính hợp lệ của Workflow và mã nguồn Action Node.
-   Bộ máy thực thi (Execution Engine) và môi trường thực thi mã nguồn
    cách ly, có giới hạn tài nguyên.
-   Chức năng theo dõi thực thi.
-   Các Workflow mẫu được xây dựng từ SOP đã lựa chọn.
-   Mã nguồn và kiểm thử tự động.
-   Bản thử nghiệm có thể thực thi.

------------------------------------------------------------------------

**Nguyên tắc đồng bộ tài liệu:** Scope này xác định ranh giới và các
nhóm tính năng của Phase 1. [`SRS_Detail.md`](SRS_Detail.md) là tài liệu
chuẩn mô tả yêu cầu phần mềm chi tiết; [`SRS_List.md`](SRS_List.md) phục
vụ tra cứu nhanh.
[`WorkflowAndNodeSpecification.md`](design/WorkflowAndNodeSpecification.md)
đặc tả cấu trúc Workflow, Node, Edge và hợp đồng kỹ thuật liên quan. Các
tài liệu thiết kế và kiểm thử phải thống nhất với phạm vi và yêu cầu đã
được nhóm duyệt.
