# GENIE — SOFTWARE REQUIREMENTS SPECIFICATION (SRS)

**Phase:** Phase 1 — Workflow Foundation  
**Version:** 0.4  
**Status:** Approved  
**Baseline:** [`Scope_v1.1.md`](Scope_v1.1.md) (bản cập nhật từ Scope v1.0 đã Approved), `SRS_v0.3.2.md` và các quyết định cập nhật ngày 27/12/2026.
**Document role:** Bản đặc tả chi tiết — Single Source of Truth cho yêu cầu phần mềm; [`SRS_Overview.md`](SRS_Overview.md) chỉ là bản tóm tắt dẫn xuất.

## 1. Introduction

Genie là hệ thống domain-agnostic cho phép xây dựng workflow thủ công hoặc sinh workflow từ SOP/yêu cầu bằng ngôn ngữ tự nhiên bằng LLM, sau đó chỉnh sửa, lưu phiên bản, validate, thực thi và theo dõi kết quả. Phase 1 xây dựng nền tảng thực thi với tập node/tool giới hạn.

**Scope:** Tuân theo `Scope_v1.1.md`, bao gồm toàn bộ Out of Scope. Chỉ hỗ trợ 6 loại node: Trigger / Start, Output, Conditional / Control, Loop, Tool / Action và Transformation / Mapping (FR-NODE-06/07/08/10/11/12). Extract Value và Error Handling không còn là loại node độc lập; khả năng đọc dữ liệu, ghi biến và xử lý lỗi vẫn thuộc phạm vi. Integration, Database, File & Document, Merge, Human Interaction và LLM không phải các loại node độc lập của Phase 1. Không thực thi code tùy ý, không parallel/distributed execution, không sub-workflow.

**References:** [Amazon SOP-Bench](https://huggingface.co/datasets/amazon/sop-bench/tree/main), [Order Fulfillment](https://huggingface.co/datasets/amazon/sop-bench/blob/main/data/order_fulfillment/sop.txt), [Customer Service](https://huggingface.co/datasets/amazon/sop-bench/blob/main/data/customer_service/sop.txt). SOP-Bench dùng để kiểm chứng và làm rõ yêu cầu, không áp đặt định dạng hoặc công nghệ triển khai Genie. Chọn tập SOP từ Amazon SOP-Bench dựa trên phạm vi và khả năng được hỗ trợ trong Phase 1 (OI-01); không yêu cầu bao phủ toàn bộ benchmark. Kế hoạch kiểm thử và đánh giá đang được xây dựng (OI-11).

### 1.1. Reading rules

- BR (Business Rules), FR (Functional Requirements), DR (Data Requirements) và NFR (Non-functional Requirements) đang hiệu lực là yêu cầu bắt buộc, trừ phần được đánh dấu chưa chốt. ID đã Retired không còn là yêu cầu độc lập và không được tái sử dụng. AC (Acceptance Criteria) là tiêu chí kiểm chứng, không phải kết quả test đã thực hiện. OI là Decision Log.
- Các quyết định ở mục 8 là baseline của bản hiện tại, không đồng nghĩa cả nhóm đã chính thức approve tài liệu. SRS chi tiết là nguồn tham chiếu duy nhất cho yêu cầu phần mềm; Overview chỉ dùng để đọc nhanh. Nếu Overview khác SRS, ưu tiên SRS và đồng bộ Overview sau khi sửa SRS. Nếu SRS mâu thuẫn với Scope đã thống nhất, đưa ra review thay vì tự mở rộng phạm vi.
- “Phải” là bắt buộc; “không được” là ràng buộc; “không yêu cầu” là ngoài mức nghiệm thu bắt buộc, không được tự suy diễn thành chức năng cần triển khai. “Nếu xác định được trước khi chạy” phân biệt static validation với runtime validation, không miễn kiểm tra runtime.
- Thành viên và agent phải đọc các FR/BR/DR/NFR và AC liên quan trong SRS chi tiết trước khi thiết kế, triển khai hoặc viết test; phải tham chiếu ID. Không tự thêm node, chức năng hoặc giá trị cho các quyết định chưa chốt. SDD, Workflow & Node Specification, ERD và API Specification phải tuân theo SRS; nếu mâu thuẫn, ghi nhận và yêu cầu thống nhất trước khi thay đổi baseline.

### 1.2. Terminology

| Term                               | Meaning                                                                                                                                                                    |
| ---------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Workflow definition                | Định nghĩa node, edge, input/output, variables và configuration của một workflow.                                                                                          |
| Draft / Version                    | Draft là bản chỉnh sửa có thể lưu; Version là snapshot đã lưu, không thay đổi.                                                                                             |
| Run / Node execution               | Một lần thực thi version cụ thể / một lượt thực thi node trong run đó.                                                                                                     |
| Control Flow / Data Binding        | Luồng quyết định node được chạy / đọc và ánh xạ dữ liệu tới input đích, không ghi biến và không kích hoạt node.                                                            |
| Workflow variable                  | Biến được khai báo trong definition, có giá trị riêng trong mỗi run; Transformation / Mapping là loại node được phép gán/cập nhật biến theo cấu hình.                      |
| Error branch                       | Luồng điều khiển dành cho lỗi runtime, được cấu hình từ node có hỗ trợ nhánh lỗi tới node thuộc catalog hiện hành; Engine điều phối, không yêu cầu node xử lý lỗi độc lập. |
| Execution Context                  | Input, variables, node outputs và trạng thái riêng của một run.                                                                                                            |
| Execution Status / Business Result | Trạng thái thực thi kỹ thuật / kết quả nghiệp vụ do workflow trả về.                                                                                                       |
| Registered Tool                    | Tool có definition và implementation được đăng ký, cho phép thực thi.                                                                                                      |

## 2. Overall Description

| Actor / External System | Responsibility                                                         |
| ----------------------- | ---------------------------------------------------------------------- |
| Workflow Author         | Tạo, sửa, lưu, quản lý version, validate và yêu cầu LLM sinh workflow. |
| Workflow Operator       | Chọn version, nhập dữ liệu, chạy và xem kết quả/lịch sử.               |
| Tool Maintainer         | Đăng ký, duy trì tool (có thể là developer).                           |
| LLM Provider            | Nhận mô tả nghiệp vụ và catalog, trả đề xuất workflow.                 |
| Registered Tool         | Thực hiện tác vụ theo input, trả result hoặc error.                    |

Đây là vai trò chức năng, không yêu cầu account management/RBAC. Một người có thể đảm nhiệm nhiều vai trò. Phụ thuộc: SOP và dữ liệu kiểm thử phù hợp Scope, registered/mock tools và ít nhất một LLM provider hoặc môi trường chạy LLM.

| Use Case | Description                                  |
| -------- | -------------------------------------------- |
| UC-01    | Tạo, sửa workflow thủ công.                  |
| UC-02    | Lưu, xem và restore version.                 |
| UC-03    | Validate workflow.                           |
| UC-04    | Chọn version, nhập input và chạy.            |
| UC-05    | Xem trạng thái, kết quả, lỗi và lịch sử.     |
| UC-06    | Sinh workflow bằng LLM, review và chỉnh sửa. |
| UC-07    | Đăng ký và sử dụng tool.                     |

## 3. Business & Workflow Rules

| ID    | Rule                                                                                                                                          |
| ----- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| BR-01 | Workflow thủ công và workflow do LLM sinh dùng chung definition, validation rules và execution semantics.                                     |
| BR-02 | Node phải thuộc loại được hỗ trợ; edge chỉ kết nối node hợp lệ trong cùng workflow.                                                           |
| BR-03 | Chỉ version và workflow input hợp lệ mới được thực thi nghiệp vụ.                                                                             |
| BR-04 | Control Flow quyết định thứ tự thực thi; Data Binding chỉ đọc/ánh xạ dữ liệu; không ghi biến, không tự kích hoạt node hoặc làm node chạy lại. |
| BR-05 | Mỗi run gắn với version đã chọn và có Execution Context riêng; một version có thể chạy nhiều lần với input khác nhau.                         |
| BR-06 | Chỉ gọi registered tools được phép; không thực thi code tùy ý.                                                                                |
| BR-07 | Execution Status độc lập với Business Result: kết quả nghiệp vụ từ chối vẫn có thể là Completed; lỗi thực thi chưa xử lý phải là Failed.      |
| BR-08 | Các node trong một run thực thi tuần tự; không parallel/distributed execution.                                                                |
| BR-09 | Người dùng phải review workflow do LLM sinh và chủ động yêu cầu chạy; generation không tự thực thi nghiệp vụ.                                 |
| BR-10 | Version đã lưu là snapshot bất biến; lưu chỉnh sửa thành version mới hoặc restore không ghi đè version cũ.                                    |

## 4. Functional Requirements

### 4.1. Workflow Management (WM)

| ID       | Requirement                                                                                                                                                                                       |
| -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| FR-WM-01 | Tạo workflow với định danh, thông tin mô tả và definition ban đầu.                                                                                                                                |
| FR-WM-02 | Xem danh sách workflow hoạt động và mở chi tiết workflow.                                                                                                                                         |
| FR-WM-03 | Chỉnh sửa thông tin, node, edge và configuration trong Draft.                                                                                                                                     |
| FR-WM-04 | Lưu và mở lại Draft, kể cả Draft chưa hợp lệ; bảo toàn thông tin, cấu trúc và configuration.                                                                                                      |
| FR-WM-05 | Soft delete workflow: ẩn khỏi danh sách hoạt động, chặn run mới và chỉnh sửa; không thay đổi run đang thực thi; bảo toàn versions và execution history để tra cứu. ID không tồn tại phải báo lỗi. |
| FR-WM-06 | Khai báo workflow input, output và variables trong definition, gồm kiểu dữ liệu, thông tin bắt buộc và giá trị khởi tạo của biến nếu được cấu hình; các khai báo thuộc snapshot version.          |
| FR-WM-07 | Editor, LLM Integration, Validator và Engine dùng mô hình chung theo BR-01.                                                                                                                       |

**Acceptance Criteria**

- AC-WM-01: Lưu Draft và mở lại phải giữ nguyên thông tin, node, edge và configuration.
- AC-WM-02: Sửa và lưu Draft phải mở lại được nội dung mới; version cũ không đổi.
- AC-WM-03: Xóa workflow phải ẩn khỏi danh sách hoạt động, chặn run mới và giữ lịch sử; ID không tồn tại báo lỗi.
- AC-WM-04: Workflow do LLM sinh mở được trong cùng editor và dùng cùng validator như workflow thủ công.

### 4.2. Workflow Version Management (VER)

| ID        | Requirement                                                                                                                                                                                            |
| --------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| FR-VER-01 | Cho phép người dùng chủ động lưu Draft thành version có định danh riêng; version là snapshot theo BR-10. Lưu Draft không tự tạo version. Việc lưu version không đồng nghĩa version đã pass validation. |
| FR-VER-02 | Xem lịch sử và nội dung từng version.                                                                                                                                                                  |
| FR-VER-03 | Restore version đã lưu phải tạo version mới có nội dung tương ứng version nguồn và cập nhật Draft theo nội dung đó; giữ nguyên lịch sử.                                                                |
| FR-VER-04 | Chọn chạy version cụ thể mà không cần restore; kiểm tra tính hợp lệ trước khi chạy (FR-VAL-01, 07).                                                                                                    |
| FR-VER-05 | Mỗi run ghi nhận ID version thực tế được dùng.                                                                                                                                                         |
| FR-VER-06 | Chỉnh sửa/restore không thay đổi version đã lưu hoặc definition của run đang thực thi.                                                                                                                 |

**Acceptance Criteria**

- AC-VER-01: Lưu V1, V2 khác nội dung; lịch sử trả đúng từng snapshot.
- AC-VER-02: Restore V1 khi có V2 phải tạo V3 mang nội dung V1, giữ nguyên V1/V2.
- AC-VER-03: Chọn chạy V1 khi V2 là version mới nhất phải dùng đúng logic và ID V1.
- AC-VER-04: Version không tồn tại hoặc thuộc workflow khác phải bị từ chối và báo lỗi.
- AC-VER-05: Sửa Draft hoặc tạo version mới khi V1 đang chạy không làm thay đổi logic còn lại của run V1.

### 4.3. Node System (NODE)

| ID         | Requirement                                                                                                                                                                                                                       |
| ---------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| FR-NODE-01 | Node Catalog cung cấp đúng 6 loại node đang hiệu lực (FR-NODE-06/07/08/10/11/12), mô tả, input/output và configuration cho người dùng và LLM; không cung cấp Extract Value hoặc Error Handling Node.                              |
| FR-NODE-02 | Mỗi node có ID, loại và configuration riêng; cho phép nhiều node cùng loại nếu không trái quy tắc của loại node.                                                                                                                  |
| FR-NODE-03 | Mỗi loại node định nghĩa input/output, configuration, quy tắc kết nối và hành vi thực thi.                                                                                                                                        |
| FR-NODE-04 | Node System cung cấp hợp đồng chung cho Validator và Engine kiểm tra, thực thi các loại node đã đăng ký.                                                                                                                          |
| FR-NODE-05 | Node nhận đồng thời workflow input, variables và output khả dụng của nhiều node đã chạy trong cùng run, kể cả node không liền kề; truy xuất được trường lồng nhau thông qua Data Binding (FR-EDGE-04), không cần node trung gian. |

Mỗi loại node sau phải cấu hình được trên editor, biểu diễn được trong definition, validate và thực thi được. Input/output dưới đây là hành vi logic, không phải schema kỹ thuật.

| ID         | Node                     | Required behavior                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| ---------- | ------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| FR-NODE-06 | Trigger / Start          | Manual Trigger nhận yêu cầu chạy và workflow input, cung cấp input cho run. Mỗi workflow hợp lệ để thực thi có đúng một Start Node.                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| FR-NODE-07 | Output                   | Đọc dữ liệu được binding, trả Business Result có cấu trúc và kết thúc run. Cho phép nhiều Output ở các nhánh khác nhau; mỗi run chỉ kết thúc một lần (tại một Output hoặc do lỗi không xử lý được).                                                                                                                                                                                                                                                                                                                                                                                                |
| FR-NODE-08 | Conditional / Control    | If/Else đánh giá điều kiện và chọn đúng một nhánh True/False. Hỗ trợ so sánh bằng/khác, so sánh số, AND/OR/NOT và kiểm tra null. Không yêu cầu Switch hoặc string matching nâng cao.                                                                                                                                                                                                                                                                                                                                                                                                               |
| FR-NODE-10 | Loop                     | For Each thực thi loop body tuần tự cho từng phần tử collection; cung cấp phần tử hiện tại, cho phép Transformation / Mapping trong loop body đọc và cập nhật biến tích lũy qua các lượt theo FR-NODE-12 và FR-EXEC-04; sau khi duyệt xong (kể cả rỗng) đi tiếp luồng kết thúc loop. Tuân thủ giới hạn FR-EXEC-09. Không yêu cầu While hoặc nested loop.                                                                                                                                                                                                                                           |
| FR-NODE-11 | Tool / Action            | Gọi registered tool với tham số hợp lệ, trả business result hoặc execution error theo tool contract.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| FR-NODE-12 | Transformation / Mapping | Chuyển đổi kiểu, ánh xạ hoặc tổng hợp dữ liệu từ một hoặc nhiều nguồn khả dụng theo cấu hình; hỗ trợ gán trực tiếp giá trị đã đọc hoặc kết quả biến đổi vào biến đã khai báo. Chỉ ghi biến khi cấu hình chỉ rõ biến đích; có thể gán lần đầu hoặc ghi đè giá trị hiện tại. Kiểm tra giá trị tương thích kiểu biến trước khi ghi; node thất bại không được ghi kết quả lỗi như một giá trị thành công. Nếu không cấu hình ghi biến, node chỉ tạo output. Chỉ dùng các phép biến đổi được hỗ trợ, gồm tối thiểu phép cộng số để đáp ứng tích lũy trong loop (AC-NODE-13); không thực thi code tùy ý. |

**Acceptance Criteria**

| ID         | Expected behavior                                                                                                                                                                                                                                                               |
| ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| AC-NODE-01 | Catalog hiển thị đúng 6 loại node hiện hành và thông tin cấu hình; không cung cấp hai loại node đã loại bỏ.                                                                                                                                                                     |
| AC-NODE-02 | Manual run với input hợp lệ: input khả dụng cho node tiếp theo.                                                                                                                                                                                                                 |
| AC-NODE-03 | Đến Output: trả đúng kết quả đã cấu hình và kết thúc run.                                                                                                                                                                                                                       |
| AC-NODE-04 | Điều kiện `amount > 100`: 150 chạy True, 50 chạy False; nhánh còn lại không chạy.                                                                                                                                                                                               |
| AC-NODE-05 | Binding trực tiếp `customer.name` từ output có cấu trúc vào input node sau phải nhận đúng giá trị, không cần Extract Value và không thay đổi biến. Nếu Transformation / Mapping được cấu hình gán cùng giá trị vào biến đã khai báo, biến có đúng giá trị và node sau đọc được. |
| AC-NODE-06 | For Each chạy đúng số phần tử; collection rỗng chạy 0 lượt; cả hai tiếp tục luồng kết thúc loop.                                                                                                                                                                                |
| AC-NODE-07 | Tool cộng nhận đúng tham số 2, 3 và trả 5.                                                                                                                                                                                                                                      |
| AC-NODE-08 | Mapping `name` sang `fullName` bảo toàn giá trị theo cấu hình.                                                                                                                                                                                                                  |
| AC-NODE-09 | Tool lỗi: Engine ghi nhận lỗi, thực thi nhánh lỗi hợp lệ nếu được cấu hình, nếu không thì run Failed; không cần Error Handling Node (AC-EXEC-05/10).                                                                                                                            |
| AC-NODE-10 | Thiếu input bắt buộc hoặc sai kiểu: báo lỗi trước tác vụ, tại static validation nếu xác định được, nếu không tại runtime.                                                                                                                                                       |
| AC-NODE-11 | Hai nhánh đến hai Output khác nhau: mỗi run chỉ trả object từ Output được chọn.                                                                                                                                                                                                 |
| AC-NODE-12 | `isActive AND amount > 100` chỉ chọn True khi cả hai điều kiện đúng.                                                                                                                                                                                                            |
| AC-NODE-13 | For Each `[1, 2, 3]` với biến total khởi tạo 0 và Transformation / Mapping cập nhật total qua mỗi lượt phải lần lượt cho 1, 3, 6; Output nhận 6. Run khác bắt đầu lại từ 0; collection rỗng giữ total = 0.                                                                      |
| AC-NODE-14 | Transformation / Mapping không cấu hình biến đích chỉ tạo output, không thay đổi biến; cấu hình ghi đè biến hợp lệ phải cập nhật giá trị, còn gán sai kiểu/biến chưa khai báo phải bị từ chối trước khi ghi.                                                                    |

### 4.4. Edge System (EDGE)

| ID         | Requirement                                                                                                                                                                                                                                                    |
| ---------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| FR-EDGE-01 | Tạo, xóa edge giữa các node cùng workflow.                                                                                                                                                                                                                     |
| FR-EDGE-02 | Mỗi edge xác định node nguồn, node đích và thông tin kết nối.                                                                                                                                                                                                  |
| FR-EDGE-03 | Control Flow hỗ trợ tuần tự, phân nhánh loại trừ nhau, hội tụ các nhánh loại trừ nhau và loop theo FR-NODE-08/10; hỗ trợ nhánh lỗi theo FR-EXEC-07. Nhánh thành công và nhánh lỗi của cùng một lượt node không được cùng kích hoạt.                            |
| FR-EDGE-04 | Data Binding đọc và ánh xạ input đích từ một hoặc nhiều nguồn khả dụng theo FR-NODE-05, gồm giá trị lồng nhau trong Object và dữ liệu Array theo khả năng truy cập được đặc tả; không ghi/cập nhật biến, sửa output nguồn hoặc quyết định thứ tự chạy (BR-04). |
| FR-EDGE-05 | Kiểm tra tính tương thích và hợp lệ của kết nối theo quy tắc node/workflow.                                                                                                                                                                                    |
| FR-EDGE-06 | Khi xóa node/edge, phát hiện kết nối và tham chiếu bị ảnh hưởng; chặn thực thi nếu còn tham chiếu không hợp lệ.                                                                                                                                                |

**Acceptance Criteria**

- AC-EDGE-01: Kết nối hợp lệ được lưu; khi chạy, control và data đi đúng cấu hình.
- AC-EDGE-02: Edge trỏ tới node không tồn tại hoặc kết nối không tương thích bị validator từ chối.
- AC-EDGE-03: Xóa node được tham chiếu phải chặn run nếu còn edge/binding không hợp lệ.
- AC-EDGE-04: Data binding không làm nhánh chưa được chọn thực thi.
- AC-EDGE-05: Start → A → B → C: C nhận đồng thời workflow input, output A/B và biến; đúng từng giá trị, không chạy lại A/B.
- AC-EDGE-06: Output bắt buộc từ nhánh chưa chạy không khả dụng: báo lỗi nếu không có cách xử lý hợp lệ; không lấy dữ liệu từ run khác.

### 4.5. Visual Workflow Builder (UI)

| ID       | Requirement                                                                                                                                 |
| -------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| FR-UI-01 | Hiển thị node và edge trực quan.                                                                                                            |
| FR-UI-02 | Thêm node từ catalog, di chuyển và xóa node.                                                                                                |
| FR-UI-03 | Tạo, xóa kết nối giữa node.                                                                                                                 |
| FR-UI-04 | Xem, sửa configuration và input binding của node; cấu hình biến đích cho Transformation / Mapping và hành vi/nhánh lỗi tại các node hỗ trợ. |
| FR-UI-05 | Lưu Draft/version, quản lý version, yêu cầu validation và chạy version với input qua UI.                                                    |
| FR-UI-06 | Hiển thị, chỉnh sửa workflow do LLM sinh trên cùng editor.                                                                                  |
| FR-UI-07 | Hiển thị lỗi validation và thông tin execution gắn với workflow/node liên quan.                                                             |

**Acceptance Criteria**

- AC-UI-01: Tạo, cấu hình, nối Start → Tool → Output; lưu version, validate và chạy được qua UI.
- AC-UI-02: Workflow do LLM sinh hiển thị node/edge; sửa và lưu được configuration.
- AC-UI-03: Validate node thiếu cấu hình: UI chỉ rõ node và lỗi; không thực thi nghiệp vụ.

### 4.6. Workflow Validation (VAL)

| ID        | Requirement                                                                                                                                                                                                                                                                     |
| --------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| FR-VAL-01 | Cho phép validate Draft/version theo yêu cầu; tự validate lại version được chọn trước mỗi run.                                                                                                                                                                                  |
| FR-VAL-02 | Kiểm tra ID, loại node, edge, đúng một Start và có Output hợp lệ theo FR-NODE-06/07.                                                                                                                                                                                            |
| FR-VAL-03 | Kiểm tra configuration bắt buộc, kiểu dữ liệu, tương thích input/output và cấu hình gán biến trong phạm vi xác định tĩnh được.                                                                                                                                                  |
| FR-VAL-04 | Kiểm tra nhánh (kể cả nhánh lỗi), loop và đường đi: node thực thi phải tiếp cận được từ Start; không có chu trình ngoài Loop được hỗ trợ; mọi đường đi phải có khả năng kết thúc hợp lệ. Nhánh lỗi phải trỏ tới node và kết nối hợp lệ, không yêu cầu loại Error Handling Node. |
| FR-VAL-05 | Kiểm tra variable/data binding/tool reference: từ chối tham chiếu không tồn tại hoặc chắc chắn không khả dụng tại thời điểm sử dụng; từ chối gán vào biến chưa khai báo hoặc giá trị không tương thích khi xác định tĩnh được.                                                  |
| FR-VAL-06 | Trả trạng thái validation, nguyên nhân lỗi và node/edge liên quan nếu xác định được.                                                                                                                                                                                            |
| FR-VAL-07 | Chặn tác vụ nghiệp vụ nếu version hoặc workflow input không hợp lệ.                                                                                                                                                                                                             |
| FR-VAL-08 | Áp dụng cùng quy tắc validation cho workflow thủ công và do LLM sinh (BR-01).                                                                                                                                                                                                   |

**Acceptance Criteria**

- AC-VAL-01: Workflow đúng cấu trúc, configuration và tham chiếu phải pass validation.
- AC-VAL-02: Thiếu hoặc có nhiều Start, thiếu đường kết thúc hợp lệ hoặc có node không thể tiếp cận: fail.
- AC-VAL-03: Node type không hỗ trợ hoặc edge trỏ node không tồn tại: fail, xác định đối tượng lỗi.
- AC-VAL-04: Thiếu cấu hình, sai kiểu hoặc tool chưa đăng ký: fail nếu xác định tĩnh được.
- AC-VAL-05: Chu trình ngoài cấu trúc Loop hỗ trợ: fail.
- AC-VAL-06: Biến chưa khai báo hoặc chắc chắn chưa có giá trị lúc sử dụng: fail.
- AC-VAL-07: Yêu cầu chạy version/input không hợp lệ: không node nào thực hiện tác vụ nghiệp vụ hoặc gọi tool.
- AC-VAL-08: Binding bắt buộc tới output của node chắc chắn chạy sau node sử dụng: fail; nếu chỉ xác định được lúc chạy, kiểm tra trước tác vụ.

Validation không chứng minh workflow đúng SOP hoặc tool sẽ thành công. Runtime validation kiểm tra các điều kiện chỉ xác định được lúc chạy; phương pháp đánh giá tính đúng nghiệp vụ thuộc OI-11 và tài liệu kiểm thử/đánh giá riêng.

### 4.7. Workflow Execution Engine (EXEC)

| ID         | Requirement                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| ---------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| FR-EXEC-01 | Nhận yêu cầu chạy gồm workflow ID, version ID và input.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| FR-EXEC-02 | Thực thi đúng version hợp lệ theo Control Flow và điều kiện của node.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| FR-EXEC-03 | Phân giải input theo FR-NODE-05/FR-EDGE-04, kiểm tra dữ liệu bắt buộc trước tác vụ, lưu output riêng của từng lượt node để node sau sử dụng; thực hiện việc ghi biến theo cấu hình Transformation / Mapping sau khi giá trị ghi đã được kiểm tra hợp lệ (FR-NODE-12). Không sửa output đã ghi nhận của lượt trước.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| FR-EXEC-04 | Cô lập variables, node outputs và trạng thái theo từng run (BR-05). Khi bắt đầu run, khởi tạo biến từ giá trị khởi tạo đã khai báo nếu có; nếu không, biến chưa có giá trị cho đến lần gán hợp lệ. Node chạy sau đọc giá trị biến hiện tại, kể cả sau một lượt loop; không lấy giá trị từ run trước. Không tự biến dữ liệu thiếu thành Null.                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| FR-EXEC-05 | Thực thi đủ 6 loại node đang hiệu lực theo FR-NODE-06/07/08/10/11/12, tuần tự theo BR-08.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| FR-EXEC-06 | Engine phát hiện, ghi nhận lỗi runtime của dữ liệu, tool và node, gồm node/lượt thực thi, nguyên nhân nếu có và thông tin lỗi được phép cung cấp (NFR-04). Xử lý lỗi là cơ chế chung của hệ thống, không phụ thuộc một loại node chuyên dụng.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| FR-EXEC-07 | Khi node gặp lỗi runtime có thể xử lý theo definition, Engine chuyển sang nhánh lỗi hợp lệ đã được cấu hình cho node đó và cung cấp thông tin lỗi của lượt vừa thất bại cho nhánh này. Không chạy nhánh thành công của lượt lỗi. Nếu không có nhánh lỗi hợp lệ hoặc gặp lỗi không thể xử lý, dừng run với Failed. Nếu nhánh lỗi (kể cả luồng tiếp nối hợp lệ của nhánh đó) kết thúc tại Output mà không còn lỗi chưa xử lý, run phải Completed theo FR-EXEC-08; việc kết thúc hợp lệ trên nhánh lỗi được cấu hình là tiêu chí xác định lỗi ban đầu đã được xử lý. Lỗi ban đầu vẫn phải được lưu. Lỗi mới phát sinh trong nhánh lỗi tuân cùng quy tắc; giới hạn run/loop luôn theo FR-EXEC-09. Business Result không thành công không tự kích hoạt nhánh lỗi. Không yêu cầu auto retry hoặc rollback. |
| FR-EXEC-08 | Trả Execution Status riêng với Business Result (nếu có). Tối thiểu có Running, Completed và Failed; Completed khi run kết thúc hợp lệ tại Output, không còn lỗi chưa xử lý (bao gồm nhánh lỗi được xử lý thành công theo FR-EXEC-07); Failed khi lỗi không xử lý được hoặc vượt giới hạn toàn run/số lượt loop. Tool timeout được xử lý như lỗi tool theo FR-EXEC-07.                                                                                                                                                                                                                                                                                                                                                                                                                                |
| FR-EXEC-09 | Áp dụng giới hạn hữu hạn cho thời gian run, thời gian gọi tool và số lượt loop. Vượt giới hạn run/loop: dừng run an toàn, ghi nguyên nhân và trả Failed. Tool timeout: ngừng chờ kết quả, ghi lỗi và xử lý theo FR-EXEC-07; không mặc định tác động bên ngoài đã được hoàn tác. Giá trị cụ thể thuộc OI-09.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| FR-EXEC-10 | Thực thi workflow thủ công và do LLM sinh theo BR-01.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |

**Acceptance Criteria**

- AC-EXEC-01: Start → Tool → Output với input hợp lệ: tool chạy đúng một lần, trả kết quả theo cấu hình.
- AC-EXEC-02: Input làm điều kiện đúng/sai chỉ kích hoạt nhánh tương ứng.
- AC-EXEC-03: Loop thực thi đúng số lượt và dữ liệu mỗi lượt, rồi tiếp tục luồng kết thúc.
- AC-EXEC-04: Hai run có input khác nhau không dùng nhầm variables hoặc outputs của nhau.
- AC-EXEC-05: Node lỗi không có cách xử lý: Failed, không tiếp tục luồng thành công.
- AC-EXEC-06: Vượt giới hạn run/loop: dừng an toàn, ghi nguyên nhân và Failed; tool timeout được ghi nhận là execution error, xử lý theo FR-EXEC-07, không giả lập tool thành công.
- AC-EXEC-07: Chạy hai version khác logic: dùng đúng logic và version ID của mỗi run.
- AC-EXEC-08: Output `{ "decision": "REJECTED" }` đúng SOP và không còn lỗi chưa xử lý: Completed + REJECTED; tool lỗi chưa xử lý: Failed.
- AC-EXEC-09: Tool trả kết quả nghiệp vụ không đủ điều kiện: Conditional xử lý được; không tự kích hoạt cơ chế xử lý lỗi.
- AC-EXEC-10: Tool gặp lỗi có nhánh lỗi hợp lệ đi tới Output: node ở nhánh thành công không chạy, nhánh lỗi nhận đúng thông tin lỗi, run Completed nếu kết thúc hợp lệ và lỗi ban đầu vẫn được ghi nhận. Nếu không cấu hình nhánh lỗi, run Failed.

### 4.8. Tool Management (TOOL)

| ID         | Requirement                                                                                                                                                                                                        |
| ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| FR-TOOL-01 | Đăng ký tool qua code hoặc configuration, liên kết definition với implementation được phép và truy xuất catalog tool khả dụng. Tool Definition độc lập với Tool Node và tái sử dụng được giữa nhiều node/workflow. |
| FR-TOOL-02 | Mỗi tool có ID, mô tả, đặc tả input/output (tham số bắt buộc, kiểu, ý nghĩa) và hợp đồng thực thi chung.                                                                                                           |
| FR-TOOL-03 | Tool Node tham chiếu registered tool và binding tham số từ giá trị cố định hoặc nguồn dữ liệu khả dụng.                                                                                                            |
| FR-TOOL-04 | Kiểm tra reference, tính khả dụng và tham số trước khi gọi; trả kết quả nghiệp vụ hoặc execution error theo contract.                                                                                              |
| FR-TOOL-05 | Cung cấp cho LLM catalog các tool khả dụng và được phép, gồm mô tả và đặc tả tham số; không cung cấp secrets, không yêu cầu cung cấp implementation.                                                               |
| FR-TOOL-06 | Từ chối code tùy ý và tool chưa đăng ký/không được phép (BR-06).                                                                                                                                                   |

**Acceptance Criteria**

- AC-TOOL-01: Tool đăng ký hợp lệ xuất hiện trong catalog cho node và LLM.
- AC-TOOL-02: Tham số hợp lệ gọi tool và trả đúng kết quả; tham số không hợp lệ bị từ chối trước tác vụ.
- AC-TOOL-03: Tool không tồn tại, không khả dụng hoặc gặp lỗi: báo lỗi rõ ràng, không giả lập thành công.
- AC-TOOL-04: Hai node dùng cùng tool với cấu hình khác nhau: mỗi node gọi đúng tham số riêng.
- AC-TOOL-05: Mock tool đã đăng ký thực thi qua cùng contract và trả kết quả theo dữ liệu kiểm thử chuẩn bị trước.

Không yêu cầu Tool Marketplace, UI quản trị tool hoặc chạy Python tùy ý từ SOP. Adapter/handler và phương thức đăng ký cụ thể thuộc Design.

### 4.9. LLM Integration (AI)

| ID       | Requirement                                                                                                                                                                                       |
| -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| FR-AI-01 | Cung cấp workflow definition, node/tool catalogs và ràng buộc cho LLM khi sinh workflow.                                                                                                          |
| FR-AI-02 | POC end-to-end với ít nhất một LLM provider: nhận SOP hoặc yêu cầu tự nhiên dạng text và sinh workflow tái sử dụng, không cố định input của một ca nghiệp vụ.                                     |
| FR-AI-03 | Chuyển kết quả sinh hợp lệ thành workflow definition chung, chỉ dùng node/tool thuộc phạm vi hỗ trợ.                                                                                              |
| FR-AI-04 | Kiểm tra kết quả sinh; báo lỗi nếu không đọc được, thiếu thông tin, không hợp lệ hoặc có khả năng/node/tool không hỗ trợ mà hệ thống phát hiện được. Không coi kết quả lỗi là workflow chạy được. |
| FR-AI-05 | Người dùng review, sửa, lưu và validate workflow do LLM sinh trong editor.                                                                                                                        |
| FR-AI-06 | Chạy version hợp lệ khi người dùng yêu cầu; tái sử dụng cùng version với input hợp lệ khác nhau mà không cần sinh lại.                                                                            |
| FR-AI-07 | Báo lỗi khi LLM không khả dụng hoặc generation thất bại; editor thủ công vẫn sử dụng được.                                                                                                        |
| FR-AI-08 | Generation không tự gọi business tool hoặc khởi chạy workflow (BR-09).                                                                                                                            |

**Acceptance Criteria**

- AC-AI-01: SOP đại diện có thể biểu diễn bằng node/tool hỗ trợ; khi sinh kết quả hợp lệ, mở, sửa, validate và chạy được trong Genie.
- AC-AI-02: LLM sinh node/tool không tồn tại: validation từ chối, không thực thi.
- AC-AI-03: Kết quả không chuyển được thành definition: báo lỗi, không đánh dấu workflow hợp lệ.
- AC-AI-04: LLM không phản hồi hoặc trả lỗi: báo generation thất bại, vẫn dùng được editor thủ công.
- AC-AI-05: Sau generation thành công, chưa gọi business tool và chưa có run cho tới khi người dùng review và yêu cầu chạy.
- AC-AI-06: Sinh và lưu V1, chạy với ít nhất hai input phù hợp: dùng cùng V1, mỗi run có dữ liệu/kết quả riêng, không sinh lại; đánh giá nghiệp vụ theo kế hoạch riêng của OI-11.
- AC-AI-07: Tool được sinh không khả dụng: báo vấn đề, chặn run không hợp lệ, không tự tạo implementation.

Không yêu cầu upload/parser tài liệu hoặc runtime LLM invocation (OI-15). Mock LLM response dùng cho kiểm thử tích hợp, không thay thế thử nghiệm với LLM thật. Validation không bảo đảm workflow sinh đúng SOP.

### 4.10. Execution Monitoring (MON)

| ID        | Requirement                                                                                                                                          |
| --------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| FR-MON-01 | Cho phép theo dõi trạng thái của run.                                                                                                                |
| FR-MON-02 | Theo dõi thứ tự và từng lượt node execution, kể cả loop; truy vết tool, tham số, kết quả/lỗi được phép hiển thị.                                     |
| FR-MON-03 | Hiển thị input, output và error của node theo NFR-04.                                                                                                |
| FR-MON-04 | Hiển thị riêng Execution Status, Business Result (nếu có) và execution error (nếu có).                                                               |
| FR-MON-05 | Ghi nhận và hiển thị version ID của mỗi run.                                                                                                         |
| FR-MON-06 | Lưu và cho phép tra cứu execution history sau khi run kết thúc, bao gồm dữ liệu tại DR-08/09, kể cả khi có version mới hoặc workflow bị soft delete. |

**Acceptance Criteria**

- AC-MON-01: Run thành công: hiển thị Completed, node đã chạy, final output và version ID.
- AC-MON-02: Workflow phân nhánh/loop: phân biệt nhánh đã chạy, node chưa chạy và từng lượt lặp.
- AC-MON-03: Node lỗi: xác định node, lượt và nguyên nhân nếu có thông tin.
- AC-MON-04: Sau khi tạo version mới, run cũ vẫn tra cứu được với version ban đầu.
- AC-MON-05: Tool gọi nhiều lần: truy vết đúng từng lượt, tham số và kết quả được phép xem.
- AC-MON-06: Kết quả nghiệp vụ từ chối hợp lệ hiển thị Completed + kết quả từ chối, không báo runtime error.

## 5. Data Requirements

Đây là dữ liệu logic cần quản lý, không phải bảng DB hoặc JSON schema. Lưu giữ các bản ghi cần để tra cứu và truy vết; không lưu secrets trong execution history (NFR-04).

| ID    | Data Object          | Required information                                                                                                                                               |
| ----- | -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| DR-01 | Workflow             | ID, mô tả, Draft definition, trạng thái xóa, thông tin version.                                                                                                    |
| DR-02 | Workflow Version     | ID, workflow ID, snapshot definition, lịch sử tạo version.                                                                                                         |
| DR-03 | Node                 | ID, loại, configuration, input/output binding, vị trí hiển thị khi lưu layout.                                                                                     |
| DR-04 | Edge                 | Định danh kết nối, node nguồn/đích, thông tin control/data flow.                                                                                                   |
| DR-05 | Node Type Definition | Loại, mô tả, input/output, configuration, quy tắc sử dụng.                                                                                                         |
| DR-06 | Workflow Data        | Khai báo input/output, variables, kiểu dữ liệu, giá trị khởi tạo (nếu có); lưu giá trị biến và output theo từng run/lượt node, phân biệt chưa có giá trị với Null. |
| DR-07 | Tool Definition      | ID, mô tả, input/output contract, liên kết implementation được phép.                                                                                               |
| DR-08 | Workflow Execution   | Run ID, workflow ID, version ID, input, Execution Status, Business Result và error nếu có.                                                                         |
| DR-09 | Node Execution       | Run ID, node ID, thứ tự/lượt, trạng thái, input, output/error; tool reference và thông tin lượt gọi nếu là Tool Node.                                              |
| DR-10 | Validation Result    | Trạng thái hợp lệ, lỗi, đối tượng liên quan, nguyên nhân.                                                                                                          |

**Data rules:** Hỗ trợ String, Number, Boolean, Object, Array và Null. Variables thuộc từng run; khai báo trong definition, khởi tạo theo version và cập nhật bởi Transformation / Mapping khi được cấu hình. Data Binding đọc giá trị hiện tại, truy cập được trường lồng nhau và dữ liệu từ nhiều nguồn khả dụng; không ghi biến hoặc sửa output đã ghi nhận. Không lấy giá trị từ run khác. Null là giá trị hợp lệ khi contract cho phép; dữ liệu thiếu hoặc chưa khả dụng không được âm thầm coi là null/giá trị mặc định để gọi tác vụ bắt buộc. Cú pháp binding, quy tắc kiểu, scope của biến loop, cách biểu diễn missing, cú pháp gán biến và tham chiếu output qua các lượt thuộc OI-08. Không lưu dữ liệu nhạy cảm trái mục đích sử dụng.

## 6. Non-functional Requirements

| ID     | Quality                        | Requirement & verification                                                                                                                                                                       |
| ------ | ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| NFR-01 | Reliability                    | Workflow/version đã lưu truy xuất được sau khi ứng dụng khởi động lại bình thường. Kiểm chứng bằng lưu–restart–đối chiếu.                                                                        |
| NFR-02 | Data Integrity                 | Lỗi lưu version không làm hỏng version cũ; dữ liệu run được cô lập. Kiểm chứng lỗi lưu và nhiều run khác input.                                                                                  |
| NFR-03 | Security                       | Chỉ chạy node/tool được phép, chặn arbitrary code. Test workflow có node/tool không hợp lệ và xác nhận không gọi tác vụ ngoài phạm vi.                                                           |
| NFR-04 | Privacy                        | Không lưu hoặc hiển thị secrets/API keys trong execution history, logs, error hoặc trace; dữ liệu nhạy cảm khác chỉ hiển thị trong phạm vi được phép. Kiểm chứng bằng dữ liệu bí mật mẫu và lỗi. |
| NFR-05 | Observability                  | Truy vết run → version → node execution/error. Kiểm chứng workflow có loop và lỗi.                                                                                                               |
| NFR-06 | Usability                      | Tạo, cấu hình, validate, chạy workflow cơ bản từ UI không cần sửa source code; lỗi chỉ rõ vấn đề. Kiểm chứng Start → Tool → Output.                                                              |
| NFR-07 | Extensibility                  | Bổ sung node/tool qua hợp đồng chung mà không đổi hành vi loại hiện có; không yêu cầu plugin SDK. Kiểm chứng bổ sung thử nghiệm và regression tests.                                             |
| NFR-08 | Performance & Resource Control | Tuân thủ giới hạn hữu hạn của FR-EXEC-09. Giá trị giới hạn thuộc OI-09; phương pháp đo và ngưỡng hiệu năng (nếu có) do nhóm phụ trách OI-11 xác định trong kế hoạch đánh giá.                    |

Không cam kết SLA production, High Availability, distributed scaling hoặc khôi phục run dở dang sau sự cố. NFR-08 chưa có ngưỡng nghiệm thu định lượng; không tự đặt ngưỡng khi chưa chốt OI-11.

**Design references:** UI theo FR-UI/VER/MON/AI; hợp đồng workflow, node, edge, tool và dữ liệu theo Workflow & Node Specification; LLM provider/adapter và kiến trúc theo SDD; database theo ERD; giao diện ứng dụng, request/response và error contract theo API Specification nếu dùng HTTP API. SRS không quy định framework, endpoint, schema vật lý hoặc thuật toán engine.

## 7. Requirements Traceability

| Scope_v1.1.md — In Scope    | SRS Coverage                                                                                           |
| --------------------------- | ------------------------------------------------------------------------------------------------------ |
| SOP Analysis                | OI-01; SOP Analysis Document                                                                           |
| Workflow Management         | FR-WM-01–07                                                                                            |
| Workflow Version Management | FR-VER-01–06, BR-05, BR-10                                                                             |
| Node System                 | FR-NODE-01–08, FR-NODE-10–12 (FR-NODE-09/13 Retired)                                                   |
| Edge System                 | FR-EDGE-01–06                                                                                          |
| Visual Workflow Builder     | FR-UI-01–07                                                                                            |
| Workflow Validation         | FR-VAL-01–08                                                                                           |
| Workflow Execution Engine   | FR-EXEC-01–10                                                                                          |
| Tool Management             | FR-TOOL-01–06                                                                                          |
| LLM Integration             | FR-AI-01–08                                                                                            |
| Execution Monitoring        | FR-MON-01–06                                                                                           |
| Testing & Evaluation        | AC, NFR verification, OI-11; Test Plan & Test Cases, Evaluation Plan, Test Results & Evaluation Report |

Giữ nguyên ID đang hiệu lực để tham chiếu trong SDD, backlog và Test Cases; không đánh lại số ID sau khi loại bỏ yêu cầu. Không bắt buộc RTM riêng nếu truy vết được bằng ID.

**Retired / chuyển trách nhiệm (so với v0.3.2):**

| ID cũ                | Trạng thái / thay thế                                                                                                                                                                                                                                                                                                                      |
| -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| FR-NODE-09           | Retired — bỏ Extract Value Node; khả năng đọc/trích xuất chuyển sang FR-NODE-05/FR-EDGE-04; khả năng ghi biến sang FR-NODE-12/FR-EXEC-03/04. AC-NODE-05/13/14 kiểm chứng.                                                                                                                                                                  |
| FR-NODE-13           | Retired — bỏ Error Handling Node; xử lý lỗi chuyển sang FR-EDGE-03, FR-EXEC-06/07/08/09, FR-MON-03/04 và NFR-05. AC-NODE-09, AC-EXEC-05/06/08/09/10 kiểm chứng.                                                                                                                                                                            |
| EV-01–07 và mục 7 cũ | Retired khỏi SRS — các nội dung phân tích SOP, phương pháp đánh giá, metric, rubric, tiêu chí nghiệm thu dự án và báo cáo do nhóm phụ trách xác định trong SOP Analysis Document, Test Plan/Evaluation Plan và Test Results & Evaluation Report (OI-01/11). Có thể tham khảo v0.3.2 nhưng không mặc định áp dụng các EV hoặc công thức cũ. |

Việc bỏ mục Testing & Evaluation Requirements không bỏ các deliverable kiểm thử/đánh giá trong Scope, cũng không bỏ các AC hoặc yêu cầu chất lượng của sản phẩm. Các tài liệu kiểm thử phải truy vết đến các yêu cầu SRS đang hiệu lực; kế hoạch benchmark không được tự sửa hoặc mở rộng yêu cầu phần mềm.

## 8. Decision Log (Open Issues)

Giữ nguyên 15 ID. **Resolved**: quyết định đã được chọn làm baseline hiện tại. **Deferred to Design**: yêu cầu hành vi đã xác định, chi tiết thiết kế còn phải chốt trước khi triển khai phần liên quan. **Open**: cần thêm dữ liệu để quyết định; không tự đặt giá trị. **In Progress**: nhóm đang xử lý vấn đề, kết quả chưa được chốt; không tự suy diễn thành quyết định đã duyệt. Toàn bộ bảng cần team review cùng tài liệu.

| ID    | Status             | Decision / remaining work                                                                                                                                                                                                                                                                                                                                                                                                         |
| ----- | ------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| OI-01 | Resolved           | Chọn tập SOP từ Amazon SOP-Bench dựa trên Scope Phase 1 và khả năng của các node, tool và Execution Engine được hỗ trợ. Không giới hạn domain; không bắt buộc chọn toàn bộ benchmark. Nhóm xác định danh sách SOP cụ thể sau khi đối chiếu với khả năng hệ thống; ghi rõ tiêu chí lựa chọn và các gap phát hiện được. Không tự mở rộng Scope để đáp ứng SOP ngoài khả năng hiện tại. Test cases và tiêu chí đánh giá thuộc OI-11. |
| OI-02 | Resolved           | Draft lưu riêng; người dùng chủ động tạo snapshot version; restore tạo version mới và cập nhật Draft. FR-WM-03/04, FR-VER-01/03/06.                                                                                                                                                                                                                                                                                               |
| OI-03 | Resolved           | Soft delete, chặn run mới/sửa, bảo toàn versions/history. FR-WM-05, FR-MON-06. Retention chi tiết thuộc OI-13.                                                                                                                                                                                                                                                                                                                    |
| OI-04 | Resolved           | Manual Trigger, đúng một Start, nhiều Output, mỗi run kết thúc một lần; không chạy graph thiếu đường kết thúc hoặc có node thực thi không tiếp cận được. FR-NODE-06/07, FR-VAL-02/04.                                                                                                                                                                                                                                             |
| OI-05 | Resolved           | If/Else; bằng/khác, so sánh số, AND/OR/NOT, null check; không yêu cầu Switch/string matching nâng cao. FR-NODE-08.                                                                                                                                                                                                                                                                                                                |
| OI-06 | Resolved           | For Each tuần tự, current item và tích lũy bằng Transformation / Mapping, giới hạn hữu hạn; While/nested loop không bắt buộc. FR-NODE-10/12, FR-EXEC-04/09.                                                                                                                                                                                                                                                                       |
| OI-07 | Resolved           | Không có Error Handling Node độc lập. Engine xử lý lỗi theo FR-EXEC-06/07/08/09: đi nhánh lỗi nếu hợp lệ, nếu không dừng an toàn; không auto retry/rollback. Cấu hình nhánh lỗi, node nào hỗ trợ nhánh lỗi và cách biểu diễn/truyền lỗi thuộc Workflow & Node Specification; không tự thêm loại node.                                                                                                                             |
| OI-08 | Deferred to Design | Đã chốt bỏ Extract Value Node: Data Binding chỉ đọc, Transformation / Mapping gán/cập nhật biến, Execution Context lưu dữ liệu riêng theo run (FR-NODE-05/12, FR-EDGE-04, FR-EXEC-03/04, DR-06). Chốt cú pháp binding/gán, phép biến đổi, tương thích/chuyển kiểu, null/missing, phạm vi biến loop và tham chiếu output qua các lượt trong Workflow & Node Specification.                                                         |
| OI-09 | Deferred to Design | Running/Completed/Failed, run/tool timeout, loop limit và xử lý lỗi theo FR-EXEC-08/09. Chốt giá trị hữu hạn, cấu hình giới hạn và cơ chế dừng trong SDD; không coi timeout là rollback tác động đã hoàn thành.                                                                                                                                                                                                                   |
| OI-10 | Resolved           | POC end-to-end ít nhất một LLM provider, text input, review trong editor trước run. FR-AI-01–08. Provider cụ thể thuộc SDD.                                                                                                                                                                                                                                                                                                       |
| OI-11 | In Progress        | Nhóm phụ trách đang xây dựng kế hoạch kiểm thử/đánh giá và tự xác định phương pháp, dữ liệu, metric, rubric, cách tổ chức thử nghiệm, ngưỡng và tiêu chí nghiệm thu phù hợp với Scope. Ghi kết quả trong Test Plan/Evaluation Plan và báo cáo tương ứng; SRS không áp đặt quy trình hoặc công thức đánh giá của v0.3.2. Chưa chốt các giá trị hoặc tiêu chí cuối cùng. Yêu cầu phần mềm vẫn theo SRS (AC, NFR-08).                |
| OI-12 | Resolved           | Đăng ký tool qua code/configuration, dùng registered/mock tools; không yêu cầu marketplace, UI quản trị tool hoặc account/RBAC. FR-TOOL-01–06. Adapter/handler thuộc SDD.                                                                                                                                                                                                                                                         |
| OI-13 | Deferred to Design | Lưu run/node execution, version, input/output/error theo DR-08/09 và FR-MON-06; không lưu secrets. Chốt retention, giới hạn dung lượng và chính sách che dữ liệu nhạy cảm trong Design.                                                                                                                                                                                                                                           |
| OI-14 | Deferred to Design | Thực thi tuần tự, nhánh loại trừ nhau và hội tụ nhánh không cần Merge Node; không parallel. FR-EDGE-03, BR-08. Chốt số edge in/out theo loại, loop back-edge, cách hội tụ, biểu diễn nhánh lỗi và truy cập output từ nhánh chưa chạy trong Workflow & Node Specification.                                                                                                                                                         |
| OI-15 | Resolved           | Chỉ LLM Workflow Generation là bắt buộc; không yêu cầu runtime LLM invocation hay LLM Node độc lập. Nếu cần LLM-based registered tool, phải được nhóm duyệt trước. FR-AI-02/08.                                                                                                                                                                                                                                                   |

## 9. Revision History

| Version | Change                                                                                                                                                                                                                                            | Status                      |
| ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------- |
| 0.1     | Initial SRS from Scope.md v1.0.                                                                                                                                                                                                                   | Draft                       |
| 0.2     | Refined node/data flow, tool contracts, reusable LLM workflows, execution semantics and SOP evaluation.                                                                                                                                           | Draft                       |
| 0.3     | Accepted prior proposed requirements; condensed wording, retained requirement/AC IDs, integrated OI decisions and consolidated evaluation/design references. Scope and 8 node types unchanged.                                                    | Draft — Pending Team Review |
| 0.3.1   | Resolved OI-01 (full Amazon SOP-Bench selection); marked OI-11 In Progress; aligned evaluation references. No node or functional requirement changes.                                                                                             | Draft — Pending Team Review |
| 0.3.2   | Revised OI-01 to select SOPs according to Phase 1 scope and supported capabilities; aligned evaluation references. OI-11 and node requirements unchanged.                                                                                         | Draft — Pending Team Review |
| 0.4     | Removed Extract Value and Error Handling as standalone nodes; transferred variable assignment, binding and error handling to supported components; retired old Section 7 and EV IDs; updated Scope baseline and created a non-normative Overview. | Draft — Pending Team Review |

_End of Software Requirements Specification._
