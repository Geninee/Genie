# GENIE — ĐẶC TẢ YÊU CẦU PHẦN MỀM (SRS)

**Phiên bản:** 0.11\
**Giai đoạn:** Phase 1 — Nền tảng Workflow  
**Trạng thái:** Bản dự thảo — Chờ nhóm duyệt  
**Ngày cập nhật:** 02/01/2027\
**Cơ sở:** [Scope.md](Scope.md) v1.4 và các quyết định được phản ánh trong bản SRS này.\
**Vai trò tài liệu:** Nguồn chuẩn duy nhất cho các yêu cầu phần mềm. `SRS_List.md` là danh sách tính năng rút gọn được dẫn xuất từ bản này.
**Tài liệu tra cứu nhanh:** [SRS_List.md](SRS_List.md).

---

<a id="section-1"></a>

## Mục lục

- [1. Giới thiệu](#section-1)
  - [1.1. Phạm vi](#section-1-1)
  - [1.2. Tài liệu tham khảo](#section-1-2)
  - [1.3. Quy tắc đọc tài liệu](#section-1-3)
  - [1.4. Thuật ngữ](#section-1-4)
- [2. Mô tả tổng quan](#section-2)
  - [2.1. Tác nhân và hệ thống bên ngoài](#section-2-1)
  - [2.2. Các ca sử dụng chính](#section-2-2)
  - [2.3. Quy tắc nghiệp vụ và Workflow (BR)](#section-2-3)
- [3. Yêu cầu chức năng](#section-3)
  - [3.1. Quản lý Workflow](#section-3-1)
  - [3.2. Quản lý Version](#section-3-2)
  - [3.3. Hệ thống Node](#section-3-3)
  - [3.4. Hệ thống Edge](#section-3-4)
  - [3.5. Trình soạn thảo trực quan](#section-3-5)
  - [3.6. Kiểm tra tính hợp lệ](#section-3-6)
  - [3.7. Execution Engine](#section-3-7)
  - [3.8. Yêu cầu về mã nguồn Action Node](#section-3-8)
  - [3.9. Tích hợp LLM](#section-3-9)
  - [3.10. Theo dõi thực thi](#section-3-10)
  - [3.11. Quản lý tài khoản](#section-3-11)
- [4. Yêu cầu dữ liệu](#section-4)
- [5. Yêu cầu phi chức năng](#section-5)
- [6. Truy vết yêu cầu](#section-6)
  - [6.1. Đối chiếu Scope và SRS](#section-6-1)
  - [6.2. Đối chiếu BR và FR](#section-6-2)
  - [6.3. Quy tắc duy trì mã định danh](#section-6-3)
  - [6.4. Tổng số BR và kết quả rà soát bao phủ FR–AC](#section-6-4)
- [7. Nhật ký quyết định và vấn đề cần theo dõi](#section-7)
- [8. Lịch sử phiên bản](#section-8)

---

# 1. Giới thiệu

Genie là hệ thống xây dựng và thực thi Workflow, không phụ thuộc vào một lĩnh vực nghiệp vụ cụ thể. Người dùng có thể tạo Workflow thủ công hoặc yêu cầu mô hình ngôn ngữ lớn (LLM) sinh Workflow từ SOP hoặc yêu cầu bằng ngôn ngữ tự nhiên. Người dùng có thể chỉnh sửa, lưu phiên bản, kiểm tra tính hợp lệ, thực thi và theo dõi kết quả.

Phase 1 tập trung xây dựng nền tảng Workflow với đúng 6 loại Node. Action Node là loại Node tổng quát cho phép người dùng viết/chỉnh sửa mã nguồn hoặc nhận mã nguồn do LLM sinh; mã nguồn này được lưu cùng Workflow Definition và Version, chỉ được kiểm tra cú pháp, thực thi trong môi trường cách ly và chịu giới hạn quyền truy cập/tài nguyên theo Scope.

<a id="section-1-1"></a>

## 1.1. Phạm vi

Tuân theo `Scope.md`, bao gồm toàn bộ nội dung ngoài phạm vi. Phase 1 hỗ trợ đúng 6 loại Node:

- Trigger.
- Output.
- Control.
- Loop.
- Action.
- Transform.

Extract Value và Error Handling không còn là loại Node độc lập. Khả năng đọc dữ liệu, ghi biến và xử lý lỗi vẫn thuộc phạm vi thông qua các thành phần được quy định trong tài liệu này.

Integration, Database, File & Document, Merge, Human Interaction và LLM không phải loại Node độc lập trong Phase 1. Mã nguồn chỉ được thực thi bên trong Action Node theo hợp đồng được kiểm tra và giới hạn; Action Node không gọi API bên ngoài hoặc trực tiếp tích hợp dịch vụ bên ngoài. Hệ thống không hỗ trợ thực thi song song hoặc phân tán và không hỗ trợ Workflow lồng nhau.

<a id="section-1-2"></a>

## 1.2. Tài liệu tham khảo

- `Scope.md`.
- [Amazon SOP-Bench](https://huggingface.co/datasets/amazon/sop-bench/tree/main).
- [SOP Order Fulfillment](https://huggingface.co/datasets/amazon/sop-bench/blob/main/data/order_fulfillment/sop.txt).
- [SOP Customer Service](https://huggingface.co/datasets/amazon/sop-bench/blob/main/data/customer_service/sop.txt).

Amazon SOP-Bench được dùng để kiểm chứng và làm rõ yêu cầu, không áp đặt định dạng hoặc công nghệ triển khai Genie. Nhóm chọn tập SOP dựa trên phạm vi Phase 1 và khả năng được hỗ trợ của Node, Action Node và Execution Engine ([OI-01](#oi-01)). Không yêu cầu bao phủ toàn bộ bộ dữ liệu. Kế hoạch kiểm thử và đánh giá đang được nhóm xây dựng ([OI-11](#oi-11)).

<a id="section-1-3"></a>

## 1.3. Quy tắc đọc tài liệu

- FR, DR và NFR đang hiệu lực là yêu cầu bắt buộc. AC là tiêu chí dùng để kiểm chứng yêu cầu, không phải kết quả kiểm thử đã thực hiện.
- BR là các quy tắc nghiệp vụ và Workflow có hiệu lực, được định nghĩa tại [mục 2.3](#section-2-3) và liên kết với FR tương ứng tại [mục 6.2](#section-6-2).
- OI là mã của các vấn đề cần theo dõi và quyết định. Trạng thái OI cho biết vấn đề đã được thống nhất, đang thực hiện hay còn phải chuyển sang bước thiết kế.
- Các mã đã Retired không còn là yêu cầu độc lập và không được tái sử dụng.
- Các quyết định tại [mục 7](#section-7) là cơ sở hiện tại của bản dự thảo, không đồng nghĩa toàn bộ nhóm đã chính thức phê duyệt tài liệu.
- SRS chi tiết là nguồn chuẩn duy nhất cho yêu cầu phần mềm. `SRS_List.md` chỉ phục vụ tra cứu nhanh. Nếu hai tài liệu khác nhau, ưu tiên SRS_Detail.md và cập nhật SRS_List.md theo bản chi tiết sau khi nhóm thống nhất.
- Nếu SRS mâu thuẫn với Scope đã thống nhất, phải đưa ra nhóm xem xét; không tự ý mở rộng phạm vi.
- “Phải” thể hiện yêu cầu bắt buộc; “không được” thể hiện ràng buộc; “không yêu cầu” có nghĩa là không thuộc mức nghiệm thu bắt buộc và không được tự suy diễn thành chức năng phải triển khai.
- Cụm từ “nếu xác định được trước khi chạy” phân biệt kiểm tra tĩnh với kiểm tra tại thời điểm chạy; cụm từ này không miễn trừ việc kiểm tra tại thời điểm chạy.
- Thành viên và AI Agent phải đọc các FR, DR, NFR và AC liên quan trước khi thiết kế, triển khai hoặc viết kiểm thử; khi trao đổi phải tham chiếu mã định danh tương ứng.
- Các mã FR, AC, DR, NFR, OI và BR trong tài liệu có liên kết nội bộ tới vị trí định nghĩa. Liên kết chỉ hỗ trợ điều hướng, không làm thay đổi ý nghĩa hoặc hiệu lực của yêu cầu.
- Không tự thêm Node, chức năng hoặc giá trị cho những quyết định chưa được thống nhất.
- SDD, Workflow & Node Specification, ERD và API Specification phải tuân theo SRS. Nếu phát hiện mâu thuẫn, phải ghi nhận và yêu cầu nhóm thống nhất trước khi thay đổi cơ sở yêu cầu.

<a id="section-1-4"></a>

## 1.4. Thuật ngữ

| Thuật ngữ | Ý nghĩa |
|---|---|
| Workflow Definition | Định nghĩa gồm Node, Edge, biến và cấu hình của một Workflow; mã nguồn Action Node là một phần cấu hình của Node. Dữ liệu đầu vào được truyền khi chạy và kết quả do Output Node trả về. |
| Draft | Bản Workflow đang được chỉnh sửa và có thể lưu lại. |
| Version | Ảnh chụp bất biến của toàn bộ Workflow Definition tại thời điểm lưu phiên bản, bao gồm mã nguồn Action Node. |
| Run | Một lần thực thi một Version cụ thể với dữ liệu đầu vào tương ứng. |
| Node Execution | Một lượt thực thi của một Node trong một Run. |
| Control Flow | Luồng điều khiển quyết định Node nào được thực thi và theo thứ tự nào. |
| Data Binding | Cơ chế đọc và ánh xạ dữ liệu vào đầu vào đích; không tự ghi biến, sửa dữ liệu nguồn hoặc kích hoạt Node. |
| Workflow Variable | Biến được khai báo trong Workflow Definition và có giá trị riêng trong từng Run. Transform là loại Node được phép gán hoặc cập nhật biến theo cấu hình. |
| Error Branch | Nhánh điều khiển dành cho lỗi khi chạy, được cấu hình từ Node có hỗ trợ nhánh lỗi tới Node thuộc danh mục hiện hành. Engine điều phối nhánh này; không cần loại Node xử lý lỗi riêng. |
| Execution Context | Tập dữ liệu và trạng thái riêng của một Run, gồm đầu vào, biến và kết quả các Node. |
| Execution Status | Trạng thái kỹ thuật của quá trình thực thi. |
| Business Result | Kết quả nghiệp vụ do Workflow trả về. |
| Mã nguồn Action Node | Mã nguồn do người dùng viết/chỉnh sửa hoặc do LLM sinh, được lưu trong cấu hình Action Node và thực thi theo hợp đồng, giới hạn của Phase 1. |
| Môi trường thực thi cách ly | Môi trường thực thi mã nguồn Action Node được tách biệt và giới hạn quyền truy cập/tài nguyên theo Scope; công nghệ cụ thể thuộc SDD. |
| LLM Provider | Nhà cung cấp dịch vụ và API cho phép Genie sử dụng mô hình ngôn ngữ lớn. |
| Structured Outputs | Cơ chế ràng buộc kết quả do LLM sinh ra theo một cấu trúc dữ liệu được chỉ định, chẳng hạn JSON Schema. |

<a id="section-2"></a>

# 2. Mô tả tổng quan

<a id="section-2-1"></a>

## 2.1. Tác nhân và hệ thống bên ngoài

| Tác nhân / Hệ thống | Trách nhiệm |
|---|---|
| Người thiết kế Workflow | Tạo, chỉnh sửa, lưu, quản lý Version, kiểm tra tính hợp lệ và yêu cầu LLM sinh Workflow. |
| Người vận hành Workflow | Chọn Version, nhập dữ liệu, yêu cầu chạy và xem kết quả hoặc lịch sử. |
| Nhà cung cấp LLM | Nhận mô tả nghiệp vụ, Workflow contract, danh mục Node và các giới hạn hiện hành, sau đó trả về đề xuất Workflow cùng mã nguồn Action Node nếu cần. |
| Môi trường thực thi Action Node | Thực thi mã nguồn Action Node trong môi trường cách ly, áp dụng giới hạn và trả kết quả hoặc lỗi cho Execution Engine. |

Các vai trò trên mô tả trách nhiệm chức năng. Người dùng đăng nhập bằng tài khoản và chỉ truy cập dữ liệu Workflow của mình. Một người có thể đảm nhiệm nhiều vai trò. Phase 1 không yêu cầu hệ thống phân quyền theo vai trò (RBAC).

Các thành phần phụ thuộc gồm: SOP và dữ liệu kiểm thử phù hợp với Scope; môi trường thực thi Action Node đáp ứng yêu cầu cách ly/giới hạn; ít nhất một LLM Provider hoặc môi trường có thể gọi LLM.

<a id="section-2-2"></a>

## 2.2. Các ca sử dụng chính

| Mã | Ca sử dụng |
|---|---|
| UC-01 | Tạo và chỉnh sửa Workflow thủ công. |
| UC-02 | Lưu, xem lịch sử và khôi phục Version. |
| UC-03 | Kiểm tra tính hợp lệ của Workflow. |
| UC-04 | Chọn Version, nhập dữ liệu và thực thi Workflow. |
| UC-05 | Xem trạng thái, kết quả, lỗi và lịch sử thực thi. |
| UC-06 | Sinh Workflow bằng LLM, xem xét và chỉnh sửa. |
| UC-07 | Nhập, xem và chỉnh sửa mã nguồn bên trong Action Node. |
| UC-08 | Sinh Workflow và mã nguồn Action Node bằng LLM; xem xét, chỉnh sửa và kiểm tra trước khi chạy. |

<a id="section-2-3"></a>

## 2.3. Quy tắc nghiệp vụ và Workflow (BR)

Các quy tắc dưới đây có hiệu lực trong Phase 1 và áp dụng cho các FR liên quan. FR mô tả hành vi hệ thống cụ thể, AC quy định cách kiểm chứng. Bảng [đối chiếu BR và FR](#section-6-2) hỗ trợ truy vết.

| Mã | Quy tắc nghiệp vụ và Workflow | FR liên quan |
|---|---|---|
| <a id="br-01"></a>BR-01 | Workflow thủ công và Workflow do LLM sinh dùng chung mô hình, quy tắc kiểm tra và thực thi. | [FR-WM-07](#fr-wm-07), [FR-VAL-08](#fr-val-08), [FR-EXEC-10](#fr-exec-10). |
| <a id="br-02"></a>BR-02 | Node phải thuộc loại được hỗ trợ; Edge chỉ kết nối các Node hợp lệ trong cùng Workflow. | [FR-NODE-01](#fr-node-01), [FR-NODE-02](#fr-node-02), [FR-EDGE-02](#fr-edge-02), [FR-EDGE-05](#fr-edge-05). |
| <a id="br-03"></a>BR-03 | Chỉ Version và Workflow Input hợp lệ mới được thực thi nghiệp vụ. | [FR-VER-04](#fr-ver-04), [FR-VAL-01](#fr-val-01), [FR-VAL-07](#fr-val-07). |
| <a id="br-05"></a>BR-05 | Mỗi Run gắn với Version đã chọn và có Execution Context riêng; một Version có thể chạy nhiều lần với dữ liệu đầu vào khác nhau. | [FR-VER-05](#fr-ver-05), [FR-VER-06](#fr-ver-06), [FR-EXEC-04](#fr-exec-04). |
| <a id="br-06"></a>BR-06 | Mã nguồn chỉ được thực thi bên trong Action Node sau khi kiểm tra cú pháp, trong môi trường cách ly và chịu giới hạn quyền truy cập/tài nguyên; Action Node không gọi API bên ngoài. | [FR-CODE-04](#fr-code-04), [FR-CODE-05](#fr-code-05), [FR-CODE-06](#fr-code-06). |
| <a id="br-07"></a>BR-07 | Execution Status độc lập với Business Result; kết quả nghiệp vụ từ chối vẫn có thể là Completed, lỗi thực thi chưa xử lý phải là Failed. | [FR-EXEC-08](#fr-exec-08), [FR-MON-04](#fr-mon-04). |
| <a id="br-08"></a>BR-08 | Các Node trong một Run thực thi tuần tự; không thực thi song song hoặc phân tán. | [FR-EXEC-05](#fr-exec-05). |
| <a id="br-09"></a>BR-09 | Người dùng phải xem xét Workflow và mã nguồn Action Node do LLM sinh, có thể chỉnh sửa/kiểm tra, sau đó chủ động yêu cầu chạy; generation không tự thực thi mã nguồn hoặc nghiệp vụ. | [FR-AI-05](#fr-ai-05), [FR-AI-08](#fr-ai-08), [FR-UI-04](#fr-ui-04). |
| <a id="br-10"></a>BR-10 | Version đã lưu là ảnh chụp bất biến, bao gồm mã nguồn Action Node; lưu chỉnh sửa hoặc khôi phục phải tạo Version mới, không ghi đè Version cũ. | [FR-VER-01](#fr-ver-01), [FR-VER-03](#fr-ver-03), [FR-VER-06](#fr-ver-06), [FR-CODE-01](#fr-code-01). |
| <a id="br-11"></a>BR-11 | Khi Workflow bị xóa mềm, Version và lịch sử thực thi vẫn phải được bảo toàn. Run đã được tiếp nhận và còn Running phải bị hủy (Cancelled). Không cho phép chỉnh sửa hoặc tạo Run mới. | [FR-WM-05](#fr-wm-05), [FR-EXEC-08](#fr-exec-08), [FR-MON-06](#fr-mon-06). |
| <a id="br-12"></a>BR-12 | Tên đăng nhập phải duy nhất. Mật khẩu phải được lưu bằng hàm băm mật khẩu có salt và không được lưu bản rõ. | [FR-ACC-01](#fr-acc-01), [FR-ACC-02](#fr-acc-02), [FR-ACC-05](#fr-acc-05). |
| <a id="br-13"></a>BR-13 | Chức năng được bảo vệ yêu cầu phiên đăng nhập hợp lệ. Phiên đã đăng xuất không được sử dụng lại. | [FR-ACC-02](#fr-acc-02), [FR-ACC-03](#fr-acc-03), [FR-ACC-04](#fr-acc-04), [FR-ACC-06](#fr-acc-06). |
| <a id="br-14"></a>BR-14 | Workflow thuộc tài khoản tạo ra nó. Chỉ chủ sở hữu được truy cập Workflow và Version, Run, lịch sử tương ứng. | [FR-ACC-06](#fr-acc-06), [FR-WM-01](#fr-wm-01), [FR-MON-06](#fr-mon-06). |

<a id="section-3"></a>

# 3. Yêu cầu chức năng

Mỗi yêu cầu chức năng được mô tả riêng theo cùng một mẫu để người đọc xác định được tác nhân, hành vi, dữ liệu đầu vào, cách xử lý, kết quả và tiêu chí kiểm chứng.

Tất cả FR trong tài liệu này thuộc phạm vi Phase 1 và là yêu cầu bắt buộc của giai đoạn. Nhóm chưa phân cấp High / Medium / Low giữa các FR.

Các AC được liệt kê sau từng nhóm chức năng để tránh lặp lại khi một AC kiểm chứng nhiều FR. Mỗi FR phải dẫn chiếu ít nhất một AC; một AC có thể kiểm chứng nhiều FR nếu kiểm chứng đầy đủ hành vi của từng FR. AC phải mô tả kết quả quan sát được, không chỉ nhắc lại nội dung FR.

<a id="section-3-1"></a>

## 3.1. Quản lý Workflow (WM)

<a id="section-3-1-1"></a>
<a id="fr-wm-01"></a>

### 3.1.1. Tạo Workflow (FR-WM-01)

| Thuộc tính | Nội dung |
|---|---|
| Mã yêu cầu | FR-WM-01 |
| Tên yêu cầu | Tạo Workflow |
| Tác nhân / Thành phần khởi tạo | Người thiết kế Workflow |
| Mô tả | Hệ thống phải cho phép tạo Workflow mới với mã định danh, thông tin mô tả và Workflow Definition ban đầu. |
| Đầu vào | Thông tin Workflow, Workflow Definition ban đầu và tài khoản hiện tại. |
| Xử lý | Tạo Workflow, gắn tài khoản hiện tại làm chủ sở hữu và lưu định nghĩa ban đầu. |
| Đầu ra | Workflow mới được tạo và có thể mở để chỉnh sửa. |
| Mức ưu tiên | Bắt buộc — Phase 1 |
| Tiêu chí chấp nhận liên quan | [AC-WM-05 — Tạo Workflow mới](#ac-wm-05) |

<a id="section-3-1-2"></a>
<a id="fr-wm-02"></a>

### 3.1.2. Xem danh sách và chi tiết Workflow (FR-WM-02)

| Thuộc tính | Nội dung |
|---|---|
| Mã yêu cầu | FR-WM-02 |
| Tên yêu cầu | Xem danh sách và chi tiết Workflow |
| Tác nhân / Thành phần khởi tạo | Người thiết kế Workflow, Người vận hành Workflow |
| Mô tả | Hệ thống phải cho phép xem danh sách Workflow đang hoạt động và mở chi tiết một Workflow. |
| Đầu vào | Yêu cầu xem danh sách hoặc mã Workflow cần mở. |
| Xử lý | Truy xuất danh sách Workflow đang hoạt động hoặc thông tin chi tiết của Workflow được chọn. |
| Đầu ra | Danh sách Workflow hoặc thông tin chi tiết của Workflow. |
| Mức ưu tiên | Bắt buộc — Phase 1 |
| Tiêu chí chấp nhận liên quan | [AC-WM-06 — Tra cứu Workflow](#ac-wm-06) |

<a id="section-3-1-3"></a>
<a id="fr-wm-03"></a>

### 3.1.3. Chỉnh sửa Workflow trong Draft (FR-WM-03)

| Thuộc tính | Nội dung |
|---|---|
| Mã yêu cầu | FR-WM-03 |
| Tên yêu cầu | Chỉnh sửa Workflow trong Draft |
| Tác nhân / Thành phần khởi tạo | Người thiết kế Workflow |
| Mô tả | Hệ thống phải cho phép chỉnh sửa thông tin, Node, Edge và cấu hình của Workflow trong Draft. |
| Đầu vào | Draft và các thay đổi do người dùng thực hiện. |
| Xử lý | Cập nhật nội dung Draft theo các thay đổi được yêu cầu; không làm thay đổi Version đã lưu. |
| Đầu ra | Draft chứa nội dung đã chỉnh sửa. |
| Mức ưu tiên | Bắt buộc — Phase 1 |
| Tiêu chí chấp nhận liên quan | [AC-WM-01 — Lưu và mở lại Draft](#ac-wm-01), [AC-WM-02 — Chỉnh sửa Draft không đổi Version](#ac-wm-02) |

<a id="section-3-1-4"></a>
<a id="fr-wm-04"></a>

### 3.1.4. Lưu và mở lại Draft (FR-WM-04)

| Thuộc tính | Nội dung |
|---|---|
| Mã yêu cầu | FR-WM-04 |
| Tên yêu cầu | Lưu và mở lại Draft |
| Tác nhân / Thành phần khởi tạo | Người thiết kế Workflow |
| Mô tả | Hệ thống phải cho phép lưu và mở lại Draft, kể cả Draft chưa hợp lệ; việc lưu phải bảo toàn thông tin, cấu trúc và cấu hình. |
| Đầu vào | Draft cần lưu hoặc mã Workflow cần mở lại. |
| Xử lý | Lưu toàn bộ nội dung Draft mà không bắt buộc Draft phải vượt qua kiểm tra tính hợp lệ. Khi mở lại, khôi phục đúng nội dung đã lưu. |
| Đầu ra | Draft được lưu hoặc mở lại với nội dung được bảo toàn. |
| Mức ưu tiên | Bắt buộc — Phase 1 |
| Tiêu chí chấp nhận liên quan | [AC-WM-01 — Lưu và mở lại Draft](#ac-wm-01), [AC-WM-02 — Chỉnh sửa Draft không đổi Version](#ac-wm-02) |

<a id="section-3-1-5"></a>
<a id="fr-wm-05"></a>

### 3.1.5. Xóa Workflow (FR-WM-05)

| Thuộc tính | Nội dung |
|---|---|
| Mã yêu cầu | FR-WM-05 |
| Tên yêu cầu | Xóa Workflow |
| Tác nhân / Thành phần khởi tạo | Người thiết kế Workflow |
| Mô tả | Hệ thống phải hỗ trợ xóa mềm Workflow. |
| Đầu vào | Mã Workflow và yêu cầu xóa. |
| Xử lý | Đánh dấu Workflow đã xóa; ẩn khỏi danh sách đang hoạt động; chặn chỉnh sửa và Run mới; hủy các Run đã tiếp nhận còn Running với trạng thái Cancelled; bảo toàn Version và lịch sử thực thi, bao gồm lịch sử Run bị hủy. Không thay đổi trạng thái Run đã kết thúc. Nếu mã không tồn tại, hệ thống phải báo lỗi. |
| Mã quy tắc liên quan | [BR-11](#br-11), [BR-14](#br-14). |
| Đầu ra | Kết quả xóa hoặc thông báo lỗi. Workflow đã xóa vẫn có thể được tra cứu lịch sử. |
| Mức ưu tiên | Bắt buộc — Phase 1 |
| Tiêu chí chấp nhận liên quan | [AC-WM-03 — Xóa mềm Workflow](#ac-wm-03) |

<a id="section-3-1-6"></a>
<a id="fr-wm-07"></a>

### 3.1.6. Dùng chung mô hình Workflow (FR-WM-07)

| Thuộc tính | Nội dung |
|---|---|
| Mã yêu cầu | FR-WM-07 |
| Tên yêu cầu | Dùng chung mô hình Workflow |
| Tác nhân / Thành phần khởi tạo | Trình soạn thảo, thành phần tích hợp LLM, bộ kiểm tra và Execution Engine |
| Mô tả | Hệ thống phải dùng chung một mô hình Workflow cho Workflow được tạo thủ công và Workflow do LLM sinh; mã nguồn Action Node là một phần của cấu hình Workflow Definition trong cả hai trường hợp. |
| Đầu vào | Workflow Definition được tạo thủ công hoặc do LLM sinh. |
| Xử lý | Chuyển cả hai nguồn tạo Workflow về cùng mô hình dữ liệu, bao gồm cấu hình/mã nguồn Action Node, và áp dụng cùng quy tắc kiểm tra, thực thi. |
| Đầu ra | Workflow và mã nguồn Action Node có thể được mở, chỉnh sửa, kiểm tra và thực thi bằng cùng cơ chế. |
| Mức ưu tiên | Bắt buộc — Phase 1 |
| Mã quy tắc liên quan | [BR-01](#br-01). |
| Tiêu chí chấp nhận liên quan | [AC-WM-04 — Mở Workflow do LLM sinh](#ac-wm-04), [AC-VAL-14 — Kiểm tra thống nhất hai nguồn](#ac-val-14), [AC-EXEC-17 — Thực thi thống nhất hai nguồn](#ac-exec-17) |

**Tiêu chí chấp nhận — Quản lý Workflow**

- <a id="ac-wm-01"></a>**AC-WM-01 — Lưu và mở lại Draft:** Lưu Draft rồi mở lại phải giữ nguyên thông tin, Node, Edge, cấu hình và mã nguồn Action Node.
- <a id="ac-wm-02"></a>**AC-WM-02 — Chỉnh sửa Draft không đổi Version:** Chỉnh sửa và lưu Draft, kể cả chỉnh sửa mã nguồn Action Node, phải mở lại được nội dung mới; Version cũ và mã nguồn trong Version cũ không thay đổi.
- <a id="ac-wm-03"></a>**AC-WM-03 — Xóa mềm Workflow:** Xóa Workflow phải ẩn khỏi danh sách đang hoạt động, chặn chỉnh sửa và Run mới, giữ Version và lịch sử. Run đang Running phải chuyển sang Cancelled và không thực hiện Node tiếp theo. Run đã kết thúc giữ nguyên trạng thái; mã Workflow không tồn tại phải báo lỗi.
- <a id="ac-wm-04"></a>**AC-WM-04 — Mở Workflow do LLM sinh:** Workflow do LLM sinh, bao gồm mã nguồn Action Node, phải mở được trong cùng trình soạn thảo và sử dụng cùng bộ kiểm tra như Workflow thủ công.
- <a id="ac-wm-05"></a>**AC-WM-05 — Tạo Workflow mới:** Khi người dùng yêu cầu tạo Workflow với thông tin khởi tạo được chấp nhận, hệ thống phải tạo một Workflow có mã định danh riêng, gắn Workflow Definition ban đầu (có thể chưa hoàn thiện), hiển thị trong danh sách đang hoạt động và cho phép mở để chỉnh sửa. Nếu tạo thất bại, hệ thống không được để lại Workflow ở trạng thái tạo dở.
- <a id="ac-wm-06"></a>**AC-WM-06 — Tra cứu Workflow:** Danh sách phải chỉ hiển thị Workflow đang hoạt động. Khi mở một Workflow tồn tại, thông tin chi tiết phải khớp với dữ liệu đã lưu. Khi mã Workflow không tồn tại, hệ thống phải thông báo không tìm thấy thay vì trả về một Workflow khác.

<a id="section-3-2"></a>

## 3.2. Quản lý Version của Workflow (VER)

<a id="section-3-2-1"></a>
<a id="fr-ver-01"></a>

### 3.2.1. Lưu Draft thành Version (FR-VER-01)

| Thuộc tính | Nội dung |
|---|---|
| Mã yêu cầu | FR-VER-01 |
| Tên yêu cầu | Lưu Draft thành Version |
| Tác nhân / Thành phần khởi tạo | Người thiết kế Workflow |
| Mô tả | Hệ thống phải cho phép người dùng chủ động lưu Draft thành một Version có mã định danh riêng. Version là ảnh chụp toàn bộ Workflow Definition tại thời điểm lưu, bao gồm mã nguồn của từng Action Node. |
| Đầu vào | Draft cần lưu thành Version. |
| Xử lý | Tạo Version mới từ Draft. Lưu Draft không tự tạo Version. Việc lưu Version không đồng nghĩa Version đã vượt qua kiểm tra tính hợp lệ. Không ghi đè Version đã lưu. |
| Đầu ra | Version mới với mã định danh và nội dung riêng. |
| Mức ưu tiên | Bắt buộc — Phase 1 |
| Mã quy tắc liên quan | [BR-10](#br-10). |
| Tiêu chí chấp nhận liên quan | [AC-VER-01 — Lưu các ảnh chụp Version](#ac-ver-01) |

<a id="section-3-2-2"></a>
<a id="fr-ver-02"></a>

### 3.2.2. Xem lịch sử và nội dung Version (FR-VER-02)

| Thuộc tính | Nội dung |
|---|---|
| Mã yêu cầu | FR-VER-02 |
| Tên yêu cầu | Xem lịch sử và nội dung Version |
| Tác nhân / Thành phần khởi tạo | Người thiết kế Workflow, Người vận hành Workflow |
| Mô tả | Hệ thống phải cho phép xem lịch sử và toàn bộ nội dung của từng Version đã lưu, bao gồm mã nguồn Action Node. |
| Đầu vào | Mã Workflow và yêu cầu xem lịch sử hoặc một Version cụ thể. |
| Xử lý | Truy xuất danh sách Version và nội dung đầy đủ của Version được chọn, bao gồm mã nguồn Action Node gắn với từng Node. |
| Đầu ra | Lịch sử Version và nội dung tương ứng, bao gồm mã nguồn Action Node. |
| Mức ưu tiên | Bắt buộc — Phase 1 |
| Tiêu chí chấp nhận liên quan | [AC-VER-01 — Lưu các ảnh chụp Version](#ac-ver-01) |

<a id="section-3-2-3"></a>
<a id="fr-ver-03"></a>

### 3.2.3. Khôi phục Version (FR-VER-03)

| Thuộc tính | Nội dung |
|---|---|
| Mã yêu cầu | FR-VER-03 |
| Tên yêu cầu | Khôi phục Version |
| Tác nhân / Thành phần khởi tạo | Người thiết kế Workflow |
| Mô tả | Hệ thống phải cho phép khôi phục toàn bộ nội dung của một Version đã lưu, bao gồm mã nguồn Action Node. |
| Đầu vào | Mã Version nguồn cần khôi phục. |
| Xử lý | Tạo một Version mới có toàn bộ nội dung tương ứng với Version nguồn, bao gồm mã nguồn Action Node; đồng thời cập nhật Draft theo nội dung đó. Không ghi đè hoặc xóa lịch sử Version cũ. |
| Đầu ra | Draft được cập nhật và một Version mới được tạo; mã nguồn Action Node của Version nguồn được bảo toàn. |
| Mức ưu tiên | Bắt buộc — Phase 1 |
| Mã quy tắc liên quan | [BR-10](#br-10). |
| Tiêu chí chấp nhận liên quan | [AC-VER-02 — Khôi phục Version thành bản mới](#ac-ver-02) |

<a id="section-3-2-4"></a>
<a id="fr-ver-04"></a>

### 3.2.4. Chọn Version để thực thi (FR-VER-04)

| Thuộc tính | Nội dung |
|---|---|
| Mã yêu cầu | FR-VER-04 |
| Tên yêu cầu | Chọn Version để thực thi |
| Tác nhân / Thành phần khởi tạo | Người vận hành Workflow |
| Mô tả | Hệ thống phải cho phép chọn và thực thi một Version cụ thể mà không cần khôi phục Version đó thành Draft. |
| Đầu vào | Mã Workflow, mã Version và dữ liệu đầu vào của Run. |
| Xử lý | Kiểm tra tính hợp lệ của Version và dữ liệu đầu vào; khi chạy, phải sử dụng đúng mã nguồn Action Node nằm trong Version được chọn, không lấy mã nguồn từ Draft hoặc Version mới nhất khác. |
| Đầu ra | Yêu cầu thực thi Version được chấp nhận hoặc bị từ chối kèm lỗi. |
| Mức ưu tiên | Bắt buộc — Phase 1 |
| Mã quy tắc liên quan | [BR-03](#br-03). |
| Tiêu chí chấp nhận liên quan | [AC-VER-03 — Chạy đúng Version được chọn](#ac-ver-03), [AC-VER-04 — Từ chối Version sai liên kết](#ac-ver-04), [AC-VAL-07 — Chặn Run không hợp lệ](#ac-val-07) |

<a id="section-3-2-5"></a>
<a id="fr-ver-05"></a>

### 3.2.5. Ghi nhận Version được sử dụng trong Run (FR-VER-05)

| Thuộc tính | Nội dung |
|---|---|
| Mã yêu cầu | FR-VER-05 |
| Tên yêu cầu | Ghi nhận Version của Run |
| Tác nhân / Thành phần khởi tạo | Execution Engine |
| Mô tả | Mỗi Run phải ghi nhận mã Version thực tế được sử dụng để thực thi. |
| Đầu vào | Mã Version đã được chọn để chạy. |
| Xử lý | Gắn mã Version vào bản ghi Run và giữ liên kết trong suốt quá trình thực thi. |
| Đầu ra | Run có thể truy xuất chính xác Version đã sử dụng. |
| Mức ưu tiên | Bắt buộc — Phase 1 |
| Mã quy tắc liên quan | [BR-05](#br-05). |
| Tiêu chí chấp nhận liên quan | [AC-VER-03 — Chạy đúng Version được chọn](#ac-ver-03), [AC-MON-01 — Hiển thị Run thành công](#ac-mon-01), [AC-MON-04 — Tra cứu Version của Run cũ](#ac-mon-04) |

<a id="section-3-2-6"></a>
<a id="fr-ver-06"></a>

### 3.2.6. Bảo toàn Version đã lưu và Run đang thực thi (FR-VER-06)

| Thuộc tính | Nội dung |
|---|---|
| Mã yêu cầu | FR-VER-06 |
| Tên yêu cầu | Bảo toàn Version đã lưu và Run đang thực thi |
| Tác nhân / Thành phần khởi tạo | Hệ thống |
| Mô tả | Chỉnh sửa Draft hoặc khôi phục Version không được làm thay đổi Version đã lưu, bao gồm mã nguồn Action Node, hoặc Workflow Definition/mã nguồn mà Run đang thực thi sử dụng. |
| Đầu vào | Yêu cầu chỉnh sửa Draft, khôi phục Version hoặc tạo Version mới trong khi có Run đang thực thi. |
| Xử lý | Giữ nguyên ảnh chụp Version đã lưu, bao gồm mã nguồn Action Node, và dữ liệu định nghĩa/mã nguồn gắn với Run hiện tại. Các thay đổi chỉ áp dụng cho Draft hoặc Version mới. |
| Đầu ra | Version cũ và Run đang thực thi tiếp tục sử dụng đúng nội dung ban đầu. |
| Mức ưu tiên | Bắt buộc — Phase 1 |
| Mã quy tắc liên quan | [BR-05](#br-05), [BR-10](#br-10). |
| Tiêu chí chấp nhận liên quan | [AC-VER-05 — Bảo toàn Run khi chỉnh sửa](#ac-ver-05) |

**Tiêu chí chấp nhận — Quản lý Version**

- <a id="ac-ver-01"></a>**AC-VER-01 — Lưu các ảnh chụp Version:** Lưu V1 và V2 có nội dung hoặc mã nguồn Action Node khác nhau; lịch sử phải trả về đúng toàn bộ nội dung và mã nguồn của từng ảnh chụp.
- <a id="ac-ver-02"></a>**AC-VER-02 — Khôi phục Version thành bản mới:** Khôi phục V1 khi đã có V2 phải tạo V3 mang toàn bộ nội dung, bao gồm mã nguồn Action Node, của V1, đồng thời giữ nguyên V1 và V2.
- <a id="ac-ver-03"></a>**AC-VER-03 — Chạy đúng Version được chọn:** Chọn chạy V1 khi V2 là Version mới nhất phải sử dụng đúng logic và mã nguồn Action Node của V1.
- <a id="ac-ver-04"></a>**AC-VER-04 — Từ chối Version sai liên kết:** Version không tồn tại hoặc thuộc Workflow khác phải bị từ chối và báo lỗi.
- <a id="ac-ver-05"></a>**AC-VER-05 — Bảo toàn Run khi chỉnh sửa:** Chỉnh sửa Draft hoặc tạo Version mới khi V1 đang chạy không được làm thay đổi logic hoặc mã nguồn Action Node mà Run V1 đang sử dụng.

<a id="section-3-3"></a>

## 3.3. Hệ thống Node (NODE)

<a id="section-3-3-1"></a>
<a id="fr-node-01"></a>

### 3.3.1. Danh mục Node (FR-NODE-01)

| Thuộc tính | Nội dung |
|---|---|
| Mã yêu cầu | FR-NODE-01 |
| Tên yêu cầu | Danh mục Node |
| Tác nhân / Thành phần khởi tạo | Người thiết kế Workflow, thành phần tích hợp LLM |
| Mô tả | Danh mục Node phải cung cấp đúng 6 loại Node đang được hỗ trợ, gồm mô tả, đầu vào, đầu ra và cấu hình cho người dùng và LLM. |
| Đầu vào | Yêu cầu truy xuất danh mục Node. |
| Xử lý | Cung cấp Trigger, Output, Control, Loop, Action và Transform. Không cung cấp Extract Value hoặc Error Handling như loại Node độc lập. |
| Đầu ra | Danh [mục 6](#section-6) loại Node và thông tin cấu hình tương ứng. |
| Mức ưu tiên | Bắt buộc — Phase 1 |
| Mã quy tắc liên quan | [BR-02](#br-02). |
| Tiêu chí chấp nhận liên quan | [AC-NODE-01 — Danh mục sáu loại Node](#ac-node-01) |

<a id="section-3-3-2"></a>
<a id="fr-node-02"></a>

### 3.3.2. Định danh và cấu hình Node (FR-NODE-02)

| Thuộc tính | Nội dung |
|---|---|
| Mã yêu cầu | FR-NODE-02 |
| Tên yêu cầu | Định danh và cấu hình Node |
| Tác nhân / Thành phần khởi tạo | Người thiết kế Workflow |
| Mô tả | Mỗi Node phải có mã định danh, loại Node và cấu hình riêng. Cho phép nhiều Node cùng loại nếu không vi phạm quy tắc của loại Node đó. |
| Đầu vào | Mã định danh, loại Node và cấu hình Node. |
| Xử lý | Lưu và quản lý từng Node độc lập trong cùng Workflow; kiểm tra quy tắc định danh và quy tắc riêng của loại Node. |
| Đầu ra | Các Node được định danh riêng và có cấu hình tương ứng. |
| Mức ưu tiên | Bắt buộc — Phase 1 |
| Mã quy tắc liên quan | [BR-02](#br-02). |
| Tiêu chí chấp nhận liên quan | [AC-NODE-01 — Danh mục sáu loại Node](#ac-node-01), [AC-EDGE-02 — Từ chối kết nối không hợp lệ](#ac-edge-02) |

<a id="section-3-3-3"></a>
<a id="fr-node-03"></a>

### 3.3.3. Hợp đồng của từng loại Node (FR-NODE-03)

| Thuộc tính | Nội dung |
|---|---|
| Mã yêu cầu | FR-NODE-03 |
| Tên yêu cầu | Hợp đồng của từng loại Node |
| Tác nhân / Thành phần khởi tạo | Hệ thống |
| Mô tả | Mỗi loại Node phải định nghĩa đầu vào, đầu ra, cấu hình, quy tắc kết nối và hành vi thực thi. |
| Đầu vào | Loại Node và cấu hình được khai báo. |
| Xử lý | Áp dụng định nghĩa tương ứng với từng loại Node khi kiểm tra và thực thi. |
| Đầu ra | Hành vi và dữ liệu của Node tuân theo định nghĩa của loại Node. |
| Mức ưu tiên | Bắt buộc — Phase 1 |
| Tiêu chí chấp nhận liên quan | [AC-NODE-01 — Danh mục sáu loại Node](#ac-node-01), [AC-NODE-02 — Cung cấp Workflow Input](#ac-node-02), [AC-NODE-03 — Trả kết quả tại Output](#ac-node-03), [AC-NODE-04 — Chọn nhánh điều kiện](#ac-node-04), [AC-NODE-06 — Lặp theo collection](#ac-node-06), [AC-NODE-07 — Truyền dữ liệu và nhận kết quả Action Node](#ac-node-07), [AC-NODE-08 — Ánh xạ trường dữ liệu](#ac-node-08), [AC-NODE-10 — Kiểm tra đầu vào Node](#ac-node-10), [AC-NODE-11 — Chọn một Output theo nhánh](#ac-node-11), [AC-NODE-12 — Kết hợp điều kiện AND](#ac-node-12), [AC-NODE-13 — Tích lũy biến trong Loop](#ac-node-13), [AC-NODE-14 — Gán biến bằng Transform](#ac-node-14), [AC-NODE-15 — Đánh giá toán tử điều kiện](#ac-node-15), [AC-NODE-16 — Thứ tự phần tử Loop](#ac-node-16), [AC-NODE-17 — Chuyển đổi kiểu dữ liệu](#ac-node-17) |

<a id="section-3-3-4"></a>
<a id="fr-node-04"></a>

### 3.3.4. Hợp đồng dùng chung cho Node (FR-NODE-04)

| Thuộc tính | Nội dung |
|---|---|
| Mã yêu cầu | FR-NODE-04 |
| Tên yêu cầu | Hợp đồng dùng chung cho Node |
| Tác nhân / Thành phần khởi tạo | Bộ kiểm tra, Execution Engine |
| Mô tả | Hệ thống Node phải cung cấp một hợp đồng dùng chung để bộ kiểm tra và Execution Engine kiểm tra, thực thi các loại Node đã đăng ký. |
| Đầu vào | Định nghĩa Node, cấu hình Node và dữ liệu của Run. |
| Xử lý | Sử dụng hợp đồng chung để nhận diện, kiểm tra và thực thi loại Node được hỗ trợ. |
| Đầu ra | Node được kiểm tra và thực thi theo cùng quy ước chung. |
| Mức ưu tiên | Bắt buộc — Phase 1 |
| Tiêu chí chấp nhận liên quan | [AC-VAL-01 — Chấp nhận Workflow hợp lệ](#ac-val-01), [AC-VAL-03 — Từ chối Node và Edge sai](#ac-val-03), [AC-EXEC-01 — Chạy Trigger Action Output](#ac-exec-01), [AC-EXEC-13 — Thực thi tuần tự](#ac-exec-13) |

<a id="section-3-3-5"></a>
<a id="fr-node-05"></a>

### 3.3.5. Truy cập dữ liệu từ nhiều nguồn (FR-NODE-05)

| Thuộc tính | Nội dung |
|---|---|
| Mã yêu cầu | FR-NODE-05 |
| Tên yêu cầu | Truy cập dữ liệu từ nhiều nguồn |
| Tác nhân / Thành phần khởi tạo | Node đang thực thi |
| Mô tả | Node phải có thể nhận dữ liệu từ Workflow Input, variables và output của nhiều Node đã chạy trong cùng Run, kể cả Node không liền kề. |
| Đầu vào | Workflow Input, giá trị biến và output khả dụng của các Node trước đó. |
| Xử lý | Cho phép truy xuất dữ liệu bằng Data Binding, bao gồm trường lồng nhau; không yêu cầu Node trung gian chỉ để trích xuất dữ liệu. |
| Đầu ra | Dữ liệu được cung cấp cho Node theo cấu hình binding. |
| Mức ưu tiên | Bắt buộc — Phase 1 |
| Mã quy tắc liên quan | [BR-05](#br-05). |
| Tiêu chí chấp nhận liên quan | [AC-NODE-05 — Đọc dữ liệu qua binding](#ac-node-05), [AC-EDGE-05 — Đọc nhiều nguồn dữ liệu](#ac-edge-05), [AC-EDGE-06 — Xử lý output chưa khả dụng](#ac-edge-06), [AC-EDGE-10 — Đọc trường lồng nhau và Array](#ac-edge-10) |

<a id="section-3-3-6"></a>
<a id="fr-node-06"></a>

### 3.3.6. Trigger Node (FR-NODE-06)

| Thuộc tính | Nội dung |
|---|---|
| Mã yêu cầu | FR-NODE-06 |
| Tên yêu cầu | Trigger Node |
| Tác nhân / Thành phần khởi tạo | Người vận hành Workflow |
| Mô tả | Manual Trigger phải nhận yêu cầu chạy và dữ liệu đầu vào của Workflow, sau đó cung cấp dữ liệu này cho Run. Mỗi Workflow đủ điều kiện thực thi phải có đúng một Trigger Node. |
| Đầu vào | Yêu cầu chạy và Workflow Input. |
| Xử lý | Khởi tạo Run và cung cấp Workflow Input cho các Node tiếp theo. |
| Đầu ra | Run được khởi tạo với dữ liệu đầu vào tương ứng. |
| Mức ưu tiên | Bắt buộc — Phase 1 |
| Tiêu chí chấp nhận liên quan | [AC-NODE-02 — Cung cấp Workflow Input](#ac-node-02), [AC-VAL-02 — Kiểm tra điểm đầu và kết thúc](#ac-val-02) |

<a id="section-3-3-7"></a>
<a id="fr-node-07"></a>

### 3.3.7. Output Node (FR-NODE-07)

| Thuộc tính | Nội dung |
|---|---|
| Mã yêu cầu | FR-NODE-07 |
| Tên yêu cầu | Output Node |
| Tác nhân / Thành phần khởi tạo | Execution Engine |
| Mô tả | Output Node phải đọc dữ liệu theo binding, trả về Business Result có cấu trúc và kết thúc Run. Có thể có nhiều Output ở các nhánh khác nhau; mỗi Run chỉ được kết thúc một lần tại một Output hoặc do lỗi không được xử lý. |
| Đầu vào | Dữ liệu được binding vào Output Node. |
| Xử lý | Tạo Business Result từ dữ liệu được cấu hình và kết thúc Run. |
| Đầu ra | Business Result và trạng thái kết thúc Run. |
| Mức ưu tiên | Bắt buộc — Phase 1 |
| Tiêu chí chấp nhận liên quan | [AC-NODE-03 — Trả kết quả tại Output](#ac-node-03), [AC-NODE-11 — Chọn một Output theo nhánh](#ac-node-11), [AC-EXEC-08 — Phân biệt kết quả và lỗi](#ac-exec-08) |

<a id="section-3-3-8"></a>
<a id="fr-node-08"></a>

### 3.3.8. Control Node (FR-NODE-08)

| Thuộc tính | Nội dung |
|---|---|
| Mã yêu cầu | FR-NODE-08 |
| Tên yêu cầu | Control Node |
| Tác nhân / Thành phần khởi tạo | Execution Engine |
| Mô tả | Control Node phải đánh giá điều kiện và chọn đúng một trong hai nhánh True hoặc False. |
| Đầu vào | Biểu thức điều kiện và dữ liệu được tham chiếu. |
| Xử lý | Hỗ trợ so sánh bằng/khác, so sánh số, AND/OR/NOT và kiểm tra Null. Không bắt buộc hỗ trợ Switch hoặc so khớp chuỗi nâng cao. |
| Đầu ra | Một nhánh True hoặc False được chọn. |
| Mức ưu tiên | Bắt buộc — Phase 1 |
| Tiêu chí chấp nhận liên quan | [AC-NODE-04 — Chọn nhánh điều kiện](#ac-node-04), [AC-NODE-12 — Kết hợp điều kiện AND](#ac-node-12), [AC-NODE-15 — Đánh giá toán tử điều kiện](#ac-node-15), [AC-EXEC-02 — Thực thi nhánh được chọn](#ac-exec-02) |

<a id="section-3-3-9"></a>
<a id="fr-node-10"></a>

### 3.3.9. Loop Node (FR-NODE-10)

| Thuộc tính | Nội dung |
|---|---|
| Mã yêu cầu | FR-NODE-10 |
| Tên yêu cầu | Loop Node |
| Tác nhân / Thành phần khởi tạo | Execution Engine |
| Mô tả | Loop Node phải hỗ trợ For Each và thực thi tuần tự phần thân vòng lặp cho từng phần tử của một collection. |
| Đầu vào | Collection cần duyệt và cấu hình phần thân vòng lặp. |
| Xử lý | Cung cấp phần tử hiện tại cho các Node bên trong vòng lặp. Cho phép Transform đọc và cập nhật biến tích lũy qua các lượt. Sau khi duyệt xong, kể cả collection rỗng, tiếp tục luồng sau vòng lặp. Tuân thủ giới hạn tại [FR-EXEC-09](#fr-exec-09). Không yêu cầu While hoặc vòng lặp lồng nhau. |
| Đầu ra | Kết quả sau các lượt lặp và luồng thực thi tiếp tục sau Loop. |
| Mức ưu tiên | Bắt buộc — Phase 1 |
| Tiêu chí chấp nhận liên quan | [AC-NODE-06 — Lặp theo collection](#ac-node-06), [AC-NODE-13 — Tích lũy biến trong Loop](#ac-node-13), [AC-NODE-16 — Thứ tự phần tử Loop](#ac-node-16), [AC-EXEC-03 — Thực thi Loop](#ac-exec-03) |

<a id="section-3-3-10"></a>
<a id="fr-node-11"></a>

### 3.3.10. Action Node (FR-NODE-11)

| Thuộc tính | Nội dung |
|---|---|
| Mã yêu cầu | FR-NODE-11 |
| Tên yêu cầu | Action Node |
| Tác nhân / Thành phần khởi tạo | Execution Engine |
| Mô tả | Action Node phải thực thi mã nguồn được lưu trong cấu hình Node theo hợp đồng mã nguồn của Phase 1. |
| Đầu vào | Mã nguồn Action Node và dữ liệu đầu vào đã được phân giải qua Data Binding. |
| Xử lý | Thực thi mã nguồn theo [FR-CODE-01](#fr-code-01)–[FR-CODE-06](#fr-code-06); không truy cập hoặc thay đổi trực tiếp Execution Context. Nhận giá trị trả về JSON-compatible hoặc lỗi thực thi. |
| Đầu ra | Giá trị trả về được dùng làm output của Action Node hoặc lỗi thực thi được chuyển cho Execution Engine. |
| Mức ưu tiên | Bắt buộc — Phase 1 |
| Tiêu chí chấp nhận liên quan | [AC-NODE-07 — Truyền dữ liệu và nhận kết quả Action Node](#ac-node-07), [AC-NODE-09 — Định tuyến lỗi Action Node](#ac-node-09), [AC-CODE-03 — Cung cấp dữ liệu qua Data Binding](#ac-code-03), [AC-CODE-04 — Kết quả JSON của Action Node](#ac-code-04), [AC-CODE-07 — Xử lý lỗi thực thi mã nguồn](#ac-code-07) |

<a id="section-3-3-11"></a>
<a id="fr-node-12"></a>

### 3.3.11. Transform Node (FR-NODE-12)

| Thuộc tính | Nội dung |
|---|---|
| Mã yêu cầu | FR-NODE-12 |
| Tên yêu cầu | Transform Node |
| Tác nhân / Thành phần khởi tạo | Execution Engine |
| Mô tả | Node phải chuyển đổi kiểu, ánh xạ hoặc tổng hợp dữ liệu từ một hay nhiều nguồn khả dụng theo cấu hình. |
| Đầu vào | Dữ liệu nguồn và cấu hình chuyển đổi hoặc ánh xạ. |
| Xử lý | Hỗ trợ gán trực tiếp giá trị đã đọc hoặc kết quả biến đổi vào biến đã khai báo. Chỉ ghi biến khi cấu hình rõ biến đích; cho phép gán lần đầu hoặc ghi đè giá trị hiện tại. Phải kiểm tra kiểu trước khi ghi. Node thất bại không được ghi lỗi như giá trị thành công. Nếu không cấu hình biến đích, Node chỉ tạo output và không thay đổi biến. Chỉ hỗ trợ các phép biến đổi đã được định nghĩa, tối thiểu có phép cộng số để đáp ứng việc tích lũy trong Loop. Không thực thi mã tùy ý. |
| Đầu ra | Output của phép biến đổi và, nếu được cấu hình, giá trị biến đã cập nhật hợp lệ. |
| Mức ưu tiên | Bắt buộc — Phase 1 |
| Tiêu chí chấp nhận liên quan | [AC-NODE-08 — Ánh xạ trường dữ liệu](#ac-node-08), [AC-NODE-13 — Tích lũy biến trong Loop](#ac-node-13), [AC-NODE-14 — Gán biến bằng Transform](#ac-node-14), [AC-NODE-17 — Chuyển đổi kiểu dữ liệu](#ac-node-17) |

**Tiêu chí chấp nhận — Hệ thống Node**

- <a id="ac-node-01"></a>**AC-NODE-01 — Danh mục sáu loại Node:** Danh mục hiển thị đúng 6 loại Node hiện hành và thông tin cấu hình; không cung cấp Extract Value hoặc Error Handling như loại Node độc lập.
- <a id="ac-node-02"></a>**AC-NODE-02 — Cung cấp Workflow Input:** Khi chạy thủ công với đầu vào hợp lệ, Workflow Input phải khả dụng cho Node tiếp theo.
- <a id="ac-node-03"></a>**AC-NODE-03 — Trả kết quả tại Output:** Khi đến Output, hệ thống trả đúng kết quả đã cấu hình và kết thúc Run.
- <a id="ac-node-04"></a>**AC-NODE-04 — Chọn nhánh điều kiện:** Với điều kiện `amount > 100`, giá trị 150 phải đi nhánh True, giá trị 50 phải đi nhánh False; nhánh còn lại không được chạy.
- <a id="ac-node-05"></a>**AC-NODE-05 — Đọc dữ liệu qua binding:** Binding trực tiếp `customer.name` từ output có cấu trúc vào đầu vào Node sau phải nhận đúng giá trị, không cần Extract Value và không làm thay đổi biến. Nếu Transform được cấu hình gán cùng giá trị vào biến đã khai báo, biến phải có đúng giá trị và Node sau phải đọc được.
- <a id="ac-node-06"></a>**AC-NODE-06 — Lặp theo collection:** For Each phải chạy đúng số phần tử. Collection rỗng phải chạy 0 lượt. Cả hai trường hợp đều tiếp tục luồng sau Loop.
- <a id="ac-node-07"></a>**AC-NODE-07 — Truyền dữ liệu và nhận kết quả Action Node:** Với Action Node có mã nguồn xử lý hai giá trị đầu vào đã được Data Binding cung cấp, mã nguồn nhận đúng các giá trị và giá trị trả về JSON-compatible được ghi nhận làm output của Node để Node tiếp theo đọc được.
- <a id="ac-node-08"></a>**AC-NODE-08 — Ánh xạ trường dữ liệu:** Ánh xạ trường `name` sang `fullName` phải bảo toàn giá trị theo cấu hình.
- <a id="ac-node-09"></a>**AC-NODE-09 — Định tuyến lỗi Action Node:** Khi mã nguồn Action Node phát sinh lỗi thực thi và có nhánh lỗi hợp lệ, Engine phải ghi nhận lỗi và chuyển sang nhánh lỗi; nếu không có nhánh lỗi hợp lệ thì Run phải Failed. Không cần Error Handling Node.
- <a id="ac-node-10"></a>**AC-NODE-10 — Kiểm tra đầu vào Node:** Thiếu đầu vào bắt buộc hoặc sai kiểu phải được báo lỗi trước khi thực hiện tác vụ; lỗi được phát hiện ở kiểm tra tĩnh nếu có thể, nếu không thì kiểm tra tại thời điểm chạy.
- <a id="ac-node-11"></a>**AC-NODE-11 — Chọn một Output theo nhánh:** Khi hai nhánh dẫn đến hai Output khác nhau, mỗi Run chỉ trả về object từ Output thuộc nhánh được chọn.
- <a id="ac-node-12"></a>**AC-NODE-12 — Kết hợp điều kiện AND:** Với điều kiện `isActive AND amount > 100`, chỉ chọn True khi cả hai điều kiện đều đúng.
- <a id="ac-node-13"></a>**AC-NODE-13 — Tích lũy biến trong Loop:** For Each với collection `[1, 2, 3]`, biến `total` khởi tạo bằng 0 và Transform cập nhật `total` qua từng lượt phải lần lượt tạo ra 1, 3, 6; Output nhận 6. Run khác phải bắt đầu lại từ 0; collection rỗng giữ `total = 0`.
- <a id="ac-node-14"></a>**AC-NODE-14 — Gán biến bằng Transform:** Transform không cấu hình biến đích chỉ tạo output, không thay đổi biến. Khi cấu hình ghi đè biến hợp lệ, giá trị biến phải được cập nhật. Gán sai kiểu hoặc gán vào biến chưa khai báo phải bị từ chối trước khi ghi.
- <a id="ac-node-15"></a>**AC-NODE-15 — Đánh giá toán tử điều kiện:** Với Control Node, kiểm thử phải xác nhận đúng kết quả cho các trường hợp bằng, khác, so sánh số ở cả hai phía và tại ranh giới, kết hợp AND/OR/NOT, và kiểm tra Null. Mỗi lần đánh giá chỉ được chọn một nhánh; nhánh không được chọn không chạy.
- <a id="ac-node-16"></a>**AC-NODE-16 — Thứ tự phần tử Loop:** Với For Each trên collection `[3, 1, 2]`, phần thân vòng lặp phải nhận lần lượt đúng phần tử `3`, `1`, `2`, mỗi phần tử đúng một lần. Collection rỗng phải chạy 0 lượt và cả hai trường hợp đều tiếp tục luồng sau Loop.
- <a id="ac-node-17"></a>**AC-NODE-17 — Chuyển đổi kiểu dữ liệu:** Với mỗi phép chuyển đổi kiểu được công bố là hỗ trợ trong Workflow & Node Specification theo [OI-08](#oi-08), Transform phải tạo đúng giá trị và kiểu đích. Giá trị không chuyển đổi được hoặc phép chuyển đổi không được hỗ trợ phải tạo lỗi và không được ghi đè biến đích. Danh sách phép chuyển đổi cụ thể không được tự suy diễn ngoài [OI-08](#oi-08).

<a id="section-3-4"></a>

## 3.4. Hệ thống Edge (EDGE)

<a id="section-3-4-1"></a>
<a id="fr-edge-01"></a>

### 3.4.1. Tạo và xóa Edge (FR-EDGE-01)

| Thuộc tính | Nội dung |
|---|---|
| Mã yêu cầu | FR-EDGE-01 |
| Tên yêu cầu | Tạo và xóa Edge |
| Tác nhân / Thành phần khởi tạo | Người thiết kế Workflow |
| Mô tả | Hệ thống phải cho phép tạo và xóa Edge giữa các Node thuộc cùng một Workflow. |
| Đầu vào | Node nguồn, Node đích và yêu cầu tạo hoặc xóa kết nối. |
| Xử lý | Tạo hoặc xóa quan hệ kết nối theo quy tắc của loại Node. |
| Đầu ra | Workflow Definition được cập nhật với Edge tương ứng. |
| Mức ưu tiên | Bắt buộc — Phase 1 |
| Tiêu chí chấp nhận liên quan | [AC-EDGE-01 — Lưu kết nối hợp lệ](#ac-edge-01), [AC-EDGE-07 — Xóa Edge](#ac-edge-07) |

<a id="section-3-4-2"></a>
<a id="fr-edge-02"></a>

### 3.4.2. Thông tin kết nối của Edge (FR-EDGE-02)

| Thuộc tính | Nội dung |
|---|---|
| Mã yêu cầu | FR-EDGE-02 |
| Tên yêu cầu | Thông tin kết nối của Edge |
| Tác nhân / Thành phần khởi tạo | Người thiết kế Workflow |
| Mô tả | Mỗi Edge phải xác định Node nguồn, Node đích và thông tin kết nối cần thiết. |
| Đầu vào | Mã Node nguồn, mã Node đích và thông tin kết nối. |
| Xử lý | Lưu thông tin kết nối và bảo đảm hai đầu kết nối thuộc cùng Workflow. |
| Đầu ra | Edge có đủ thông tin để kiểm tra và thực thi. |
| Mức ưu tiên | Bắt buộc — Phase 1 |
| Mã quy tắc liên quan | [BR-02](#br-02). |
| Tiêu chí chấp nhận liên quan | [AC-EDGE-02 — Từ chối kết nối không hợp lệ](#ac-edge-02), [AC-EDGE-08 — Kiểm tra cùng Workflow](#ac-edge-08) |

<a id="section-3-4-3"></a>
<a id="fr-edge-03"></a>

### 3.4.3. Luồng điều khiển (FR-EDGE-03)

| Thuộc tính | Nội dung |
|---|---|
| Mã yêu cầu | FR-EDGE-03 |
| Tên yêu cầu | Luồng điều khiển |
| Tác nhân / Thành phần khởi tạo | Execution Engine |
| Mô tả | Control Flow phải hỗ trợ thực thi tuần tự, phân nhánh loại trừ nhau, hội tụ các nhánh loại trừ nhau và Loop theo [FR-NODE-08](#fr-node-08)/[FR-NODE-10](#fr-node-10). Hệ thống phải hỗ trợ nhánh lỗi theo [FR-EXEC-07](#fr-exec-07). |
| Đầu vào | Edge điều khiển và kết quả đánh giá của Node. |
| Xử lý | Quyết định Node tiếp theo được thực thi. Nhánh thành công và nhánh lỗi của cùng một lượt Node không được cùng kích hoạt. |
| Đầu ra | Luồng thực thi tiếp theo theo đúng nhánh được chọn. |
| Mức ưu tiên | Bắt buộc — Phase 1 |
| Mã quy tắc liên quan | [BR-08](#br-08). |
| Tiêu chí chấp nhận liên quan | [AC-EDGE-01 — Lưu kết nối hợp lệ](#ac-edge-01), [AC-EDGE-04 — Binding không kích hoạt nhánh](#ac-edge-04), [AC-EDGE-09 — Hội tụ nhánh loại trừ](#ac-edge-09), [AC-EXEC-02 — Thực thi nhánh được chọn](#ac-exec-02), [AC-EXEC-10 — Chuyển sang nhánh lỗi](#ac-exec-10) |

<a id="section-3-4-4"></a>
<a id="fr-edge-04"></a>

### 3.4.4. Data Binding (FR-EDGE-04)

| Thuộc tính | Nội dung |
|---|---|
| Mã yêu cầu | FR-EDGE-04 |
| Tên yêu cầu | Data Binding |
| Tác nhân / Thành phần khởi tạo | Node cần dữ liệu, Execution Engine |
| Mô tả | Data Binding phải đọc và ánh xạ đầu vào đích từ một hoặc nhiều nguồn dữ liệu khả dụng. |
| Đầu vào | Nguồn dữ liệu, đường dẫn truy xuất và đầu vào đích. |
| Xử lý | Hỗ trợ truy xuất object lồng nhau và dữ liệu trong array theo khả năng được đặc tả. Data Binding chỉ đọc và ánh xạ; không ghi hoặc cập nhật biến, không sửa output nguồn và không quyết định thứ tự thực thi. |
| Đầu ra | Giá trị được ánh xạ vào đầu vào đích hoặc lỗi nếu dữ liệu không khả dụng hay không hợp lệ. |
| Mức ưu tiên | Bắt buộc — Phase 1 |
| Tiêu chí chấp nhận liên quan | [AC-EDGE-04 — Binding không kích hoạt nhánh](#ac-edge-04), [AC-EDGE-05 — Đọc nhiều nguồn dữ liệu](#ac-edge-05), [AC-EDGE-06 — Xử lý output chưa khả dụng](#ac-edge-06), [AC-EDGE-10 — Đọc trường lồng nhau và Array](#ac-edge-10), [AC-NODE-05 — Đọc dữ liệu qua binding](#ac-node-05) |

<a id="section-3-4-5"></a>
<a id="fr-edge-05"></a>

### 3.4.5. Kiểm tra kết nối (FR-EDGE-05)

| Thuộc tính | Nội dung |
|---|---|
| Mã yêu cầu | FR-EDGE-05 |
| Tên yêu cầu | Kiểm tra kết nối |
| Tác nhân / Thành phần khởi tạo | Bộ kiểm tra |
| Mô tả | Hệ thống phải kiểm tra tính tương thích và hợp lệ của kết nối theo quy tắc của Node và Workflow. |
| Đầu vào | Edge và định nghĩa của Node nguồn, Node đích. |
| Xử lý | Kiểm tra sự tồn tại, loại kết nối và các quy tắc kết nối tương ứng. |
| Đầu ra | Kết quả kiểm tra hoặc lỗi xác định Edge liên quan. |
| Mức ưu tiên | Bắt buộc — Phase 1 |
| Mã quy tắc liên quan | [BR-02](#br-02). |
| Tiêu chí chấp nhận liên quan | [AC-EDGE-01 — Lưu kết nối hợp lệ](#ac-edge-01), [AC-EDGE-02 — Từ chối kết nối không hợp lệ](#ac-edge-02), [AC-EDGE-08 — Kiểm tra cùng Workflow](#ac-edge-08), [AC-VAL-09 — Kiểm tra định danh và kết nối](#ac-val-09) |

<a id="section-3-4-6"></a>
<a id="fr-edge-06"></a>

### 3.4.6. Xử lý tham chiếu bị ảnh hưởng khi xóa (FR-EDGE-06)

| Thuộc tính | Nội dung |
|---|---|
| Mã yêu cầu | FR-EDGE-06 |
| Tên yêu cầu | Xử lý tham chiếu bị ảnh hưởng khi xóa |
| Tác nhân / Thành phần khởi tạo | Người thiết kế Workflow, Bộ kiểm tra |
| Mô tả | Khi xóa Node hoặc Edge, hệ thống phải phát hiện các kết nối và tham chiếu bị ảnh hưởng. |
| Đầu vào | Yêu cầu xóa Node hoặc Edge. |
| Xử lý | Xác định các Edge và Data Binding liên quan. Nếu còn tham chiếu không hợp lệ, hệ thống phải chặn thực thi cho đến khi được sửa. |
| Đầu ra | Kết quả xóa và thông tin tham chiếu bị ảnh hưởng nếu có. |
| Mức ưu tiên | Bắt buộc — Phase 1 |
| Tiêu chí chấp nhận liên quan | [AC-EDGE-03 — Xóa Node có tham chiếu](#ac-edge-03), [AC-EDGE-07 — Xóa Edge](#ac-edge-07), [AC-EDGE-10 — Đọc trường lồng nhau và Array](#ac-edge-10) |

**Tiêu chí chấp nhận — Hệ thống Edge**

- <a id="ac-edge-01"></a>**AC-EDGE-01 — Lưu kết nối hợp lệ:** Kết nối hợp lệ phải được lưu; khi chạy, luồng điều khiển và dữ liệu phải đi đúng cấu hình.
- <a id="ac-edge-02"></a>**AC-EDGE-02 — Từ chối kết nối không hợp lệ:** Edge trỏ tới Node không tồn tại hoặc kết nối không tương thích phải bị bộ kiểm tra từ chối.
- <a id="ac-edge-03"></a>**AC-EDGE-03 — Xóa Node có tham chiếu:** Xóa Node đang được tham chiếu phải chặn Run nếu vẫn còn Edge hoặc binding không hợp lệ.
- <a id="ac-edge-04"></a>**AC-EDGE-04 — Binding không kích hoạt nhánh:** Data Binding không được làm nhánh chưa được chọn thực thi.
- <a id="ac-edge-05"></a>**AC-EDGE-05 — Đọc nhiều nguồn dữ liệu:** Với Trigger → A → B → C, Node C phải nhận đồng thời Workflow Input, output của A/B và biến với đúng giá trị; A/B không được chạy lại.
- <a id="ac-edge-06"></a>**AC-EDGE-06 — Xử lý output chưa khả dụng:** Output bắt buộc từ nhánh chưa chạy không khả dụng. Hệ thống phải báo lỗi nếu không có cách xử lý hợp lệ và không được lấy dữ liệu từ Run khác.
- <a id="ac-edge-07"></a>**AC-EDGE-07 — Xóa Edge:** Xóa một Edge phải loại bỏ kết nối đó khỏi Workflow Definition. Khi chạy, Engine không được đi qua Edge đã xóa. Nếu việc xóa làm phát sinh đường đi hoặc tham chiếu bắt buộc không hợp lệ, Validator phải chỉ rõ đối tượng bị ảnh hưởng và chặn Run.
- <a id="ac-edge-08"></a>**AC-EDGE-08 — Kiểm tra cùng Workflow:** Edge nối hai Node thuộc cùng Workflow và tương thích phải được chấp nhận. Edge nối Node thuộc hai Workflow khác nhau phải bị từ chối; hệ thống phải xác định được Node nguồn và Node đích liên quan.
- <a id="ac-edge-09"></a>**AC-EDGE-09 — Hội tụ nhánh loại trừ:** Với Control có hai nhánh hội tụ về cùng một Node phía sau, chỉ nhánh được chọn được thực thi và Node hội tụ chỉ chạy đúng một lần. Node thuộc nhánh không được chọn không được chạy.
- <a id="ac-edge-10"></a>**AC-EDGE-10 — Đọc trường lồng nhau và Array:** Data Binding phải đọc đúng trường lồng nhau và phần tử trong Array theo cú pháp được chốt tại [OI-08](#oi-08). Việc đọc không được sửa dữ liệu nguồn, cập nhật biến, chạy lại Node nguồn hoặc làm thay đổi Control Flow.

<a id="section-3-5"></a>

## 3.5. Trình soạn thảo Workflow trực quan (UI)

<a id="section-3-5-1"></a>
<a id="fr-ui-01"></a>

### 3.5.1. Hiển thị Node và Edge (FR-UI-01)

| Thuộc tính | Nội dung |
|---|---|
| Mã yêu cầu | FR-UI-01 |
| Tên yêu cầu | Hiển thị Node và Edge |
| Tác nhân / Thành phần khởi tạo | Người thiết kế Workflow |
| Mô tả | Giao diện phải hiển thị trực quan các Node và Edge của Workflow. |
| Đầu vào | Workflow Definition và thông tin bố cục hiển thị. |
| Xử lý | Hiển thị Node, Edge và quan hệ kết nối tương ứng. |
| Đầu ra | Sơ đồ Workflow có thể quan sát và thao tác. |
| Mức ưu tiên | Bắt buộc — Phase 1 |
| Tiêu chí chấp nhận liên quan | [AC-UI-01 — Tạo và chạy trên giao diện](#ac-ui-01), [AC-UI-02 — Chỉnh sửa Workflow do LLM sinh](#ac-ui-02) |

<a id="section-3-5-2"></a>
<a id="fr-ui-02"></a>

### 3.5.2. Thêm, di chuyển và xóa Node (FR-UI-02)

| Thuộc tính | Nội dung |
|---|---|
| Mã yêu cầu | FR-UI-02 |
| Tên yêu cầu | Thêm, di chuyển và xóa Node |
| Tác nhân / Thành phần khởi tạo | Người thiết kế Workflow |
| Mô tả | Giao diện phải cho phép thêm Node từ danh mục, di chuyển và xóa Node. |
| Đầu vào | Loại Node cần thêm, vị trí hiển thị và yêu cầu di chuyển hoặc xóa. |
| Xử lý | Cập nhật Workflow Definition và bố cục hiển thị theo thao tác. |
| Đầu ra | Sơ đồ và Draft được cập nhật. |
| Mức ưu tiên | Bắt buộc — Phase 1 |
| Tiêu chí chấp nhận liên quan | [AC-UI-04 — Thao tác Node trên sơ đồ](#ac-ui-04) |

<a id="section-3-5-3"></a>
<a id="fr-ui-03"></a>

### 3.5.3. Tạo và xóa kết nối trên giao diện (FR-UI-03)

| Thuộc tính | Nội dung |
|---|---|
| Mã yêu cầu | FR-UI-03 |
| Tên yêu cầu | Tạo và xóa kết nối trên giao diện |
| Tác nhân / Thành phần khởi tạo | Người thiết kế Workflow |
| Mô tả | Giao diện phải cho phép tạo và xóa kết nối giữa các Node. |
| Đầu vào | Node nguồn, Node đích và thao tác kết nối hoặc ngắt kết nối. |
| Xử lý | Cập nhật Edge trong Workflow Definition và hiển thị thay đổi trên sơ đồ. |
| Đầu ra | Sơ đồ có kết nối mới hoặc đã xóa. |
| Mức ưu tiên | Bắt buộc — Phase 1 |
| Tiêu chí chấp nhận liên quan | [AC-UI-05 — Thao tác Edge trên sơ đồ](#ac-ui-05) |

<a id="section-3-5-4"></a>
<a id="fr-ui-04"></a>

### 3.5.4. Xem và chỉnh sửa cấu hình Node (FR-UI-04)

| Thuộc tính | Nội dung |
|---|---|
| Mã yêu cầu | FR-UI-04 |
| Tên yêu cầu | Xem và chỉnh sửa cấu hình Node |
| Tác nhân / Thành phần khởi tạo | Người thiết kế Workflow |
| Mô tả | Giao diện phải cho phép xem và sửa cấu hình, đầu vào binding của Node; cấu hình biến đích cho Transform và hành vi/nhánh lỗi tại Node có hỗ trợ. Với Action Node, giao diện phải cho phép nhập, xem và chỉnh sửa mã nguồn ngay trong trình soạn thảo. |
| Đầu vào | Node được chọn và cấu hình mới. |
| Xử lý | Hiển thị cấu hình hiện tại; cho phép chỉnh sửa cấu hình và mã nguồn Action Node, sau đó cập nhật Draft. |
| Đầu ra | Cấu hình Node được cập nhật. |
| Mức ưu tiên | Bắt buộc — Phase 1 |
| Tiêu chí chấp nhận liên quan | [AC-UI-06 — Chỉnh cấu hình Node](#ac-ui-06), [AC-UI-09 — Chỉnh sửa mã nguồn Action Node](#ac-ui-09) |

<a id="section-3-5-5"></a>
<a id="fr-ui-05"></a>

### 3.5.5. Lưu, kiểm tra và chạy Workflow trên giao diện (FR-UI-05)

| Thuộc tính | Nội dung |
|---|---|
| Mã yêu cầu | FR-UI-05 |
| Tên yêu cầu | Lưu, kiểm tra và chạy Workflow trên giao diện |
| Tác nhân / Thành phần khởi tạo | Người thiết kế Workflow, Người vận hành Workflow |
| Mô tả | Giao diện phải hỗ trợ lưu Draft/Version, quản lý Version, yêu cầu kiểm tra tính hợp lệ và chạy Version với dữ liệu đầu vào. |
| Đầu vào | Draft hoặc Version, yêu cầu kiểm tra hoặc chạy và dữ liệu đầu vào. |
| Xử lý | Gửi yêu cầu tới các chức năng tương ứng và hiển thị kết quả. |
| Đầu ra | Draft/Version được lưu, kết quả kiểm tra hoặc thông tin Run. |
| Mức ưu tiên | Bắt buộc — Phase 1 |
| Tiêu chí chấp nhận liên quan | [AC-UI-01 — Tạo và chạy trên giao diện](#ac-ui-01), [AC-UI-07 — Hiển thị kết quả yêu cầu chạy](#ac-ui-07), [AC-WM-01 — Lưu và mở lại Draft](#ac-wm-01), [AC-VER-01 — Lưu các ảnh chụp Version](#ac-ver-01), [AC-VAL-07 — Chặn Run không hợp lệ](#ac-val-07) |

<a id="section-3-5-6"></a>
<a id="fr-ui-06"></a>

### 3.5.6. Chỉnh sửa Workflow do LLM sinh (FR-UI-06)

| Thuộc tính | Nội dung |
|---|---|
| Mã yêu cầu | FR-UI-06 |
| Tên yêu cầu | Chỉnh sửa Workflow do LLM sinh |
| Tác nhân / Thành phần khởi tạo | Người thiết kế Workflow |
| Mô tả | Giao diện phải hiển thị và cho phép chỉnh sửa Workflow cùng mã nguồn Action Node do LLM sinh trên cùng trình soạn thảo được dùng cho Workflow thủ công. |
| Đầu vào | Workflow Definition do LLM sinh. |
| Xử lý | Hiển thị Node, Edge, cấu hình và mã nguồn Action Node; cho phép người dùng xem xét, chỉnh sửa mã nguồn, kiểm tra và lưu như Workflow thông thường trước khi chủ động yêu cầu chạy. |
| Đầu ra | Workflow do LLM sinh có thể được xem xét, chỉnh sửa và lưu. |
| Mức ưu tiên | Bắt buộc — Phase 1 |
| Tiêu chí chấp nhận liên quan | [AC-UI-02 — Chỉnh sửa Workflow do LLM sinh](#ac-ui-02), [AC-WM-04 — Mở Workflow do LLM sinh](#ac-wm-04), [AC-AI-05 — Chờ người dùng yêu cầu chạy](#ac-ai-05) |

<a id="section-3-5-7"></a>
<a id="fr-ui-07"></a>

### 3.5.7. Hiển thị lỗi và thông tin thực thi (FR-UI-07)

| Thuộc tính | Nội dung |
|---|---|
| Mã yêu cầu | FR-UI-07 |
| Tên yêu cầu | Hiển thị lỗi và thông tin thực thi |
| Tác nhân / Thành phần khởi tạo | Người thiết kế Workflow, Người vận hành Workflow |
| Mô tả | Giao diện phải hiển thị lỗi kiểm tra và thông tin thực thi gắn với Workflow hoặc Node liên quan. |
| Đầu vào | Kết quả kiểm tra, trạng thái Run và thông tin Node Execution. |
| Xử lý | Liên kết lỗi và thông tin thực thi với đối tượng tương ứng trên giao diện. |
| Đầu ra | Người dùng xác định được đối tượng và nguyên nhân lỗi khi có thông tin. |
| Mức ưu tiên | Bắt buộc — Phase 1 |
| Tiêu chí chấp nhận liên quan | [AC-UI-03 — Hiển thị lỗi kiểm tra](#ac-ui-03), [AC-UI-08 — Định vị lỗi trên giao diện](#ac-ui-08), [AC-MON-03 — Hiển thị lỗi Node](#ac-mon-03), [AC-MON-08 — Bảo vệ dữ liệu hiển thị](#ac-mon-08) |

**Tiêu chí chấp nhận — Trình soạn thảo trực quan**

- <a id="ac-ui-01"></a>**AC-UI-01 — Tạo và chạy trên giao diện:** Tạo, cấu hình và nối Trigger → Action → Output; lưu Version, kiểm tra tính hợp lệ và chạy được từ giao diện.
- <a id="ac-ui-02"></a>**AC-UI-02 — Chỉnh sửa Workflow do LLM sinh:** Workflow do LLM sinh phải hiển thị Node/Edge, cấu hình và mã nguồn Action Node; người dùng có thể xem, chỉnh sửa mã nguồn, lưu và kiểm tra Workflow trước khi yêu cầu chạy.
- <a id="ac-ui-03"></a>**AC-UI-03 — Hiển thị lỗi kiểm tra:** Khi kiểm tra Node thiếu cấu hình, giao diện phải chỉ rõ Node và lỗi; không được thực thi tác vụ nghiệp vụ.
- <a id="ac-ui-04"></a>**AC-UI-04 — Thao tác Node trên sơ đồ:** Người dùng có thể thêm, di chuyển và xóa Node trên sơ đồ. Vị trí hiển thị và thay đổi cấu trúc phải được phản ánh trong Draft; sau khi lưu và mở lại, nội dung phải được giữ nguyên. Nếu xóa Node còn tham chiếu, giao diện phải thể hiện lỗi hoặc đối tượng bị ảnh hưởng.
- <a id="ac-ui-05"></a>**AC-UI-05 — Thao tác Edge trên sơ đồ:** Người dùng có thể tạo và xóa Edge trên sơ đồ. Kết nối phải xuất hiện hoặc biến mất tương ứng; sau khi lưu và mở lại Draft, trạng thái kết nối phải được giữ nguyên.
- <a id="ac-ui-06"></a>**AC-UI-06 — Chỉnh cấu hình Node:** Khi chọn Node, giao diện phải hiển thị cấu hình hiện tại và cho phép chỉnh sửa các trường cấu hình, Data Binding, biến đích của Transform, nhánh lỗi tại Node có hỗ trợ và mã nguồn của Action Node. Sau khi lưu và mở lại, cấu hình/mã nguồn mới phải được giữ nguyên; nội dung không hợp lệ phải được chỉ rõ.
- <a id="ac-ui-07"></a>**AC-UI-07 — Hiển thị kết quả yêu cầu chạy:** Sau khi yêu cầu chạy từ giao diện, người dùng phải xem được kết quả tiếp nhận hoặc từ chối yêu cầu, trạng thái Run và Business Result nếu có. Nếu Version hoặc Workflow Input không hợp lệ, giao diện phải hiển thị lỗi và không được báo rằng Workflow đã thực thi thành công.
- <a id="ac-ui-08"></a>**AC-UI-08 — Định vị lỗi trên giao diện:** Khi có lỗi kiểm tra hoặc lỗi thực thi, giao diện phải xác định được Node hoặc Edge liên quan nếu thông tin đó có trong kết quả. Với Node chạy nhiều lượt trong Loop, người dùng phải phân biệt được lượt phát sinh lỗi.
- <a id="ac-ui-09"></a>**AC-UI-09 — Chỉnh sửa mã nguồn Action Node:** Người dùng có thể nhập, xem và chỉnh sửa mã nguồn ngay trong Action Node; thay đổi được lưu trong Draft và giữ nguyên khi mở lại. Thao tác này không tạo loại Node mới và không tự khởi chạy mã nguồn.

<a id="section-3-6"></a>

## 3.6. Kiểm tra tính hợp lệ của Workflow (VAL)

<a id="section-3-6-1"></a>
<a id="fr-val-01"></a>

### 3.6.1. Kiểm tra theo yêu cầu và trước khi chạy (FR-VAL-01)

| Thuộc tính | Nội dung |
|---|---|
| Mã yêu cầu | FR-VAL-01 |
| Tên yêu cầu | Kiểm tra theo yêu cầu và trước khi chạy |
| Tác nhân / Thành phần khởi tạo | Người thiết kế Workflow, Người vận hành Workflow |
| Mô tả | Hệ thống phải cho phép kiểm tra Draft/Version theo yêu cầu và tự kiểm tra lại Version được chọn trước mỗi Run. |
| Đầu vào | Draft hoặc Version cần kiểm tra; Version và Workflow Input được chọn để chạy. |
| Xử lý | Thực hiện kiểm tra theo quy tắc hiện hành. Trước mỗi Run, kiểm tra lại Version và dữ liệu đầu vào tương ứng. |
| Đầu ra | Kết quả kiểm tra và danh sách lỗi nếu có. |
| Mức ưu tiên | Bắt buộc — Phase 1 |
| Mã quy tắc liên quan | [BR-03](#br-03). |
| Tiêu chí chấp nhận liên quan | [AC-VAL-01 — Chấp nhận Workflow hợp lệ](#ac-val-01), [AC-VAL-07 — Chặn Run không hợp lệ](#ac-val-07) |

<a id="section-3-6-2"></a>
<a id="fr-val-02"></a>

### 3.6.2. Kiểm tra định danh, loại Node, Edge và điểm bắt đầu/kết thúc (FR-VAL-02)

| Thuộc tính | Nội dung |
|---|---|
| Mã yêu cầu | FR-VAL-02 |
| Tên yêu cầu | Kiểm tra cấu trúc Workflow |
| Tác nhân / Thành phần khởi tạo | Bộ kiểm tra |
| Mô tả | Hệ thống phải kiểm tra mã định danh, loại Node, Edge, số lượng Trigger và sự tồn tại của Output hợp lệ. |
| Đầu vào | Workflow Definition. |
| Xử lý | Kiểm tra cấu trúc Node/Edge, bảo đảm có đúng một Trigger và có Output hợp lệ theo [FR-NODE-06](#fr-node-06)/[FR-NODE-07](#fr-node-07). |
| Đầu ra | Kết quả kiểm tra cấu trúc và lỗi liên quan nếu có. |
| Mức ưu tiên | Bắt buộc — Phase 1 |
| Mã quy tắc liên quan | [BR-02](#br-02). |
| Tiêu chí chấp nhận liên quan | [AC-VAL-02 — Kiểm tra điểm đầu và kết thúc](#ac-val-02), [AC-VAL-03 — Từ chối Node và Edge sai](#ac-val-03), [AC-VAL-09 — Kiểm tra định danh và kết nối](#ac-val-09) |

<a id="section-3-6-3"></a>
<a id="fr-val-03"></a>

### 3.6.3. Kiểm tra cấu hình và kiểu dữ liệu (FR-VAL-03)

| Thuộc tính | Nội dung |
|---|---|
| Mã yêu cầu | FR-VAL-03 |
| Tên yêu cầu | Kiểm tra cấu hình và kiểu dữ liệu |
| Tác nhân / Thành phần khởi tạo | Bộ kiểm tra |
| Mô tả | Hệ thống phải kiểm tra cấu hình bắt buộc, kiểu dữ liệu, tính tương thích giữa đầu vào/đầu ra, cấu hình gán biến và cú pháp mã nguồn Action Node trước khi thực thi. |
| Đầu vào | Workflow Definition, cấu hình Node, khai báo kiểu dữ liệu và mã nguồn Action Node. |
| Xử lý | Kiểm tra các trường bắt buộc, kiểu, khả năng tương thích và cú pháp mã nguồn Action Node theo [FR-CODE-04](#fr-code-04). |
| Đầu ra | Kết quả kiểm tra hoặc lỗi cấu hình/kiểu dữ liệu. |
| Mức ưu tiên | Bắt buộc — Phase 1 |
| Tiêu chí chấp nhận liên quan | [AC-VAL-01 — Chấp nhận Workflow hợp lệ](#ac-val-01), [AC-VAL-04 — Kiểm tra cấu hình tĩnh](#ac-val-04), [AC-VAL-10 — Kiểm tra kiểu và cấu hình](#ac-val-10) |

<a id="section-3-6-4"></a>
<a id="fr-val-04"></a>

### 3.6.4. Kiểm tra nhánh, Loop và đường đi (FR-VAL-04)

| Thuộc tính | Nội dung |
|---|---|
| Mã yêu cầu | FR-VAL-04 |
| Tên yêu cầu | Kiểm tra nhánh, Loop và đường đi |
| Tác nhân / Thành phần khởi tạo | Bộ kiểm tra |
| Mô tả | Hệ thống phải kiểm tra các nhánh, kể cả nhánh lỗi, Loop và đường đi trong Workflow. |
| Đầu vào | Workflow Definition và toàn bộ Edge. |
| Xử lý | Bảo đảm Node cần thực thi có thể tiếp cận từ Trigger; không có chu trình ngoài cấu trúc Loop được hỗ trợ; mọi đường đi có khả năng kết thúc hợp lệ. Nhánh lỗi phải trỏ tới Node và kết nối hợp lệ. Không yêu cầu Error Handling Node. |
| Đầu ra | Kết quả kiểm tra luồng điều khiển và lỗi liên quan nếu có. |
| Mức ưu tiên | Bắt buộc — Phase 1 |
| Tiêu chí chấp nhận liên quan | [AC-VAL-02 — Kiểm tra điểm đầu và kết thúc](#ac-val-02), [AC-VAL-05 — Từ chối chu trình ngoài Loop](#ac-val-05), [AC-VAL-11 — Kiểm tra đường đi và nhánh lỗi](#ac-val-11) |

<a id="section-3-6-5"></a>
<a id="fr-val-05"></a>

### 3.6.5. Kiểm tra biến và Data Binding (FR-VAL-05)

| Thuộc tính | Nội dung |
|---|---|
| Mã yêu cầu | FR-VAL-05 |
| Tên yêu cầu | Kiểm tra biến và Data Binding |
| Tác nhân / Thành phần khởi tạo | Bộ kiểm tra |
| Mô tả | Hệ thống phải kiểm tra tham chiếu biến và Data Binding, bao gồm các nguồn dữ liệu được Action Node sử dụng. |
| Đầu vào | Workflow Definition, khai báo biến và nguồn binding. |
| Xử lý | Từ chối tham chiếu không tồn tại hoặc chắc chắn không khả dụng tại thời điểm sử dụng. Từ chối gán vào biến chưa khai báo hoặc giá trị không tương thích nếu xác định được tĩnh. |
| Đầu ra | Kết quả kiểm tra và lỗi tham chiếu hoặc kiểu dữ liệu nếu có. |
| Mức ưu tiên | Bắt buộc — Phase 1 |
| Tiêu chí chấp nhận liên quan | [AC-VAL-04 — Kiểm tra cấu hình tĩnh](#ac-val-04), [AC-VAL-06 — Kiểm tra biến khả dụng](#ac-val-06), [AC-VAL-08 — Kiểm tra thứ tự tham chiếu](#ac-val-08), [AC-VAL-12 — Kiểm tra tham chiếu tồn tại](#ac-val-12), [AC-CODE-03 — Cung cấp dữ liệu qua Data Binding](#ac-code-03) |

<a id="section-3-6-6"></a>
<a id="fr-val-06"></a>

### 3.6.6. Trả kết quả kiểm tra (FR-VAL-06)

| Thuộc tính | Nội dung |
|---|---|
| Mã yêu cầu | FR-VAL-06 |
| Tên yêu cầu | Trả kết quả kiểm tra |
| Tác nhân / Thành phần khởi tạo | Bộ kiểm tra |
| Mô tả | Hệ thống phải trả trạng thái kiểm tra, nguyên nhân lỗi và Node/Edge liên quan nếu xác định được. |
| Đầu vào | Kết quả của quá trình kiểm tra. |
| Xử lý | Tổng hợp trạng thái và thông tin lỗi có thể xác định. |
| Đầu ra | Kết quả kiểm tra có cấu trúc. |
| Mức ưu tiên | Bắt buộc — Phase 1 |
| Tiêu chí chấp nhận liên quan | [AC-VAL-03 — Từ chối Node và Edge sai](#ac-val-03), [AC-VAL-13 — Trả chẩn đoán kiểm tra](#ac-val-13) |

<a id="section-3-6-7"></a>
<a id="fr-val-07"></a>

### 3.6.7. Chặn tác vụ khi Workflow hoặc Input không hợp lệ (FR-VAL-07)

| Thuộc tính | Nội dung |
|---|---|
| Mã yêu cầu | FR-VAL-07 |
| Tên yêu cầu | Chặn tác vụ khi dữ liệu không hợp lệ |
| Tác nhân / Thành phần khởi tạo | Người vận hành Workflow, Execution Engine |
| Mô tả | Hệ thống phải chặn tác vụ nghiệp vụ nếu Version, Workflow Input, Data Binding hoặc cú pháp mã nguồn Action Node không hợp lệ. |
| Đầu vào | Version được chọn và Workflow Input. |
| Xử lý | Kiểm tra tính hợp lệ của Version, Workflow Input, binding và mã nguồn Action Node trước khi thực thi mã nguồn hoặc thực hiện tác vụ nghiệp vụ. |
| Đầu ra | Run bị từ chối kèm lỗi; không mã nguồn Action Node hoặc tác vụ nghiệp vụ nào được thực thi. |
| Mức ưu tiên | Bắt buộc — Phase 1 |
| Mã quy tắc liên quan | [BR-03](#br-03). |
| Tiêu chí chấp nhận liên quan | [AC-VAL-07 — Chặn Run không hợp lệ](#ac-val-07), [AC-VAL-08 — Kiểm tra thứ tự tham chiếu](#ac-val-08) |

<a id="section-3-6-8"></a>
<a id="fr-val-08"></a>

### 3.6.8. Áp dụng cùng quy tắc kiểm tra (FR-VAL-08)

| Thuộc tính | Nội dung |
|---|---|
| Mã yêu cầu | FR-VAL-08 |
| Tên yêu cầu | Áp dụng cùng quy tắc kiểm tra |
| Tác nhân / Thành phần khởi tạo | Bộ kiểm tra |
| Mô tả | Hệ thống phải áp dụng cùng quy tắc kiểm tra cho Workflow tạo thủ công và Workflow do LLM sinh. |
| Đầu vào | Workflow Definition từ một trong hai nguồn tạo. |
| Xử lý | Kiểm tra cả hai loại Workflow theo cùng quy tắc và hợp đồng. |
| Đầu ra | Kết quả kiểm tra nhất quán, không phụ thuộc nguồn tạo Workflow. |
| Mức ưu tiên | Bắt buộc — Phase 1 |
| Mã quy tắc liên quan | [BR-01](#br-01). |
| Tiêu chí chấp nhận liên quan | [AC-VAL-01 — Chấp nhận Workflow hợp lệ](#ac-val-01), [AC-VAL-02 — Kiểm tra điểm đầu và kết thúc](#ac-val-02), [AC-VAL-03 — Từ chối Node và Edge sai](#ac-val-03), [AC-VAL-04 — Kiểm tra cấu hình tĩnh](#ac-val-04), [AC-VAL-05 — Từ chối chu trình ngoài Loop](#ac-val-05), [AC-VAL-06 — Kiểm tra biến khả dụng](#ac-val-06), [AC-VAL-07 — Chặn Run không hợp lệ](#ac-val-07), [AC-VAL-08 — Kiểm tra thứ tự tham chiếu](#ac-val-08), [AC-VAL-14 — Kiểm tra thống nhất hai nguồn](#ac-val-14) |

**Tiêu chí chấp nhận — Kiểm tra tính hợp lệ**

- <a id="ac-val-01"></a>**AC-VAL-01 — Chấp nhận Workflow hợp lệ:** Workflow có cấu trúc, cấu hình và tham chiếu hợp lệ phải vượt qua kiểm tra.
- <a id="ac-val-02"></a>**AC-VAL-02 — Kiểm tra điểm đầu và kết thúc:** Thiếu hoặc có nhiều Trigger, thiếu đường kết thúc hợp lệ hoặc có Node không thể tiếp cận phải bị từ chối.
- <a id="ac-val-03"></a>**AC-VAL-03 — Từ chối Node và Edge sai:** Loại Node không được hỗ trợ hoặc Edge trỏ tới Node không tồn tại phải bị từ chối và xác định đối tượng lỗi.
- <a id="ac-val-04"></a>**AC-VAL-04 — Kiểm tra cấu hình tĩnh:** Thiếu cấu hình, sai kiểu hoặc mã nguồn Action Node có cú pháp không hợp lệ phải bị từ chối nếu có thể xác định trước khi chạy.
- <a id="ac-val-05"></a>**AC-VAL-05 — Từ chối chu trình ngoài Loop:** Chu trình nằm ngoài cấu trúc Loop được hỗ trợ phải bị từ chối.
- <a id="ac-val-06"></a>**AC-VAL-06 — Kiểm tra biến khả dụng:** Biến chưa khai báo hoặc chắc chắn chưa có giá trị tại thời điểm sử dụng phải bị từ chối.
- <a id="ac-val-07"></a>**AC-VAL-07 — Chặn Run không hợp lệ:** Yêu cầu chạy Version hoặc Input không hợp lệ, hoặc có mã nguồn Action Node sai cú pháp, phải bị chặn; không Action Node nào được thực thi.
- <a id="ac-val-08"></a>**AC-VAL-08 — Kiểm tra thứ tự tham chiếu:** Binding bắt buộc tới output của Node chắc chắn chỉ chạy sau Node sử dụng phải bị từ chối. Nếu chỉ xác định được tại thời điểm chạy, hệ thống phải kiểm tra trước khi thực hiện tác vụ.
- <a id="ac-val-09"></a>**AC-VAL-09 — Kiểm tra định danh và kết nối:** Workflow có mã định danh Node trùng nhau, Edge trùng định danh hoặc Edge nối tới Node thuộc Workflow khác phải bị từ chối. Kết quả phải chỉ rõ định danh hoặc hai đầu kết nối gây lỗi.
- <a id="ac-val-10"></a>**AC-VAL-10 — Kiểm tra kiểu và cấu hình:** Cấu hình thiếu trường bắt buộc, kiểu đầu vào không tương thích với hợp đồng của Node, hoặc phép gán có kiểu không tương thích với biến đích phải bị từ chối khi có thể xác định tĩnh. Cú pháp mã nguồn Action Node phải được kiểm tra trước khi thực thi. Kết quả phải xác định Node, trường hoặc biến liên quan.
- <a id="ac-val-11"></a>**AC-VAL-11 — Kiểm tra đường đi và nhánh lỗi:** Workflow có nhánh điều khiển hoặc nhánh lỗi không hợp lệ, đường đi có thể được kích hoạt nhưng không có điểm kết thúc hợp lệ, hoặc chu trình ngoài cấu trúc Loop được hỗ trợ phải bị từ chối. Workflow có các nhánh hợp lệ hội tụ về cùng một Node phải được chấp nhận.
- <a id="ac-val-12"></a>**AC-VAL-12 — Kiểm tra tham chiếu tồn tại:** Tham chiếu tới biến hoặc Node output không tồn tại phải bị từ chối. Nguồn dữ liệu chắc chắn chưa khả dụng tại thời điểm sử dụng phải bị từ chối nếu xác định được tĩnh; trường hợp chỉ xác định được khi chạy phải được kiểm tra trước tác vụ nghiệp vụ. Quy tắc Missing/Null và cú pháp tham chiếu tuân theo [OI-08](#oi-08).
- <a id="ac-val-13"></a>**AC-VAL-13 — Trả chẩn đoán kiểm tra:** Kết quả kiểm tra phải thể hiện trạng thái hợp lệ/không hợp lệ và danh sách lỗi. Mỗi lỗi phải có nguyên nhân và mã Node/Edge liên quan nếu xác định được; Workflow không hợp lệ không được trả kết quả như thể đã vượt qua kiểm tra.
- <a id="ac-val-14"></a>**AC-VAL-14 — Kiểm tra thống nhất hai nguồn:** Cùng một Workflow Definition hợp lệ hoặc không hợp lệ, khi được tạo thủ công và khi được chuyển đổi từ kết quả LLM, phải nhận cùng kết quả kiểm tra và cùng loại lỗi. Nguồn tạo không được làm thay đổi quy tắc Validator.

Kiểm tra tính hợp lệ không chứng minh Workflow đúng với SOP hoặc mã nguồn Action Node chắc chắn trả về kết quả nghiệp vụ mong muốn. Kiểm tra tại thời điểm chạy xử lý những điều kiện chỉ có thể xác định khi Run diễn ra. Phương pháp đánh giá tính đúng nghiệp vụ thuộc [OI-11](#oi-11) và các tài liệu kiểm thử/đánh giá riêng.

<a id="section-3-7"></a>

## 3.7. Execution Engine (EXEC)

<a id="section-3-7-1"></a>
<a id="fr-exec-01"></a>

### 3.7.1. Nhận yêu cầu thực thi (FR-EXEC-01)

| Thuộc tính | Nội dung |
|---|---|
| Mã yêu cầu | FR-EXEC-01 |
| Tên yêu cầu | Nhận yêu cầu thực thi |
| Tác nhân / Thành phần khởi tạo | Người vận hành Workflow |
| Mô tả | Execution Engine phải nhận yêu cầu chạy gồm mã Workflow, mã Version và dữ liệu đầu vào. |
| Đầu vào | Workflow ID, Version ID và Workflow Input. |
| Xử lý | Xác định Workflow và Version được yêu cầu; chuyển sang bước kiểm tra trước khi thực thi. |
| Đầu ra | Yêu cầu thực thi được tiếp nhận hoặc bị từ chối. |
| Mức ưu tiên | Bắt buộc — Phase 1 |
| Tiêu chí chấp nhận liên quan | [AC-EXEC-01 — Chạy Trigger Action Output](#ac-exec-01), [AC-EXEC-07 — Thực thi đúng Version](#ac-exec-07), [AC-EXEC-11 — Từ chối định danh Run sai](#ac-exec-11) |

<a id="section-3-7-2"></a>
<a id="fr-exec-02"></a>

### 3.7.2. Thực thi đúng Version và Control Flow (FR-EXEC-02)

| Thuộc tính | Nội dung |
|---|---|
| Mã yêu cầu | FR-EXEC-02 |
| Tên yêu cầu | Thực thi đúng Version và Control Flow |
| Tác nhân / Thành phần khởi tạo | Execution Engine |
| Mô tả | Execution Engine phải thực thi đúng Version hợp lệ theo Control Flow và điều kiện của từng Node. |
| Đầu vào | Version đã chọn, Workflow Input và kết quả các Node trong Run. |
| Xử lý | Thực thi Node theo luồng điều khiển, điều kiện và cấu hình của Version đã chọn. |
| Đầu ra | Kết quả thực thi tương ứng với Version và nhánh được chọn. |
| Mức ưu tiên | Bắt buộc — Phase 1 |
| Tiêu chí chấp nhận liên quan | [AC-EXEC-02 — Thực thi nhánh được chọn](#ac-exec-02), [AC-EXEC-07 — Thực thi đúng Version](#ac-exec-07), [AC-EXEC-13 — Thực thi tuần tự](#ac-exec-13) |

<a id="section-3-7-3"></a>
<a id="fr-exec-03"></a>

### 3.7.3. Phân giải dữ liệu và ghi biến (FR-EXEC-03)

| Thuộc tính | Nội dung |
|---|---|
| Mã yêu cầu | FR-EXEC-03 |
| Tên yêu cầu | Phân giải dữ liệu và ghi biến |
| Tác nhân / Thành phần khởi tạo | Execution Engine |
| Mô tả | Execution Engine phải phân giải đầu vào theo [FR-NODE-05](#fr-node-05) và [FR-EDGE-04](#fr-edge-04), kiểm tra dữ liệu bắt buộc trước tác vụ và lưu output riêng cho từng lượt Node. |
| Đầu vào | Binding, Workflow Input, biến và output khả dụng của Node. |
| Xử lý | Cung cấp dữ liệu cho Node sau; thực hiện ghi biến theo cấu hình Transform sau khi giá trị ghi đã được kiểm tra hợp lệ. Không sửa output đã ghi nhận của lượt trước. |
| Đầu ra | Đầu vào Node được phân giải và dữ liệu của từng lượt Node được lưu riêng. |
| Mức ưu tiên | Bắt buộc — Phase 1 |
| Tiêu chí chấp nhận liên quan | [AC-EXEC-01 — Chạy Trigger Action Output](#ac-exec-01), [AC-EXEC-03 — Thực thi Loop](#ac-exec-03), [AC-EXEC-12 — Lưu và đọc output từng lượt](#ac-exec-12), [AC-NODE-13 — Tích lũy biến trong Loop](#ac-node-13), [AC-NODE-14 — Gán biến bằng Transform](#ac-node-14) |

<a id="section-3-7-4"></a>
<a id="fr-exec-04"></a>

### 3.7.4. Cô lập Execution Context theo Run (FR-EXEC-04)

| Thuộc tính | Nội dung |
|---|---|
| Mã yêu cầu | FR-EXEC-04 |
| Tên yêu cầu | Cô lập dữ liệu theo Run |
| Tác nhân / Thành phần khởi tạo | Execution Engine |
| Mô tả | Execution Engine phải cô lập variables, node outputs và trạng thái theo từng Run. |
| Đầu vào | Workflow Definition, giá trị khởi tạo của biến và Workflow Input. |
| Xử lý | Khi bắt đầu Run, khởi tạo biến từ giá trị đã khai báo nếu có. Nếu không có giá trị khởi tạo, biến chưa có giá trị cho đến lần gán hợp lệ. Node chạy sau đọc giá trị hiện tại, kể cả sau một lượt Loop. Không lấy giá trị từ Run trước và không tự chuyển dữ liệu thiếu thành Null. |
| Đầu ra | Mỗi Run có Execution Context độc lập. |
| Mức ưu tiên | Bắt buộc — Phase 1 |
| Mã quy tắc liên quan | [BR-05](#br-05). |
| Tiêu chí chấp nhận liên quan | [AC-EXEC-04 — Cô lập dữ liệu giữa các Run](#ac-exec-04), [AC-NODE-13 — Tích lũy biến trong Loop](#ac-node-13) |

<a id="section-3-7-5"></a>
<a id="fr-exec-05"></a>

### 3.7.5. Thực thi các loại Node được hỗ trợ (FR-EXEC-05)

| Thuộc tính | Nội dung |
|---|---|
| Mã yêu cầu | FR-EXEC-05 |
| Tên yêu cầu | Thực thi các loại Node được hỗ trợ |
| Tác nhân / Thành phần khởi tạo | Execution Engine |
| Mô tả | Execution Engine phải thực thi đủ 6 loại Node đang hiệu lực theo [FR-NODE-06](#fr-node-06)/[FR-NODE-07](#fr-node-07)/[FR-NODE-08](#fr-node-08)/[FR-NODE-10](#fr-node-10)/[FR-NODE-11](#fr-node-11)/[FR-NODE-12](#fr-node-12), trong đó Action Node thực thi mã nguồn theo [FR-CODE-01](#fr-code-01)–[FR-CODE-06](#fr-code-06). |
| Đầu vào | Node và cấu hình của Node trong Version hợp lệ. |
| Xử lý | Thực thi tuần tự theo [BR-08](#br-08) và quy tắc riêng của từng loại Node. Không thực thi song song hoặc phân tán. |
| Đầu ra | Kết quả thực thi của từng Node theo đúng thứ tự. |
| Mức ưu tiên | Bắt buộc — Phase 1 |
| Mã quy tắc liên quan | [BR-08](#br-08). |
| Tiêu chí chấp nhận liên quan | [AC-EXEC-01 — Chạy Trigger Action Output](#ac-exec-01), [AC-EXEC-03 — Thực thi Loop](#ac-exec-03), [AC-EXEC-13 — Thực thi tuần tự](#ac-exec-13) |

<a id="section-3-7-6"></a>
<a id="fr-exec-06"></a>

### 3.7.6. Ghi nhận và xử lý lỗi thực thi (FR-EXEC-06)

| Thuộc tính | Nội dung |
|---|---|
| Mã yêu cầu | FR-EXEC-06 |
| Tên yêu cầu | Ghi nhận và xử lý lỗi thực thi |
| Tác nhân / Thành phần khởi tạo | Execution Engine |
| Mô tả | Execution Engine phải phát hiện và ghi nhận lỗi tại thời điểm chạy liên quan đến dữ liệu, mã nguồn Action Node và Node. |
| Đầu vào | Lỗi phát sinh trong quá trình thực thi. |
| Xử lý | Ghi nhận Node, lượt thực thi, nguyên nhân nếu có và thông tin lỗi được phép cung cấp theo [NFR-04](#nfr-04). Xử lý lỗi là cơ chế chung của hệ thống, không phụ thuộc một loại Node chuyên dụng. |
| Đầu ra | Bản ghi lỗi gắn với Run và Node Execution tương ứng. |
| Mức ưu tiên | Bắt buộc — Phase 1 |
| Tiêu chí chấp nhận liên quan | [AC-EXEC-05 — Dừng khi lỗi không được xử lý](#ac-exec-05), [AC-EXEC-06 — Áp dụng giới hạn thực thi](#ac-exec-06), [AC-EXEC-10 — Chuyển sang nhánh lỗi](#ac-exec-10), [AC-EXEC-14 — Ghi lỗi theo lượt](#ac-exec-14), [AC-EXEC-15 — Xử lý lỗi trong nhánh lỗi](#ac-exec-15) |

<a id="section-3-7-7"></a>
<a id="fr-exec-07"></a>

### 3.7.7. Chuyển sang nhánh lỗi (FR-EXEC-07)

| Thuộc tính | Nội dung |
|---|---|
| Mã yêu cầu | FR-EXEC-07 |
| Tên yêu cầu | Chuyển sang nhánh lỗi |
| Tác nhân / Thành phần khởi tạo | Execution Engine |
| Mô tả | Khi Node gặp lỗi tại thời điểm chạy và lỗi có thể được xử lý theo Workflow Definition, Engine phải chuyển sang nhánh lỗi hợp lệ đã cấu hình cho Node đó. |
| Đầu vào | Lỗi của lượt Node và nhánh lỗi được cấu hình. |
| Xử lý | Cung cấp thông tin lỗi của lượt vừa thất bại cho nhánh lỗi. Không chạy nhánh thành công của lượt bị lỗi. Nếu không có nhánh lỗi hợp lệ hoặc lỗi không thể xử lý, dừng Run với trạng thái Failed. Nếu nhánh lỗi hoặc luồng tiếp nối hợp lệ của nhánh đó kết thúc tại Output mà không còn lỗi chưa xử lý, Run phải Completed. Lỗi ban đầu vẫn phải được lưu. Lỗi mới trong nhánh lỗi tuân theo cùng quy tắc. Giới hạn Run/Loop luôn được áp dụng. Business Result không thành công không tự kích hoạt nhánh lỗi. Không yêu cầu tự động thử lại hoặc hoàn tác tác động đã thực hiện. |
| Đầu ra | Run tiếp tục theo nhánh lỗi hợp lệ hoặc kết thúc Failed. |
| Mức ưu tiên | Bắt buộc — Phase 1 |
| Tiêu chí chấp nhận liên quan | [AC-EXEC-05 — Dừng khi lỗi không được xử lý](#ac-exec-05), [AC-EXEC-10 — Chuyển sang nhánh lỗi](#ac-exec-10), [AC-EXEC-15 — Xử lý lỗi trong nhánh lỗi](#ac-exec-15) |

<a id="section-3-7-8"></a>
<a id="fr-exec-08"></a>

### 3.7.8. Trả trạng thái thực thi riêng với kết quả nghiệp vụ (FR-EXEC-08)

| Thuộc tính | Nội dung |
|---|---|
| Mã yêu cầu | FR-EXEC-08 |
| Tên yêu cầu | Trả trạng thái thực thi riêng với kết quả nghiệp vụ |
| Tác nhân / Thành phần khởi tạo | Execution Engine |
| Mô tả | Hệ thống phải trả Execution Status riêng với Business Result nếu có. |
| Đầu vào | Trạng thái kết thúc Run, lỗi chưa xử lý và Business Result nếu có. |
| Xử lý | Hỗ trợ Running, Completed, Failed và Cancelled. Khi Workflow bị xóa mềm, hủy Run đã tiếp nhận còn Running, ngừng điều phối Node mới và không ghi nhận kết quả thành công trả về muộn. Ghi lý do hủy vào lịch sử. Completed khi Run kết thúc hợp lệ tại Output và không còn lỗi chưa xử lý, kể cả khi nhánh lỗi được xử lý thành công. Failed khi có lỗi mã nguồn Action Node không được xử lý hoặc vượt giới hạn Run/Action Node/Loop. Lỗi cú pháp phải bị chặn trước khi chạy; lỗi runtime, timeout hoặc vượt giới hạn tài nguyên được xử lý như lỗi thực thi theo [FR-EXEC-06](#fr-exec-06)/[FR-EXEC-07](#fr-exec-07). |
| Đầu ra | Execution Status và Business Result được trả riêng biệt. Run bị hủy trả Cancelled cùng lý do hủy. |
| Mức ưu tiên | Bắt buộc — Phase 1 |
| Mã quy tắc liên quan | [BR-07](#br-07), [BR-11](#br-11). |
| Tiêu chí chấp nhận liên quan | [AC-EXEC-08 — Phân biệt kết quả và lỗi](#ac-exec-08), [AC-EXEC-09 — Xử lý kết quả nghiệp vụ](#ac-exec-09), [AC-EXEC-16 — Chuyển trạng thái Run](#ac-exec-16), [AC-EXEC-18 — Hủy Run khi xóa Workflow](#ac-exec-18), [AC-MON-09 — Tách trạng thái và kết quả](#ac-mon-09) |

<a id="section-3-7-9"></a>
<a id="fr-exec-09"></a>

### 3.7.9. Áp dụng giới hạn thực thi (FR-EXEC-09)

| Thuộc tính | Nội dung |
|---|---|
| Mã yêu cầu | FR-EXEC-09 |
| Tên yêu cầu | Áp dụng giới hạn thực thi |
| Tác nhân / Thành phần khởi tạo | Execution Engine |
| Mô tả | Hệ thống phải áp dụng giới hạn hữu hạn cho thời gian Run, thời gian và tài nguyên thực thi mã nguồn Action Node, cùng số lượt Loop. |
| Đầu vào | Cấu hình giới hạn và trạng thái thực thi. |
| Xử lý | Khi vượt giới hạn Run, Action Node hoặc Loop, hệ thống phải dừng phần thực thi liên quan an toàn, ghi nguyên nhân và chuyển lỗi cho Engine xử lý theo [FR-EXEC-06](#fr-exec-06)/[FR-EXEC-07](#fr-exec-07). Không được ghi nhận output thành công cho mã nguồn đã bị dừng do vượt giới hạn. Giá trị giới hạn cụ thể thuộc [OI-09](#oi-09). |
| Đầu ra | Run tiếp tục trong giới hạn hoặc kết thúc Failed kèm nguyên nhân. |
| Mức ưu tiên | Bắt buộc — Phase 1 |
| Tiêu chí chấp nhận liên quan | [AC-EXEC-06 — Áp dụng giới hạn thực thi](#ac-exec-06) |

<a id="section-3-7-10"></a>
<a id="fr-exec-10"></a>

### 3.7.10. Thực thi Workflow từ mọi nguồn tạo (FR-EXEC-10)

| Thuộc tính | Nội dung |
|---|---|
| Mã yêu cầu | FR-EXEC-10 |
| Tên yêu cầu | Thực thi Workflow từ mọi nguồn tạo |
| Tác nhân / Thành phần khởi tạo | Execution Engine |
| Mô tả | Hệ thống phải thực thi Workflow tạo thủ công và Workflow do LLM sinh theo cùng quy tắc. |
| Đầu vào | Workflow Definition hợp lệ từ một trong hai nguồn tạo. |
| Xử lý | Sử dụng cùng cơ chế kiểm tra và thực thi; không phụ thuộc nguồn tạo Workflow. |
| Đầu ra | Kết quả thực thi tuân theo cùng quy tắc. |
| Mức ưu tiên | Bắt buộc — Phase 1 |
| Mã quy tắc liên quan | [BR-01](#br-01). |
| Tiêu chí chấp nhận liên quan | [AC-EXEC-01 — Chạy Trigger Action Output](#ac-exec-01), [AC-EXEC-10 — Chuyển sang nhánh lỗi](#ac-exec-10), [AC-EXEC-17 — Thực thi thống nhất hai nguồn](#ac-exec-17), [AC-AI-01 — Sinh Workflow từ SOP đại diện](#ac-ai-01) |

**Tiêu chí chấp nhận — Execution Engine**

- <a id="ac-exec-01"></a>**AC-EXEC-01 — Chạy Trigger Action Output:** Với Trigger → Action → Output và đầu vào hợp lệ, mã nguồn Action Node phải được thực thi đúng một lần và giá trị JSON-compatible trả về phải được dùng làm output theo hợp đồng.
- <a id="ac-exec-02"></a>**AC-EXEC-02 — Thực thi nhánh được chọn:** Đầu vào làm điều kiện đúng hoặc sai chỉ được kích hoạt nhánh tương ứng.
- <a id="ac-exec-03"></a>**AC-EXEC-03 — Thực thi Loop:** Loop phải thực thi đúng số lượt và dữ liệu của từng lượt, sau đó tiếp tục luồng kết thúc.
- <a id="ac-exec-04"></a>**AC-EXEC-04 — Cô lập dữ liệu giữa các Run:** Hai Run có đầu vào khác nhau không được dùng nhầm variables hoặc outputs của nhau.
- <a id="ac-exec-05"></a>**AC-EXEC-05 — Dừng khi lỗi không được xử lý:** Node gặp lỗi nhưng không có cách xử lý hợp lệ phải làm Run Failed; không được tiếp tục luồng thành công.
- <a id="ac-exec-06"></a>**AC-EXEC-06 — Áp dụng giới hạn thực thi:** Vượt giới hạn Run/Action Node/Loop phải dừng an toàn, ghi nguyên nhân và chuyển lỗi cho Engine xử lý theo [FR-EXEC-07](#fr-exec-07); không được ghi nhận mã nguồn đã dừng như thực thi thành công.
- <a id="ac-exec-07"></a>**AC-EXEC-07 — Thực thi đúng Version:** Chạy hai Version có logic khác nhau phải sử dụng đúng logic và mã Version của từng Run.
- <a id="ac-exec-08"></a>**AC-EXEC-08 — Phân biệt kết quả và lỗi:** Action Node trả về một giá trị nghiệp vụ thể hiện từ chối nhưng không có lỗi thực thi chưa xử lý vẫn có thể dẫn tới Completed cùng kết quả đó. Lỗi runtime của mã nguồn Action Node chưa được xử lý phải dẫn tới Failed.
- <a id="ac-exec-09"></a>**AC-EXEC-09 — Xử lý kết quả nghiệp vụ:** Action Node trả về output JSON hợp lệ nhưng không đáp ứng điều kiện nghiệp vụ phải cho phép Control xử lý; không tự kích hoạt cơ chế xử lý lỗi.
- <a id="ac-exec-10"></a>**AC-EXEC-10 — Chuyển sang nhánh lỗi:** Khi mã nguồn Action Node phát sinh lỗi runtime và có nhánh lỗi hợp lệ dẫn tới Output, luồng thành công của lượt bị lỗi không được chạy; nhánh lỗi nhận đúng thông tin lỗi; Run Completed nếu kết thúc hợp lệ và lỗi ban đầu vẫn được ghi nhận. Nếu không có nhánh lỗi hợp lệ, Run Failed.
- <a id="ac-exec-11"></a>**AC-EXEC-11 — Từ chối định danh Run sai:** Yêu cầu có Workflow ID hoặc Version ID không tồn tại, Version thuộc Workflow khác, hoặc thiếu thông tin định danh bắt buộc phải bị từ chối. Không được tạo một Run có thể thực thi hoặc bắt đầu thực thi Node khi yêu cầu chưa hợp lệ.
- <a id="ac-exec-12"></a>**AC-EXEC-12 — Lưu và đọc output từng lượt:** Khi một Node tạo output, output phải được lưu riêng cho đúng Node Execution và lượt chạy. Node sau phải đọc đúng output theo binding; việc đọc không được sửa output đã lưu. Nếu dữ liệu đầu vào bắt buộc thiếu hoặc sai kiểu, mã nguồn Action Node tương ứng không được thực thi.
- <a id="ac-exec-13"></a>**AC-EXEC-13 — Thực thi tuần tự:** Với Workflow có nhiều Node nối tiếp, Node sau chỉ được bắt đầu sau khi Node trước hoàn tất. Các Node trong một Run, kể cả các lượt Loop, không được thực thi chồng lấn hoặc song song.
- <a id="ac-exec-14"></a>**AC-EXEC-14 — Ghi lỗi theo lượt:** Khi phát sinh lỗi, bản ghi phải gắn được lỗi với Run, Node và lượt thực thi tương ứng; nếu lỗi xảy ra trong Loop phải xác định được lượt liên quan. Thông tin lỗi và dữ liệu ghi nhận không được làm lộ secrets hoặc API keys.
- <a id="ac-exec-15"></a>**AC-EXEC-15 — Xử lý lỗi trong nhánh lỗi:** Nếu một Node trong nhánh lỗi tiếp tục phát sinh lỗi, Engine phải áp dụng cùng quy tắc xử lý lỗi; nếu không có nhánh lỗi hợp lệ tiếp theo thì Run phải Failed. Lỗi ban đầu và lỗi phát sinh trong nhánh lỗi phải được lưu riêng. Kết quả nghiệp vụ không thành công nhưng được trả về hợp lệ không được coi là lỗi thực thi.
- <a id="ac-exec-16"></a>**AC-EXEC-16 — Chuyển trạng thái Run:** Trong khi một Node đang thực thi, truy vấn trạng thái Run phải trả Running. Khi Run kết thúc hợp lệ tại Output và không còn lỗi chưa xử lý, trạng thái phải chuyển thành Completed; khi có lỗi không xử lý được hoặc vượt giới hạn, trạng thái phải là Failed.
- <a id="ac-exec-17"></a>**AC-EXEC-17 — Thực thi thống nhất hai nguồn:** Hai Workflow Definition tương đương về cấu trúc và cấu hình, một được tạo thủ công và một do LLM sinh, khi chạy với cùng dữ liệu đầu vào và cùng điều kiện thực thi phải được kiểm tra và thực thi theo cùng quy tắc, cho kết quả tương ứng như nhau.
- <a id="ac-exec-18"></a>**AC-EXEC-18 — Hủy Run khi xóa Workflow:** Khi xóa mềm Workflow có Run đang Running, Run phải chuyển sang Cancelled, ghi lý do và không bắt đầu Node mới hoặc commit kết quả thành công trả về muộn. Lịch sử và Version vẫn tra cứu được. Không giả định tác động bên ngoài đã được hoàn tác.

<a id="section-3-8"></a>

## 3.8. Yêu cầu về mã nguồn Action Node (CODE)

<a id="section-3-8-1"></a>
<a id="fr-code-01"></a>

### 3.8.1. Lưu mã nguồn trong Action Node (FR-CODE-01)

| Thuộc tính | Nội dung |
|---|---|
| Mã yêu cầu | FR-CODE-01 |
| Tên yêu cầu | Lưu mã nguồn trong Action Node |
| Tác nhân / Thành phần khởi tạo | Người thiết kế Workflow, thành phần tích hợp LLM |
| Mô tả | Mỗi Action Node phải lưu mã nguồn thực thi như một phần cấu hình của Node và Workflow Definition. |
| Đầu vào | Mã nguồn và cấu hình của Action Node trong Draft hoặc Workflow Definition do LLM sinh. |
| Xử lý | Lưu, đọc và duy trì quan hệ giữa mã nguồn với đúng Action Node. Mã nguồn phải được lưu cùng Draft và được đưa vào ảnh chụp Version tương ứng; không yêu cầu một kho mã nguồn độc lập hoặc loại Node riêng để chứa mã nguồn. |
| Đầu ra | Mã nguồn được gắn với Action Node trong Workflow Definition và có thể được khôi phục theo Draft/Version. |
| Mức ưu tiên | Bắt buộc — Phase 1 |
| Mã quy tắc liên quan | [BR-10](#br-10). |
| Tiêu chí chấp nhận liên quan | [AC-CODE-01 — Lưu mã nguồn trong Draft](#ac-code-01), [AC-CODE-02 — Bảo toàn mã nguồn theo Version](#ac-code-02) |

<a id="section-3-8-2"></a>
<a id="fr-code-02"></a>

### 3.8.2. Cung cấp dữ liệu đầu vào qua Data Binding (FR-CODE-02)

| Thuộc tính | Nội dung |
|---|---|
| Mã yêu cầu | FR-CODE-02 |
| Tên yêu cầu | Cung cấp dữ liệu đầu vào qua Data Binding |
| Tác nhân / Thành phần khởi tạo | Bộ kiểm tra, Execution Engine |
| Mô tả | Action Node chỉ nhận dữ liệu đầu vào thông qua Data Binding theo hợp đồng chung của Workflow. |
| Đầu vào | Các binding đã cấu hình và giá trị nguồn khả dụng trong Execution Context của Run hiện tại. |
| Xử lý | Phân giải binding và cung cấp giá trị cho mã nguồn Action Node. Mã nguồn không được tự truy cập hoặc thay đổi trực tiếp Execution Context. Không yêu cầu người dùng khai báo riêng `inputSchema` hoặc `outputSchema` cho từng Action Node. |
| Đầu ra | Dữ liệu đầu vào đã được binding được cung cấp cho mã nguồn theo hợp đồng Action Node. |
| Mức ưu tiên | Bắt buộc — Phase 1 |
| Tiêu chí chấp nhận liên quan | [AC-CODE-03 — Cung cấp dữ liệu qua Data Binding](#ac-code-03) |

<a id="section-3-8-3"></a>
<a id="fr-code-03"></a>

### 3.8.3. Trả kết quả JSON từ Action Node (FR-CODE-03)

| Thuộc tính | Nội dung |
|---|---|
| Mã yêu cầu | FR-CODE-03 |
| Tên yêu cầu | Trả kết quả JSON từ Action Node |
| Tác nhân / Thành phần khởi tạo | Execution Engine |
| Mô tả | Giá trị do mã nguồn Action Node trả về phải có thể biểu diễn dưới dạng dữ liệu JSON và được sử dụng làm output của Node. |
| Đầu vào | Giá trị trả về từ mã nguồn Action Node. |
| Xử lý | Kiểm tra khả năng biểu diễn giá trị trả về dưới dạng JSON; lưu output theo Node Execution để các Node tiếp theo có thể truy cập qua Data Binding. Giá trị không thể biểu diễn theo hợp đồng phải được xử lý như lỗi thực thi, không được ghi nhận là output thành công. |
| Đầu ra | Output JSON của Action Node hoặc lỗi nếu giá trị trả về không đáp ứng hợp đồng. |
| Mức ưu tiên | Bắt buộc — Phase 1 |
| Tiêu chí chấp nhận liên quan | [AC-CODE-04 — Kết quả JSON của Action Node](#ac-code-04) |

<a id="section-3-8-4"></a>
<a id="fr-code-04"></a>

### 3.8.4. Kiểm tra cú pháp mã nguồn trước khi thực thi (FR-CODE-04)

| Thuộc tính | Nội dung |
|---|---|
| Mã yêu cầu | FR-CODE-04 |
| Tên yêu cầu | Kiểm tra cú pháp mã nguồn trước khi thực thi |
| Tác nhân / Thành phần khởi tạo | Bộ kiểm tra, Execution Engine |
| Mô tả | Hệ thống phải kiểm tra cú pháp mã nguồn Action Node trước khi thực thi. |
| Đầu vào | Mã nguồn của tất cả Action Node trong Workflow Definition được yêu cầu kiểm tra hoặc chạy. |
| Xử lý | Phát hiện lỗi cú pháp theo ngôn ngữ/runtime được hỗ trợ; trả chẩn đoán gắn với Action Node liên quan và chặn thực thi nếu mã nguồn không hợp lệ. Áp dụng cùng quy tắc cho mã nguồn do người dùng viết và mã nguồn do LLM sinh. |
| Đầu ra | Kết quả kiểm tra cú pháp và chẩn đoán; mã nguồn sai cú pháp không được thực thi. |
| Mức ưu tiên | Bắt buộc — Phase 1 |
| Tiêu chí chấp nhận liên quan | [AC-CODE-05 — Chặn mã nguồn sai cú pháp](#ac-code-05), [AC-AI-11 — Kiểm tra mã nguồn do AI sinh](#ac-ai-11) |

<a id="section-3-8-5"></a>
<a id="fr-code-05"></a>

### 3.8.5. Cách ly và giới hạn quyền truy cập của mã nguồn (FR-CODE-05)

| Thuộc tính | Nội dung |
|---|---|
| Mã yêu cầu | FR-CODE-05 |
| Tên yêu cầu | Cách ly và giới hạn quyền truy cập của mã nguồn |
| Tác nhân / Thành phần khởi tạo | Môi trường thực thi Action Node |
| Mô tả | Mã nguồn Action Node phải được thực thi trong môi trường cách ly và không được gọi API bên ngoài hoặc trực tiếp tích hợp dịch vụ bên ngoài trong Phase 1. |
| Đầu vào | Mã nguồn đã qua kiểm tra cú pháp và dữ liệu đầu vào đã được binding. |
| Xử lý | Thực thi mã nguồn với quyền truy cập giới hạn theo Scope; không cấp quyền để mã nguồn trực tiếp truy cập hoặc thay đổi Execution Context. Ngôn ngữ lập trình, runtime và công nghệ cách ly cụ thể được xác định trong SDD, không được suy diễn từ SRS. |
| Đầu ra | Mã nguồn được thực thi trong phạm vi cách ly hoặc bị chặn khi vi phạm giới hạn được cấu hình. |
| Mức ưu tiên | Bắt buộc — Phase 1 |
| Mã quy tắc liên quan | [BR-06](#br-06). |
| Tiêu chí chấp nhận liên quan | [AC-CODE-06 — Cách ly và giới hạn truy cập](#ac-code-06) |

<a id="section-3-8-6"></a>
<a id="fr-code-06"></a>

### 3.8.6. Giới hạn tài nguyên và chuyển lỗi thực thi mã nguồn (FR-CODE-06)

| Thuộc tính | Nội dung |
|---|---|
| Mã yêu cầu | FR-CODE-06 |
| Tên yêu cầu | Giới hạn tài nguyên và chuyển lỗi thực thi mã nguồn |
| Tác nhân / Thành phần khởi tạo | Môi trường thực thi Action Node, Execution Engine |
| Mô tả | Hệ thống phải giới hạn thời gian và tài nguyên thực thi mã nguồn Action Node; phải phát hiện và chuyển các lỗi runtime, timeout hoặc vượt giới hạn cho Execution Engine. |
| Đầu vào | Mã nguồn đang thực thi, cấu hình giới hạn và trạng thái thực thi. |
| Xử lý | Dừng phần thực thi vượt giới hạn, không ghi output thành công, ghi nhận nguyên nhân và chuyển lỗi cho Engine xử lý theo quy tắc Run/nhánh lỗi. Giá trị giới hạn cụ thể thuộc [OI-09](#oi-09). |
| Đầu ra | Kết quả thực thi hợp lệ hoặc lỗi được gắn với Run và Node Execution tương ứng. |
| Mức ưu tiên | Bắt buộc — Phase 1 |
| Mã quy tắc liên quan | [BR-06](#br-06). |
| Tiêu chí chấp nhận liên quan | [AC-CODE-07 — Xử lý lỗi runtime](#ac-code-07), [AC-CODE-08 — Dừng khi vượt giới hạn tài nguyên](#ac-code-08) |

**Tiêu chí chấp nhận — Mã nguồn Action Node**

- <a id="ac-code-01"></a>**AC-CODE-01 — Lưu mã nguồn trong Draft:** Khi người dùng nhập hoặc chỉnh sửa mã nguồn của một Action Node và lưu Draft, mở lại Draft phải khôi phục đúng mã nguồn gắn với đúng Node.
- <a id="ac-code-02"></a>**AC-CODE-02 — Bảo toàn mã nguồn theo Version:** Lưu V1 với mã nguồn A, chỉnh sửa mã nguồn thành B và lưu V2 phải giữ nguyên A trong V1 và B trong V2. Run chọn V1 phải sử dụng mã nguồn A, không bị ảnh hưởng bởi Draft/V2.
- <a id="ac-code-03"></a>**AC-CODE-03 — Cung cấp dữ liệu qua Data Binding:** Action Node phải nhận đúng các giá trị đã được phân giải qua Data Binding. Mã nguồn không được tự đọc hoặc ghi trực tiếp Execution Context; thiếu binding bắt buộc hoặc binding không hợp lệ phải ngăn việc thực thi Action Node. Không yêu cầu khai báo riêng `inputSchema`/`outputSchema` cho từng Action Node.
- <a id="ac-code-04"></a>**AC-CODE-04 — Kết quả JSON của Action Node:** Giá trị trả về có thể biểu diễn dưới dạng JSON phải được lưu làm output của Action Node và đọc được bởi Node tiếp theo qua Data Binding. Giá trị không thể biểu diễn theo hợp đồng phải tạo lỗi thực thi và không được ghi nhận là output thành công.
- <a id="ac-code-05"></a>**AC-CODE-05 — Chặn mã nguồn sai cú pháp:** Mã nguồn Action Node sai cú pháp phải tạo chẩn đoán xác định được Node liên quan và bị chặn trước khi thực thi. Mã nguồn hợp lệ phải vượt qua bước kiểm tra cú pháp; kiểm tra này áp dụng cho cả mã do người dùng viết và mã do LLM sinh.
- <a id="ac-code-06"></a>**AC-CODE-06 — Cách ly và giới hạn truy cập:** Mã nguồn Action Node phải chạy trong môi trường cách ly, không được trực tiếp truy cập/thay đổi Execution Context và không được gọi API bên ngoài. Việc vi phạm giới hạn phải bị chặn hoặc trả lỗi, không được tiếp tục như một lần chạy thành công.
- <a id="ac-code-07"></a>**AC-CODE-07 — Xử lý lỗi runtime:** Khi mã nguồn Action Node phát sinh exception/lỗi runtime, hệ thống phải ghi nhận lỗi theo Run, Node và lượt thực thi; chuyển sang nhánh lỗi hợp lệ nếu có, nếu không Run phải Failed. Không được ghi output thành công cho lượt bị lỗi.
- <a id="ac-code-08"></a>**AC-CODE-08 — Dừng khi vượt giới hạn tài nguyên:** Khi mã nguồn Action Node vượt giới hạn thời gian hoặc tài nguyên được cấu hình, hệ thống phải dừng phần thực thi, ghi nhận nguyên nhân và chuyển lỗi cho Execution Engine; không được tiếp tục thực thi hoặc trả kết quả thành công giả.

<a id="section-3-9"></a>

## 3.9. Tích hợp LLM (AI)

<a id="section-3-9-1"></a>
<a id="fr-ai-01"></a>

### 3.9.1. Cung cấp thông tin cho LLM (FR-AI-01)

| Thuộc tính | Nội dung |
|---|---|
| Mã yêu cầu | FR-AI-01 |
| Tên yêu cầu | Cung cấp thông tin cho LLM |
| Tác nhân / Thành phần khởi tạo | Người thiết kế Workflow, thành phần tích hợp LLM |
| Mô tả | Hệ thống phải cung cấp hợp đồng cấu trúc Workflow Definition, danh mục 6 loại Node, hợp đồng mã nguồn Action Node và các giới hạn hiện hành cho LLM khi sinh Workflow. |
| Đầu vào | SOP hoặc yêu cầu bằng ngôn ngữ tự nhiên, danh mục Node, hợp đồng Action Node và các giới hạn hiện hành. |
| Xử lý | Chuẩn bị mô tả nghiệp vụ, cấu trúc Workflow và các giới hạn được hỗ trợ để gửi cho LLM. |
| Đầu ra | Yêu cầu sinh Workflow có đủ thông tin và ràng buộc. |
| Mức ưu tiên | Bắt buộc — Phase 1 |
| Tiêu chí chấp nhận liên quan | [AC-AI-01 — Sinh Workflow từ SOP đại diện](#ac-ai-01), [AC-AI-08 — Cung cấp ngữ cảnh cho LLM](#ac-ai-08), [AC-AI-10 — Sinh mã nguồn Action Node](#ac-ai-10) |

<a id="section-3-9-2"></a>
<a id="fr-ai-02"></a>

### 3.9.2. Thử nghiệm sinh Workflow đầu cuối (FR-AI-02)

| Thuộc tính | Nội dung |
|---|---|
| Mã yêu cầu | FR-AI-02 |
| Tên yêu cầu | Thử nghiệm sinh Workflow đầu cuối |
| Tác nhân / Thành phần khởi tạo | Người thiết kế Workflow, LLM Provider |
| Mô tả | Bản thử nghiệm đầu cuối phải nhận SOP hoặc yêu cầu dạng văn bản và sinh Workflow có thể tái sử dụng, không cố định dữ liệu đầu vào của một trường hợp nghiệp vụ. |
| Đầu vào | SOP hoặc yêu cầu nghiệp vụ dạng văn bản. |
| Xử lý | Gửi yêu cầu tới ít nhất một LLM Provider và chuyển kết quả thành Workflow Definition theo hợp đồng chung. |
| Đầu ra | Workflow Definition có thể được xem xét, chỉnh sửa, kiểm tra và chạy lại với dữ liệu đầu vào phù hợp. |
| Mức ưu tiên | Bắt buộc — Phase 1 |
| Tiêu chí chấp nhận liên quan | [AC-AI-01 — Sinh Workflow từ SOP đại diện](#ac-ai-01), [AC-AI-06 — Tái sử dụng Version do LLM sinh](#ac-ai-06), [AC-AI-08 — Cung cấp ngữ cảnh cho LLM](#ac-ai-08) |

<a id="section-3-9-3"></a>
<a id="fr-ai-03"></a>

### 3.9.3. Chuyển kết quả LLM thành Workflow Definition (FR-AI-03)

| Thuộc tính | Nội dung |
|---|---|
| Mã yêu cầu | FR-AI-03 |
| Tên yêu cầu | Chuyển kết quả LLM thành Workflow Definition |
| Tác nhân / Thành phần khởi tạo | Thành phần tích hợp LLM |
| Mô tả | Hệ thống phải chuyển kết quả sinh hợp lệ thành Workflow Definition chung, chỉ sử dụng 6 loại Node được hỗ trợ và đặt mã nguồn thực thi bên trong Action Node. |
| Đầu vào | Kết quả do LLM trả về. |
| Xử lý | Phân tích và chuyển đổi kết quả sang mô hình Workflow chung; từ chối loại Node không được hỗ trợ hoặc mã nguồn Action Node không đáp ứng hợp đồng hiện hành. |
| Đầu ra | Workflow Definition hoặc lỗi chuyển đổi. |
| Mức ưu tiên | Bắt buộc — Phase 1 |
| Tiêu chí chấp nhận liên quan | [AC-AI-02 — Từ chối Node không được hỗ trợ](#ac-ai-02), [AC-AI-03 — Báo lỗi chuyển đổi kết quả](#ac-ai-03), [AC-AI-09 — Từ chối kết quả sinh không hợp lệ](#ac-ai-09), [AC-AI-10 — Sinh mã nguồn Action Node](#ac-ai-10) |

<a id="section-3-9-4"></a>
<a id="fr-ai-04"></a>

### 3.9.4. Kiểm tra kết quả sinh từ LLM (FR-AI-04)

| Thuộc tính | Nội dung |
|---|---|
| Mã yêu cầu | FR-AI-04 |
| Tên yêu cầu | Kiểm tra kết quả sinh từ LLM |
| Tác nhân / Thành phần khởi tạo | Thành phần tích hợp LLM, Validator |
| Mô tả | Hệ thống phải kiểm tra kết quả sinh, bao gồm cấu trúc Workflow và mã nguồn Action Node; báo lỗi nếu không đọc được, thiếu thông tin, sai cú pháp hoặc có thành phần không được hỗ trợ mà hệ thống phát hiện được. |
| Đầu vào | Kết quả sinh từ LLM. |
| Xử lý | Kiểm tra khả năng phân tích, cấu trúc và các quy tắc Workflow. Không coi kết quả lỗi là Workflow có thể chạy. |
| Đầu ra | Workflow Definition được chuyển tiếp để người dùng xem xét hoặc thông báo lỗi. |
| Mức ưu tiên | Bắt buộc — Phase 1 |
| Tiêu chí chấp nhận liên quan | [AC-AI-02 — Từ chối Node không được hỗ trợ](#ac-ai-02), [AC-AI-03 — Báo lỗi chuyển đổi kết quả](#ac-ai-03), [AC-AI-09 — Từ chối kết quả sinh không hợp lệ](#ac-ai-09), [AC-AI-11 — Kiểm tra mã nguồn do AI sinh](#ac-ai-11) |

<a id="section-3-9-5"></a>
<a id="fr-ai-05"></a>

### 3.9.5. Người dùng xem xét Workflow do LLM sinh (FR-AI-05)

| Thuộc tính | Nội dung |
|---|---|
| Mã yêu cầu | FR-AI-05 |
| Tên yêu cầu | Người dùng xem xét Workflow do LLM sinh |
| Tác nhân / Thành phần khởi tạo | Người thiết kế Workflow |
| Mô tả | Hệ thống phải cho phép người dùng xem xét, chỉnh sửa mã nguồn Action Node do LLM sinh, lưu và kiểm tra toàn bộ Workflow trong trình soạn thảo trước khi yêu cầu chạy. |
| Đầu vào | Workflow Definition do LLM sinh. |
| Xử lý | Hiển thị Workflow trên trình soạn thảo chung và cho phép người dùng chỉnh sửa trước khi yêu cầu chạy. |
| Đầu ra | Workflow được người dùng xem xét và có thể lưu hoặc kiểm tra. |
| Mức ưu tiên | Bắt buộc — Phase 1 |
| Mã quy tắc liên quan | [BR-09](#br-09). |
| Tiêu chí chấp nhận liên quan | [AC-AI-01 — Sinh Workflow từ SOP đại diện](#ac-ai-01), [AC-AI-05 — Chờ người dùng yêu cầu chạy](#ac-ai-05), [AC-AI-10 — Sinh mã nguồn Action Node](#ac-ai-10), [AC-UI-02 — Chỉnh sửa Workflow do LLM sinh](#ac-ui-02) |

<a id="section-3-9-6"></a>
<a id="fr-ai-06"></a>

### 3.9.6. Tái sử dụng Version do LLM sinh (FR-AI-06)

| Thuộc tính | Nội dung |
|---|---|
| Mã yêu cầu | FR-AI-06 |
| Tên yêu cầu | Tái sử dụng Version do LLM sinh |
| Tác nhân / Thành phần khởi tạo | Người vận hành Workflow |
| Mô tả | Hệ thống phải cho phép chạy lại Version hợp lệ khi người dùng yêu cầu, với các dữ liệu đầu vào phù hợp khác nhau mà không cần sinh lại Workflow. |
| Đầu vào | Version hợp lệ và Workflow Input mới. |
| Xử lý | Thực thi Version đã lưu trong Run mới với Execution Context độc lập. |
| Đầu ra | Kết quả của Run mới; Version được tái sử dụng. |
| Mức ưu tiên | Bắt buộc — Phase 1 |
| Tiêu chí chấp nhận liên quan | [AC-AI-06 — Tái sử dụng Version do LLM sinh](#ac-ai-06), [AC-EXEC-04 — Cô lập dữ liệu giữa các Run](#ac-exec-04), [AC-EXEC-07 — Thực thi đúng Version](#ac-exec-07) |

<a id="section-3-9-7"></a>
<a id="fr-ai-07"></a>

### 3.9.7. Xử lý LLM không khả dụng hoặc sinh thất bại (FR-AI-07)

| Thuộc tính | Nội dung |
|---|---|
| Mã yêu cầu | FR-AI-07 |
| Tên yêu cầu | Xử lý LLM không khả dụng hoặc sinh thất bại |
| Tác nhân / Thành phần khởi tạo | LLM Provider, thành phần tích hợp LLM |
| Mô tả | Hệ thống phải báo lỗi khi LLM không khả dụng hoặc quá trình sinh Workflow thất bại; trình soạn thảo thủ công vẫn phải sử dụng được. |
| Đầu vào | Yêu cầu sinh Workflow và lỗi từ LLM Provider nếu có. |
| Xử lý | Ghi nhận và thông báo lỗi generation; không làm mất khả năng tạo hoặc chỉnh sửa Workflow thủ công. |
| Đầu ra | Thông báo lỗi sinh Workflow; chức năng soạn thảo thủ công vẫn hoạt động. |
| Mức ưu tiên | Bắt buộc — Phase 1 |
| Tiêu chí chấp nhận liên quan | [AC-AI-04 — Xử lý LLM không khả dụng](#ac-ai-04) |

<a id="section-3-9-8"></a>
<a id="fr-ai-08"></a>

### 3.9.8. Không tự thực thi sau khi sinh Workflow (FR-AI-08)

| Thuộc tính | Nội dung |
|---|---|
| Mã yêu cầu | FR-AI-08 |
| Tên yêu cầu | Không tự thực thi sau khi sinh Workflow |
| Tác nhân / Thành phần khởi tạo | Thành phần tích hợp LLM |
| Mô tả | Quá trình sinh Workflow không được thực thi mã nguồn Action Node hoặc khởi chạy Workflow. Hệ thống không gọi LLM để sinh hoặc thay đổi mã nguồn trong lúc Workflow đang thực thi. |
| Đầu vào | SOP hoặc yêu cầu sinh Workflow. |
| Xử lý | Chỉ tạo và trả Workflow Definition cùng mã nguồn Action Node nếu có. Không thực thi mã nguồn hoặc tạo Run từ thao tác generation; chỉ thực thi sau khi người dùng đã xem xét, kiểm tra/lưu và chủ động yêu cầu chạy. |
| Đầu ra | Workflow Definition chờ người dùng xem xét; không phát sinh Run hoặc tác vụ nghiệp vụ từ riêng thao tác generation. |
| Mức ưu tiên | Bắt buộc — Phase 1 |
| Mã quy tắc liên quan | [BR-09](#br-09). |
| Tiêu chí chấp nhận liên quan | [AC-AI-05 — Chờ người dùng yêu cầu chạy](#ac-ai-05) |

**Tiêu chí chấp nhận — Tích hợp LLM**

- <a id="ac-ai-01"></a>**AC-AI-01 — Sinh Workflow từ SOP đại diện:** SOP đại diện có thể biểu diễn bằng 6 loại Node được hỗ trợ và mã nguồn Action Node phù hợp; khi sinh kết quả hợp lệ, Workflow phải mở, xem xét, chỉnh sửa, kiểm tra và chạy được trong Genie.
- <a id="ac-ai-02"></a>**AC-AI-02 — Từ chối Node không được hỗ trợ:** Nếu LLM sinh loại Node không được hỗ trợ, Validator phải từ chối và không thực thi. Mã nguồn Action Node do LLM sinh vẫn phải qua kiểm tra cú pháp và hợp đồng như mã nguồn do người dùng viết.
- <a id="ac-ai-03"></a>**AC-AI-03 — Báo lỗi chuyển đổi kết quả:** Nếu không thể chuyển kết quả thành Workflow Definition, hệ thống phải báo lỗi và không đánh dấu Workflow hợp lệ.
- <a id="ac-ai-04"></a>**AC-AI-04 — Xử lý LLM không khả dụng:** Khi LLM không phản hồi hoặc trả lỗi, hệ thống phải báo generation thất bại; trình soạn thảo thủ công vẫn sử dụng được.
- <a id="ac-ai-05"></a>**AC-AI-05 — Chờ người dùng yêu cầu chạy:** Sau khi generation thành công, hệ thống chưa được thực thi mã nguồn Action Node hoặc tạo Run cho tới khi người dùng xem xét và chủ động yêu cầu chạy.
- <a id="ac-ai-06"></a>**AC-AI-06 — Tái sử dụng Version do LLM sinh:** Sau khi sinh và lưu V1, chạy với ít nhất hai bộ dữ liệu đầu vào phù hợp phải sử dụng cùng V1; mỗi Run có dữ liệu và kết quả riêng, không sinh lại Workflow. Việc đánh giá nghiệp vụ tuân theo kế hoạch riêng của [OI-11](#oi-11).
- <a id="ac-ai-08"></a>**AC-AI-08 — Cung cấp ngữ cảnh cho LLM:** Yêu cầu gửi tới LLM phải chứa SOP/yêu cầu nghiệp vụ, cấu trúc Workflow Definition, danh mục 6 loại Node, hợp đồng mã nguồn Action Node, quy tắc Data Binding, định dạng kết quả JSON và các giới hạn Workflow cần tuân thủ. Nội dung gửi đi không được chứa secrets hoặc API keys.
- <a id="ac-ai-09"></a>**AC-AI-09 — Từ chối kết quả sinh không hợp lệ:** Kết quả LLM không đọc được, thiếu trường bắt buộc, sai cấu trúc hoặc chứa Node không được hỗ trợ/mã nguồn Action Node không đáp ứng hợp đồng phải bị từ chối hoặc đánh dấu không hợp lệ. Hệ thống phải trả lỗi xác định được vấn đề và không được tạo Run từ kết quả đó.
- <a id="ac-ai-10"></a>**AC-AI-10 — Sinh mã nguồn Action Node:** Khi yêu cầu nghiệp vụ cần xử lý dữ liệu hoặc logic nội bộ, LLM có thể sinh mã nguồn bên trong Action Node theo hợp đồng đầu vào qua Data Binding và kết quả JSON. Mã nguồn phải được trả về cùng Workflow Definition, cho phép người dùng xem và chỉnh sửa trước khi lưu/kiểm tra; generation không tự thực thi mã nguồn.
- <a id="ac-ai-11"></a>**AC-AI-11 — Kiểm tra mã nguồn do AI sinh:** Mã nguồn Action Node do LLM sinh phải chịu cùng bước kiểm tra cú pháp như mã nguồn do người dùng viết. Nếu sai cú pháp, hệ thống phải chỉ rõ Action Node liên quan, đánh dấu kết quả không hợp lệ và chặn thực thi cho đến khi người dùng chỉnh sửa và kiểm tra lại.

Không yêu cầu tải lên hoặc phân tích tài liệu bằng bộ xử lý riêng, LLM Invocation trong lúc Workflow đang chạy hoặc sinh/thay đổi mã nguồn Action Node trong thời gian thực thi ([OI-15](#oi-15)). Phản hồi LLM giả lập chỉ phục vụ kiểm thử tích hợp, không thay thế thử nghiệm với LLM thật. Kiểm tra tính hợp lệ không bảo đảm Workflow sinh ra đúng SOP.

<a id="section-3-10"></a>

## 3.10. Theo dõi thực thi (MON)

<a id="section-3-10-1"></a>
<a id="fr-mon-01"></a>

### 3.10.1. Theo dõi trạng thái Run (FR-MON-01)

| Thuộc tính | Nội dung |
|---|---|
| Mã yêu cầu | FR-MON-01 |
| Tên yêu cầu | Theo dõi trạng thái Run |
| Tác nhân / Thành phần khởi tạo | Người vận hành Workflow |
| Mô tả | Hệ thống phải cho phép theo dõi trạng thái của Run. |
| Đầu vào | Mã Run. |
| Xử lý | Truy xuất trạng thái hiện tại của Run. |
| Đầu ra | Execution Status của Run. |
| Mức ưu tiên | Bắt buộc — Phase 1 |
| Tiêu chí chấp nhận liên quan | [AC-MON-01 — Hiển thị Run thành công](#ac-mon-01), [AC-MON-03 — Hiển thị lỗi Node](#ac-mon-03), [AC-MON-07 — Tra cứu trạng thái Run](#ac-mon-07) |

<a id="section-3-10-2"></a>
<a id="fr-mon-02"></a>

### 3.10.2. Theo dõi từng lượt Node Execution (FR-MON-02)

| Thuộc tính | Nội dung |
|---|---|
| Mã yêu cầu | FR-MON-02 |
| Tên yêu cầu | Theo dõi từng lượt Node Execution |
| Tác nhân / Thành phần khởi tạo | Người vận hành Workflow |
| Mô tả | Hệ thống phải theo dõi thứ tự và từng lượt Node Execution, kể cả các lượt trong Loop. |
| Đầu vào | Mã Run và thông tin Node Execution. |
| Xử lý | Ghi nhận thứ tự, lượt thực thi, input đã binding, output, lỗi và thông tin giới hạn thực thi của Action Node trong phạm vi được phép hiển thị. |
| Đầu ra | Lịch sử thực thi chi tiết theo từng Node và từng lượt. |
| Mức ưu tiên | Bắt buộc — Phase 1 |
| Tiêu chí chấp nhận liên quan | [AC-MON-02 — Theo dõi nhánh và Loop](#ac-mon-02), [AC-MON-05 — Theo dõi từng lượt thực thi Action Node](#ac-mon-05) |

<a id="section-3-10-3"></a>
<a id="fr-mon-03"></a>

### 3.10.3. Hiển thị dữ liệu và lỗi của Node (FR-MON-03)

| Thuộc tính | Nội dung |
|---|---|
| Mã yêu cầu | FR-MON-03 |
| Tên yêu cầu | Hiển thị dữ liệu và lỗi của Node |
| Tác nhân / Thành phần khởi tạo | Người vận hành Workflow |
| Mô tả | Hệ thống phải hiển thị input, output và error của Node theo giới hạn bảo vệ dữ liệu tại [NFR-04](#nfr-04). |
| Đầu vào | Bản ghi Node Execution. |
| Xử lý | Hiển thị dữ liệu và lỗi được phép xem, không để lộ secrets hoặc API keys. |
| Đầu ra | Thông tin input/output/error của Node. |
| Mức ưu tiên | Bắt buộc — Phase 1 |
| Tiêu chí chấp nhận liên quan | [AC-MON-03 — Hiển thị lỗi Node](#ac-mon-03), [AC-MON-08 — Bảo vệ dữ liệu hiển thị](#ac-mon-08), [AC-EXEC-14 — Ghi lỗi theo lượt](#ac-exec-14) |

<a id="section-3-10-4"></a>
<a id="fr-mon-04"></a>

### 3.10.4. Hiển thị riêng trạng thái và kết quả nghiệp vụ (FR-MON-04)

| Thuộc tính | Nội dung |
|---|---|
| Mã yêu cầu | FR-MON-04 |
| Tên yêu cầu | Hiển thị riêng trạng thái và kết quả nghiệp vụ |
| Tác nhân / Thành phần khởi tạo | Người vận hành Workflow |
| Mô tả | Hệ thống phải hiển thị riêng Execution Status, Business Result nếu có và lỗi thực thi nếu có. |
| Đầu vào | Trạng thái Run, Business Result và execution error. |
| Xử lý | Hiển thị các thông tin riêng biệt, không đồng nhất kết quả nghiệp vụ từ chối với lỗi thực thi. |
| Đầu ra | Trạng thái thực thi, kết quả nghiệp vụ và lỗi được trình bày riêng. |
| Mức ưu tiên | Bắt buộc — Phase 1 |
| Mã quy tắc liên quan | [BR-07](#br-07), [BR-11](#br-11). |
| Tiêu chí chấp nhận liên quan | [AC-EXEC-08 — Phân biệt kết quả và lỗi](#ac-exec-08), [AC-MON-01 — Hiển thị Run thành công](#ac-mon-01), [AC-MON-06 — Hiển thị kết quả từ chối](#ac-mon-06), [AC-MON-09 — Tách trạng thái và kết quả](#ac-mon-09) |

<a id="section-3-10-5"></a>
<a id="fr-mon-05"></a>

### 3.10.5. Ghi nhận Version của Run (FR-MON-05)

| Thuộc tính | Nội dung |
|---|---|
| Mã yêu cầu | FR-MON-05 |
| Tên yêu cầu | Ghi nhận Version của Run |
| Tác nhân / Thành phần khởi tạo | Người vận hành Workflow |
| Mô tả | Hệ thống phải ghi nhận và hiển thị mã Version được sử dụng trong mỗi Run. |
| Đầu vào | Mã Run và mã Version đã thực thi. |
| Xử lý | Lưu và hiển thị quan hệ giữa Run và Version. |
| Đầu ra | Người dùng xác định được Version của từng Run. |
| Mức ưu tiên | Bắt buộc — Phase 1 |
| Tiêu chí chấp nhận liên quan | [AC-MON-01 — Hiển thị Run thành công](#ac-mon-01), [AC-MON-04 — Tra cứu Version của Run cũ](#ac-mon-04) |

<a id="section-3-10-6"></a>
<a id="fr-mon-06"></a>

### 3.10.6. Lưu và tra cứu lịch sử thực thi (FR-MON-06)

| Thuộc tính | Nội dung |
|---|---|
| Mã yêu cầu | FR-MON-06 |
| Tên yêu cầu | Lưu và tra cứu lịch sử thực thi |
| Tác nhân / Thành phần khởi tạo | Người vận hành Workflow |
| Mô tả | Hệ thống phải lưu và cho phép tra cứu lịch sử sau khi Run kết thúc. |
| Đầu vào | Mã Workflow, mã Run hoặc yêu cầu tra cứu lịch sử. |
| Xử lý | Lưu và truy xuất dữ liệu theo [DR-08](#dr-08)/[DR-09](#dr-09), kể cả khi Workflow có Version mới hoặc đã bị xóa mềm. |
| Mã quy tắc liên quan | [BR-11](#br-11). |
| Đầu ra | Lịch sử Run và Node Execution tương ứng, kể cả Run bị hủy. |
| Mức ưu tiên | Bắt buộc — Phase 1 |
| Tiêu chí chấp nhận liên quan | [AC-MON-04 — Tra cứu Version của Run cũ](#ac-mon-04), [AC-MON-05 — Theo dõi từng lượt thực thi Action Node](#ac-mon-05), [AC-MON-10 — Tra cứu lịch sử sau xóa mềm](#ac-mon-10) |

**Tiêu chí chấp nhận — Theo dõi thực thi**

- <a id="ac-mon-01"></a>**AC-MON-01 — Hiển thị Run thành công:** Run thành công phải hiển thị Completed, các Node đã chạy, output cuối và mã Version.
- <a id="ac-mon-02"></a>**AC-MON-02 — Theo dõi nhánh và Loop:** Với Workflow có phân nhánh hoặc Loop, hệ thống phải hiển thị đúng thứ tự Node Execution, phân biệt nhánh đã chạy, Node chưa chạy và từng lượt lặp.
- <a id="ac-mon-03"></a>**AC-MON-03 — Hiển thị lỗi Node:** Khi Node lỗi, người dùng phải xác định được Node, lượt thực thi và nguyên nhân nếu có thông tin.
- <a id="ac-mon-04"></a>**AC-MON-04 — Tra cứu Version của Run cũ:** Sau khi tạo Version mới, Run cũ vẫn phải tra cứu được cùng Version ban đầu.
- <a id="ac-mon-05"></a>**AC-MON-05 — Theo dõi từng lượt thực thi Action Node:** Khi Action Node được thực thi nhiều lần, kể cả trong Loop, hệ thống phải truy vết đúng từng lượt theo Run/Node/iteration và hiển thị input/output/error trong phạm vi được phép xem. Lỗi do timeout hoặc vượt giới hạn tài nguyên phải được thể hiện như lỗi thực thi.
- <a id="ac-mon-06"></a>**AC-MON-06 — Hiển thị kết quả từ chối:** Kết quả nghiệp vụ từ chối nhưng được trả về hợp lệ phải hiển thị Completed cùng kết quả từ chối, không báo lỗi thực thi.
- <a id="ac-mon-07"></a>**AC-MON-07 — Tra cứu trạng thái Run:** Khi tra cứu một Run đang chạy, đã hoàn tất hoặc thất bại, hệ thống phải trả đúng trạng thái Running, Completed, Failed hoặc Cancelled tương ứng. Mã Run không tồn tại phải trả thông báo không tìm thấy.
- <a id="ac-mon-08"></a>**AC-MON-08 — Bảo vệ dữ liệu hiển thị:** Với một Node Execution, người dùng phải xem được input, output và error trong phạm vi được phép, kèm Node và lượt thực thi liên quan. Secrets và API keys phải được che hoặc loại bỏ khỏi nội dung hiển thị.
- <a id="ac-mon-09"></a>**AC-MON-09 — Tách trạng thái và kết quả:** Giao diện phải trình bày riêng Execution Status, Business Result và execution error. Kết quả nghiệp vụ từ chối nhưng thực thi hợp lệ phải hiển thị Completed cùng Business Result; lỗi chưa xử lý phải hiển thị Failed cùng thông tin lỗi.
- <a id="ac-mon-10"></a>**AC-MON-10 — Tra cứu lịch sử sau xóa mềm:** Trong thời hạn lưu giữ dữ liệu đã được nhóm chốt theo [OI-13](#oi-13), người dùng phải tra cứu được lịch sử theo mã Workflow hoặc mã Run, kể cả sau khi Workflow được tạo Version mới hoặc bị xóa mềm. Lịch sử phải giữ đúng Version ban đầu, các Node Execution tương ứng và trạng thái Cancelled cùng lý do nếu Run bị hủy do xóa Workflow, đồng thời tuân thủ [NFR-04](#nfr-04).

<a id="section-3-11"></a>

## 3.11. Quản lý tài khoản (ACC)

<a id="fr-acc-01"></a>

### 3.11.1. Đăng ký tài khoản (FR-ACC-01)

| Thuộc tính | Nội dung |
|---|---|
| Mã yêu cầu | FR-ACC-01 |
| Tên yêu cầu | Đăng ký tài khoản |
| Tác nhân / Thành phần khởi tạo | Người dùng chưa đăng nhập |
| Mô tả | Cho phép tạo tài khoản bằng tên đăng nhập duy nhất và mật khẩu. |
| Đầu vào | Tên đăng nhập và mật khẩu. |
| Xử lý | Kiểm tra dữ liệu và tính duy nhất. Lưu mật khẩu bằng hàm băm mật khẩu có salt, không lưu bản rõ. |
| Đầu ra | Tài khoản mới hoặc thông báo lỗi dữ liệu. |
| Mức ưu tiên | Bắt buộc — Phase 1 |
| Mã quy tắc liên quan | [BR-12](#br-12) |
| Tiêu chí chấp nhận liên quan | [AC-ACC-01 — Đăng ký tài khoản](#ac-acc-01) |

<a id="fr-acc-02"></a>

### 3.11.2. Đăng nhập (FR-ACC-02)

| Thuộc tính | Nội dung |
|---|---|
| Mã yêu cầu | FR-ACC-02 |
| Tên yêu cầu | Đăng nhập |
| Tác nhân / Thành phần khởi tạo | Người dùng chưa đăng nhập |
| Mô tả | Xác thực tên đăng nhập và mật khẩu để tạo phiên đăng nhập. |
| Đầu vào | Tên đăng nhập và mật khẩu. |
| Xử lý | Xác minh thông tin xác thực. Nếu hợp lệ, tạo phiên gắn với tài khoản. Nếu sai, từ chối với thông báo chung. |
| Đầu ra | Phiên đăng nhập hoặc lỗi xác thực. |
| Mức ưu tiên | Bắt buộc — Phase 1 |
| Mã quy tắc liên quan | [BR-12](#br-12), [BR-13](#br-13) |
| Tiêu chí chấp nhận liên quan | [AC-ACC-02 — Xác thực đăng nhập](#ac-acc-02) |

<a id="fr-acc-03"></a>

### 3.11.3. Đăng xuất (FR-ACC-03)

| Thuộc tính | Nội dung |
|---|---|
| Mã yêu cầu | FR-ACC-03 |
| Tên yêu cầu | Đăng xuất |
| Tác nhân / Thành phần khởi tạo | Người dùng đã đăng nhập |
| Mô tả | Cho phép kết thúc phiên đăng nhập hiện tại. |
| Đầu vào | Yêu cầu đăng xuất từ phiên hiện tại. |
| Xử lý | Vô hiệu hóa phiên hiện tại và từ chối yêu cầu sử dụng lại phiên đó. |
| Đầu ra | Kết quả đăng xuất. |
| Mức ưu tiên | Bắt buộc — Phase 1 |
| Mã quy tắc liên quan | [BR-13](#br-13) |
| Tiêu chí chấp nhận liên quan | [AC-ACC-03 — Vô hiệu hóa phiên đăng xuất](#ac-acc-03) |

<a id="fr-acc-04"></a>

### 3.11.4. Xem thông tin tài khoản (FR-ACC-04)

| Thuộc tính | Nội dung |
|---|---|
| Mã yêu cầu | FR-ACC-04 |
| Tên yêu cầu | Xem thông tin tài khoản |
| Tác nhân / Thành phần khởi tạo | Người dùng đã đăng nhập |
| Mô tả | Cho phép người dùng xem thông tin định danh của tài khoản hiện tại. |
| Đầu vào | Phiên đăng nhập hợp lệ. |
| Xử lý | Truy xuất mã tài khoản và tên đăng nhập của phiên. Không trả mật khẩu hoặc giá trị băm. |
| Đầu ra | Thông tin tài khoản hiện tại. |
| Mức ưu tiên | Bắt buộc — Phase 1 |
| Mã quy tắc liên quan | [BR-13](#br-13), [BR-14](#br-14) |
| Tiêu chí chấp nhận liên quan | [AC-ACC-04 — Xem tài khoản hiện tại](#ac-acc-04) |

<a id="fr-acc-05"></a>

### 3.11.5. Đổi mật khẩu (FR-ACC-05)

| Thuộc tính | Nội dung |
|---|---|
| Mã yêu cầu | FR-ACC-05 |
| Tên yêu cầu | Đổi mật khẩu |
| Tác nhân / Thành phần khởi tạo | Người dùng đã đăng nhập |
| Mô tả | Cho phép đổi mật khẩu của chính tài khoản. |
| Đầu vào | Phiên hợp lệ, mật khẩu hiện tại và mật khẩu mới. |
| Xử lý | Xác minh mật khẩu hiện tại và kiểm tra mật khẩu mới. Lưu giá trị băm mới khi hợp lệ. |
| Đầu ra | Kết quả đổi mật khẩu hoặc thông báo lỗi. |
| Mức ưu tiên | Bắt buộc — Phase 1 |
| Mã quy tắc liên quan | [BR-12](#br-12), [BR-13](#br-13) |
| Tiêu chí chấp nhận liên quan | [AC-ACC-05 — Đổi mật khẩu](#ac-acc-05) |

<a id="fr-acc-06"></a>

### 3.11.6. Kiểm soát quyền sở hữu (FR-ACC-06)

| Thuộc tính | Nội dung |
|---|---|
| Mã yêu cầu | FR-ACC-06 |
| Tên yêu cầu | Kiểm soát quyền sở hữu |
| Tác nhân / Thành phần khởi tạo | Người dùng đã đăng nhập |
| Mô tả | Chỉ cho phép người dùng truy cập Workflow, Version và Run thuộc tài khoản của mình. |
| Đầu vào | Phiên hợp lệ và mã đối tượng cần truy cập. |
| Xử lý | Gắn Workflow mới với tài khoản hiện tại. Kiểm tra quyền sở hữu khi liệt kê, xem, sửa, xóa, khôi phục, chạy hoặc tra cứu lịch sử. Version và Run kế thừa chủ sở hữu của Workflow. Từ chối nếu không đủ quyền. |
| Đầu ra | Dữ liệu hoặc kết quả được phép, hoặc lỗi từ chối truy cập. |
| Mức ưu tiên | Bắt buộc — Phase 1 |
| Mã quy tắc liên quan | [BR-13](#br-13), [BR-14](#br-14) |
| Tiêu chí chấp nhận liên quan | [AC-ACC-06 — Cách ly dữ liệu theo chủ sở hữu](#ac-acc-06) |

**Tiêu chí chấp nhận — Quản lý tài khoản**

- <a id="ac-acc-01"></a>**AC-ACC-01 — Đăng ký tài khoản:** Tên đăng nhập hợp lệ chưa tồn tại và mật khẩu hợp lệ phải tạo được tài khoản. Tên trùng hoặc dữ liệu không hợp lệ phải bị từ chối. Mật khẩu phải được lưu bằng hàm băm mật khẩu có salt, không lưu bản rõ.
- <a id="ac-acc-02"></a>**AC-ACC-02 — Xác thực đăng nhập:** Thông tin đúng phải tạo phiên gắn đúng tài khoản. Thông tin sai phải bị từ chối, không tạo phiên và không tiết lộ tên đăng nhập có tồn tại hay không.
- <a id="ac-acc-03"></a>**AC-ACC-03 — Vô hiệu hóa phiên đăng xuất:** Sau đăng xuất, phiên hiện tại không còn truy cập được chức năng yêu cầu đăng nhập.
- <a id="ac-acc-04"></a>**AC-ACC-04 — Xem tài khoản hiện tại:** Người dùng đã đăng nhập chỉ xem được mã và tên đăng nhập của chính mình. Phản hồi không chứa mật khẩu hoặc giá trị băm.
- <a id="ac-acc-05"></a>**AC-ACC-05 — Đổi mật khẩu:** Đổi mật khẩu với mật khẩu hiện tại đúng và mật khẩu mới hợp lệ phải thành công. Mật khẩu hiện tại sai hoặc mật khẩu mới không hợp lệ không được thay đổi thông tin xác thực.
- <a id="ac-acc-06"></a>**AC-ACC-06 — Cách ly dữ liệu theo chủ sở hữu:** Với hai tài khoản A và B, B không được xem, sửa, xóa, khôi phục, chạy hoặc tra cứu lịch sử Workflow của A bằng cách thay mã đối tượng. Danh sách của B không chứa Workflow của A. Yêu cầu chưa đăng nhập bị từ chối.

<a id="section-4"></a>

# 4. Yêu cầu dữ liệu

Các đối tượng dưới đây mô tả dữ liệu logic hệ thống phải quản lý, không phải cấu trúc bảng cơ sở dữ liệu hoặc JSON Schema vật lý.

| Mã | Đối tượng dữ liệu | Thông tin bắt buộc |
|---|---|---|
| <a id="dr-01"></a>DR-01 | Workflow | Mã, mã tài khoản chủ sở hữu, mô tả, Draft Definition, trạng thái xóa và thông tin Version. |
| <a id="dr-02"></a>DR-02 | Workflow Version | Mã Version, mã Workflow, ảnh chụp toàn bộ Definition bao gồm mã nguồn Action Node và lịch sử tạo Version. |
| <a id="dr-03"></a>DR-03 | Node | Mã, loại, cấu hình, mã nguồn nếu là Action Node, input/output binding và vị trí hiển thị khi lưu bố cục. |
| <a id="dr-04"></a>DR-04 | Edge | Định danh kết nối, Node nguồn/đích và thông tin luồng điều khiển/dữ liệu. |
| <a id="dr-05"></a>DR-05 | Node Type Definition | Loại Node, mô tả, input/output, cấu hình và quy tắc sử dụng; gồm hợp đồng mã nguồn, giới hạn và hành vi của Action Node. |
| <a id="dr-06"></a>DR-06 | Workflow Data | Khai báo biến, kiểu dữ liệu và giá trị khởi tạo nếu có; input của Run, giá trị biến và output theo từng Run/lượt Node; khả năng phân biệt chưa có giá trị với Null. |
| <a id="dr-08"></a>DR-08 | Workflow Execution | Mã Run, mã Workflow, mã Version, input, Execution Status, Business Result, lý do hủy hoặc error nếu có. |
| <a id="dr-09"></a>DR-09 | Node Execution | Mã Run, mã Node, thứ tự/lượt, trạng thái, input đã binding, output/error và thông tin thực thi/giới hạn nếu là Action Node. |
| <a id="dr-10"></a>DR-10 | Validation Result | Trạng thái hợp lệ, lỗi, đối tượng liên quan và nguyên nhân. |
| <a id="dr-11"></a>DR-11 | Tài khoản | Mã tài khoản, tên đăng nhập duy nhất và giá trị băm mật khẩu có salt. |
| <a id="dr-12"></a>DR-12 | Phiên đăng nhập | Định danh phiên, mã tài khoản và trạng thái hiệu lực. |
| <a id="dr-13"></a>DR-13 | Action Node Source Code | Mã Node, mã nguồn gắn với Action Node và metadata cần thiết để môi trường thực thi nhận diện mã nguồn theo runtime được lựa chọn trong SDD. Mã nguồn là một phần của Workflow Definition/Version, không phải đối tượng quản lý độc lập với Workflow Definition. |

**Quy tắc dữ liệu:**

- Hỗ trợ String, Number, Boolean, Object, Array và Null.
- Variables thuộc từng Run; được khai báo trong Workflow Definition, khởi tạo theo Version và được cập nhật bởi Transform khi cấu hình.
- Data Binding đọc giá trị hiện tại, truy cập được trường lồng nhau và dữ liệu từ nhiều nguồn khả dụng; không ghi biến hoặc sửa output đã ghi nhận. Action Node nhận dữ liệu qua binding, không trực tiếp truy cập/thay đổi Execution Context.
- Không lấy dữ liệu từ Run khác.
- Null là giá trị hợp lệ khi hợp đồng dữ liệu cho phép.
- Dữ liệu thiếu hoặc chưa khả dụng không được âm thầm chuyển thành Null hoặc giá trị mặc định để cung cấp cho Action Node hoặc Node có đầu vào bắt buộc.
- Cú pháp binding, quy tắc kiểu, phạm vi biến trong Loop, cách biểu diễn Missing, cú pháp gán biến và tham chiếu output qua các lượt thuộc [OI-08](#oi-08).
- Giá trị trả về của Action Node phải biểu diễn được dưới dạng JSON để lưu trữ và truyền cho Node tiếp theo.
- Mã nguồn Action Node không được gọi API bên ngoài trong Phase 1; ngôn ngữ/runtime và công nghệ cách ly thuộc SDD.
- Không lưu dữ liệu nhạy cảm ngoài mục đích sử dụng được cho phép.

<a id="section-5"></a>

# 5. Yêu cầu phi chức năng

| Mã | Nhóm chất lượng | Yêu cầu và cách kiểm chứng |
|---|---|---|
| <a id="nfr-01"></a>NFR-01 | Độ tin cậy | Workflow/Version đã lưu phải truy xuất được sau khi ứng dụng khởi động lại bình thường. Kiểm chứng bằng cách lưu, khởi động lại và đối chiếu dữ liệu. |
| <a id="nfr-02"></a>NFR-02 | Toàn vẹn dữ liệu | Lỗi khi lưu Version không được làm hỏng Version cũ; dữ liệu Run phải được cô lập. Kiểm chứng bằng tình huống lỗi lưu và nhiều Run có đầu vào khác nhau. |
| <a id="nfr-03"></a>NFR-03 | An toàn | Chỉ thực thi mã nguồn bên trong Action Node theo hợp đồng; phải kiểm tra cú pháp trước khi chạy, cách ly môi trường, giới hạn quyền truy cập/tài nguyên và chặn gọi API bên ngoài. Kiểm thử mã sai cú pháp, truy cập ngoài phạm vi và tình huống vượt giới hạn; xác nhận không thực thi thành công ngoài phạm vi. |
| <a id="nfr-04"></a>NFR-04 | Riêng tư dữ liệu | Không lưu hoặc hiển thị mật khẩu bản rõ, secrets/API keys trong lịch sử thực thi, log, lỗi hoặc trace. Dữ liệu nhạy cảm khác chỉ được hiển thị trong phạm vi cho phép. Kiểm chứng bằng dữ liệu bí mật mẫu và tình huống lỗi. |
| <a id="nfr-05"></a>NFR-05 | Khả năng truy vết | Phải truy vết được Run → Version → Node Execution/error. Kiểm chứng bằng Workflow có Loop và lỗi. |
| <a id="nfr-06"></a>NFR-06 | Khả năng sử dụng | Người dùng phải tạo, cấu hình, kiểm tra và chạy được Workflow cơ bản từ giao diện; có thể nhập/xem/chỉnh sửa mã nguồn ngay trong Action Node mà không cần công cụ chỉnh sửa mã riêng. Thông báo lỗi phải chỉ rõ Node và vấn đề nếu xác định được. Kiểm chứng bằng Trigger → Action → Output. |
| <a id="nfr-07"></a>NFR-07 | Khả năng mở rộng | Hợp đồng chung cho phép duy trì và mở rộng các thành phần hỗ trợ Workflow/Action Node mà không làm thay đổi hành vi của các loại Node hiện có. Không yêu cầu marketplace hoặc bộ công cụ phát triển plugin. Kiểm chứng bằng kiểm thử hồi quy khi cập nhật thành phần thực thi được hỗ trợ. |
| <a id="nfr-08"></a>NFR-08 | Hiệu năng và kiểm soát tài nguyên | Phải tuân thủ giới hạn hữu hạn cho Run, Action Node và Loop tại [FR-EXEC-09](#fr-exec-09)/[FR-CODE-06](#fr-code-06). Giá trị giới hạn thuộc [OI-09](#oi-09); phương pháp đo và ngưỡng hiệu năng, nếu có, do nhóm phụ trách [OI-11](#oi-11) xác định trong kế hoạch đánh giá. |

Không cam kết SLA production, High Availability, mở rộng theo mô hình phân tán hoặc khôi phục Run dở dang sau sự cố.

[NFR-08](#nfr-08) hiện chưa có ngưỡng nghiệm thu định lượng. Không tự đặt ngưỡng khi [OI-11](#oi-11) chưa được nhóm chốt.

**Tài liệu thiết kế tham chiếu:**

- Giao diện theo FR-UI, FR-VER, FR-MON, FR-AI và FR-ACC.
- Hợp đồng Workflow, Node, Edge, Data Binding và mã nguồn Action Node theo Workflow & Node Specification.
- LLM Provider, bộ tiếp hợp và kiến trúc theo SDD.
- Cấu trúc lưu trữ theo ERD.
- Giao diện ứng dụng, request/response và hợp đồng lỗi theo API Specification nếu hệ thống sử dụng HTTP API.

SRS không quy định framework, endpoint, cấu trúc lưu trữ vật lý hoặc thuật toán của Execution Engine.

<a id="section-6"></a>

# 6. Truy vết yêu cầu

<a id="section-6-1"></a>

## 6.1. Đối chiếu Scope và SRS

| Phạm vi trong Scope.md | Yêu cầu SRS tương ứng |
|---|---|
| Quản lý tài khoản | [FR-ACC-01](#fr-acc-01)–[FR-ACC-06](#fr-acc-06), [BR-12](#br-12), [BR-13](#br-13), [BR-14](#br-14). |
| SOP Analysis | [OI-01](#oi-01); SOP Analysis Document. |
| Quản lý Workflow | [FR-WM-01](#fr-wm-01)–[FR-WM-02](#fr-wm-02)–[FR-WM-03](#fr-wm-03)–[FR-WM-04](#fr-wm-04)–[FR-WM-05](#fr-wm-05)–[FR-WM-07](#fr-wm-07). |
| Quản lý Version | [FR-VER-01](#fr-ver-01)–[FR-VER-02](#fr-ver-02)–[FR-VER-03](#fr-ver-03)–[FR-VER-04](#fr-ver-04)–[FR-VER-05](#fr-ver-05)–[FR-VER-06](#fr-ver-06). |
| Hệ thống Node | [FR-NODE-01](#fr-node-01)–[FR-NODE-02](#fr-node-02)–[FR-NODE-03](#fr-node-03)–[FR-NODE-04](#fr-node-04)–[FR-NODE-05](#fr-node-05)–[FR-NODE-06](#fr-node-06)–[FR-NODE-07](#fr-node-07)–[FR-NODE-08](#fr-node-08), [FR-NODE-10](#fr-node-10)–[FR-NODE-11](#fr-node-11)–[FR-NODE-12](#fr-node-12), [FR-CODE-01](#fr-code-01)–[FR-CODE-06](#fr-code-06). |
| Hệ thống Edge | [FR-EDGE-01](#fr-edge-01)–[FR-EDGE-02](#fr-edge-02)–[FR-EDGE-03](#fr-edge-03)–[FR-EDGE-04](#fr-edge-04)–[FR-EDGE-05](#fr-edge-05)–[FR-EDGE-06](#fr-edge-06). |
| Trình soạn thảo Workflow trực quan | [FR-UI-01](#fr-ui-01)–[FR-UI-02](#fr-ui-02)–[FR-UI-03](#fr-ui-03)–[FR-UI-04](#fr-ui-04)–[FR-UI-05](#fr-ui-05)–[FR-UI-06](#fr-ui-06)–[FR-UI-07](#fr-ui-07). |
| Kiểm tra tính hợp lệ | [FR-VAL-01](#fr-val-01)–[FR-VAL-02](#fr-val-02)–[FR-VAL-03](#fr-val-03)–[FR-VAL-04](#fr-val-04)–[FR-VAL-05](#fr-val-05)–[FR-VAL-06](#fr-val-06)–[FR-VAL-07](#fr-val-07)–[FR-VAL-08](#fr-val-08). |
| Execution Engine | [FR-EXEC-01](#fr-exec-01)–[FR-EXEC-02](#fr-exec-02)–[FR-EXEC-03](#fr-exec-03)–[FR-EXEC-04](#fr-exec-04)–[FR-EXEC-05](#fr-exec-05)–[FR-EXEC-06](#fr-exec-06)–[FR-EXEC-07](#fr-exec-07)–[FR-EXEC-08](#fr-exec-08)–[FR-EXEC-09](#fr-exec-09)–[FR-EXEC-10](#fr-exec-10). |
| Mã nguồn Action Node | [FR-CODE-01](#fr-code-01)–[FR-CODE-06](#fr-code-06), [FR-UI-04](#fr-ui-04), [FR-UI-06](#fr-ui-06), [FR-VAL-03](#fr-val-03), [FR-VAL-07](#fr-val-07), [FR-AI-03](#fr-ai-03)–[FR-AI-05](#fr-ai-05). |
| Tích hợp LLM | [FR-AI-01](#fr-ai-01)–[FR-AI-02](#fr-ai-02)–[FR-AI-03](#fr-ai-03)–[FR-AI-04](#fr-ai-04)–[FR-AI-05](#fr-ai-05)–[FR-AI-06](#fr-ai-06)–[FR-AI-07](#fr-ai-07)–[FR-AI-08](#fr-ai-08). |
| Theo dõi thực thi | [FR-MON-01](#fr-mon-01)–[FR-MON-02](#fr-mon-02)–[FR-MON-03](#fr-mon-03)–[FR-MON-04](#fr-mon-04)–[FR-MON-05](#fr-mon-05)–[FR-MON-06](#fr-mon-06). |
| Kiểm thử và đánh giá | AC, kiểm chứng NFR, [OI-11](#oi-11); Test Plan & Test Cases, Evaluation Plan, Test Results & Evaluation Report. |

<a id="section-6-2"></a>

## 6.2. Đối chiếu BR và FR

| Mã BR | FR liên quan |
|---|---|
| [BR-01](#br-01) | [FR-WM-07](#fr-wm-07), [FR-VAL-08](#fr-val-08), [FR-EXEC-10](#fr-exec-10). |
| [BR-02](#br-02) | [FR-NODE-01](#fr-node-01), [FR-NODE-02](#fr-node-02), [FR-EDGE-02](#fr-edge-02), [FR-EDGE-05](#fr-edge-05). |
| [BR-03](#br-03) | [FR-VER-04](#fr-ver-04), [FR-VAL-01](#fr-val-01), [FR-VAL-07](#fr-val-07). |
| [BR-05](#br-05) | [FR-VER-05](#fr-ver-05), [FR-VER-06](#fr-ver-06), [FR-EXEC-04](#fr-exec-04). |
| [BR-06](#br-06) | [FR-CODE-04](#fr-code-04), [FR-CODE-05](#fr-code-05), [FR-CODE-06](#fr-code-06), [FR-EXEC-09](#fr-exec-09). |
| [BR-07](#br-07) | [FR-EXEC-08](#fr-exec-08), [FR-MON-04](#fr-mon-04). |
| [BR-08](#br-08) | [FR-EXEC-05](#fr-exec-05). |
| [BR-09](#br-09) | [FR-AI-05](#fr-ai-05), [FR-AI-08](#fr-ai-08), [FR-UI-04](#fr-ui-04). |
| [BR-10](#br-10) | [FR-VER-01](#fr-ver-01), [FR-VER-03](#fr-ver-03), [FR-VER-06](#fr-ver-06), [FR-CODE-01](#fr-code-01). |
| [BR-11](#br-11) | [FR-WM-05](#fr-wm-05), [FR-EXEC-08](#fr-exec-08), [FR-MON-06](#fr-mon-06). |
| [BR-12](#br-12) | [FR-ACC-01](#fr-acc-01), [FR-ACC-02](#fr-acc-02), [FR-ACC-05](#fr-acc-05). |
| [BR-13](#br-13) | [FR-ACC-02](#fr-acc-02), [FR-ACC-03](#fr-acc-03), [FR-ACC-04](#fr-acc-04), [FR-ACC-06](#fr-acc-06). |
| [BR-14](#br-14) | [FR-ACC-06](#fr-acc-06), [FR-WM-01](#fr-wm-01), [FR-MON-06](#fr-mon-06). |

Các BR có hiệu lực tại [mục 2.3](#section-2-3). Bảng trên liên kết mỗi quy tắc với các FR triển khai hoặc kiểm chứng quy tắc đó.

<a id="section-6-3"></a>

## 6.3. Quy tắc duy trì mã định danh

- Khi xóa một mã yêu cầu hoặc tiêu chí, phải xóa theo tất cả tham chiếu tới mã đó trong các tài liệu liên quan.
- Không tái sử dụng mã đã Retired cho yêu cầu có ý nghĩa khác. Trong v0.11, nhóm FR-TOOL-01–FR-TOOL-06 và AC-TOOL-01–AC-TOOL-10 được Retired vì cơ chế Registered Tool không còn thuộc Scope Phase 1; AC-AI-07 được Retired vì chỉ kiểm tra Tool không khả dụng; DR-07 (Tool Definition) được Retired và thay bằng DR-13 (Action Node Source Code). OI-12 được giữ lại để truy vết lịch sử nhưng chuyển trạng thái Retired. Các yêu cầu mã nguồn Action Node sử dụng mã FR-CODE/AC-CODE mới.

<a id="section-6-4"></a>

## 6.4. Tổng số BR và kết quả rà soát bao phủ FR–AC

- Tổng số BR đang hiệu lực: **13**.
- Tổng số FR đang hiệu lực: **80**.
- Số FR có ít nhất một AC tham chiếu: **80/80**.
- Tổng số AC đang hiệu lực được định danh: **113**.
- Không còn FR nào thiếu tham chiếu AC.

Việc bao phủ được xác định theo hành vi mà AC kiểm chứng, không chỉ dựa trên việc có mã AC trong bảng FR. Một AC có thể dùng chung cho nhiều FR khi nội dung kiểm chứng đáp ứng đầy đủ từng yêu cầu.

Các AC có nội dung phụ thuộc [OI-08](#oi-08), [OI-09](#oi-09), [OI-13](#oi-13), [OI-14](#oi-14) hoặc [OI-16](#oi-16) phải được cụ thể hóa thành dữ liệu kiểm thử và bước kiểm thử sau khi nhóm chốt các quyết định tương ứng. Điều này không cho phép tự đặt cú pháp, giới hạn, thời hạn lưu giữ hoặc quy tắc thiết kế còn đang mở.

<a id="section-7"></a>

# 7. Nhật ký quyết định và vấn đề cần theo dõi

Trạng thái được sử dụng trong bảng:

- **Đã thống nhất:** Nhóm đã chọn phương án làm cơ sở hiện tại.
- **Chuyển sang thiết kế:** Yêu cầu hành vi đã xác định; chi tiết triển khai cần được chốt trong tài liệu thiết kế.
- **Đang mở:** Cần thêm dữ liệu trước khi quyết định; không tự đặt giá trị.
- **Đang thực hiện:** Nhóm đang xử lý vấn đề; kết quả chưa được chốt và không được tự suy diễn thành quyết định đã duyệt.

Bảng giữ các mã OI đã theo dõi và bổ sung OI-16; OI-12 được giữ để truy vết nhưng đã Retired. Toàn bộ nội dung cần được nhóm rà soát cùng tài liệu.

| Mã | Trạng thái | Quyết định / Công việc còn lại |
|---|---|---|
| <a id="oi-01"></a>OI-01 | Đã thống nhất | Chọn tập SOP từ Amazon SOP-Bench dựa trên phạm vi Phase 1 và khả năng của 6 loại Node, Action Node và Execution Engine được hỗ trợ. Không giới hạn lĩnh vực; không bắt buộc chọn toàn bộ benchmark. Nhóm xác định danh sách SOP cụ thể sau khi đối chiếu khả năng hệ thống; ghi rõ tiêu chí lựa chọn và các khoảng trống phát hiện được. Không tự mở rộng Scope để đáp ứng SOP ngoài khả năng hiện tại. Test cases và tiêu chí đánh giá thuộc [OI-11](#oi-11). |
| <a id="oi-02"></a>OI-02 | Đã thống nhất | Draft được lưu riêng; người dùng chủ động tạo ảnh chụp Version; khôi phục tạo Version mới và cập nhật Draft. [FR-WM-03](#fr-wm-03)/[FR-WM-04](#fr-wm-04), [FR-VER-01](#fr-ver-01)/[FR-VER-03](#fr-ver-03)/[FR-VER-06](#fr-ver-06). |
| <a id="oi-03"></a>OI-03 | Đã thống nhất | Xóa mềm; chặn Run mới và chỉnh sửa; hủy Run còn Running và bảo toàn Version/lịch sử, kể cả lịch sử Run bị hủy. [BR-11](#br-11). [FR-WM-05](#fr-wm-05), [FR-MON-06](#fr-mon-06). Chi tiết lưu giữ dữ liệu thuộc [OI-13](#oi-13). |
| <a id="oi-04"></a>OI-04 | Đã thống nhất | Manual Trigger; đúng một Trigger; có thể có nhiều Output; mỗi Run kết thúc một lần. Không chạy Workflow thiếu đường kết thúc hoặc có Node thực thi không thể tiếp cận. [FR-NODE-06](#fr-node-06)/[FR-NODE-07](#fr-node-07), [FR-VAL-02](#fr-val-02)/[FR-VAL-04](#fr-val-04). |
| <a id="oi-05"></a>OI-05 | Đã thống nhất | If/Else; hỗ trợ bằng/khác, so sánh số, AND/OR/NOT và kiểm tra Null; không yêu cầu Switch hoặc so khớp chuỗi nâng cao. [FR-NODE-08](#fr-node-08). |
| <a id="oi-06"></a>OI-06 | Đã thống nhất | For Each tuần tự, cung cấp phần tử hiện tại và hỗ trợ tích lũy bằng Transform; áp dụng giới hạn hữu hạn. Không yêu cầu While hoặc vòng lặp lồng nhau. [FR-NODE-10](#fr-node-10)/[FR-NODE-12](#fr-node-12), [FR-EXEC-04](#fr-exec-04)/[FR-EXEC-09](#fr-exec-09). |
| <a id="oi-07"></a>OI-07 | Đã thống nhất | Không có Error Handling Node độc lập. Engine xử lý lỗi theo [FR-EXEC-06](#fr-exec-06)/[FR-EXEC-07](#fr-exec-07)/[FR-EXEC-08](#fr-exec-08)/[FR-EXEC-09](#fr-exec-09): đi nhánh lỗi nếu hợp lệ, nếu không thì dừng an toàn. Không tự động thử lại hoặc hoàn tác. Cấu hình nhánh lỗi, loại Node nào hỗ trợ nhánh lỗi và cách biểu diễn/truyền lỗi thuộc Workflow & Node Specification; không tự thêm loại Node. |
| <a id="oi-08"></a>OI-08 | Chuyển sang thiết kế | Đã thống nhất bỏ Extract Value Node: Data Binding chỉ đọc; Transform gán hoặc cập nhật biến; Execution Context lưu dữ liệu riêng theo Run ([FR-NODE-05](#fr-node-05)/[FR-NODE-12](#fr-node-12), [FR-EDGE-04](#fr-edge-04), [FR-EXEC-03](#fr-exec-03)/[FR-EXEC-04](#fr-exec-04), [DR-06](#dr-06)). Cần chốt cú pháp binding/gán, phép biến đổi, tương thích/chuyển kiểu, Null/Missing, phạm vi biến Loop và tham chiếu output qua các lượt trong Workflow & Node Specification. |
| <a id="oi-09"></a>OI-09 | Chuyển sang thiết kế | Đã xác định Running/Completed/Failed/Cancelled, giới hạn thời gian Run, thời gian/tài nguyên thực thi Action Node, giới hạn Loop và xử lý lỗi theo [FR-EXEC-08](#fr-exec-08)/[FR-EXEC-09](#fr-exec-09)/[FR-CODE-06](#fr-code-06). Cần chốt giá trị hữu hạn, cấu hình giới hạn và cơ chế dừng trong SDD; dừng do timeout/giới hạn không bảo đảm hoàn tác tác động đã hoàn thành. |
| <a id="oi-10"></a>OI-10 | Đã thống nhất | Bản thử nghiệm đầu cuối phải sử dụng ít nhất một LLM Provider, nhận đầu vào văn bản và cho phép xem xét trong trình soạn thảo trước khi chạy. [FR-AI-01](#fr-ai-01)–[FR-AI-02](#fr-ai-02)–[FR-AI-03](#fr-ai-03)–[FR-AI-04](#fr-ai-04)–[FR-AI-05](#fr-ai-05)–[FR-AI-06](#fr-ai-06)–[FR-AI-07](#fr-ai-07)–[FR-AI-08](#fr-ai-08). Provider cụ thể thuộc SDD. |
| <a id="oi-11"></a>OI-11 | Đang thực hiện | Nhóm phụ trách đang xây dựng kế hoạch kiểm thử/đánh giá và tự xác định phương pháp, dữ liệu, metric, rubric, cách tổ chức thử nghiệm, ngưỡng và tiêu chí nghiệm thu phù hợp với Scope. Ghi kết quả trong Test Plan/Evaluation Plan và báo cáo tương ứng. SRS không áp đặt quy trình hoặc công thức đánh giá của v0.3.2. Chưa chốt các giá trị hoặc tiêu chí cuối cùng. Yêu cầu phần mềm vẫn theo SRS (AC, [NFR-08](#nfr-08)). |
| <a id="oi-12"></a>OI-12 | Retired | Nội dung đăng ký và sử dụng Registered Tool không còn thuộc Scope Phase 1 v1.4. Không duy trì Tool Registry, Tool Catalog hoặc Tool Node; các mã FR-TOOL-01–06 và AC-TOOL-01–10 được Retired. Thay thế bằng hợp đồng mã nguồn Action Node tại [FR-CODE-01](#fr-code-01)–[FR-CODE-06](#fr-code-06). |
| <a id="oi-13"></a>OI-13 | Chuyển sang thiết kế | Lưu Run/Node Execution, Version, input/output/error theo [DR-08](#dr-08)/[DR-09](#dr-09) và [FR-MON-06](#fr-mon-06); không lưu secrets. Cần chốt thời hạn lưu giữ, giới hạn dung lượng và chính sách che dữ liệu nhạy cảm trong tài liệu thiết kế. |
| <a id="oi-14"></a>OI-14 | Chuyển sang thiết kế | Thực thi tuần tự, nhánh loại trừ nhau và hội tụ nhánh không cần Merge Node; không thực thi song song. [FR-EDGE-03](#fr-edge-03), [FR-EXEC-05](#fr-exec-05). Cần chốt số Edge vào/ra theo loại, back-edge của Loop, cách hội tụ, biểu diễn nhánh lỗi và truy cập output từ nhánh chưa chạy trong Workflow & Node Specification. |
| <a id="oi-15"></a>OI-15 | Đã thống nhất | Chỉ sinh Workflow và mã nguồn Action Node bằng LLM ở giai đoạn tạo Workflow; không yêu cầu LLM Invocation trong lúc chạy hoặc LLM Node độc lập. Không gọi LLM để sinh/thay đổi mã nguồn trong khi Workflow đang thực thi. [FR-AI-02](#fr-ai-02)/[FR-AI-08](#fr-ai-08). |
| <a id="oi-16"></a>OI-16 | Chuyển sang thiết kế | Chốt ngôn ngữ lập trình, runtime, công nghệ cách ly và ranh giới quyền truy cập cho Action Node trong SDD. Các lựa chọn phải đáp ứng yêu cầu kiểm tra cú pháp, cách ly, không gọi API bên ngoài, truyền input qua Data Binding, trả output JSON và giới hạn tài nguyên tại [FR-CODE-02](#fr-code-02)–[FR-CODE-06](#fr-code-06). SRS không chọn trước ngôn ngữ hoặc công nghệ sandbox. |

<a id="section-8"></a>

# 8. Lịch sử phiên bản

| Phiên bản | Nội dung thay đổi | Trạng thái |
|---|---|---|
| 0.1 | SRS ban đầu được xây dựng từ Scope.md v1.0. | Bản dự thảo |
| 0.2 | Làm rõ luồng Node/Data, hợp đồng Tool, khả năng tái sử dụng Workflow do LLM sinh, ngữ nghĩa thực thi và đánh giá SOP. | Bản dự thảo |
| 0.3 | Tiếp nhận các đề xuất trước đó; rút gọn cách diễn đạt, giữ mã yêu cầu/AC, tích hợp quyết định OI và hợp nhất tham chiếu đánh giá/thiết kế. Scope và 8 loại Node chưa thay đổi. | Bản dự thảo — Chờ nhóm duyệt |
| 0.3.1 | Thống nhất [OI-01](#oi-01) theo hướng chọn toàn bộ Amazon SOP-Bench; đánh dấu [OI-11](#oi-11) đang thực hiện; đồng bộ tham chiếu đánh giá. Không thay đổi Node hoặc yêu cầu chức năng. | Bản dự thảo — Chờ nhóm duyệt |
| 0.3.2 | Điều chỉnh [OI-01](#oi-01): chọn SOP theo phạm vi Phase 1 và khả năng được hỗ trợ; đồng bộ tham chiếu đánh giá. [OI-11](#oi-11) và yêu cầu Node không thay đổi. | Bản dự thảo — Chờ nhóm duyệt |
| 0.4 | Loại bỏ Extract Value và Error Handling khỏi danh mục Node độc lập; chuyển việc gán biến, binding và xử lý lỗi sang các thành phần phù hợp; loại bỏ [mục 7](#section-7) và các mã EV cũ; cập nhật Scope và tạo tài liệu Overview không mang tính quy phạm. | Bản dự thảo — Chờ nhóm duyệt |
| 0.5 | Chuyển toàn bộ tài liệu sang tiếng Việt; bỏ mục Business & Workflow Rules độc lập và chuyển nội dung [BR-01](#br-01)–[BR-10](#br-10) vào các FR tương ứng; trình bày riêng từng FR theo mẫu thuộc tính thống nhất; giữ nguyên mã FR, AC, DR, NFR và OI; cập nhật số thứ tự các mục. Không chủ ý thay đổi phạm vi hoặc hành vi đã quy định ở v0.4. | Bản dự thảo — Chờ nhóm duyệt |
| 0.6 | Rà soát bao phủ FR–AC; bổ sung và làm rõ AC cho các hành vi chưa được kiểm chứng đầy đủ; cập nhật tham chiếu AC tại từng FR; bổ sung bảng tổng kết bao phủ; thêm mục lục, điểm neo và liên kết nội bộ giữa các mã định danh để hỗ trợ điều hướng. Không thay đổi phạm vi, ý nghĩa yêu cầu, thiết kế đã thống nhất hoặc các quyết định OI còn mở. | Bản dự thảo — Chờ nhóm duyệt |
| 0.7 | Khôi phục BR-01–BR-10 thành mục quy tắc nghiệp vụ và Workflow có hiệu lực; giữ mã và liên kết FR. | Bản dự thảo — Chờ nhóm duyệt |
| 0.8 | Bỏ BR-04 khỏi danh sách quy tắc đang hiệu lực, giữ hành vi Control Flow và Data Binding trong FR. Thêm BR-11 về bảo toàn Version, lịch sử và hủy Run đang chạy khi xóa mềm Workflow. | Bản dự thảo — Chờ nhóm duyệt |
| 0.9 | Bỏ mục 6.4, áp dụng xóa tham chiếu khi xóa mã, bổ sung yêu cầu tài khoản và tên cho các AC. | Bản dự thảo — Chờ nhóm duyệt |
| 0.10 | Bỏ yêu cầu khai báo dữ liệu ở cấp Workflow và tiêu chí riêng tương ứng, bỏ khai báo schema đầu vào/đầu ra khỏi Workflow Definition, đánh lại mục 6.4 và bổ sung tổng số BR. | Bản dự thảo — Chờ nhóm duyệt |
| 0.11 | Đồng bộ Scope v1.4: thay mô hình Registered Tool bằng Action Node có mã nguồn do người dùng viết/chỉnh sửa hoặc LLM sinh; bổ sung hợp đồng Data Binding/JSON output, lưu mã nguồn theo Workflow Definition và Version, kiểm tra cú pháp, cách ly, giới hạn tài nguyên, xử lý lỗi, giao diện chỉnh sửa và truy vết. Retire FR-TOOL/AC-TOOL và OI-12; cập nhật FR/AC, DR, NFR, OI và bảng truy vết. Không chọn ngôn ngữ hoặc công nghệ sandbox trong SRS. | Bản dự thảo — Chờ nhóm duyệt |

---

_Kết thúc tài liệu Đặc tả yêu cầu phần mềm._