# GENIE — DANH SÁCH TÍNH NĂNG (SRS LIST)

**Phiên bản:** 0.10\
**Giai đoạn:** Phase 1 — Nền tảng Workflow  
**Trạng thái:** Bản rút gọn — Dẫn xuất từ SRS_Detail.md v0.10\
**Tài liệu chuẩn:** [SRS_Detail.md](SRS_Detail.md)  
**Mục đích:** Tra cứu nhanh các tính năng thuộc phạm vi Phase 1.

## Cách sử dụng

- Mỗi dòng trong mục 3 là một yêu cầu chức năng (FR). Mục 4 liệt kê các quy tắc nghiệp vụ và Workflow (BR) đang có hiệu lực.
- Mã và tên tính năng là liên kết trực tiếp đến yêu cầu đầy đủ tương ứng trong [SRS_Detail.md](SRS_Detail.md).
- Mô tả ở đây chỉ tóm tắt mục đích của tính năng; không thay thế nội dung yêu cầu, quy tắc hoặc tiêu chí nghiệm thu.
- Khi cần biết điều kiện, hành vi chi tiết, trường hợp lỗi hoặc Acceptance Criteria (AC), mở yêu cầu tương ứng trong SRS_Detail.md.
- Nếu có khác biệt giữa hai tài liệu, luôn ưu tiên SRS_Detail.md. SRS_List.md phải được cập nhật theo bản chi tiết, không được dùng để thay đổi yêu cầu.

## Phạm vi bản rút gọn

- Bao gồm **80 yêu cầu chức năng** thuộc 11 phân hệ.
- Liệt kê FR và BR; không lặp lại Acceptance Criteria, mô hình dữ liệu, yêu cầu phi chức năng hoặc nhật ký quyết định.
- Các mục đã loại bỏ khỏi phạm vi hiện tại không được liệt kê như tính năng đang hỗ trợ.

## Mục lục

- [3.1. Quản lý Workflow](#phan-3-1)
- [3.2. Quản lý Version của Workflow](#phan-3-2)
- [3.3. Hệ thống Node](#phan-3-3)
- [3.4. Hệ thống Edge](#phan-3-4)
- [3.5. Trình soạn thảo Workflow trực quan](#phan-3-5)
- [3.6. Kiểm tra tính hợp lệ của Workflow](#phan-3-6)
- [3.7. Thực thi Workflow](#phan-3-7)
- [3.8. Quản lý Tool](#phan-3-8)
- [3.9. Tích hợp LLM](#phan-3-9)
- [3.10. Theo dõi thực thi](#phan-3-10)
- [3.11. Quản lý tài khoản](#phan-3-11)
- [4. Quy tắc nghiệp vụ và Workflow](#phan-4)

---

<a id="phan-3-1"></a>

## 3.1. Quản lý Workflow (6 tính năng)

- **[FR-WM-01 — Tạo Workflow](SRS_Detail.md#fr-wm-01)** — Tạo Workflow mới với mã định danh, mô tả và cấu trúc ban đầu.
- **[FR-WM-02 — Xem danh sách và chi tiết Workflow](SRS_Detail.md#fr-wm-02)** — Xem danh sách Workflow đang hoạt động và mở thông tin chi tiết của một Workflow.
- **[FR-WM-03 — Chỉnh sửa Workflow trong Draft](SRS_Detail.md#fr-wm-03)** — Chỉnh sửa thông tin, Node, Edge và cấu hình trong Draft.
- **[FR-WM-04 — Lưu và mở lại Draft](SRS_Detail.md#fr-wm-04)** — Lưu và mở lại Draft, kể cả khi Draft chưa hợp lệ, đồng thời bảo toàn nội dung đã lưu.
- **[FR-WM-05 — Xóa Workflow](SRS_Detail.md#fr-wm-05)** — Xóa mềm Workflow, hủy Run đang chạy và bảo toàn Version, lịch sử thực thi.
- **[FR-WM-07 — Dùng chung mô hình Workflow](SRS_Detail.md#fr-wm-07)** — Dùng cùng một mô hình Workflow cho nội dung tạo thủ công và nội dung do LLM sinh.

<a id="phan-3-2"></a>

## 3.2. Quản lý Version của Workflow (6 tính năng)

- **[FR-VER-01 — Lưu Draft thành Version](SRS_Detail.md#fr-ver-01)** — Chủ động lưu Draft thành Version có mã riêng và lưu ảnh chụp nội dung tại thời điểm tạo.
- **[FR-VER-02 — Xem lịch sử và nội dung Version](SRS_Detail.md#fr-ver-02)** — Xem lịch sử và nội dung của các Version đã lưu.
- **[FR-VER-03 — Khôi phục Version](SRS_Detail.md#fr-ver-03)** — Khôi phục nội dung từ một Version đã lưu.
- **[FR-VER-04 — Chọn Version để thực thi](SRS_Detail.md#fr-ver-04)** — Chọn và chạy một Version cụ thể mà không cần khôi phục Version đó thành Draft.
- **[FR-VER-05 — Ghi nhận Version được sử dụng trong Run](SRS_Detail.md#fr-ver-05)** — Ghi nhận mã Version thực tế được sử dụng trong từng Run.
- **[FR-VER-06 — Bảo toàn Version đã lưu và Run đang thực thi](SRS_Detail.md#fr-ver-06)** — Bảo đảm chỉnh sửa Draft hoặc khôi phục Version không làm thay đổi Version đã lưu hay nội dung mà Run đang sử dụng.

<a id="phan-3-3"></a>

## 3.3. Hệ thống Node (11 tính năng)

- **[FR-NODE-01 — Danh mục Node](SRS_Detail.md#fr-node-01)** — Cung cấp đúng 6 loại Node được hỗ trợ cùng mô tả, đầu vào, đầu ra và cấu hình.
- **[FR-NODE-02 — Định danh và cấu hình Node](SRS_Detail.md#fr-node-02)** — Mỗi Node có mã định danh, loại và cấu hình riêng; cho phép nhiều Node cùng loại theo quy tắc tương ứng.
- **[FR-NODE-03 — Hợp đồng của từng loại Node](SRS_Detail.md#fr-node-03)** — Xác định đầu vào, đầu ra, cấu hình, quy tắc kết nối và hành vi thực thi của từng loại Node.
- **[FR-NODE-04 — Hợp đồng dùng chung cho Node](SRS_Detail.md#fr-node-04)** — Cung cấp hợp đồng chung để bộ kiểm tra và Execution Engine làm việc với các loại Node đã đăng ký.
- **[FR-NODE-05 — Truy cập dữ liệu từ nhiều nguồn](SRS_Detail.md#fr-node-05)** — Cho phép Node đọc Workflow Input, biến và đầu ra của các Node đã chạy trong cùng Run.
- **[FR-NODE-06 — Trigger Node](SRS_Detail.md#fr-node-06)** — Nhận yêu cầu chạy và dữ liệu đầu vào; mỗi Workflow đủ điều kiện chạy phải có đúng một Trigger Node.
- **[FR-NODE-07 — Output Node](SRS_Detail.md#fr-node-07)** — Đọc dữ liệu theo binding, trả Business Result có cấu trúc và kết thúc Run.
- **[FR-NODE-08 — Control Node](SRS_Detail.md#fr-node-08)** — Đánh giá điều kiện và chọn đúng một nhánh True hoặc False.
- **[FR-NODE-10 — Loop Node](SRS_Detail.md#fr-node-10)** — Lặp tuần tự qua từng phần tử của một collection bằng For Each.
- **[FR-NODE-11 — Action Node](SRS_Detail.md#fr-node-11)** — Gọi Tool đã đăng ký với bộ tham số hợp lệ.
- **[FR-NODE-12 — Transform Node](SRS_Detail.md#fr-node-12)** — Chuyển đổi kiểu, ánh xạ hoặc tổng hợp dữ liệu từ một hay nhiều nguồn theo cấu hình.

<a id="phan-3-4"></a>

## 3.4. Hệ thống Edge (6 tính năng)

- **[FR-EDGE-01 — Tạo và xóa Edge](SRS_Detail.md#fr-edge-01)** — Tạo và xóa kết nối giữa các Node trong cùng một Workflow.
- **[FR-EDGE-02 — Thông tin kết nối của Edge](SRS_Detail.md#fr-edge-02)** — Lưu Node nguồn, Node đích và thông tin cần thiết của mỗi kết nối.
- **[FR-EDGE-03 — Luồng điều khiển](SRS_Detail.md#fr-edge-03)** — Hỗ trợ thực thi tuần tự, phân nhánh, hội tụ nhánh, Loop và nhánh lỗi theo quy tắc của Workflow.
- **[FR-EDGE-04 — Data Binding](SRS_Detail.md#fr-edge-04)** — Đọc và ánh xạ đầu vào đích từ một hoặc nhiều nguồn dữ liệu khả dụng.
- **[FR-EDGE-05 — Kiểm tra kết nối](SRS_Detail.md#fr-edge-05)** — Kiểm tra tính tương thích và hợp lệ của kết nối theo quy tắc Node và Workflow.
- **[FR-EDGE-06 — Xử lý tham chiếu bị ảnh hưởng khi xóa](SRS_Detail.md#fr-edge-06)** — Phát hiện kết nối và tham chiếu bị ảnh hưởng khi xóa Node hoặc Edge.

<a id="phan-3-5"></a>

## 3.5. Trình soạn thảo Workflow trực quan (7 tính năng)

- **[FR-UI-01 — Hiển thị Node và Edge](SRS_Detail.md#fr-ui-01)** — Hiển thị trực quan các Node và Edge của Workflow.
- **[FR-UI-02 — Thêm, di chuyển và xóa Node](SRS_Detail.md#fr-ui-02)** — Thêm Node từ danh mục, di chuyển Node và xóa Node trên giao diện.
- **[FR-UI-03 — Tạo và xóa kết nối trên giao diện](SRS_Detail.md#fr-ui-03)** — Tạo và xóa kết nối giữa các Node trên giao diện.
- **[FR-UI-04 — Xem và chỉnh sửa cấu hình Node](SRS_Detail.md#fr-ui-04)** — Xem và chỉnh sửa cấu hình, binding đầu vào, biến đích và nhánh lỗi tại Node có hỗ trợ.
- **[FR-UI-05 — Lưu, kiểm tra và chạy Workflow trên giao diện](SRS_Detail.md#fr-ui-05)** — Lưu Draft/Version, quản lý Version, kiểm tra tính hợp lệ và chạy Version với dữ liệu đầu vào.
- **[FR-UI-06 — Chỉnh sửa Workflow do LLM sinh](SRS_Detail.md#fr-ui-06)** — Xem và chỉnh sửa Workflow do LLM sinh trên cùng trình soạn thảo dùng cho Workflow thủ công.
- **[FR-UI-07 — Hiển thị lỗi và thông tin thực thi](SRS_Detail.md#fr-ui-07)** — Hiển thị lỗi kiểm tra và thông tin thực thi gắn với Workflow hoặc Node liên quan.

<a id="phan-3-6"></a>

## 3.6. Kiểm tra tính hợp lệ của Workflow (8 tính năng)

- **[FR-VAL-01 — Kiểm tra theo yêu cầu và trước khi chạy](SRS_Detail.md#fr-val-01)** — Kiểm tra Draft/Version theo yêu cầu và kiểm tra lại Version trước mỗi Run.
- **[FR-VAL-02 — Kiểm tra định danh, loại Node, Edge và điểm bắt đầu/kết thúc](SRS_Detail.md#fr-val-02)** — Kiểm tra mã định danh, loại Node, Edge, số lượng Trigger và sự tồn tại của Output hợp lệ.
- **[FR-VAL-03 — Kiểm tra cấu hình và kiểu dữ liệu](SRS_Detail.md#fr-val-03)** — Kiểm tra cấu hình bắt buộc, kiểu dữ liệu, tính tương thích đầu vào/đầu ra và cấu hình gán biến có thể xác định tĩnh.
- **[FR-VAL-04 — Kiểm tra nhánh, Loop và đường đi](SRS_Detail.md#fr-val-04)** — Kiểm tra nhánh thường, nhánh lỗi, Loop và các đường đi trong Workflow.
- **[FR-VAL-05 — Kiểm tra biến, Data Binding và Tool](SRS_Detail.md#fr-val-05)** — Kiểm tra tham chiếu biến, Data Binding và Tool.
- **[FR-VAL-06 — Trả kết quả kiểm tra](SRS_Detail.md#fr-val-06)** — Trả trạng thái kiểm tra, nguyên nhân lỗi và Node/Edge liên quan khi xác định được.
- **[FR-VAL-07 — Chặn tác vụ khi Workflow hoặc Input không hợp lệ](SRS_Detail.md#fr-val-07)** — Chặn tác vụ nghiệp vụ khi Version hoặc Workflow Input không hợp lệ.
- **[FR-VAL-08 — Áp dụng cùng quy tắc kiểm tra](SRS_Detail.md#fr-val-08)** — Áp dụng cùng quy tắc kiểm tra cho Workflow tạo thủ công và Workflow do LLM sinh.

<a id="phan-3-7"></a>

## 3.7. Thực thi Workflow (10 tính năng)

- **[FR-EXEC-01 — Nhận yêu cầu thực thi](SRS_Detail.md#fr-exec-01)** — Tiếp nhận yêu cầu chạy gồm mã Workflow, mã Version và dữ liệu đầu vào.
- **[FR-EXEC-02 — Thực thi đúng Version và Control Flow](SRS_Detail.md#fr-exec-02)** — Chạy đúng Version hợp lệ theo luồng điều khiển và điều kiện của từng Node.
- **[FR-EXEC-03 — Phân giải dữ liệu và ghi biến](SRS_Detail.md#fr-exec-03)** — Phân giải đầu vào, kiểm tra dữ liệu bắt buộc trước tác vụ và lưu đầu ra riêng cho từng lượt Node.
- **[FR-EXEC-04 — Cô lập Execution Context theo Run](SRS_Detail.md#fr-exec-04)** — Cô lập biến, đầu ra Node và trạng thái trong phạm vi từng Run.
- **[FR-EXEC-05 — Thực thi các loại Node được hỗ trợ](SRS_Detail.md#fr-exec-05)** — Thực thi 6 loại Node được hỗ trợ theo đúng thứ tự và quy tắc của từng loại.
- **[FR-EXEC-06 — Ghi nhận và xử lý lỗi thực thi](SRS_Detail.md#fr-exec-06)** — Phát hiện và ghi nhận lỗi phát sinh trong lúc chạy liên quan đến dữ liệu, Tool hoặc Node.
- **[FR-EXEC-07 — Chuyển sang nhánh lỗi](SRS_Detail.md#fr-exec-07)** — Chuyển sang nhánh lỗi hợp lệ đã cấu hình khi Node gặp lỗi có thể xử lý.
- **[FR-EXEC-08 — Trả trạng thái thực thi riêng với kết quả nghiệp vụ](SRS_Detail.md#fr-exec-08)** — Trả trạng thái thực thi riêng biệt với kết quả nghiệp vụ nếu có, bao gồm Cancelled khi xóa mềm Workflow.
- **[FR-EXEC-09 — Áp dụng giới hạn thực thi](SRS_Detail.md#fr-exec-09)** — Áp dụng giới hạn hữu hạn cho thời gian Run, thời gian gọi Tool và số lượt Loop.
- **[FR-EXEC-10 — Thực thi Workflow từ mọi nguồn tạo](SRS_Detail.md#fr-exec-10)** — Áp dụng cùng quy tắc thực thi cho Workflow tạo thủ công và Workflow do LLM sinh.

<a id="phan-3-8"></a>

## 3.8. Quản lý Tool (6 tính năng)

- **[FR-TOOL-01 — Đăng ký và tra cứu Tool](SRS_Detail.md#fr-tool-01)** — Đăng ký Tool bằng mã nguồn hoặc cấu hình và tra cứu danh mục Tool khả dụng.
- **[FR-TOOL-02 — Định nghĩa Tool](SRS_Detail.md#fr-tool-02)** — Định nghĩa mã, mô tả, đặc tả đầu vào/đầu ra và hợp đồng thực thi của Tool.
- **[FR-TOOL-03 — Tham chiếu Tool từ Action Node](SRS_Detail.md#fr-tool-03)** — Cho phép Action Node tham chiếu Tool đã đăng ký và cấu hình tham số từ giá trị cố định hoặc nguồn dữ liệu.
- **[FR-TOOL-04 — Kiểm tra trước khi gọi Tool](SRS_Detail.md#fr-tool-04)** — Kiểm tra tham chiếu, khả năng sử dụng và tham số trước khi gọi Tool.
- **[FR-TOOL-05 — Cung cấp danh mục Tool cho LLM](SRS_Detail.md#fr-tool-05)** — Cung cấp cho LLM danh mục Tool được phép cùng mô tả và đặc tả tham số.
- **[FR-TOOL-06 — Chặn mã tùy ý và Tool không được phép](SRS_Detail.md#fr-tool-06)** — Từ chối mã tùy ý và Tool chưa đăng ký hoặc không được phép.

<a id="phan-3-9"></a>

## 3.9. Tích hợp LLM (8 tính năng)

- **[FR-AI-01 — Cung cấp thông tin cho LLM](SRS_Detail.md#fr-ai-01)** — Cung cấp Workflow Definition, danh mục Node, danh mục Tool và các ràng buộc cho LLM.
- **[FR-AI-02 — Thử nghiệm sinh Workflow đầu cuối](SRS_Detail.md#fr-ai-02)** — Nhận SOP hoặc yêu cầu dạng văn bản và sinh Workflow có thể tái sử dụng với dữ liệu đầu vào khác nhau.
- **[FR-AI-03 — Chuyển kết quả LLM thành Workflow Definition](SRS_Detail.md#fr-ai-03)** — Chuyển kết quả sinh hợp lệ thành Workflow Definition chung chỉ dùng Node và Tool được hỗ trợ.
- **[FR-AI-04 — Kiểm tra kết quả sinh từ LLM](SRS_Detail.md#fr-ai-04)** — Phát hiện và báo lỗi khi kết quả sinh không đọc được, thiếu thông tin, không hợp lệ hoặc chứa thành phần không được hỗ trợ.
- **[FR-AI-05 — Người dùng xem xét Workflow do LLM sinh](SRS_Detail.md#fr-ai-05)** — Cho phép người dùng xem xét, chỉnh sửa, lưu và kiểm tra Workflow do LLM sinh.
- **[FR-AI-06 — Tái sử dụng Version do LLM sinh](SRS_Detail.md#fr-ai-06)** — Chạy lại Version đã lưu với dữ liệu đầu vào phù hợp khác nhau mà không cần sinh lại Workflow.
- **[FR-AI-07 — Xử lý LLM không khả dụng hoặc sinh thất bại](SRS_Detail.md#fr-ai-07)** — Thông báo khi LLM không khả dụng hoặc sinh thất bại; vẫn duy trì khả năng soạn thảo thủ công.
- **[FR-AI-08 — Không tự thực thi sau khi sinh Workflow](SRS_Detail.md#fr-ai-08)** — Không tự gọi Business Tool hoặc khởi chạy Workflow sau khi sinh; chờ người dùng chủ động yêu cầu chạy.

<a id="phan-3-10"></a>

## 3.10. Theo dõi thực thi (6 tính năng)

- **[FR-MON-01 — Theo dõi trạng thái Run](SRS_Detail.md#fr-mon-01)** — Xem trạng thái hiện tại của Run.
- **[FR-MON-02 — Theo dõi từng lượt Node Execution](SRS_Detail.md#fr-mon-02)** — Theo dõi thứ tự và từng lượt thực thi Node, bao gồm các lượt trong Loop.
- **[FR-MON-03 — Hiển thị dữ liệu và lỗi của Node](SRS_Detail.md#fr-mon-03)** — Hiển thị đầu vào, đầu ra và lỗi của Node theo giới hạn bảo vệ dữ liệu.
- **[FR-MON-04 — Hiển thị riêng trạng thái và kết quả nghiệp vụ](SRS_Detail.md#fr-mon-04)** — Hiển thị riêng trạng thái thực thi, kết quả nghiệp vụ và lỗi thực thi nếu có.
- **[FR-MON-05 — Ghi nhận Version của Run](SRS_Detail.md#fr-mon-05)** — Ghi nhận và hiển thị mã Version được sử dụng trong mỗi Run.
- **[FR-MON-06 — Lưu và tra cứu lịch sử thực thi](SRS_Detail.md#fr-mon-06)** — Lưu và tra cứu lịch sử Run cùng các lượt thực thi Node sau khi Run kết thúc.

<a id="phan-3-11"></a>

## 3.11. Quản lý tài khoản (6 yêu cầu)

- **[FR-ACC-01 — Đăng ký tài khoản](SRS_Detail.md#fr-acc-01)** — Tạo tài khoản với tên đăng nhập duy nhất và mật khẩu.
- **[FR-ACC-02 — Đăng nhập](SRS_Detail.md#fr-acc-02)** — Xác thực và tạo phiên đăng nhập.
- **[FR-ACC-03 — Đăng xuất](SRS_Detail.md#fr-acc-03)** — Vô hiệu hóa phiên hiện tại.
- **[FR-ACC-04 — Xem thông tin tài khoản](SRS_Detail.md#fr-acc-04)** — Xem thông tin định danh của chính mình.
- **[FR-ACC-05 — Đổi mật khẩu](SRS_Detail.md#fr-acc-05)** — Đổi mật khẩu sau khi xác minh mật khẩu hiện tại.
- **[FR-ACC-06 — Kiểm soát quyền sở hữu](SRS_Detail.md#fr-acc-06)** — Giới hạn truy cập Workflow, Version và Run theo chủ sở hữu.

---

<a id="phan-4"></a>

# 4. Quy tắc nghiệp vụ và Workflow (BR)

Các quy tắc đầy đủ và liên kết FR nằm trong [SRS_Detail.md](SRS_Detail.md#section-2-3).

- **[BR-01](SRS_Detail.md#br-01)** — Workflow thủ công và Workflow do LLM sinh dùng chung mô hình, quy tắc kiểm tra và thực thi.
- **[BR-02](SRS_Detail.md#br-02)** — Node phải thuộc loại được hỗ trợ; Edge chỉ kết nối các Node hợp lệ trong cùng Workflow.
- **[BR-03](SRS_Detail.md#br-03)** — Chỉ Version và Workflow Input hợp lệ mới được thực thi nghiệp vụ.
- **[BR-05](SRS_Detail.md#br-05)** — Mỗi Run gắn với Version đã chọn và có Execution Context riêng; một Version có thể chạy nhiều lần với dữ liệu đầu vào khác nhau.
- **[BR-06](SRS_Detail.md#br-06)** — Chỉ gọi Tool đã đăng ký và được phép; không thực thi mã tùy ý.
- **[BR-07](SRS_Detail.md#br-07)** — Execution Status độc lập với Business Result; kết quả nghiệp vụ từ chối vẫn có thể là Completed, lỗi thực thi chưa xử lý phải là Failed.
- **[BR-08](SRS_Detail.md#br-08)** — Các Node trong một Run thực thi tuần tự; không thực thi song song hoặc phân tán.
- **[BR-09](SRS_Detail.md#br-09)** — Người dùng phải xem xét Workflow do LLM sinh và chủ động yêu cầu chạy; generation không tự thực thi nghiệp vụ.
- **[BR-10](SRS_Detail.md#br-10)** — Version đã lưu là ảnh chụp bất biến; lưu chỉnh sửa hoặc khôi phục phải tạo Version mới, không ghi đè Version cũ.
- **[BR-11](SRS_Detail.md#br-11)** — Khi xóa mềm Workflow, bảo toàn Version và lịch sử thực thi, hủy Run đã tiếp nhận còn Running và chặn chỉnh sửa hoặc Run mới.
- **[BR-12](SRS_Detail.md#br-12)** — Tên đăng nhập duy nhất, mật khẩu được lưu bằng hàm băm có salt.
- **[BR-13](SRS_Detail.md#br-13)** — Chức năng được bảo vệ yêu cầu phiên hợp lệ, phiên đã đăng xuất không được dùng lại.
- **[BR-14](SRS_Detail.md#br-14)** — Chỉ chủ sở hữu được truy cập Workflow và Version, Run, lịch sử tương ứng.

---

**Quy tắc duy trì:** Khi thêm, sửa hoặc loại bỏ FR hoặc BR trong SRS_Detail.md, phải cập nhật SRS_List.md để danh sách luôn phản ánh đúng bản chi tiết.
