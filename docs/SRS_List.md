# GENIE — DANH SÁCH TÍNH NĂNG (SRS LIST)

**Phiên bản:** 0.11  
**Giai đoạn:** Phase 1 — Nền tảng Workflow  
**Trạng thái:** Bản rút gọn — Dẫn xuất từ SRS_Detail.md v0.11  
**Tài liệu chuẩn:** [SRS_Detail.md](SRS_Detail.md)  
**Tài liệu phạm vi:** [Scope.md](Scope.md)  
**Mục đích:** Tra cứu nhanh các yêu cầu chức năng đang có hiệu lực thuộc Phase 1.

## Cách sử dụng

- Mỗi dòng là một yêu cầu chức năng (FR) đang có hiệu lực trong SRS_Detail.md.
- Mã và tên tính năng liên kết trực tiếp đến yêu cầu đầy đủ tương ứng trong SRS_Detail.md.
- Mô tả ở đây chỉ tóm tắt mục đích; không thay thế nội dung yêu cầu, quy tắc hoặc tiêu chí nghiệm thu.
- Khi cần điều kiện, hành vi chi tiết, trường hợp lỗi hoặc Acceptance Criteria (AC), mở yêu cầu tương ứng trong SRS_Detail.md.
- Nếu có khác biệt giữa hai tài liệu, luôn ưu tiên SRS_Detail.md. SRS_List.md phải được cập nhật theo bản chi tiết, không được dùng để thay đổi yêu cầu.

## Phạm vi bản rút gọn

- Bao gồm **80 yêu cầu chức năng đang có hiệu lực** thuộc **11 phân hệ**.
- Chỉ liệt kê FR; không lặp lại Acceptance Criteria, mô hình dữ liệu, yêu cầu phi chức năng hoặc nhật ký quyết định.
- Không liệt kê các mã đã Retired. FR-TOOL-01 và FR-TOOL-06 còn xuất hiện trong nội dung lịch sử/truy vết của SRS chi tiết nhưng không thuộc danh mục tính năng hiện hành.

## Mục lục

- [3.1. Quản lý Workflow](#phan-3-1)
- [3.2. Quản lý Version của Workflow](#phan-3-2)
- [3.3. Hệ thống Node](#phan-3-3)
- [3.4. Hệ thống Edge](#phan-3-4)
- [3.5. Trình soạn thảo Workflow trực quan](#phan-3-5)
- [3.6. Kiểm tra tính hợp lệ của Workflow](#phan-3-6)
- [3.7. Thực thi Workflow](#phan-3-7)
- [3.8. Mã nguồn Action Node](#phan-3-8)
- [3.9. Tích hợp LLM](#phan-3-9)
- [3.10. Theo dõi thực thi](#phan-3-10)
- [3.11. Quản lý tài khoản](#phan-3-11)

---

<a id="phan-3-1"></a>

## 3.1. Quản lý Workflow (6 tính năng)

- **[FR-WM-01 — Tạo Workflow](SRS_Detail.md#fr-wm-01)** — Tạo Workflow mới với mã định danh, mô tả và cấu trúc ban đầu.
- **[FR-WM-02 — Xem danh sách và chi tiết Workflow](SRS_Detail.md#fr-wm-02)** — Xem danh sách Workflow và mở thông tin chi tiết của một Workflow.
- **[FR-WM-03 — Chỉnh sửa Workflow trong Draft](SRS_Detail.md#fr-wm-03)** — Chỉnh sửa thông tin, Node, Edge và cấu hình trong Draft.
- **[FR-WM-04 — Lưu và mở lại Draft](SRS_Detail.md#fr-wm-04)** — Lưu và mở lại Draft, kể cả khi Draft chưa hợp lệ, đồng thời bảo toàn nội dung đã lưu.
- **[FR-WM-05 — Xóa Workflow](SRS_Detail.md#fr-wm-05)** — Xóa mềm Workflow mà không xóa vật lý dữ liệu liên quan.
- **[FR-WM-07 — Dùng chung mô hình Workflow](SRS_Detail.md#fr-wm-07)** — Dùng cùng một mô hình Workflow cho nội dung tạo thủ công và nội dung do LLM sinh.

<a id="phan-3-2"></a>

## 3.2. Quản lý Version của Workflow (6 tính năng)

- **[FR-VER-01 — Lưu Draft thành Version](SRS_Detail.md#fr-ver-01)** — Chủ động lưu Draft thành Version có mã riêng và ảnh chụp nội dung tại thời điểm tạo.
- **[FR-VER-02 — Xem lịch sử và nội dung Version](SRS_Detail.md#fr-ver-02)** — Xem lịch sử và nội dung của các Version đã lưu.
- **[FR-VER-03 — Khôi phục Version](SRS_Detail.md#fr-ver-03)** — Khôi phục nội dung từ một Version đã lưu thành Draft/Version mới theo quy tắc.
- **[FR-VER-04 — Chọn Version để thực thi](SRS_Detail.md#fr-ver-04)** — Chọn và chạy một Version cụ thể mà không cần khôi phục Version đó thành Draft.
- **[FR-VER-05 — Ghi nhận Version được sử dụng trong Run](SRS_Detail.md#fr-ver-05)** — Ghi nhận mã Version thực tế được sử dụng trong từng Run.
- **[FR-VER-06 — Bảo toàn Version đã lưu và Run đang thực thi](SRS_Detail.md#fr-ver-06)** — Bảo đảm chỉnh sửa Draft hoặc khôi phục Version không làm thay đổi Version đã lưu hay nội dung mà Run đang sử dụng, bao gồm mã nguồn Action Node.

<a id="phan-3-3"></a>

## 3.3. Hệ thống Node (11 tính năng)

- **[FR-NODE-01 — Danh mục Node](SRS_Detail.md#fr-node-01)** — Cung cấp đúng 6 loại Node được hỗ trợ cùng mô tả, đầu vào, đầu ra và cấu hình.
- **[FR-NODE-02 — Định danh và cấu hình Node](SRS_Detail.md#fr-node-02)** — Mỗi Node có mã định danh, loại và cấu hình riêng.
- **[FR-NODE-03 — Hợp đồng của từng loại Node](SRS_Detail.md#fr-node-03)** — Xác định đầu vào, đầu ra, cấu hình, quy tắc kết nối và hành vi thực thi của từng loại Node.
- **[FR-NODE-04 — Hợp đồng dùng chung cho Node](SRS_Detail.md#fr-node-04)** — Cung cấp hợp đồng chung để Validator và Execution Engine làm việc với các loại Node.
- **[FR-NODE-05 — Truy cập dữ liệu từ nhiều nguồn](SRS_Detail.md#fr-node-05)** — Cho phép Node đọc Workflow Input, biến và output của các Node đã chạy trong cùng Run.
- **[FR-NODE-06 — Trigger Node](SRS_Detail.md#fr-node-06)** — Nhận yêu cầu chạy và dữ liệu đầu vào; mỗi Workflow đủ điều kiện chạy phải có đúng một Trigger.
- **[FR-NODE-07 — Output Node](SRS_Detail.md#fr-node-07)** — Đọc dữ liệu theo binding, trả Business Result có cấu trúc và kết thúc Run.
- **[FR-NODE-08 — Control Node](SRS_Detail.md#fr-node-08)** — Đánh giá điều kiện và chọn đúng một nhánh True hoặc False.
- **[FR-NODE-10 — Loop Node](SRS_Detail.md#fr-node-10)** — Lặp tuần tự qua từng phần tử của một collection bằng For Each.
- **[FR-NODE-11 — Action Node](SRS_Detail.md#fr-node-11)** — Thực thi mã nguồn được lưu trong cấu hình Node với dữ liệu đầu vào qua Data Binding và trả kết quả JSON-compatible.
- **[FR-NODE-12 — Transform Node](SRS_Detail.md#fr-node-12)** — Chuyển đổi, ánh xạ hoặc tổng hợp dữ liệu; có thể gán kết quả vào biến đã khai báo.

<a id="phan-3-4"></a>

## 3.4. Hệ thống Edge (6 tính năng)

- **[FR-EDGE-01 — Tạo và xóa Edge](SRS_Detail.md#fr-edge-01)** — Tạo và xóa kết nối giữa các Node trong cùng Workflow.
- **[FR-EDGE-02 — Thông tin kết nối của Edge](SRS_Detail.md#fr-edge-02)** — Lưu Node nguồn, Node đích và thông tin cần thiết của mỗi kết nối.
- **[FR-EDGE-03 — Luồng điều khiển](SRS_Detail.md#fr-edge-03)** — Hỗ trợ thực thi tuần tự, phân nhánh, hội tụ, Loop và nhánh lỗi theo quy tắc Workflow.
- **[FR-EDGE-04 — Data Binding](SRS_Detail.md#fr-edge-04)** — Đọc và ánh xạ đầu vào đích từ một hoặc nhiều nguồn dữ liệu khả dụng.
- **[FR-EDGE-05 — Kiểm tra kết nối](SRS_Detail.md#fr-edge-05)** — Kiểm tra tính tương thích và hợp lệ của kết nối theo quy tắc Node và Workflow.
- **[FR-EDGE-06 — Xử lý tham chiếu bị ảnh hưởng khi xóa](SRS_Detail.md#fr-edge-06)** — Phát hiện kết nối và tham chiếu bị ảnh hưởng khi xóa Node hoặc Edge.

<a id="phan-3-5"></a>

## 3.5. Trình soạn thảo Workflow trực quan (7 tính năng)

- **[FR-UI-01 — Hiển thị Node và Edge](SRS_Detail.md#fr-ui-01)** — Hiển thị trực quan các Node và Edge của Workflow.
- **[FR-UI-02 — Thêm, di chuyển và xóa Node](SRS_Detail.md#fr-ui-02)** — Thêm Node từ danh mục, di chuyển Node và xóa Node trên giao diện.
- **[FR-UI-03 — Tạo và xóa kết nối trên giao diện](SRS_Detail.md#fr-ui-03)** — Tạo và xóa kết nối giữa các Node trên giao diện.
- **[FR-UI-04 — Xem và chỉnh sửa cấu hình Node](SRS_Detail.md#fr-ui-04)** — Xem và chỉnh sửa cấu hình, binding đầu vào, biến đích, nhánh lỗi và mã nguồn Action Node.
- **[FR-UI-05 — Lưu, kiểm tra và chạy Workflow trên giao diện](SRS_Detail.md#fr-ui-05)** — Lưu Draft/Version, quản lý Version, kiểm tra tính hợp lệ và chạy Version với dữ liệu đầu vào.
- **[FR-UI-06 — Chỉnh sửa Workflow do LLM sinh](SRS_Detail.md#fr-ui-06)** — Xem và chỉnh sửa Workflow cùng mã nguồn Action Node do LLM sinh.
- **[FR-UI-07 — Hiển thị lỗi và thông tin thực thi](SRS_Detail.md#fr-ui-07)** — Hiển thị lỗi kiểm tra và thông tin thực thi gắn với Workflow hoặc Node liên quan.

<a id="phan-3-6"></a>

## 3.6. Kiểm tra tính hợp lệ của Workflow (8 tính năng)

- **[FR-VAL-01 — Kiểm tra theo yêu cầu và trước khi chạy](SRS_Detail.md#fr-val-01)** — Kiểm tra Draft/Version theo yêu cầu và kiểm tra lại Version trước mỗi Run.
- **[FR-VAL-02 — Kiểm tra định danh, loại Node, Edge và điểm bắt đầu/kết thúc](SRS_Detail.md#fr-val-02)** — Kiểm tra mã định danh, loại Node, Edge, số lượng Trigger và sự tồn tại của Output hợp lệ.
- **[FR-VAL-03 — Kiểm tra cấu hình và kiểu dữ liệu](SRS_Detail.md#fr-val-03)** — Kiểm tra cấu hình bắt buộc, kiểu dữ liệu, tính tương thích và assignment có thể xác định tĩnh.
- **[FR-VAL-04 — Kiểm tra nhánh, Loop và đường đi](SRS_Detail.md#fr-val-04)** — Kiểm tra nhánh thường, nhánh lỗi, Loop và các đường đi trong Workflow.
- **[FR-VAL-05 — Kiểm tra biến và Data Binding](SRS_Detail.md#fr-val-05)** — Kiểm tra tham chiếu biến và Data Binding.
- **[FR-VAL-06 — Trả kết quả kiểm tra](SRS_Detail.md#fr-val-06)** — Trả trạng thái kiểm tra, nguyên nhân lỗi và Node/Edge liên quan khi xác định được.
- **[FR-VAL-07 — Chặn tác vụ khi Workflow hoặc Input không hợp lệ](SRS_Detail.md#fr-val-07)** — Chặn tác vụ nghiệp vụ khi Version hoặc Workflow Input không hợp lệ.
- **[FR-VAL-08 — Áp dụng cùng quy tắc kiểm tra](SRS_Detail.md#fr-val-08)** — Áp dụng cùng quy tắc kiểm tra cho Workflow tạo thủ công và Workflow do LLM sinh.

<a id="phan-3-7"></a>

## 3.7. Thực thi Workflow (10 tính năng)

- **[FR-EXEC-01 — Nhận yêu cầu thực thi](SRS_Detail.md#fr-exec-01)** — Tiếp nhận yêu cầu chạy gồm mã Workflow, mã Version và dữ liệu đầu vào.
- **[FR-EXEC-02 — Thực thi đúng Version và Control Flow](SRS_Detail.md#fr-exec-02)** — Chạy đúng Version hợp lệ theo luồng điều khiển và điều kiện của từng Node.
- **[FR-EXEC-03 — Phân giải dữ liệu và ghi biến](SRS_Detail.md#fr-exec-03)** — Phân giải đầu vào, kiểm tra dữ liệu bắt buộc trước tác vụ và lưu output riêng cho từng lượt Node.
- **[FR-EXEC-04 — Cô lập Execution Context theo Run](SRS_Detail.md#fr-exec-04)** — Cô lập biến, output Node và trạng thái trong phạm vi từng Run.
- **[FR-EXEC-05 — Thực thi các loại Node được hỗ trợ](SRS_Detail.md#fr-exec-05)** — Thực thi 6 loại Node được hỗ trợ theo đúng thứ tự và quy tắc của từng loại.
- **[FR-EXEC-06 — Ghi nhận và xử lý lỗi thực thi](SRS_Detail.md#fr-exec-06)** — Phát hiện và ghi nhận lỗi phát sinh trong lúc chạy liên quan đến dữ liệu, mã nguồn Action Node hoặc Node.
- **[FR-EXEC-07 — Chuyển sang nhánh lỗi](SRS_Detail.md#fr-exec-07)** — Chuyển sang nhánh lỗi hợp lệ đã cấu hình khi Node gặp lỗi có thể xử lý.
- **[FR-EXEC-08 — Trả trạng thái thực thi riêng với kết quả nghiệp vụ](SRS_Detail.md#fr-exec-08)** — Trả trạng thái thực thi riêng biệt với kết quả nghiệp vụ nếu có.
- **[FR-EXEC-09 — Áp dụng giới hạn thực thi](SRS_Detail.md#fr-exec-09)** — Áp dụng giới hạn hữu hạn cho thời gian Run, thời gian thực thi Action Node và số lượt Loop.
- **[FR-EXEC-10 — Thực thi Workflow từ mọi nguồn tạo](SRS_Detail.md#fr-exec-10)** — Áp dụng cùng quy tắc thực thi cho Workflow tạo thủ công và Workflow do LLM sinh.

<a id="phan-3-8"></a>

## 3.8. Mã nguồn Action Node (6 tính năng)

- **[FR-CODE-01 — Lưu mã nguồn trong Action Node](SRS_Detail.md#fr-code-01)** — Lưu mã nguồn trong cấu hình Action Node, Draft và Version tương ứng.
- **[FR-CODE-02 — Cung cấp dữ liệu đầu vào qua Data Binding](SRS_Detail.md#fr-code-02)** — Phân giải binding và cung cấp dữ liệu đầu vào cho mã nguồn; không cho phép truy cập trực tiếp Execution Context.
- **[FR-CODE-03 — Trả kết quả JSON từ Action Node](SRS_Detail.md#fr-code-03)** — Kiểm tra và lưu giá trị trả về có thể biểu diễn dưới dạng JSON làm output của Node.
- **[FR-CODE-04 — Kiểm tra cú pháp mã nguồn trước khi thực thi](SRS_Detail.md#fr-code-04)** — Kiểm tra cú pháp và chặn mã nguồn không hợp lệ trước khi chạy.
- **[FR-CODE-05 — Cách ly và giới hạn quyền truy cập của mã nguồn](SRS_Detail.md#fr-code-05)** — Thực thi mã nguồn trong môi trường cách ly, giới hạn quyền truy cập và không gọi API bên ngoài trong Phase 1.
- **[FR-CODE-06 — Giới hạn tài nguyên và chuyển lỗi thực thi mã nguồn](SRS_Detail.md#fr-code-06)** — Giới hạn thời gian/tài nguyên, dừng phần thực thi vượt giới hạn và chuyển lỗi cho Execution Engine.

<a id="phan-3-9"></a>

## 3.9. Tích hợp LLM (8 tính năng)

- **[FR-AI-01 — Cung cấp thông tin cho LLM](SRS_Detail.md#fr-ai-01)** — Cung cấp Workflow Definition, danh mục Node, hợp đồng mã nguồn Action Node và các giới hạn cho LLM.
- **[FR-AI-02 — Thử nghiệm sinh Workflow đầu cuối](SRS_Detail.md#fr-ai-02)** — Nhận SOP hoặc yêu cầu dạng văn bản và sinh Workflow có thể tái sử dụng với dữ liệu đầu vào khác nhau.
- **[FR-AI-03 — Chuyển kết quả LLM thành Workflow Definition](SRS_Detail.md#fr-ai-03)** — Chuyển kết quả sinh hợp lệ thành Workflow Definition chung chỉ dùng Node và cấu hình được hỗ trợ.
- **[FR-AI-04 — Kiểm tra kết quả sinh từ LLM](SRS_Detail.md#fr-ai-04)** — Phát hiện và báo lỗi khi kết quả sinh không đọc được, thiếu thông tin hoặc không hợp lệ.
- **[FR-AI-05 — Người dùng xem xét Workflow do LLM sinh](SRS_Detail.md#fr-ai-05)** — Cho phép người dùng xem xét, chỉnh sửa, lưu và kiểm tra Workflow cùng mã nguồn được sinh.
- **[FR-AI-06 — Tái sử dụng Version do LLM sinh](SRS_Detail.md#fr-ai-06)** — Chạy lại Version đã lưu với dữ liệu đầu vào phù hợp khác nhau mà không cần sinh lại Workflow.
- **[FR-AI-07 — Xử lý LLM không khả dụng hoặc sinh thất bại](SRS_Detail.md#fr-ai-07)** — Thông báo khi LLM không khả dụng hoặc sinh thất bại; vẫn duy trì khả năng soạn thảo thủ công.
- **[FR-AI-08 — Không tự thực thi sau khi sinh Workflow](SRS_Detail.md#fr-ai-08)** — Không tự khởi chạy Workflow hoặc thực thi mã nguồn sau khi sinh; chờ người dùng chủ động yêu cầu chạy.

<a id="phan-3-10"></a>

## 3.10. Theo dõi thực thi (6 tính năng)

- **[FR-MON-01 — Theo dõi trạng thái Run](SRS_Detail.md#fr-mon-01)** — Xem trạng thái hiện tại của Run.
- **[FR-MON-02 — Theo dõi từng lượt Node Execution](SRS_Detail.md#fr-mon-02)** — Theo dõi thứ tự và từng lượt thực thi Node, bao gồm các lượt trong Loop.
- **[FR-MON-03 — Hiển thị dữ liệu và lỗi của Node](SRS_Detail.md#fr-mon-03)** — Hiển thị đầu vào, đầu ra và lỗi của Node theo giới hạn bảo vệ dữ liệu.
- **[FR-MON-04 — Hiển thị riêng trạng thái và kết quả nghiệp vụ](SRS_Detail.md#fr-mon-04)** — Hiển thị riêng trạng thái thực thi, kết quả nghiệp vụ và lỗi nếu có.
- **[FR-MON-05 — Ghi nhận Version của Run](SRS_Detail.md#fr-mon-05)** — Ghi nhận và hiển thị mã Version được sử dụng trong mỗi Run.
- **[FR-MON-06 — Lưu và tra cứu lịch sử thực thi](SRS_Detail.md#fr-mon-06)** — Lưu và tra cứu lịch sử Run cùng các lượt thực thi Node sau khi Run kết thúc.

<a id="phan-3-11"></a>

## 3.11. Quản lý tài khoản (6 tính năng)

- **[FR-ACC-01 — Đăng ký tài khoản](SRS_Detail.md#fr-acc-01)** — Cho phép người dùng tạo tài khoản.
- **[FR-ACC-02 — Đăng nhập](SRS_Detail.md#fr-acc-02)** — Xác thực người dùng và tạo phiên đăng nhập.
- **[FR-ACC-03 — Đăng xuất](SRS_Detail.md#fr-acc-03)** — Kết thúc phiên đăng nhập hiện tại.
- **[FR-ACC-04 — Xem thông tin tài khoản](SRS_Detail.md#fr-acc-04)** — Xem thông tin tài khoản hiện tại.
- **[FR-ACC-05 — Đổi mật khẩu](SRS_Detail.md#fr-acc-05)** — Cho phép người dùng đổi mật khẩu theo quy tắc bảo mật.
- **[FR-ACC-06 — Kiểm soát quyền sở hữu](SRS_Detail.md#fr-acc-06)** — Giới hạn truy cập Workflow, Version, Run và lịch sử theo tài khoản sở hữu.

---

**Quy tắc duy trì:** Khi thêm, sửa hoặc loại bỏ FR trong SRS_Detail.md, phải cập nhật SRS_List.md để danh sách luôn phản ánh đúng bản chi tiết.
