# GENIE — SRS OVERVIEW

**Phase:** Phase 1 — Workflow Foundation  
**Derived from:** [SRS v0.4](SRS_v0.4.md)  
**Scope:** [Scope v1.1](Scope_v1.1.md)  
**Status:** Quick Reference — Non-normative; Approved

> Bản này chỉ để đọc nhanh. **SRS_v0.4.md là Single Source of Truth cho yêu cầu phần mềm.** Khi có khác biệt, ưu tiên SRS chi tiết. Developer, Tester và AI Agent phải đọc các FR, BR, DR, NFR và AC liên quan trong bản chi tiết trước khi thiết kế, triển khai hoặc kiểm thử. Không suy diễn thêm yêu cầu từ Overview. Cập nhật SRS chi tiết trước, sau đó đồng bộ Overview.

## 1. Mục tiêu và phạm vi

Genie là nền tảng domain-agnostic cho phép tạo workflow thủ công hoặc sinh workflow từ SOP/yêu cầu bằng ngôn ngữ tự nhiên bằng LLM; sau đó chỉnh sửa, lưu phiên bản, validate, thực thi và theo dõi kết quả.

- Phase 1 tập trung nền tảng workflow thực thi tuần tự với 6 loại node và các tool đã đăng ký.
- SOP-Bench là nguồn phân tích và kiểm chứng; lựa chọn SOP phù hợp Scope và khả năng hệ thống, không bắt buộc bao phủ toàn bộ benchmark (OI-01).
- Phương pháp kiểm thử và đánh giá do nhóm phụ trách OI-11 xác định trong tài liệu riêng.
- Không chạy code tùy ý, không parallel/distributed execution, không sub-workflow; không yêu cầu runtime LLM, collaboration hoặc tính năng enterprise/production. Xem toàn bộ Out of Scope trong Scope v1.1.

## 2. Luồng sử dụng chính

```text
Tạo workflow thủ công / Sinh workflow bằng LLM
                     ↓
              Review và sửa Draft
                     ↓
                 Lưu Version
                     ↓
       Chọn Version + cung cấp Input
                     ↓
           Validate trước mỗi run
                     ↓
      Execution Engine + Registered Tools
                     ↓
         Output / Error + Run History
```

Người dùng có thể validate Draft/version bất kỳ lúc nào. Lưu Draft khác với tạo version; lưu version không đồng nghĩa đã pass validation. Chỉ chạy version/input hợp lệ và khi người dùng chủ động yêu cầu. (FR-WM, FR-VER, FR-VAL, FR-AI; BR-03/09.)

## 3. Sáu loại node

| Node                     | Trách nhiệm                                                                                            | SRS ID     |
| ------------------------ | ------------------------------------------------------------------------------------------------------ | ---------- |
| Trigger / Start          | Nhận yêu cầu chạy thủ công và workflow input; đúng một Start.                                          | FR-NODE-06 |
| Output                   | Trả Business Result có cấu trúc và kết thúc run; có thể có nhiều Output, mỗi run chỉ kết thúc một lần. | FR-NODE-07 |
| Conditional / Control    | If/Else chọn đúng một nhánh True/False; so sánh, AND/OR/NOT và null check.                             | FR-NODE-08 |
| Loop                     | For Each tuần tự; truy cập phần tử hiện tại, hỗ trợ tích lũy qua các lượt, rồi đi tiếp luồng kết thúc. | FR-NODE-10 |
| Tool / Action            | Gọi registered tool với tham số hợp lệ, nhận kết quả hoặc lỗi.                                         | FR-NODE-11 |
| Transformation / Mapping | Chuyển đổi, ánh xạ, tổng hợp dữ liệu; gán/cập nhật biến khi có cấu hình rõ ràng.                       | FR-NODE-12 |

Extract Value và Error Handling **không còn là node độc lập**. FR-NODE-09/13 đã Retired; không tái sử dụng các ID này. Xem cơ chế thay thế ở mục 4–5 dưới đây.

## 4. Data Flow và variables

| Thành phần               | Trách nhiệm                                                                                                                                                         |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Control Flow             | Quyết định thứ tự thực thi, nhánh, hội tụ, loop và nhánh lỗi.                                                                                                       |
| Data Binding             | Chỉ đọc và ánh xạ workflow input, variables hoặc output khả dụng từ nhiều node đã chạy (kể cả không liền kề, trường lồng nhau); không ghi biến hoặc kích hoạt node. |
| Transformation / Mapping | Tạo output; gán hoặc cập nhật biến đã khai báo khi được cấu hình; kiểm tra kiểu trước khi ghi.                                                                      |
| Execution Context        | Quản lý input, output từng lượt node và biến riêng cho mỗi run.                                                                                                     |

Ví dụ: Conditional đọc `customer.balance` trực tiếp từ output của Tool Node qua binding. Với tổng tích lũy, khai báo `total = 0` trong definition; Transformation trong loop cập nhật `total` sau mỗi lượt. `[1, 2, 3]` cho tổng 6; run mới bắt đầu lại từ 0.

Không dùng dữ liệu từ run khác, không sửa output đã ghi nhận của lượt trước, không tự coi missing là Null. Cú pháp binding, gán biến và chi tiết phạm vi loop thuộc OI-08.

**Tham chiếu:** FR-WM-06, FR-NODE-05/10/12, FR-EDGE-03/04, FR-EXEC-03/04, DR-06, AC-NODE-05/13/14.

## 5. Xử lý lỗi

Engine xử lý lỗi ở cấp hệ thống, không cần Error Handling Node.

- Nếu có nhánh lỗi hợp lệ đã cấu hình: chuyển sang nhánh đó, truyền thông tin lỗi; không chạy nhánh thành công của lượt bị lỗi. Nếu nhánh kết thúc hợp lệ tại Output và không còn lỗi chưa xử lý, run Completed, nhưng vẫn lưu lỗi ban đầu.
- Nếu không có cách xử lý hợp lệ: dừng run, ghi lỗi và trả Failed. Vượt giới hạn toàn run/số lượt loop luôn làm run Failed; tool timeout là execution error. Không mặc định retry hoặc rollback.
- Business Result độc lập với Execution Status. Ví dụ, đơn hàng bị từ chối đúng SOP vẫn có thể là Completed; lỗi kỹ thuật chưa xử lý là Failed.

**Tham chiếu:** BR-07, FR-EDGE-03, FR-EXEC-06–09, FR-MON-03/04, AC-EXEC-05/06/08/09/10, OI-07/09/14.

## 6. Các nhóm chức năng cần triển khai

| Module                  | Tóm tắt                                                                                                                              | Đọc SRS chi tiết    |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------ | ------------------- |
| Workflow Management     | CRUD Draft; soft delete giữ versions/history, chặn chỉnh sửa và run mới.                                                             | FR-WM-01–07         |
| Version Management      | Snapshot bất biến; restore tạo version mới và cập nhật Draft; chạy đúng version được chọn.                                           | FR-VER-01–06        |
| Node System             | Catalog 6 node, hợp đồng chung, cấu hình, input/output.                                                                              | FR-NODE-01–08/10–12 |
| Edge System             | Control Flow, Data Binding, kiểm tra kết nối và tham chiếu.                                                                          | FR-EDGE-01–06       |
| Visual Workflow Builder | Thêm/xóa/nối/configure node, lưu, validate, chạy, hiển thị lỗi.                                                                      | FR-UI-01–07         |
| Workflow Validation     | Kiểm tra graph, cấu hình, kiểu, tool, biến, binding; chặn tác vụ khi version/input không hợp lệ.                                     | FR-VAL-01–08        |
| Execution Engine        | Thực thi tuần tự, cô lập dữ liệu, hỗ trợ loop/branch, giới hạn tài nguyên, lỗi và kết quả.                                           | FR-EXEC-01–10       |
| Tool Management         | Đăng ký qua code/configuration; definition độc lập node; kiểm tra tham số và chỉ gọi tool được phép.                                 | FR-TOOL-01–06       |
| LLM Integration         | POC với ít nhất một provider; sinh workflow tái sử dụng, review/sửa/validate trước khi chạy; generation không tự gọi business tools. | FR-AI-01–08         |
| Execution Monitoring    | Truy vết run, version, từng lượt node/tool, input/output/error và lịch sử.                                                           | FR-MON-01–06        |

## 7. Ràng buộc chung

- Workflow thủ công và do LLM sinh dùng cùng definition, validator và engine (BR-01).
- Chỉ node/tool được hỗ trợ; không thực thi code tùy ý (BR-02/06).
- Mỗi run gắn một version bất biến, có Execution Context riêng (BR-05/10).
- Thực thi tuần tự, một nhánh điều kiện được chọn, không parallel (BR-08, FR-NODE-08).
- Lưu dữ liệu logic để truy vết; không lưu/hiển thị secrets trong log, history hoặc lỗi (DR-01–10, NFR-04).
- Kiểm chứng reliability, data integrity, security, privacy, observability, usability, extensibility và resource limits theo NFR-01–08. Không tự đặt ngưỡng hiệu năng chưa chốt.

## 8. Những quyết định cần tiếp tục xử lý

| ID    | Trạng thái         | Nội dung                                                                              |
| ----- | ------------------ | ------------------------------------------------------------------------------------- |
| OI-01 | Resolved           | Tiêu chí phạm vi đã chốt; danh sách SOP cụ thể chọn theo khả năng hệ thống.           |
| OI-08 | Deferred to Design | Cú pháp binding/assignment, kiểu, null/missing, scope biến loop, output qua các lượt. |
| OI-09 | Deferred to Design | Giá trị timeout, loop limit, cơ chế dừng.                                             |
| OI-11 | In Progress        | Nhóm phụ trách tự xác định phương pháp, dữ liệu, metric, ngưỡng và kế hoạch đánh giá. |
| OI-13 | Deferred to Design | Retention, dung lượng, che dữ liệu nhạy cảm.                                          |
| OI-14 | Deferred to Design | Edge semantics, hội tụ, loop back-edge, nhánh lỗi.                                    |

Các quyết định Resolved còn lại và toàn bộ Acceptance Criteria xem trong SRS chi tiết. Không dùng Overview để thay thế Decision Log hoặc Test Cases.
