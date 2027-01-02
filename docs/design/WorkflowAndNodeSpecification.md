# GENIE — ĐẶC TẢ WORKFLOW VÀ NODE

**Giai đoạn:** Phase 1 — Nền tảng Workflow  
**Phiên bản tài liệu:** 0.6  
**Trạng thái:** Bản dự thảo — Chờ nhóm rà soát  
**Ngày cập nhật:** 02/01/2027  
**Tài liệu cơ sở:** [Scope v1.4](../Scope.md), [SRS chi tiết v0.11](../SRS_Detail.md) và `WNS_Review_Decisions_VI_Aligned.md`

**Vai trò:** Hợp đồng kỹ thuật dùng chung cho Trình soạn thảo, Bộ kiểm tra tính hợp lệ, Bộ máy thực thi (Execution Engine), thành phần sinh Workflow bằng LLM và hệ thống kiểm thử.

---

## Cách đọc và tra cứu nhanh

Tài liệu được chia thành ba phần: phần mở đầu hướng dẫn cách đọc; phần đặc tả chính quy định hợp đồng kỹ thuật; phần cuối cung cấp ví dụ, truy vết và lịch sử thay đổi.

### Mục lục

- [1. Mục đích và nguyên tắc áp dụng](#wns-1)
  - [1.1. Mục đích](#wns-1-1)
  - [1.2. Thứ tự ưu tiên tài liệu](#wns-1-2)
  - [1.3. Phạm vi hỗ trợ](#wns-1-3)
  - [1.4. Quy ước trình bày và cách đọc](#wns-1-4)
- [2. Định nghĩa Workflow](#wns-2)
  - [2.1. Hợp đồng JSON](#wns-2-1)
  - [2.2. Vòng đời Workflow](#wns-2-2)
- [3. Mô hình dữ liệu và biểu thức](#wns-3)
  - [3.1. TypeSpec](#wns-3-1)
  - [3.2. Missing và Null](#wns-3-2)
  - [3.3. VariableSpec](#wns-3-3)
  - [3.4. Expression và Data Binding](#wns-3-4)
  - [3.5. Danh sách toán tử](#wns-3-5)
- [4. Node, Edge và cấu trúc đồ thị](#wns-4)
  - [4.1. Mô hình Node](#wns-4-1)
  - [4.2. ControlEdge và port](#wns-4-2)
  - [4.3. Data Connection](#wns-4-3)
  - [4.4. Phạm vi Loop và quy tắc hội tụ](#wns-4-4)
- [5. Các loại Node được hỗ trợ](#wns-5)
  - [5.1. Trigger](#wns-5-1) · [5.2. Output](#wns-5-2) · [5.3. Control](#wns-5-3)
  - [5.4. Loop](#wns-5-4) · [5.5. Action](#wns-5-5) · [5.6. Transform](#wns-5-6)
- [6. Hợp đồng mã nguồn Action Node](#wns-6)
  - [6.1. Lưu trữ](#wns-6-1) · [6.2. Dữ liệu vào](#wns-6-2)
  - [6.3. Kết quả](#wns-6-3) · [6.4. Kiểm tra và thực thi cách ly](#wns-6-4)
- [7. Execution Context và thực thi Run](#wns-7)
  - [7.1. Execution Context](#wns-7-1) · [7.2. Trình tự thực thi](#wns-7-2)
  - [7.3. Trạng thái](#wns-7-3) · [7.4. Xử lý lỗi](#wns-7-4) · [7.5. Giới hạn](#wns-7-5)
- [8. Hợp đồng kiểm tra tính hợp lệ](#wns-8)
  - [8.1. Kiểm tra tĩnh](#wns-8-1) · [8.2. Các giai đoạn kiểm tra](#wns-8-2) · [8.3. Diagnostics](#wns-8-3)
- [9. Hợp đồng dùng chung cho Editor và LLM](#wns-9)
  - [9.1. Trình soạn thảo](#wns-9-1) · [9.2. Thành phần sinh Workflow bằng LLM](#wns-9-2) · [9.3. Validator và Execution Engine](#wns-9-3)
- [10. Workflow Definition tham chiếu](#wns-10)
  - [10.1. Action, Control và nhánh lỗi](#wns-10-1) · [10.2. For Each và biến tích lũy](#wns-10-2) · [10.3. Trường hợp kiểm tra](#wns-10-3)
- [11. Quyết định thiết kế và nội dung bàn giao](#wns-11)
- [12. Ma trận truy vết yêu cầu](#wns-12)
  - [12.1. Bảng tra cứu nhanh](#wns-12-1)
  - [12.2. Mã FR/AC theo nhóm](#wns-12-2)
  - [12.3. BR, DR, NFR và OI](#wns-12-3)
  - [12.4. Phần ngoài phạm vi WNS](#wns-12-4)
- [13. Lịch sử phiên bản](#wns-13)
- [Phụ lục A. Ví dụ JSON đầy đủ](#wns-appendix-a)

### Tra cứu theo nhu cầu

| Khi cần tìm | Mục cần đọc |
| --- | --- |
| Cấu trúc JSON và vòng đời Workflow | [§2](#wns-2) |
| Kiểu dữ liệu, biến, Missing và Null | [§3.1–§3.3](#wns-3-1) |
| Expression, Data Binding và Operator | [§3.4–§3.5](#wns-3-4) |
| Node, Edge, port, Loop scope và điểm hội tụ | [§4](#wns-4) |
| Cấu hình và hành vi của từng loại Node | [§5](#wns-5) |
| Mã nguồn, dữ liệu vào, kết quả và sandbox của Action Node | [§5.5–§6](#wns-5-5) |
| Trình tự Run, trạng thái, lỗi và giới hạn | [§7](#wns-7) |
| Quy tắc validation và cấu trúc diagnostics | [§8](#wns-8) |
| Trách nhiệm của Editor, LLM và Backend | [§9](#wns-9) |
| Workflow minh họa | [§10](#wns-10) và [Phụ lục A](#wns-appendix-a) |
| FR/AC nào được đặc tả ở đâu | [§12](#wns-12) |
| Nội dung chuyển sang SDD, ERD hoặc API | [§11](#wns-11) |

### Đọc theo vai trò

| Người đọc | Lộ trình đề xuất |
| --- | --- |
| Reviewer | §1 → §2–§9 → §11–§13; đối chiếu các mã trong [SRS chi tiết](../SRS_Detail.md). |
| Developer | §2 → §8; sau đó tra §5–§7 theo thành phần đang triển khai và xem ví dụ tại §10/Phụ lục A. |
| Người xây dựng Editor hoặc thành phần sinh Workflow | §2–§6 để hiểu hợp đồng dữ liệu; §8–§9 để hiểu quy tắc kiểm tra và sử dụng hợp đồng. |

### Bản đồ nội dung

| Mục | Vai trò của mục | Nội dung chính |
| --- | --- | --- |
| §1 | Định hướng sử dụng | Mục đích, phạm vi, thứ tự ưu tiên và quy ước đọc/viết. |
| §2 | Định nghĩa đối tượng chính | Workflow Definition, các trường JSON và vòng đời Draft/Version/Run. |
| §3 | Định nghĩa dữ liệu | TypeSpec, VariableSpec, Missing/Null, Expression, Data Binding và Operator. |
| §4 | Định nghĩa cấu trúc đồ thị | Node, ControlEdge, Data Connection, Loop scope và quy tắc hội tụ. |
| §5 | Định nghĩa hành vi Node | Cấu hình, hành vi, đầu ra và lỗi của sáu loại Node. |
| §6 | Định nghĩa Action Node | Lưu mã nguồn, dữ liệu vào, kết quả, kiểm tra cú pháp và sandbox. |
| §7 | Định nghĩa thực thi | Execution Context, trình tự Run, trạng thái, ErrorRecord và giới hạn. |
| §8 | Định nghĩa validation | Quy tắc kiểm tra tĩnh, preflight, runtime check và diagnostics. |
| §9 | Phân định trách nhiệm thành phần | Editor, LLM, Validator và Execution Engine phải dùng chung hợp đồng. |
| §10 | Minh họa hợp đồng | Các tình huống Workflow đại diện và kết quả kỳ vọng. |
| §11 | Phân định công việc thiết kế | Nội dung hiện hành, nội dung cần review và nội dung bàn giao. |
| §12 | Tra cứu truy vết | Đối chiếu FR/AC/BR/DR/NFR/OI với mục WNS. |
| §13 | Quản lý thay đổi | Lịch sử phiên bản và phạm vi thay đổi của từng bản. |

---

<a id="wns-1"></a>

## 1. Mục đích và nguyên tắc áp dụng

<a id="wns-1-1"></a>

### 1.1. Mục đích

Tài liệu này xác định hợp đồng kỹ thuật chung cho cấu trúc Workflow, mô hình dữ liệu, Node, Edge, Action Node, biểu thức, quy tắc kiểm tra tính hợp lệ và cơ chế thực thi trong Genie.

Mục tiêu là bảo đảm các thành phần của hệ thống cùng hiểu và xử lý một Workflow theo những quy tắc thống nhất. Workflow được tạo thủ công và Workflow được sinh bằng mô hình ngôn ngữ lớn (LLM) phải sử dụng cùng cấu trúc, cùng quy tắc kiểm tra và cùng cơ chế thực thi.

<a id="wns-1-2"></a>

### 1.2. Thứ tự ưu tiên tài liệu

- SRS chi tiết là nguồn chuẩn xác định các yêu cầu phần mềm. [SRS List](../SRS_List.md) chỉ phục vụ tra cứu nhanh.
- Scope xác định ranh giới và phạm vi của Phase 1.
- Tài liệu này cụ thể hóa hợp đồng kỹ thuật để đáp ứng các yêu cầu trong SRS và Scope.
- Nếu phát hiện mâu thuẫn giữa tài liệu này với SRS hoặc Scope, phải ghi nhận để nhóm rà soát. Không tự ý dùng tài liệu này để thay đổi yêu cầu đã được thống nhất.

Các mã FR, AC, DR, NFR và OI được giữ nguyên nhằm bảo đảm khả năng truy vết giữa các tài liệu.

<a id="wns-1-3"></a>

### 1.3. Phạm vi hỗ trợ

Phase 1 hỗ trợ đúng sáu loại Node:

- `trigger`: bắt đầu Workflow.
- `output`: trả kết quả và kết thúc Workflow.
- `control`: đánh giá điều kiện và chọn nhánh thực thi.
- `loop`: lặp tuần tự qua một danh sách phần tử.
- `action`: thực thi mã nguồn do người dùng viết/chỉnh sửa hoặc LLM sinh trong môi trường cách ly.
- `transform`: chuyển đổi, ánh xạ dữ liệu và tùy chọn cập nhật một biến.

Không bổ sung loại Node độc lập cho Extract Value, Error Handling, Merge, LLM hoặc Code. Mã nguồn được cấu hình bên trong Action Node.

Các giới hạn khác:

- Action Node thực thi mã nguồn tùy chỉnh nhưng chỉ trong môi trường cách ly, bị giới hạn quyền truy cập và tài nguyên; không được gọi API bên ngoài trong Phase 1.
- Không thực thi Workflow song song hoặc phân tán.
- Không hỗ trợ vòng lặp lồng nhau hoặc Workflow con (Sub-workflow).
- Không tự động thử lại (retry) hoặc hoàn tác (rollback).
- Không quy định Framework, cơ sở dữ liệu, API, nhà cung cấp LLM (provider), giá trị timeout, thời hạn lưu giữ dữ liệu hoặc phương pháp đánh giá benchmark. Các nội dung này thuộc tài liệu thiết kế và kiểm thử tương ứng (§11).

<a id="wns-1-4"></a>

### 1.4. Quy ước trình bày và cách đọc

#### Ngôn ngữ

- Dùng tiếng Việt tường minh cho phần mô tả. Chỉ giữ thuật ngữ tiếng Anh khi đó là tên chuẩn, tên định danh, tên trường, tên trạng thái hoặc thuật ngữ chuyên môn cần phân biệt.
- Lần đầu dùng một thuật ngữ chuyên môn có thể ghi tiếng Việt kèm tên tiếng Anh trong ngoặc. Các lần sau ưu tiên dùng một cách gọi thống nhất.
- Không dịch hoặc tự đổi tên Node, port, operator, trường JSON, trạng thái hay mã định danh.
- Thuật ngữ chung của dự án tuân theo [SRS chi tiết §1.4](../SRS_Detail.md#section-1-4). WNS chỉ giải thích bổ sung khi cần làm rõ hợp đồng kỹ thuật.

#### Từ ngữ quy phạm

| Cách viết | Ý nghĩa |
| --- | --- |
| **Phải** | Yêu cầu bắt buộc; thành phần liên quan phải đáp ứng. |
| **Không được** | Hành vi bị cấm. |
| **Nên** | Khuyến nghị; nếu không áp dụng cần có lý do thiết kế. |
| **Có thể** | Khả năng được cho phép hoặc lựa chọn tùy điều kiện. |
| **Tùy chọn** | Trường hoặc cấu hình có thể không xuất hiện. |
| **Không yêu cầu** | Không thuộc mức nghiệm thu bắt buộc của Phase 1; không được suy diễn thành chức năng phải triển khai. |

#### Cấu trúc mô tả

Mỗi nhóm nội dung dùng mẫu phù hợp với bản chất của nó. Không bắt buộc có mục con nếu khía cạnh đó không áp dụng.

| Loại nội dung | Cấu trúc ưu tiên |
| --- | --- |
| Hợp đồng dữ liệu / Expression | Mục đích → cấu trúc và trường → quy tắc → ví dụ → truy vết. |
| Loại Node | Mục đích → cấu hình → đầu vào → hành vi → đầu ra → xử lý lỗi/giới hạn → truy vết. |
| Cơ chế thực thi / Validation | Mục đích → điều kiện đầu vào → trình tự xử lý → trạng thái/kết quả → lỗi và giới hạn → truy vết. |
| Trách nhiệm thành phần | Thành phần chịu trách nhiệm → việc phải làm → việc không được làm → điểm giao tiếp với hợp đồng khác. |

#### Mã, tên trường và liên kết

- Tên trường JSON dùng `camelCase`, trừ khi một hợp đồng bên ngoài quy định khác.
- Giá trị enum, tên port, `kind`, `source`, `op` và tên trạng thái phải được viết đúng như hợp đồng; không tự tạo biến thể chữ hoa/thường.
- Mã FR, AC, BR, DR, NFR, OI và WNS phải được giữ ổn định. Không tái sử dụng mã đã Retired cho ý nghĩa khác.
- Tham chiếu `§x.y` trỏ đến mục trong WNS. Mã FR/AC và các mã SRS khác được liên kết trực tiếp đến vị trí định nghĩa trong SRS.
- Mỗi quy tắc chỉ có một nơi định nghĩa chuẩn. Mục khác chỉ tóm tắt khi cần và phải dẫn đến nơi định nghĩa đó, không sao chép lại toàn bộ quy tắc.
- JSON trong code block là ví dụ minh họa hợp đồng; chỉ các quy tắc được mô tả bằng từ ngữ quy phạm mới xác định yêu cầu.

---

<a id="wns-2"></a>

## 2. Định nghĩa Workflow (Workflow Definition)

<a id="wns-2-1"></a>

### 2.1. Hợp đồng JSON

Các trường trong bảng và hợp đồng bên dưới là bắt buộc, trừ khi được ghi rõ là tùy chọn. Cấu trúc JSON này được dùng chung cho Workflow tạo thủ công và Workflow do LLM sinh ra.

| Trường | Kiểu dữ liệu / quy tắc |
| --- | --- |
| `schemaVersion` | Chuỗi có giá trị `"1.0"`. Đây là phiên bản của định dạng dữ liệu, không phải phiên bản Workflow. |
| `name` | Chuỗi không được rỗng. |
| `description` | Chuỗi, tùy chọn; chỉ dùng để mô tả Workflow. |
| `variables` | Map ánh xạ tên biến sang VariableSpec; có thể là `{}`. |
| `nodes` | Mảng Node (`Node[]`); mỗi Node phải có ID duy nhất. |
| `edges` | Mảng ControlEdge (`ControlEdge[]`); mỗi Edge phải có ID duy nhất. Data Binding được khai báo trong cấu hình Node, không lưu trong mảng này. |

Mỗi Workflow gắn với tài khoản tạo ra nó. Chỉ chủ sở hữu được truy cập Workflow, Version, Run và lịch sử tương ứng theo BR-14 và FR-ACC-06. Phiên đăng nhập và tài khoản thuộc hợp đồng dữ liệu hệ thống.

Các thông tin `workflowId`, `versionId`, `runId`, trạng thái xóa, thời điểm tạo và lịch sử quản lý thuộc metadata của hệ thống; không nằm trong Workflow Definition.

<a id="wns-2-2"></a>

### 2.2. Vòng đời Workflow

- **Draft:** Có thể lưu ngay cả khi chưa hợp lệ. Hệ thống phải giữ nguyên nội dung người dùng đang chỉnh sửa. Lưu Draft không tạo Version.
- **Tạo Version:** Tạo một ảnh chụp bất biến (immutable snapshot) của toàn bộ Workflow Definition, bao gồm cả thông tin bố cục và mã nguồn của mọi Action Node. Version chưa hợp lệ vẫn có thể được lưu, nhưng không được phép thực thi.
- **Khôi phục Version (Restore):** Tạo một Version mới từ ảnh chụp của Version được chọn, đồng thời cập nhật Draft. Không ghi đè Version cũ.
- **Thực thi (Run):** Yêu cầu thực thi phải chỉ định `workflowId`, `versionId` và dữ liệu đầu vào. Không nhận trực tiếp một graph tùy ý. Hệ thống phải thực hiện kiểm tra trước khi chạy (preflight) theo §8.2. Nếu sai quyền sở hữu, Workflow đã bị xóa mềm, Definition không hợp lệ, mã nguồn Action Node không hợp lệ hoặc runtime không khả dụng hoặc dữ liệu đầu vào không hợp lệ thì phải từ chối trước khi thực hiện tác vụ nghiệp vụ; trường hợp này không tạo một business run.
- Run đã được tiếp nhận sử dụng snapshot và Execution Context của chính nó khi Draft được sửa hoặc Version được khôi phục. Khi Workflow bị xóa mềm, Run còn Running phải bị hủy và chuyển sang Cancelled. Run đã kết thúc giữ nguyên trạng thái. Version và lịch sử vẫn được bảo toàn.

**Truy vết:** Xem [ma trận truy vết tương ứng tại §12](#trace-workflow-version).

---

<a id="wns-3"></a>

## 3. Mô hình dữ liệu và biểu thức

<a id="wns-3-1"></a>

### 3.1. TypeSpec — JSON Schema Subset

TypeSpec sử dụng một tập con có giới hạn của JSON Schema Draft 2020-12. Mục tiêu là dùng một chuẩn mô tả kiểu dữ liệu phổ biến, đồng thời giới hạn độ phức tạp để Editor, Validator, Engine và LLM có cùng cách hiểu.

Các keyword được hỗ trợ:

| Keyword | Quy tắc |
| --- | --- |
| `type` | Một trong `string`, `number`, `boolean`, `object`, `array`, `null`; cho phép mảng gồm một kiểu dữ liệu không-null và `null` để biểu diễn nullable. Không hỗ trợ union tổng quát. |
| `properties` | Chỉ dùng cho `object`; map tên thuộc tính sang schema con. |
| `required` | Chỉ dùng cho `object`; danh sách tên thuộc tính bắt buộc, không trùng và phải có trong `properties`. |
| `additionalProperties` | Chỉ dùng cho `object`; Boolean, mặc định theo JSON Schema nếu không khai báo. |
| `items` | Chỉ dùng cho `array`; schema áp dụng cho từng phần tử. Nếu bỏ qua, phần tử có thể là mọi JSON value hợp lệ. |

Không hỗ trợ `$ref`, `oneOf`, `anyOf`, `allOf` hoặc các keyword ngoài allowlist nêu trên. Không dùng `nullable` tùy chỉnh. Ví dụ nullable string:

``` json
{ "type": ["string", "null"] }
```

Validator phải kiểm tra schema tự thân thuộc đúng subset trước khi biên dịch hoặc sử dụng. Nếu triển khai bằng TypeScript, Ajv được ưu tiên làm thư viện kiểm tra JSON Schema; đây là khuyến nghị kỹ thuật, không phải yêu cầu bắt buộc về framework. Backend là nơi kiểm tra có thẩm quyền. Không bật các tùy chọn làm thay đổi dữ liệu như coercion, tự điền default hoặc xóa thuộc tính thừa.

Ví dụ object:

``` json
{
  "type": "object",
  "properties": {
    "customerId": { "type": "string" },
    "note": { "type": ["string", "null"] }
  },
  "required": ["customerId"],
  "additionalProperties": false
}
```

Các quy tắc bổ sung:

- Không tự động chuyển đổi kiểu dữ liệu: `"42"` khác `42`; `0` khác `false`.
- Tên khóa JSON phân biệt chữ hoa và chữ thường, không được trùng lặp.
- Object không phụ thuộc thứ tự khóa; Array có thứ tự và chỉ số bắt đầu từ `0`.
- `number` phải là số hữu hạn theo IEEE 754 binary64; không chấp nhận `NaN` hoặc `Infinity`.
- Không hỗ trợ kiểu Date riêng. Ngày giờ được biểu diễn bằng chuỗi theo quy ước của dữ liệu nghiệp vụ.
- Không dùng schema của Action Node để khai báo `inputSchema`/`outputSchema` riêng; dữ liệu vào đi qua Data Binding và kết quả phải là JSON-compatible theo FR-CODE-02/03.

**Truy vết:** Xem [ma trận truy vết tương ứng tại §12](#trace-data-expression).

<a id="wns-3-2"></a>

### 3.2. Giá trị thiếu (Missing) và giá trị rỗng (Null)

`Missing` và `Null` là hai trạng thái khác nhau, không được tự động chuyển đổi qua lại.

- **Missing:** Trường không xuất hiện trong object, biến chưa được gán, Node chưa chạy hoặc chỉ số truy cập nằm ngoài phạm vi của array. Missing không phải là một giá trị JSON.
- **Null:** Giá trị `null` được khai báo tường minh. Giá trị này chỉ hợp lệ nếu schema cho phép.
- Truy cập vào một giá trị scalar hoặc `null` bằng key/index không phù hợp sẽ gây lỗi binding.
- Trường input không bắt buộc có thể vắng mặt. Tuy nhiên, nếu một expression cố đọc giá trị đang Missing thì phải phát sinh lỗi Missing trước khi thực hiện tác vụ.
- `isNull` chỉ kiểm tra giá trị có thực sự là `null` hay không; không dùng để kiểm tra một giá trị có tồn tại hay không.
- Không được ghi hoặc tạo literal đại diện cho Missing.
- `exists` kiểm tra khả năng hiện diện: giá trị tồn tại (kể cả `null`) trả `true`; Missing trả `false`. `exists` không được che giấu Binding Error do truy cập sai kiểu hoặc đường dẫn không hợp lệ.
- `isNull` chỉ kiểm tra `null` tường minh; nếu toán hạng Missing thì phát sinh lỗi.
- Không có toán tử fallback mặc định trong hợp đồng hiện tại.

<a id="wns-3-3"></a>

### 3.3. VariableSpec

Cấu trúc VariableSpec:

``` json
{
  "schema": "TypeSpec",
  "initialValue": "JSONValue"
}
```

Trong đó `initialValue` là trường tùy chọn.

Ví dụ:

``` json
{
  "total": {
    "schema": { "type": "number" },
    "initialValue": 0
  },
  "customerName": {
    "schema": { "type": ["string", "null"] }
  }
}
```

Các quy tắc:

- Biến phải được khai báo trong Workflow Definition.
- Nếu có `initialValue`, giá trị khởi tạo phải phù hợp với schema của biến.
- Nếu bỏ qua `initialValue`, biến bắt đầu ở trạng thái Missing; trạng thái này khác với việc khởi tạo biến bằng `null`.
- Mỗi Run khởi tạo một bản sao độc lập của các biến. Phạm vi tồn tại của biến là toàn bộ Run; không có biến cục bộ riêng cho từng Loop.
- Các lượt thực thi tiếp theo đọc giá trị hiện tại của biến.
- Chỉ Node `transform` được phép ghi vào biến đã khai báo.
- `loopItem` và `loopIndex` thuộc Loop frame, không phải Workflow variable.
- Expression phải được phân giải và kiểm tra kiểu trước khi commit. Nếu có lỗi thì không ghi biến.
- Output đã lưu là bất biến và không được chia sẻ tham chiếu có thể thay đổi (mutable reference) với biến.

<a id="wns-3-4"></a>

### 3.4. Expression và Data Binding

Expression được biểu diễn bằng JSON và phải có trường phân biệt loại `kind`.

Không hỗ trợ template string, `eval`, mã tùy ý hoặc tự động phân tích một chuỗi literal thành expression.

| `kind` | Các trường | Kết quả |
| --- | --- | --- |
| `literal` | `value`: JSONValue | Giá trị cố định. |
| `ref` | `source`, `path` và các trường bổ sung theo bảng bên dưới | Đọc dữ liệu từ một nguồn. |
| `object` | `fields`: map tên trường sang Expression | Tạo một object mới. |
| `array` | `items`: mảng Expression | Tạo một array mới theo đúng thứ tự. |
| `op` | `op`, `args`: mảng Expression | Thực hiện một toán tử nằm trong danh sách cho phép. |

**Quy tắc của `path`:**

- `path` là một mảng các thành phần đường dẫn (segment).
- Segment kiểu chuỗi biểu thị khóa của object.
- Segment kiểu số nguyên không âm biểu thị chỉ số của array.
- `path: []` có nghĩa là đọc toàn bộ giá trị của nguồn.
- Không hỗ trợ wildcard, đường dẫn động hoặc tự phân tích cú pháp dot-path.

**Các giá trị `source`:**

| `source` | Trường bổ sung | Giá trị được đọc |
| --- | --- | --- |
| `input` | Không có | Dữ liệu đầu vào của Workflow. |
| `variable` | `name` | Giá trị hiện tại của biến. |
| `nodeOutput` | `nodeId`, `occurrence` | Output bất biến của một lượt thực thi thành công. |
| `loopItem` | `loopId` | Phần tử hiện tại của Loop; chỉ dùng trong body tương ứng. |
| `loopIndex` | `loopId` | Chỉ số hiện tại của Loop; chỉ dùng trong body tương ứng. |
| `error` | `nodeId`, `occurrence` | ErrorRecord đã được định tuyến đến nhánh lỗi, nếu khả dụng (§7.4). |

**Quy tắc của `occurrence`:**

- `{"kind":"root"}`: tham chiếu lượt thực thi ở phạm vi root. Output của Loop chỉ khả dụng sau khi Loop hoàn tất bình thường.
- `{"kind":"current"}`: tham chiếu Node nguồn và Node đích nằm trong cùng Loop body, tại cùng một iteration. Không được dùng bên ngoài body.
- `{"kind":"iteration","index":0}`: tham chiếu Node nguồn trong body tại iteration có chỉ số được chỉ định. `index` phải là số nguyên không âm và là giá trị literal. Có thể đọc một iteration đã chạy, kể cả sau khi Loop kết thúc hoặc từ một Loop khác. Nếu Loop nguồn vẫn đang chạy, chỉ được đọc iteration không vượt quá iteration hiện tại. Không tự động hiểu là iteration trước đó; iteration trong tương lai hoặc chưa chạy được xem là Missing.

Ví dụ tham chiếu output của Node:

``` json
{
  "kind": "ref",
  "source": "nodeOutput",
  "nodeId": "getCustomer",
  "occurrence": { "kind": "root" },
  "path": ["customer", "balance"]
}
```

Ví dụ tạo object từ nhiều nguồn:

``` json
{
  "kind": "object",
  "fields": {
    "customerId": {
      "kind": "ref",
      "source": "input",
      "path": ["customerId"]
    },
    "total": {
      "kind": "ref",
      "source": "variable",
      "name": "total",
      "path": []
    },
    "currency": {
      "kind": "literal",
      "value": "USD"
    }
  }
}
```

Các quy tắc thực thi:

- Expression phải được phân giải trước khi thực thi mã nguồn Action Node hoặc ghi biến.
- Expression không được tạo tác động phụ (side effect).
- Nếu một giá trị đã được cấu hình nhưng không tồn tại, toàn bộ expression phải báo lỗi; không tự động bỏ qua trường đó.
- Nếu muốn bỏ qua một tham số tùy chọn, không đưa trường tương ứng vào mapping.
- Binding có thể đọc dữ liệu từ nhiều nguồn, kể cả các Node không nằm liền kề nhau trong luồng điều khiển.
- Binding không kích hoạt Node, không chạy lại Node và không ghi biến.
- Bộ kiểm tra tĩnh (static validator) phải từ chối những tham chiếu chắc chắn không hợp lệ. Những tham chiếu chỉ có thể xác định khi chạy sẽ được kiểm tra tại thời điểm sử dụng (§8).

<a id="wns-3-5"></a>

### 3.5. Danh sách toán tử được phép (Operator Allowlist)

Expression evaluator chỉ hỗ trợ đúng 19 operator dưới đây. Không dùng `eval`, template string hoặc thực thi mã tùy ý để đánh giá Expression.

| `op` | Số lượng / kiểu đối số và quy tắc kết quả |
| --- | --- |
| `eq`, `ne` | 2 giá trị JSON; so sánh theo kiểu và nội dung. Object theo key/value, array theo thứ tự phần tử. |
| `gt`, `gte`, `lt`, `lte` | 2 Number hữu hạn; trả Boolean. |
| `and`, `or` | 2 Boolean; short-circuit trái sang phải. |
| `not` | 1 Boolean; trả Boolean phủ định. |
| `isNull` | 1 giá trị; `true` chỉ khi là `null`; Missing gây lỗi. |
| `exists` | 1 tham chiếu/giá trị có thể Missing; trả `true` nếu hiện diện, kể cả `null`; trả `false` nếu Missing. Binding Error khác vẫn phải được báo lỗi. |
| `add`, `sub`, `mul`, `div`, `mod` | Mỗi phép nhận đúng 2 Number hữu hạn; kết quả phải hữu hạn. `div` và `mod` cho số chia bằng 0 phải báo lỗi. `mod` theo phép remainder của JavaScript/TypeScript, ví dụ `-7 % 3 = -1`. |
| `toString` | 1 giá trị string/number/boolean; không phụ thuộc locale; Boolean chuyển thành chữ thường. |
| `toNumber` | 1 number hoặc chuỗi đúng cú pháp số JSON; không trim ngầm, không dùng dấu phân cách locale; kết quả hữu hạn. |
| `toBoolean` | 1 Boolean hoặc chuỗi chính xác `"true"`/`"false"`. |

Các quy tắc bổ sung:

- Không tự động ép kiểu. Sai arity, sai kiểu, conversion thất bại, chia/lấy dư cho 0, kết quả không hữu hạn hoặc operator không hỗ trợ đều gây lỗi.
- Missing không được sử dụng như JSON value thông thường. Ngoại lệ là toán hạng của `exists` theo quy tắc trên.
- `and`/`or` phải giữ short-circuit; evaluator không được resolve vô điều kiện mọi đối số trước khi đánh giá.
- Định nghĩa operator phải tập trung trong một Operator Registry do developer quản lý, gồm tên, arity, kiểu đầu vào/đầu ra và implementation. Editor/LLM chỉ nhận metadata cần thiết; không nhận implementation.
- Editor, Validator, Engine và LLM phải sử dụng cùng metadata/allowlist. Backend là nơi thực thi và kiểm tra cuối cùng.
- Thêm operator phải được review và cập nhật đồng bộ định nghĩa, implementation, catalog và kiểm thử. Không tự thêm operator ngoài allowlist.

**Truy vết:** Xem [ma trận truy vết tương ứng tại §12](#trace-data-expression).

<a id="wns-4"></a>

## 4. Node, Edge và quy tắc cấu trúc đồ thị

<a id="wns-4-1"></a>

### 4.1. Mô hình Node

| Trường | Kiểu dữ liệu / quy tắc |
| --- | --- |
| `id` | Chuỗi duy nhất và ổn định trong quá trình chỉnh sửa. |
| `type` | Một trong sáu giá trị `trigger`, `output`, `control`, `loop`, `action`, `transform`. |
| `label` | Chuỗi tùy chọn, chỉ phục vụ hiển thị; không được dùng làm tham chiếu. |
| `scope` | Chuỗi tùy chọn. Nếu bỏ qua thì Node thuộc phạm vi root; nếu có thì giá trị phải là ID của Loop sở hữu body. Không chấp nhận `null` hoặc chuỗi rỗng. |
| `config` | Object cấu hình theo loại Node (§5). |
| `position` | Tùy chọn, có dạng `{ "x": number, "y": number }`; chỉ phục vụ bố cục hiển thị. |

Các quy tắc:

- ID của Node và Edge phải là chuỗi không rỗng, phân biệt chữ hoa và chữ thường.
- Tên biến và tên khóa object không được rỗng.
- Không tái sử dụng ID của Node đã xóa nếu Draft vẫn còn tham chiếu cũ đến ID đó.
- Node Catalog phải cung cấp loại Node, mô tả, cấu hình, đầu vào/đầu ra, port và quy tắc tham chiếu. Mọi thành phần của hệ thống phải sử dụng cùng catalog.

<a id="wns-4-2"></a>

### 4.2. ControlEdge và port

Ví dụ:

``` json
{
  "id": "e1",
  "source": "trigger",
  "sourcePort": "next",
  "target": "getCustomer",
  "targetPort": "in"
}
```

Các quy tắc:

- `source` và `target` phải trỏ đến Node tồn tại trong cùng Workflow Definition.
- Port nguồn và port đích phải hợp lệ theo loại Node.
- ID Edge và bộ giá trị `(source, sourcePort, target, targetPort)` phải duy nhất.
- Hai nhánh `true` và `false` được phép nối đến cùng một Node bằng hai Edge riêng biệt.
- Không có độ ưu tiên Edge (priority). Không dùng thứ tự phần tử trong mảng `edges` để xác định thứ tự thực thi.
- Mảng `edges` chỉ chứa luồng điều khiển (control edge).

**Số lượng kết nối theo từng loại Node:**

| Loại Node | Kết nối đi vào | Kết nối đi ra |
| --- | --- | --- |
| `trigger` | 0 | `next`: đúng 1 |
| `output` | `in`: ít nhất 1 | 0 |
| `control` | `in`: ít nhất 1 | `true`: đúng 1, `false`: đúng 1, `error`: 0 hoặc 1 |
| `loop` | `in`: ít nhất 1, `return`: ít nhất 1 | `body`: đúng 1, `done`: đúng 1, `error`: 0 hoặc 1 |
| `action` | `in`: ít nhất 1 | `next`: đúng 1, `error`: 0 hoặc 1 |
| `transform` | `in`: ít nhất 1 | `next`: đúng 1, `error`: 0 hoặc 1 |

Các quy tắc bổ sung:

- Các giới hạn số lượng kết nối được áp dụng khi kiểm tra Workflow có đủ điều kiện thực thi hay không. Draft vẫn được phép lưu khi còn thiếu Edge.
- `trigger` và `loop` chỉ được đặt ở phạm vi root.
- Dữ liệu đầu vào của Trigger phải được kiểm tra trước khi Run bắt đầu.
- Trigger và Output không có port lỗi.
- **Quy tắc hội tụ:** Khi một token đi vào port `in` từ nhánh đã được chọn, Node đích được phép thực thi ngay. Node không phải chờ các nhánh khác đi vào cùng điểm hội tụ.
- Không có cơ chế chờ hội tụ (merge barrier).
- Node ở phạm vi root được thực thi tối đa một lần trong mỗi Run; Node trong body được thực thi tối đa một lần trong mỗi iteration.

<a id="wns-4-3"></a>

### 4.3. Kết nối dữ liệu (Data Connection)

- Data Flow được biểu diễn bằng `ref` trong expression của Node đích. Không lưu Data Edge trùng lặp trong mảng `edges`.
- Trình soạn thảo có thể hiển thị một Data Edge ảo (virtual data edge) với định danh `(targetNodeId, configExpressionPath, sourceReference)`.
- Input, variable và Loop frame không cần có Node nguồn riêng.
- Thêm, sửa hoặc xóa Data Connection tương ứng với việc sửa hoặc xóa binding. Thao tác này không làm thay đổi Control Edge.
- Draft vẫn có thể được lưu khi Data Binding chưa hợp lệ.
- Khi xóa Node, hệ thống phải xóa hoặc đánh dấu không hợp lệ các Control Edge liên quan. Validator phải phát hiện binding vẫn tham chiếu đến ID đã bị xóa.
- Không tự động thay đổi nguồn dữ liệu hoặc tự nối lại graph.
- Data Connection không tạo token và không tạo cơ chế chờ hội tụ.

<a id="wns-4-4"></a>

### 4.4. Phạm vi Loop và quy tắc hội tụ

- Edge từ port `loop.body` phải đi đến Node có `scope = loop.id`.
- Edge từ `loop.done` hoặc `loop.error` phải đi đến Node thuộc phạm vi root.
- Edge trong cùng phạm vi phải nối vào port `in`.
- Từ root đi vào body chỉ được thực hiện thông qua port `body` của Loop sở hữu body đó.
- Từ body quay về root chỉ được thực hiện thông qua port `return` của Loop sở hữu body đó.
- Không cho phép nối chéo giữa hai Loop body.
- Nếu loại bỏ các Edge đi vào port `return`, mỗi phạm vi phải tạo thành một đồ thị có hướng không chu trình (DAG).
- Mọi Node thuộc root hoặc body phải có thể được tiếp cận từ Trigger hoặc điểm bắt đầu body tương ứng.
- Mọi đường đi trong root phải kết thúc tại Output, xét cả các đường `done`/`error` của Loop.
- Mọi đường đi trong body phải kết thúc tại `return` hoặc Output; trong đó phải tồn tại ít nhất một đường đi đến `return`.
- `return` kết thúc iteration hiện tại và yêu cầu Loop chuyển sang iteration tiếp theo. Nó không tạo một lần thực thi Loop mới.
- Nếu Output được thực thi bên trong body, toàn bộ Run kết thúc sớm; những iteration còn lại không được thực thi.
- Control chỉ phát token qua `true` hoặc `false`.
- Action và Transform chỉ phát token qua `next` hoặc `error`.
- Khi có lỗi, Node không được phát token qua port thành công.
- Không hỗ trợ nhiều token thực thi song song.
- Trong body, Error Edge chỉ được nối đến Node cùng phạm vi hoặc port `return` của Loop sở hữu body. Không được nhảy tùy ý từ body ra root.
- Lỗi trong body chưa được xử lý sẽ làm Run chuyển sang Failed. Loop không tự động bắt lỗi.

Ví dụ luồng:

``` text
Trigger → Loop ──done──→ Output
          │ body
          ▼
       Transform ──next → return──→ Loop
          └──error (optional)──→ Output trong body
```

**Truy vết:** Xem [ma trận truy vết tương ứng tại §12](#trace-graph).

---

<a id="wns-5"></a>

## 5. Các loại Node được hỗ trợ

Các trường cấu hình được quy định bên dưới. Port được xác định theo §4.2. Quy tắc xử lý lỗi và trạng thái thực thi được xác định tại §7.

<a id="wns-5-1"></a>

### 5.1. Trigger (`trigger`) — FR-NODE-06

**Mục đích:** Bắt đầu một Run và đưa dữ liệu đầu vào của Workflow vào luồng thực thi.

**Cấu hình:** `{}`.

**Hành vi và đầu ra:**

- Mỗi Workflow phải có đúng một Trigger thuộc phạm vi root.
- Run được khởi tạo thủ công (Manual Trigger) với Version và dữ liệu đầu vào hợp lệ.
- Output của Trigger là bản sao dữ liệu đầu vào Workflow; Trigger phát port `next` đúng một lần.
- `ref` đến nguồn `input` đọc cùng nội dung dữ liệu đầu vào này.

**Giới hạn:**

- Không tự động kích hoạt Workflow khi mở, lưu, kiểm tra tính hợp lệ hoặc sinh Workflow.
- Không hỗ trợ lịch chạy (schedule) hoặc webhook trong hợp đồng này.

<a id="wns-5-2"></a>

### 5.2. Output (`output`) — FR-NODE-07

**Mục đích:** Trả kết quả nghiệp vụ và kết thúc Run.

**Cấu hình:** `value: Expression`.

**Hành vi và đầu ra:**

- Kết quả của expression phải là object. Workflow không khai báo schema đầu ra chung.
- Khi expression được phân giải và kiểm tra thành công, giá trị thu được trở thành kết quả nghiệp vụ (Business Result), Run chuyển sang `Completed` và không phát token tiếp theo.
- Một Workflow có thể có nhiều Output Node, nhưng mỗi Run chỉ được kết thúc một lần.
- Output nằm trong Loop body cũng kết thúc toàn bộ Run.

**Xử lý lỗi:** Nếu binding hoặc kiểu dữ liệu không hợp lệ, Run phải chuyển sang `Failed`; không được tạo kết quả giả.

<a id="wns-5-3"></a>

### 5.3. Control (`control`) — FR-NODE-08

**Mục đích:** Đánh giá một điều kiện Boolean và chọn đúng một nhánh thực thi.

**Cấu hình:** `condition: Expression`.

**Hành vi và đầu ra:**

- Kết quả của expression phải là Boolean; không áp dụng quy tắc chuyển đổi truthy/falsy.
- Output của Node có dạng `{"result": true}` hoặc `{"result": false}`.
- Nếu kết quả là `true`, Node phát token qua port `true`; nếu là `false`, Node phát token qua port `false`.
- Việc đánh giá điều kiện phải tuân theo allowlist và ngữ nghĩa operator tại §3.5.

**Xử lý lỗi:** Nếu phân giải expression thất bại hoặc kết quả không phải Boolean, Node chuyển sang `Failed`. Nếu có Error Edge hợp lệ thì định tuyến lỗi qua port `error`; không phát token qua `true` hoặc `false`.

<a id="wns-5-4"></a>

### 5.4. Loop (`loop`) — FR-NODE-10

**Mục đích:** Lặp tuần tự qua từng phần tử của một collection.

**Cấu hình:** `collection: Expression`.

**Hành vi:**

- Kết quả của expression phải là Array.
- Khi token đi vào port `in`, Loop phân giải expression và tạo snapshot của collection đúng một lần. Nếu có lỗi, Loop đi qua port `error` nếu có; nếu không, Run chuyển sang `Failed`. Body không được thực thi khi collection không hợp lệ.
- Loop thực hiện For Each tuần tự theo chỉ số từ `0` đến `length - 1`.
- Mỗi iteration cung cấp `loopItem` và `loopIndex` ở chế độ chỉ đọc (read-only).
- Transform có thể cập nhật biến tích lũy trong quá trình lặp. Execution Record của các Node trong body được lưu riêng theo từng iteration.
- Khi token đi vào `return`, Loop ghi nhận một iteration đã hoàn tất. Nếu vẫn còn phần tử, Loop chuyển token sang `body` để thực hiện iteration tiếp theo.
- Nếu collection rỗng, Loop đi thẳng đến `done` với `iterationsCompleted = 0`.
- Loop không tự động tổng hợp output của các Node trong body. Muốn đọc output của một iteration cụ thể, sử dụng `occurrence.iteration`; muốn tổng hợp kết quả, sử dụng biến tích lũy.
- Không tự động tham chiếu output của iteration trước.

**Đầu ra:**

- Khi đã xử lý hết phần tử, Loop đóng frame, tạo output `{"iterationsCompleted": n}` và phát port `done` đúng một lần.
- Output của Loop chưa khả dụng trong khi body vẫn đang thực thi.

**Xử lý lỗi và giới hạn:**

- Nếu vượt giới hạn iteration, đây là lỗi nghiêm trọng (fatal); không định tuyến qua Error Edge.
- Execution Record của Loop ở phạm vi root giữ trạng thái `Running` trong khi body thực thi.
- Khi Run kết thúc sớm hoặc xảy ra lỗi, frame được đóng theo §7.3. Không phát `done` và không tạo output thành công giả.

<a id="wns-5-5"></a>

### 5.5. Action (`action`) — FR-NODE-11, FR-CODE-01–06

**Mục đích:** Thực thi mã nguồn tùy chỉnh để xử lý dữ liệu và logic nội bộ của Workflow.

Action là một trong sáu loại Node cố định. Người dùng có thể viết/chỉnh sửa mã nguồn hoặc nhận mã nguồn do LLM sinh; không tạo loại Node mới.

**Cấu hình logic tối thiểu:**

- `sourceCode: string`: mã nguồn thực thi được lưu trong cấu hình Action Node và Workflow Definition.
- `inputs: Expression`: biểu thức tạo object dữ liệu vào từ Data Binding; đây là dữ liệu duy nhất mà mã nguồn nhận từ Workflow.
- Tên trường `sourceCode` và `inputs` hiện là đề xuất của WNS, chưa được xem là tên trường chính thức cho đến khi nhóm xác nhận. Ngôn ngữ, runtime và định dạng mã nguồn được chốt trong SDD theo OI-16.

**Nguyên tắc:**

- Không yêu cầu khai báo `inputSchema` hoặc `outputSchema` riêng cho Action Node.
- Quy tắc lưu mã nguồn, phân giải dữ liệu vào, kiểm tra kết quả, kiểm tra cú pháp, cách ly, giới hạn tài nguyên và xử lý lỗi được định nghĩa tập trung tại [§6](#wns-6) và [§7](#wns-7).

<a id="wns-5-6"></a>

### 5.6. Transform (`transform`) — FR-NODE-12

**Mục đích:** Tạo giá trị mới từ Expression và, nếu được cấu hình, cập nhật một biến của Workflow.

**Cấu hình:** `value: Expression` và trường `assignTo: string` tùy chọn.

**Hành vi:**

- `value` trả về một giá trị JSON; có thể dùng để trích xuất, chuyển đổi kiểu, ánh xạ dữ liệu hoặc tính toán.
- Nếu có `assignTo`, giá trị phải là tên một biến đã khai báo.
- Khi gán biến, Engine phải kiểm tra giá trị phù hợp với schema của biến trước khi ghi hoặc ghi đè.
- Nếu không có `assignTo`, Transform chỉ tạo output và không thay đổi biến.
- Không tự động gán biến dựa trên `label` hoặc ID của Node.

**Đầu ra và tính toàn vẹn:**

- Output của Transform luôn là kết quả expression, kể cả khi Node có thực hiện gán biến.
- Output và thay đổi biến phải được commit nhất quán.
- Không sửa đổi input hoặc output đã được lưu trước đó.
- Khi thành công, Node phát port `next`.

**Xử lý lỗi:** Nếu phân giải expression hoặc kiểm tra kiểu thất bại, không được ghi nhận thay đổi thành công. Node đi qua Error Edge nếu hợp lệ; nếu không, Run chuyển sang `Failed`.

**Ghi chú rà soát:** Bản dự thảo hiện dùng trường `assignTo` kiểu chuỗi, nên một lượt Transform chỉ gán một biến. Đây là lựa chọn thiết kế cần review chéo trước khi chốt; nếu cần cập nhật nhiều biến, có thể nối tiếp nhiều Transform Node.

**Truy vết:** Xem [ma trận truy vết tương ứng tại §12](#trace-node).

---

<a id="wns-6"></a>

## 6. Hợp đồng mã nguồn Action Node

<a id="wns-6-1"></a>

### 6.1. Lưu trữ và định danh mã nguồn

- Mã nguồn là một phần của `config` thuộc Action Node trong Workflow Definition; không tạo Tool Definition, Tool Registry hoặc Tool ID.
- Mã nguồn phải được lưu cùng Draft và được đưa vào snapshot Version. Restore phải khôi phục đúng mã nguồn của Version nguồn.
- Mỗi Action Node có cấu hình mã nguồn độc lập. Việc nhiều Node có nội dung mã nguồn giống nhau không tạo ra một implementation dùng chung có vòng đời riêng.
- Thay đổi không tương thích của mã nguồn chỉ ảnh hưởng Draft/Version mới; không sửa snapshot cũ.
- Không lưu credential, secret hoặc API key trong Workflow Definition hay mã nguồn.

<a id="wns-6-2"></a>

### 6.2. Hợp đồng dữ liệu vào

- Engine phân giải `inputs` theo Expression/Data Binding contract tại §3.4 trước khi gọi runtime.
- `inputs` phải là object JSON-compatible. Mọi giá trị Missing hoặc Binding Error phải được xử lý trước khi thực thi mã nguồn.
- Mã nguồn chỉ nhận bản sao dữ liệu đầu vào được binding. Không truyền Execution Context, biến nội bộ, Node output store, Loop frame hoặc đối tượng runtime có khả năng truy cập ngược.
- Data Binding là read-only; Action Node không được sửa dữ liệu nguồn hoặc ghi Workflow variable. Muốn cập nhật biến, dùng Transform Node.

<a id="wns-6-3"></a>

### 6.3. Hợp đồng kết quả

- Mã nguồn phải trả về một giá trị có thể biểu diễn thành JSON value.
- Engine phải serialize/validate kết quả trước khi commit output.
- Không chấp nhận `undefined`, function, symbol, cyclic object, NaN, Infinity hoặc giá trị runtime-specific không có biểu diễn JSON theo hợp đồng.
- Output thành công là bất biến và được lưu theo `(nodeId, occurrence)` như các Node khác.
- Không khai báo schema đầu vào/đầu ra riêng cho Action Node. Kiểm tra cấu trúc dữ liệu dựa trên JSON compatibility và các binding/schema liên quan.

<a id="wns-6-4"></a>

### 6.4. Kiểm tra cú pháp và thực thi cách ly

- Cùng một quy tắc kiểm tra cú pháp áp dụng cho mã nguồn do người dùng viết và mã nguồn do LLM sinh.
- Kiểm tra cú pháp không đồng nghĩa với chứng minh mã nguồn an toàn hoặc đúng nghiệp vụ.
- Mã nguồn chỉ được chạy trong sandbox cách ly; không có quyền gọi API bên ngoài hoặc tích hợp dịch vụ bên ngoài trong Phase 1.
- Sandbox phải cô lập mã nguồn khỏi host và Execution Context; quyền filesystem, network, process, environment và các tài nguyên khác phải bị giới hạn theo thiết kế SDD.
- Thời gian thực thi và tài nguyên phải có giới hạn hữu hạn. Khi vượt giới hạn, runtime phải dừng hoặc cô lập tiến trình thực thi và báo lỗi cho Engine.
- Ngôn ngữ, runtime, sandbox technology, giới hạn cụ thể và cơ chế cancellation được quyết định trong SDD theo OI-09/OI-16; WNS không tự chọn công nghệ.

**Truy vết:** Xem [ma trận truy vết tương ứng tại §12](#trace-code).

<a id="wns-7"></a>

## 7. Execution Context, lỗi và quy tắc thực thi Run

<a id="wns-7-1"></a>

### 7.1. Mô hình Execution Context

Execution Context là vùng dữ liệu riêng của một Run. Mỗi Run có context độc lập, không chia sẻ trạng thái thực thi với Run khác.

| Dữ liệu | Định danh / vòng đời |
| --- | --- |
| Input | Object chỉ đọc sau preflight; tồn tại riêng trong từng Run. |
| Variables | Map tên biến sang giá trị hiện tại hoặc Missing; tồn tại riêng trong từng Run. |
| Node outputs | Ánh xạ `(nodeId, occurrence)` sang giá trị bất biến; chỉ được tạo sau khi Node thực thi thành công. |
| Node errors | Ánh xạ `(nodeId, occurrence)` sang ErrorRecord; lượt thực thi bị lỗi không có success output. |
| Loop frame | Gồm Loop ID, snapshot collection, index hiện tại và số iteration đã hoàn tất; chỉ tồn tại khi Loop đang chạy. |
| Execution records | Gồm Run/version/node ID, sequence, occurrence, status, input/output/error, tham chiếu cấu hình Action Node nếu có và timestamp tùy chọn. |

Các quy tắc:

- Execution Record ở phạm vi root sử dụng `root`.
- Execution Record trong body sử dụng `iteration` cùng index của Loop sở hữu body.
- Reference đọc dữ liệu từ context nội bộ, không đọc dữ liệu log đã được che hoặc lược bỏ (redacted).
- Cách lưu trữ vật lý và thời hạn lưu giữ dữ liệu thuộc SDD/ERD.

<a id="wns-7-2"></a>

### 7.2. Trình tự thực thi

1.  Thực hiện preflight theo §8.2. Nếu thất bại, từ chối Run trước khi thực hiện tác vụ nghiệp vụ.
2.  Gắn cố định Version được chọn (pin version), tạo Run ở trạng thái `Running` và khởi tạo Execution Context mới. Sau đó cấp một token tại Trigger.
3.  Với mỗi lượt thực thi Node:
    - Kiểm tra giới hạn thực thi.
    - Tạo Execution Record.
    - Phân giải và kiểm tra dữ liệu đầu vào.
    - Thực thi Node.
    - Kiểm tra kết quả.
    - Commit output hoặc thay đổi biến.
    - Chọn đúng một port tiếp theo.
    - Nếu xảy ra lỗi, xử lý theo §7.4.
4.  Loop điều phối `body`, `return` và `done` theo §5.4. Tại một thời điểm chỉ có một token và tối đa một tác vụ nghiệp vụ được thực hiện.
5.  Khi Output hợp lệ được tạo, Run chuyển sang `Completed`. Nếu có lỗi chưa được xử lý hoặc lỗi nghiêm trọng, Run chuyển sang `Failed`. Nếu Workflow bị xóa mềm khi Run còn Running, chuyển sang `Cancelled`, dừng token và bỏ qua kết quả thành công trả về muộn. Token phải dừng khi Run đạt trạng thái kết thúc. Lịch sử thực thi được lưu cùng Version và Execution Record tương ứng; không tái sử dụng Execution Context cho Run khác.

Không suy ra thứ tự thực thi từ thứ tự phần tử trong mảng `nodes`/`edges`, vị trí hiển thị hoặc quan hệ phụ thuộc dữ liệu. Workflow tạo thủ công và Workflow do LLM sinh phải sử dụng cùng một luồng kiểm tra và thực thi.

<a id="wns-7-3"></a>

### 7.3. Trạng thái và giám sát thực thi

| Đối tượng | Trạng thái / ý nghĩa |
| --- | --- |
| Run | `Running`, `Completed` (đã tạo Business Result dạng object), `Failed` (không tạo được Business Result hoàn chỉnh), `Cancelled` (Run bị hủy do xóa mềm Workflow). |
| Node Execution | `Running`, `Completed`, `Failed`. Loop có thêm `EndedEarly` khi Output trong body kết thúc Run hợp lệ trước khi Loop hoàn tất. |
| Node chưa được thực thi | Không tạo Execution Record giả. Trình soạn thảo suy ra trạng thái `Not executed` từ Workflow Definition và Execution Record theo từng iteration. |

Các quy tắc:

- Khi Loop hoàn tất bình thường, Loop có trạng thái `Completed` và output chứa `iterationsCompleted`.
- Nếu body gặp lỗi nghiêm trọng hoặc lỗi chưa được xử lý, Loop chuyển sang `Failed`.
- Nếu Output trong body kết thúc Run hợp lệ, Loop chuyển sang `EndedEarly`.
- Hai trường hợp `Failed` và `EndedEarly` không tạo Loop success output.
- Khi Run đã kết thúc, không được để lại Execution Record ở trạng thái `Running`.
- Khi hủy Run do xóa Workflow, yêu cầu dừng mã nguồn Action Node đang chạy nếu runtime hỗ trợ. Không commit kết quả đến muộn. Node Execution đang Running chuyển sang Failed với nguyên nhân hủy để không còn bản ghi Running.
- `sequence` thể hiện thứ tự bắt đầu lượt thực thi. Loop ở trạng thái `Running` trong khi body chạy không có nghĩa là hệ thống đang thực thi song song.
- Lịch sử phải phân biệt lỗi kỹ thuật, lỗi đã được định tuyến/xử lý và trường hợp nghiệp vụ từ chối.
- Không lưu hoặc hiển thị secrets/API keys trong history, log, error hoặc catalog.
- Dữ liệu nhạy cảm phải được che theo NFR-04. Chi tiết về thời hạn lưu giữ và chính sách dữ liệu thuộc OI-13.

<a id="wns-7-4"></a>

### 7.4. Xử lý lỗi

Ví dụ ErrorRecord:

``` json
{
  "code": "ACTION_TIMEOUT",
  "message": "Action Node did not complete within its allowed time",
  "nodeId": "getInventory",
  "occurrence": { "kind": "root" }
}
```

Các quy tắc:

- ErrorRecord gắn với Node phải có các trường `code`, `message`, `nodeId` và `occurrence`.
- ErrorRecord trong body sử dụng `{"kind":"iteration","index":n}`. Giá trị `current` chỉ là bộ chọn tham chiếu (selector).
- Lỗi ở cấp Run có thể không gắn với Node cụ thể.
- Error Reference chỉ được đọc ErrorRecord đã được làm sạch dữ liệu (sanitized) và đã được định tuyến.
- Không cung cấp stack trace hoặc secret qua Error Reference.
- `code` không phải HTTP status code.

**Phân loại lỗi và cách xử lý:**

| Loại lỗi | Cách xử lý |
| --- | --- |
| Missing, đường dẫn không hợp lệ, sai kiểu, lỗi expression/chuyển đổi, input hoặc assignment sai schema | Node chuyển sang `Failed` trước khi thực hiện tác vụ hoặc ghi biến; định tuyến qua port `error` nếu hợp lệ. |
| mã nguồn Action Node không hợp lệ hoặc runtime không khả dụng, exception/lỗi runtime hoặc output không hợp lệ | Node chuyển sang `Failed`; định tuyến qua port `error` nếu hợp lệ. Không tạo output giả. |
| Action Node timeout | Ngừng chờ, ghi nhận lỗi và định tuyến qua port `error` nếu hợp lệ. Bỏ qua kết quả trả về muộn; không giả định rằng tác động phụ đã được hoàn tác. |
| Run timeout hoặc vượt giới hạn Loop | Lỗi nghiêm trọng, Run chuyển sang `Failed`; không định tuyến qua Error Edge và không thực hiện tác vụ tiếp theo. |
| Output lỗi, context không an toàn hoặc lỗi không có Error Edge hợp lệ | Run chuyển sang `Failed` và ghi nhận nguyên nhân. |

**Các mã lỗi đề xuất:**

- `BINDING_MISSING`
- `BINDING_PATH_INVALID`
- `TYPE_MISMATCH`
- `EXPRESSION_INVALID`
- `ACTION_RUNTIME_UNAVAILABLE`
- `ACTION_EXECUTION_FAILED`
- `ACTION_OUTPUT_INVALID`
- `ACTION_TIMEOUT`
- `RUN_TIMEOUT`
- `LOOP_LIMIT_EXCEEDED`
- `INTERNAL_ERROR`

Nếu được phép, mã lỗi từ runtime có thể được giữ trong metadata đã làm sạch dữ liệu. Engine phải phân loại lỗi theo các nhóm ổn định. Khi mở rộng, mã lỗi và thông điệp phải được đồng bộ với API.

**Khi định tuyến lỗi:**

- Ghi nhận Node ở trạng thái `Failed` và tạo ErrorRecord.
- Không commit biến hoặc output thành công của lượt thực thi bị lỗi.
- Chỉ phát token qua port `error`, không phát qua port thành công.
- Nhánh lỗi có thể đọc `source: "error"`.
- Sau điểm hội tụ, Error Reference chỉ khả dụng nếu lỗi thực sự đã được định tuyến đến luồng đó. Nếu không, giá trị được xem là Missing.
- Không tự động gán biến từ ErrorRecord.
- Nếu luồng lỗi đi đến một Output hợp lệ, Run có thể chuyển sang `Completed`; các lỗi đã được định tuyến trên luồng đó được xem là đã xử lý. ErrorRecord và trạng thái `Failed` ban đầu của Node vẫn phải được giữ lại.
- Nếu phát sinh lỗi mới, áp dụng cùng quy tắc.
- Lỗi chưa được xử lý hoặc lỗi nghiêm trọng luôn làm Run chuyển sang `Failed`.
- Không tự động bỏ qua lỗi, retry hoặc rollback.
- Một kết quả từ chối về mặt nghiệp vụ nhưng đúng hợp đồng vẫn có thể dẫn đến `Completed`; không tự động định tuyến kết quả đó sang nhánh lỗi.

<a id="wns-7-5"></a>

### 7.5. Giới hạn thực thi (OI-09)

- SDD phải xác định các giá trị hữu hạn và cơ chế cancellation cho Run timeout, Action Node timeout và giới hạn số iteration của Loop.
- Run deadline bắt đầu từ thời điểm hệ thống tiếp nhận yêu cầu và bao gồm cả thời gian thực thi các Node, kể cả Action Node.
- Run deadline có mức ưu tiên cao hơn Action Node timeout. Action Node timeout không được kéo dài Run deadline.
- Nếu Action Node timeout xảy ra trước Run deadline, lỗi có thể được định tuyến qua Error Edge hợp lệ.
- Số iteration được tính theo số lượt đã bắt đầu trên từng Loop trong một Run. Hệ thống kiểm tra giới hạn trước khi bắt đầu lượt tiếp theo.
- Collection rỗng không tiêu thụ iteration.
- Nếu vẫn còn phần tử nhưng đã đạt giới hạn, Run chuyển sang `Failed` trước khi bắt đầu iteration vượt giới hạn.
- Khi Run bị hủy do xóa Workflow hoặc xảy ra lỗi nghiêm trọng, không được tạo token hoặc thực thi mã nguồn Action Node mới; không commit kết quả thành công trả về muộn.

**Truy vết:** Xem [ma trận truy vết tương ứng tại §12](#trace-execution-monitoring).

---

<a id="wns-8"></a>

## 8. Hợp đồng kiểm tra tính hợp lệ (Validation Contract)

Validator phải sử dụng cùng một bộ quy tắc cho Trình soạn thảo, Workflow do LLM sinh và preflight. Quá trình validation không được thực thi mã nguồn Action Node hoặc tạo Run.

Draft và Version vẫn có thể được lưu dù validation thất bại, nhưng không được đánh dấu là có thể thực thi nếu chưa vượt qua preflight.

<a id="wns-8-1"></a>

### 8.1. Các quy tắc kiểm tra tĩnh

| ID | Nội dung kiểm tra | Truy vết SRS |
| --- | --- | --- |
| V-01 | `schemaVersion`, cấu trúc JSON, trường bắt buộc, discriminator, kiểu dữ liệu trường, ID/khóa; không chấp nhận khóa trùng hoặc trường thực thi nằm ngoài hợp đồng. | FR-VAL-02/03 |
| V-02 | Chỉ sử dụng sáu loại Node; ID Node/Edge duy nhất; có đúng một Trigger ở root và ít nhất một Output. | FR-VAL-02 |
| V-03 | Kiểm tra `source`/`target`, port, số lượng kết nối và phạm vi (scope). | FR-EDGE-05/06, FR-VAL-02/04 |
| V-04 | Kiểm tra khả năng tiếp cận, điều kiện kết thúc, DAG theo từng scope và back-edge chỉ quay về `return` của Loop sở hữu; không có vòng lặp lồng nhau hoặc chu trình tùy ý. | FR-VAL-04 |
| V-05 | Kiểm tra config, TypeSpec, biến/`initialValue`, cú pháp expression, số lượng và kiểu đối số của operator ở mức tĩnh. | FR-VAL-03/05 |
| V-06 | Kiểm tra cấu hình Action Node, sự hiện diện của mã nguồn và cú pháp theo ngôn ngữ/runtime được hỗ trợ; không thực thi mã nguồn trong validation. | FR-CODE-01/04, FR-VAL-05 |
| V-07 | Kiểm tra nguồn binding, occurrence, path, tham chiếu Loop, biến đích của assignment và kiểu output; từ chối tham chiếu không tồn tại hoặc chắc chắn không khả dụng. | FR-VAL-03/05, FR-NODE-05 |
| V-08 | Kiểm tra condition là Boolean, collection là Array, Output là object và assignment phù hợp kiểu biến nếu có thể xác định tĩnh. | FR-VAL-03/05 |
| V-09 | Kiểm tra Error Edge đúng port/target/scope; Error Reference không trỏ đến lỗi chắc chắn chưa được định tuyến trước thời điểm đọc. | FR-VAL-04/05, FR-EXEC-07 |

Các quy tắc bổ sung:

- Phải phân biệt lỗi schema, lỗi graph và trường hợp chỉ có thể xác định khi chạy (runtime-dependent).
- TypeSpec mở hoặc chưa xác định không được mặc định xem là tương thích; phải kiểm tra tại runtime.
- Phải phân tích khả năng tiếp cận và thứ tự thực thi.
- Nếu một tham chiếu chắc chắn không tồn tại, validation phải thất bại.
- Nếu một tham chiếu chỉ tồn tại trên một số nhánh, validator có thể phát cảnh báo (warning); nếu luồng thực tế đi vào nhánh không có giá trị thì runtime phải phát sinh lỗi.
- Phân tích phải tôn trọng quy tắc short-circuit.
- Validation không được tạo tác động phụ.
- Ví dụ `Trigger → A → B → C`: C đọc output của A là hợp lệ; A đọc output của C chắc chắn không hợp lệ. Sau điểm hội tụ, output chỉ tồn tại ở nhánh `true` có thể bị Missing nếu luồng thực thi đến từ nhánh `false`. Không cần Merge Node.

<a id="wns-8-2"></a>

### 8.2. Các giai đoạn kiểm tra

| Giai đoạn | Nội dung kiểm tra / xử lý khi thất bại |
| --- | --- |
| Kiểm tra Draft/Version | Thực hiện V-01–09; không cần dữ liệu đầu vào của Run; trả về diagnostics và không thực thi Workflow. |
| Preflight | Thực hiện lại V-01–09 trên Version được chọn; kiểm tra phiên đăng nhập, quyền sở hữu theo FR-ACC-06, trạng thái xóa mềm và dữ liệu đầu vào là object; từ chối trước khi thực hiện tác vụ nghiệp vụ nếu thất bại. |
| Runtime trước khi thực hiện tác vụ | Kiểm tra ref/path/occurrence, Missing, kiểu expression/arguments, khả năng sẵn sàng của runtime sandbox và giới hạn thực thi; xử lý theo quy tắc Node error/fatal tại §7.4. |
| Runtime trước khi commit | Kiểm tra kết quả handler, kiểu output/assignment theo hợp đồng Node, Action Node hoặc biến và deadline; nếu lỗi thì không ghi nhận thành công. |

Việc vượt qua validation không chứng minh mã nguồn Action Node đúng nghiệp vụ hoặc Workflow thực hiện SOP chính xác. Đánh giá hiệu quả thuộc OI-11.

<a id="wns-8-3"></a>

### 8.3. Diagnostics

Ví dụ:

``` json
{
  "valid": false,
  "diagnostics": [
    {
      "severity": "error",
      "code": "NODE_CONFIG_REQUIRED",
      "message": "Action node requires sourceCode",
      "nodeId": "checkInventory",
      "path": ["nodes", 1, "config", "sourceCode"]
    }
  ]
}
```

Các quy tắc:

- `valid` là `true` nếu không có diagnostic nào có `severity` là `error`.
- `diagnostics` là một mảng.
- Mỗi Diagnostic có các trường `severity` (`error`/`warning`), `code` và `message`.
- Các trường `nodeId`, `edgeId`, `path` là tùy chọn.
- `path` trỏ đến vị trí trong Workflow Definition hoặc dữ liệu đầu vào đang được kiểm tra.
- ID/Version không hợp lệ, không thuộc Workflow tương ứng hoặc Workflow đã bị xóa mềm phải trả về lỗi quản lý tương ứng. HTTP status thuộc phạm vi API.
- Trình soạn thảo phải đánh dấu vị trí lỗi dựa trên ID/path.
- Nếu Workflow do LLM sinh không hợp lệ, hệ thống phải báo lỗi và không cho thực thi. Không bắt buộc có cơ chế tự động sửa lỗi (auto-repair).

**Truy vết:** Xem [ma trận truy vết tương ứng tại §12](#trace-validation).

---

<a id="wns-9"></a>

## 9. Hợp đồng dùng chung cho Trình soạn thảo và LLM

<a id="wns-9-1"></a>

### 9.1. Trình soạn thảo

- Phải giữ đầy đủ Workflow Definition, thông tin bố cục và mã nguồn của từng Action Node.
- Hỗ trợ sáu loại Node được quy định trong tài liệu.
- Cung cấp biểu mẫu cấu hình Node, port và Data Binding theo Node Catalog.
- Cung cấp vùng nhập/xem/chỉnh sửa mã nguồn bên trong Action Node; cho phép người dùng review và chỉnh sửa mã nguồn do LLM sinh.
- Cho phép lưu Draft chưa hợp lệ; hiển thị diagnostics theo ID/path và vị trí mã nguồn khi có thể.
- Editor không được thực thi mã nguồn để kiểm tra cú pháp; việc kiểm tra có thẩm quyền thuộc Backend/Validator.

<a id="wns-9-2"></a>

### 9.2. Thành phần sinh Workflow bằng LLM

- Nhận nội dung SOP/yêu cầu, schema Workflow, Node Catalog, Expression/Operator Catalog, Action Node contract và các giới hạn Phase 1.
- Có thể sinh cả cấu trúc Workflow, Data Binding và mã nguồn bên trong Action Node.
- Mã nguồn do LLM sinh phải tuân theo cùng hợp đồng với mã nguồn do người dùng viết; không được tự tạo loại Node, quyền truy cập, API call hoặc khả năng ngoài Scope.
- Không gửi credential, secret, implementation nội bộ hoặc thông tin truy cập sandbox cho LLM.
- Kết quả LLM mặc định không đáng tin cậy. Backend phải parse và kiểm tra Workflow, binding và cú pháp mã nguồn bằng cùng bộ quy tắc áp dụng cho Workflow thủ công.
- Người dùng phải xem xét/chỉnh sửa và lưu Version trước khi chủ động yêu cầu thực thi.
- Generation không được chạy mã nguồn, gọi business API hoặc tự động Run Workflow.
- Không gọi LLM để sinh/thay đổi mã nguồn trong lúc Workflow đang thực thi.
- Nếu Generation thất bại, người dùng vẫn có thể tiếp tục tạo Workflow thủ công.

<a id="wns-9-3"></a>

### 9.3. Validator và Execution Engine

- Dùng cùng Workflow Definition và quy tắc validation cho Workflow thủ công và Workflow do LLM sinh.
- Validation phải kiểm tra schema/graph/binding và cú pháp Action Node; không thực thi mã nguồn.
- Preflight phải kiểm tra lại Version được chọn, quyền sở hữu, trạng thái Workflow, input và mã nguồn trước khi tạo business Run.
- Engine thực thi đúng mã nguồn nằm trong Version đã pin; không lấy mã nguồn từ Draft hoặc Version khác.
- Mỗi Action Node nhận input đã binding, chạy trong sandbox và trả JSON-compatible output.
- Engine xử lý runtime error, serialization error, timeout và resource limit theo §7.4; không commit output lỗi.
- Không yêu cầu gọi LLM trong thời gian Workflow đang thực thi.
- Ngôn ngữ/runtime/sandbox cụ thể thuộc SDD/OI-16.

**Truy vết:** Xem [ma trận truy vết — Editor và LLM tại §12](#trace-editor-ai).

<a id="wns-10"></a>

## 10. Workflow Definition tham chiếu

Hai ví dụ dưới đây chỉ nhằm minh họa hợp đồng kỹ thuật; không phải SOP đã được kiểm chứng từ SOP-Bench. Workflow phải được lưu thành Version trước khi thực thi. Kết quả kỳ vọng trong ví dụ không phải kết quả kiểm thử thực tế.

<a id="wns-10-1"></a>

### 10.1. Ví dụ A — Action, Control và nhánh lỗi

Action Node minh họa nhận `productId` qua Data Binding và trả về object JSON-compatible. Đoạn mã chỉ minh họa logic; cú pháp thực tế phụ thuộc ngôn ngữ/runtime được nhóm chọn trong SDD.

Workflow Definition JSON đầy đủ được đặt tại [Phụ lục A.1](#wns-appendix-a-1) để phần chính tập trung vào luồng xử lý và kết quả kỳ vọng.

| Dữ liệu đầu vào / hành vi giả lập | Kết quả kỳ vọng |
| --- | --- |
| `{"productId":"A"}`, `available=true` | trigger → inventory → check → approved; Run `Completed` với `{"decision":"APPROVED"}`. |
| `{"productId":"B"}`, `available=false` | trigger → inventory → check → rejected; Run `Completed` với `{"decision":"REJECTED"}`; không có lỗi kỹ thuật. |
| `{"productId":"C"}`, mã nguồn phát sinh lỗi runtime | trigger → inventory(`Failed`) → unavailable; Run `Completed` với `{"decision":"UNAVAILABLE"}`; vẫn lưu lỗi của inventory. |
| C, bỏ e5 và Node unavailable khỏi Definition | trigger → inventory(`Failed`); Run `Failed`, không có Business Result cuối cùng. |
| `{"productId":42}` | Binding tham số sai kiểu khi gọi Action; mã nguồn Action Node không được thực thi và Engine xử lý lỗi theo nhánh lỗi nếu có. |

<a id="wns-10-2"></a>

### 10.2. Ví dụ B — For Each và biến tích lũy

Workflow Definition JSON đầy đủ được đặt tại [Phụ lục A.2](#wns-appendix-a-2).

- Với `{"prices":[1,2,3]}` và giới hạn đủ lớn: `total` lần lượt có giá trị 1, 3, 6. Output của Loop là `{"iterationsCompleted":3}`. Run `Completed` với `{"total":6,"count":3}`. Output của Node sum tại các index 0/1/2 lần lượt vẫn là 1/3/6.
- Đọc lại output của Node sum tại iteration 0 bằng expression:

Expression đọc output của Node `sum` tại iteration 0 cũng được đặt tại [Phụ lục A.2](#wns-appendix-a-2).

- Với một Run mới có `{"prices":[]}`, kết quả là `Completed` với `{"total":0,"count":0}` và không có body record.
- Nếu `prices` không phải Array, Loop phải báo lỗi khi phân giải collection; không chạy body.
- Giả sử giới hạn iteration là 2 và input là `[1,2,3]`, Run chuyển sang `Failed` trước iteration thứ 3 và không chạy Output. Không được xem `total=3` là Business Result cuối cùng. Giá trị giới hạn 2 chỉ nhằm minh họa.

<a id="wns-10-3"></a>

### 10.3. Các trường hợp kiểm tra hợp đồng

| Tình huống | Kết quả kỳ vọng / truy vết |
| --- | --- |
| Transform không có `assignTo` | Chỉ tạo output; biến không thay đổi ([AC-NODE-14 — Gán biến bằng Transform](../SRS_Detail.md#ac-node-14)). |
| Gán sai kiểu hoặc biến chưa được khai báo | Validation tĩnh thất bại nếu xác định được; nếu không thì runtime phát sinh lỗi và không ghi biến ([AC-NODE-14 — Gán biến bằng Transform](../SRS_Detail.md#ac-node-14), [AC-VAL-06 — Kiểm tra biến khả dụng](../SRS_Detail.md#ac-val-06)). |
| `isNull` với giá trị null thật / Missing | Lần lượt trả về `true` / phát sinh lỗi (DR-06, FR-EXEC-04). |
| C đọc input và output của A/B đã thực thi | Đọc đúng giá trị; không chạy lại A/B ([AC-EDGE-05 — Đọc nhiều nguồn dữ liệu](../SRS_Detail.md#ac-edge-05)). |
| Nhánh false đọc output chỉ tồn tại ở nhánh true sau điểm hội tụ | Nếu expression được phân giải thì giá trị Missing dẫn đến định tuyến lỗi hoặc Run Failed ([AC-EDGE-06 — Xử lý output chưa khả dụng](../SRS_Detail.md#ac-edge-06)). |
| Error → Transform → Output hợp lệ | Run `Completed`; giữ lỗi gốc và không chạy nhánh thành công ([AC-EXEC-10 — Chuyển sang nhánh lỗi](../SRS_Detail.md#ac-exec-10)). |
| LLM sinh loại Node ngoài sáu loại, mã nguồn không hợp lệ hoặc cấu hình Action vượt giới hạn Phase 1 | Validation/preflight thất bại; không thực thi ([AC-NODE-01 — Danh mục sáu loại Node](../SRS_Detail.md#ac-node-01), [AC-CODE-05 — Chặn mã nguồn sai cú pháp](../SRS_Detail.md#ac-code-05), [AC-CODE-06 — Cách ly và giới hạn truy cập](../SRS_Detail.md#ac-code-06)). |

---

<a id="wns-11"></a>

## 11. Quyết định thiết kế và nội dung bàn giao

Mục này tóm tắt các mã WNS được giữ lại từ v0.1 để truy vết lịch sử. Bảng phân biệt quy tắc đang được sử dụng, nội dung còn cần review và nội dung đã chuyển sang tài liệu khác. Bảng không tự thay đổi trạng thái OI trong SRS và không thay thế nhật ký quyết định review.

| ID | Nội dung | Tình trạng hiện tại | Nơi xử lý / mã liên quan |
| --- | --- | --- | --- |
| WNS-01 | Dùng `schemaVersion` trong JSON; tách snapshot Workflow khỏi metadata quản lý. | Đang dùng trong hợp đồng hiện hành. | OI-02; §2.1–§2.2. |
| WNS-02 | Dùng TypeSpec; phân biệt nullable/Missing; giới hạn number ở số hữu hạn theo IEEE 754 binary64 và yêu cầu chuyển đổi kiểu tường minh. | Đang dùng trong hợp đồng hiện hành. | OI-08; §3.1–§3.3. |
| WNS-03 | Biểu diễn Expression bằng AST theo allowlist; binding chỉ đọc; biến có phạm vi toàn Run. | Đang dùng; giới hạn một biến được ghi trong mỗi lượt Transform cần review chéo trước khi chốt. | OI-08; §3.3–§3.5, §5.6. |
| WNS-04 | Output bất biến, được định danh theo occurrence `root`/`current`/`iteration`; không tự động tham chiếu iteration trước. | Đang dùng trong hợp đồng hiện hành. | OI-08; §3.4, §7.1. |
| WNS-05 | Tách Control Edge khỏi Data Connection; Data Connection được suy ra từ binding; điểm hội tụ không phải cơ chế chờ tất cả nhánh. | Đang dùng trong hợp đồng hiện hành. | OI-14; §3.4, §4.2–§4.4. |
| WNS-06 | Loop có `scope`/`body`/`return`/`done`; không hỗ trợ Loop lồng nhau; Output trong body kết thúc Run và Loop có thể ở trạng thái `EndedEarly`. | Đang dùng trong hợp đồng hiện hành. | OI-06/14; §4.4, §5.4, §7.3. |
| WNS-07 | Control/Loop/Action/Transform có thể có Error Port; lỗi trong body không được nhảy tùy ý ra root; ErrorRecord phải được làm sạch dữ liệu. | Đang dùng trong hợp đồng hiện hành. | OI-07/14; §4.2, §5, §7.4. |
| WNS-08 | Hợp đồng Registered Tool độc lập với Node. | Không áp dụng cho Phase 1. Registered Tool, Tool Definition, Tool Registry và Tool ID độc lập đã bị loại khỏi phạm vi; OI-12 được Retired. | OI-12 (Retired); mã được giữ để bảo toàn lịch sử. Logic tùy chỉnh nằm trong Action Node tại §5.5–§6. |
| WNS-09 | Preflight thất bại thì từ chối trước khi tạo Run nghiệp vụ; diagnostics có ID/path/code; Execution Record được phân biệt theo occurrence. | Đang dùng trong hợp đồng hiện hành. | FR-VAL/EXEC/MON; §7–§8. |
| WNS-10 | Quy định ngữ nghĩa của các giới hạn thực thi; giá trị cụ thể và cơ chế cancellation được chốt trong SDD. | Ngữ nghĩa thuộc WNS; giá trị và công nghệ chuyển sang SDD. | OI-09; §7.5. |
| WNS-11 | Quy định ranh giới Execution Context và việc che dữ liệu; thời hạn lưu giữ, quota và chính sách dữ liệu được chốt trong SDD/ERD. | Ngữ nghĩa thuộc WNS; lưu trữ và chính sách chi tiết chuyển sang SDD/ERD. | OI-13; §7.1–§7.3. |

<a id="wns-11-handoff"></a>

### Nội dung bàn giao cho các tài liệu khác

- **SDD:** Kiến trúc và phân chia module; thuật toán Engine/Validation; Action runtime và LLM adapter; tính nguyên tử và lưu trữ; xử lý Draft đồng thời và xóa mềm; giới hạn hữu hạn/cancellation; quyền riêng tư và thời hạn lưu giữ. SDD phải giữ các bất biến đã nêu trong WNS, gồm thực thi tuần tự, snapshot Version bất biến và không chấp nhận kết quả thành công trả về muộn.
- **ERD:** Các thực thể Workflow/Draft/Version/Run/Node Execution; cách lưu Workflow Definition, cấu hình và mã nguồn Action Node theo Version; khóa, quan hệ và thời hạn lưu giữ. Không mặc định mỗi object JSON tương ứng với một bảng dữ liệu và không giả định có thực thể Tool độc lập trong Phase 1.
- **API:** CRUD, Draft/Version/Restore, Validate, Run/History, Node Catalog, Operator Catalog và Generation. Request/response/error phải dùng hợp đồng này, không tạo một Workflow Definition thứ hai.
- **Phân tích SOP/Kiểm thử/Đánh giá:** Lựa chọn SOP theo khả năng được hỗ trợ và phạm vi Scope (OI-01). Nhóm tự xác định phương pháp, metric và threshold theo OI-11. Các ví dụ tại §10 và Phụ lục A không phải kết quả benchmark.

---

<a id="wns-12"></a>

## 12. Ma trận truy vết yêu cầu

Ma trận này là điểm tra cứu chung giữa SRS và WNS: từ mã FR/AC có thể tìm đến mục đặc tả kỹ thuật; từ mỗi mục WNS có thể lần ngược về các yêu cầu liên quan. Các mã được liên kết trực tiếp đến vị trí định nghĩa trong [SRS chi tiết](../SRS_Detail.md).

<a id="wns-12-1"></a>

### 12.1. Bảng tra cứu nhanh FR/AC ↔ WNS

| Nhóm yêu cầu | Mục WNS |
| --- | --- |
| Workflow và Version | [§2.1](#wns-2-1), [§2.2](#wns-2-2), [§6.1](#wns-6-1), [§7.2](#wns-7-2), [§9.3](#wns-9-3) |
| Dữ liệu, Expression và Data Binding | [§3.1–§3.5](#wns-3-1), [§5.6](#wns-5-6) |
| Node, Edge và cấu trúc đồ thị | [§4.1–§4.4](#wns-4-1), [§5](#wns-5), [§8.1](#wns-8-1) |
| Trình soạn thảo | [§4.1–§4.3](#wns-4-1), [§9.1](#wns-9-1) |
| Kiểm tra tính hợp lệ | [§3](#wns-3), [§4](#wns-4), [§8](#wns-8), [§9.2–§9.3](#wns-9-2) |
| Thực thi và theo dõi Run | [§2.2](#wns-2-2), [§5](#wns-5), [§6](#wns-6), [§7](#wns-7), [§10](#wns-10) |
| Mã nguồn Action Node | [§5.5](#wns-5-5), [§6](#wns-6), [§7.4–§7.5](#wns-7-4), [§8.1](#wns-8-1), [§9.2–§9.3](#wns-9-2) |
| Sinh Workflow bằng LLM | [§8.1–§8.3](#wns-8-1), [§9.1–§9.3](#wns-9-1), [§10](#wns-10) |
| Quyền sở hữu Workflow | [§2.1](#wns-2-1), [§8.2](#wns-8-2) |

<a id="wns-12-2"></a>

### 12.2. Mã FR/AC theo nhóm

<a id="trace-workflow-version"></a>

#### Workflow và Version

- **FR:** [FR-WM-01](../SRS_Detail.md#fr-wm-01), [FR-WM-03](../SRS_Detail.md#fr-wm-03), [FR-WM-04](../SRS_Detail.md#fr-wm-04), [FR-WM-05](../SRS_Detail.md#fr-wm-05), [FR-WM-07](../SRS_Detail.md#fr-wm-07), [FR-VER-01](../SRS_Detail.md#fr-ver-01), [FR-VER-02](../SRS_Detail.md#fr-ver-02), [FR-VER-03](../SRS_Detail.md#fr-ver-03), [FR-VER-04](../SRS_Detail.md#fr-ver-04), [FR-VER-05](../SRS_Detail.md#fr-ver-05), [FR-VER-06](../SRS_Detail.md#fr-ver-06)
- **AC:** [AC-WM-01](../SRS_Detail.md#ac-wm-01), [AC-WM-02](../SRS_Detail.md#ac-wm-02), [AC-WM-03](../SRS_Detail.md#ac-wm-03), [AC-WM-04](../SRS_Detail.md#ac-wm-04), [AC-VER-01](../SRS_Detail.md#ac-ver-01), [AC-VER-02](../SRS_Detail.md#ac-ver-02), [AC-VER-03](../SRS_Detail.md#ac-ver-03), [AC-VER-04](../SRS_Detail.md#ac-ver-04), [AC-VER-05](../SRS_Detail.md#ac-ver-05)
- **Mục WNS:** [§2.1](#wns-2-1), [§2.2](#wns-2-2), [§6.1](#wns-6-1), [§7.2](#wns-7-2), [§9.3](#wns-9-3)

<a id="trace-data-expression"></a>

#### Dữ liệu, Expression và Data Binding

- **FR:** [FR-NODE-05](../SRS_Detail.md#fr-node-05), [FR-NODE-12](../SRS_Detail.md#fr-node-12), [FR-EDGE-04](../SRS_Detail.md#fr-edge-04), [FR-VAL-03](../SRS_Detail.md#fr-val-03), [FR-VAL-05](../SRS_Detail.md#fr-val-05), [FR-CODE-02](../SRS_Detail.md#fr-code-02), [FR-CODE-03](../SRS_Detail.md#fr-code-03)
- **AC:** [AC-NODE-05](../SRS_Detail.md#ac-node-05), [AC-NODE-08](../SRS_Detail.md#ac-node-08), [AC-NODE-13](../SRS_Detail.md#ac-node-13), [AC-NODE-14](../SRS_Detail.md#ac-node-14), [AC-NODE-17](../SRS_Detail.md#ac-node-17), [AC-EDGE-04](../SRS_Detail.md#ac-edge-04), [AC-EDGE-05](../SRS_Detail.md#ac-edge-05), [AC-EDGE-06](../SRS_Detail.md#ac-edge-06), [AC-EDGE-10](../SRS_Detail.md#ac-edge-10), [AC-VAL-06](../SRS_Detail.md#ac-val-06), [AC-VAL-10](../SRS_Detail.md#ac-val-10), [AC-VAL-12](../SRS_Detail.md#ac-val-12), [AC-CODE-03](../SRS_Detail.md#ac-code-03), [AC-CODE-04](../SRS_Detail.md#ac-code-04)
- **Mục WNS:** [§3.1–§3.5](#wns-3-1), [§5.6](#wns-5-6)

<a id="trace-node"></a> <a id="trace-graph"></a>

#### Node, Edge và cấu trúc đồ thị

- **FR:** [FR-NODE-01](../SRS_Detail.md#fr-node-01), [FR-NODE-02](../SRS_Detail.md#fr-node-02), [FR-NODE-03](../SRS_Detail.md#fr-node-03), [FR-NODE-04](../SRS_Detail.md#fr-node-04), [FR-NODE-06](../SRS_Detail.md#fr-node-06), [FR-NODE-07](../SRS_Detail.md#fr-node-07), [FR-NODE-08](../SRS_Detail.md#fr-node-08), [FR-NODE-10](../SRS_Detail.md#fr-node-10), [FR-NODE-11](../SRS_Detail.md#fr-node-11), [FR-NODE-12](../SRS_Detail.md#fr-node-12), [FR-EDGE-01](../SRS_Detail.md#fr-edge-01), [FR-EDGE-02](../SRS_Detail.md#fr-edge-02), [FR-EDGE-03](../SRS_Detail.md#fr-edge-03), [FR-EDGE-04](../SRS_Detail.md#fr-edge-04), [FR-EDGE-05](../SRS_Detail.md#fr-edge-05), [FR-EDGE-06](../SRS_Detail.md#fr-edge-06), [FR-VAL-02](../SRS_Detail.md#fr-val-02), [FR-VAL-04](../SRS_Detail.md#fr-val-04)
- **AC:** [AC-NODE-01](../SRS_Detail.md#ac-node-01), [AC-NODE-02](../SRS_Detail.md#ac-node-02), [AC-NODE-03](../SRS_Detail.md#ac-node-03), [AC-NODE-04](../SRS_Detail.md#ac-node-04), [AC-NODE-05](../SRS_Detail.md#ac-node-05), [AC-NODE-06](../SRS_Detail.md#ac-node-06), [AC-NODE-07](../SRS_Detail.md#ac-node-07), [AC-NODE-08](../SRS_Detail.md#ac-node-08), [AC-NODE-09](../SRS_Detail.md#ac-node-09), [AC-NODE-10](../SRS_Detail.md#ac-node-10), [AC-NODE-11](../SRS_Detail.md#ac-node-11), [AC-NODE-12](../SRS_Detail.md#ac-node-12), [AC-NODE-13](../SRS_Detail.md#ac-node-13), [AC-NODE-14](../SRS_Detail.md#ac-node-14), [AC-NODE-15](../SRS_Detail.md#ac-node-15), [AC-NODE-16](../SRS_Detail.md#ac-node-16), [AC-NODE-17](../SRS_Detail.md#ac-node-17), [AC-EDGE-01](../SRS_Detail.md#ac-edge-01), [AC-EDGE-02](../SRS_Detail.md#ac-edge-02), [AC-EDGE-03](../SRS_Detail.md#ac-edge-03), [AC-EDGE-04](../SRS_Detail.md#ac-edge-04), [AC-EDGE-05](../SRS_Detail.md#ac-edge-05), [AC-EDGE-06](../SRS_Detail.md#ac-edge-06), [AC-EDGE-07](../SRS_Detail.md#ac-edge-07), [AC-EDGE-08](../SRS_Detail.md#ac-edge-08), [AC-EDGE-09](../SRS_Detail.md#ac-edge-09), [AC-EDGE-10](../SRS_Detail.md#ac-edge-10), [AC-VAL-02](../SRS_Detail.md#ac-val-02), [AC-VAL-03](../SRS_Detail.md#ac-val-03), [AC-VAL-05](../SRS_Detail.md#ac-val-05), [AC-VAL-09](../SRS_Detail.md#ac-val-09), [AC-VAL-11](../SRS_Detail.md#ac-val-11)
- **Mục WNS:** [§4.1–§4.4](#wns-4-1), [§5](#wns-5), [§8.1](#wns-8-1)

<a id="trace-editor"></a>

#### Trình soạn thảo

- **FR:** [FR-UI-01](../SRS_Detail.md#fr-ui-01), [FR-UI-02](../SRS_Detail.md#fr-ui-02), [FR-UI-03](../SRS_Detail.md#fr-ui-03), [FR-UI-04](../SRS_Detail.md#fr-ui-04), [FR-UI-05](../SRS_Detail.md#fr-ui-05), [FR-UI-06](../SRS_Detail.md#fr-ui-06), [FR-UI-07](../SRS_Detail.md#fr-ui-07)
- **AC:** [AC-UI-01](../SRS_Detail.md#ac-ui-01), [AC-UI-02](../SRS_Detail.md#ac-ui-02), [AC-UI-03](../SRS_Detail.md#ac-ui-03), [AC-UI-04](../SRS_Detail.md#ac-ui-04), [AC-UI-05](../SRS_Detail.md#ac-ui-05), [AC-UI-06](../SRS_Detail.md#ac-ui-06), [AC-UI-07](../SRS_Detail.md#ac-ui-07), [AC-UI-08](../SRS_Detail.md#ac-ui-08), [AC-UI-09](../SRS_Detail.md#ac-ui-09)
- **Mục WNS:** [§4.1–§4.3](#wns-4-1), [§9.1](#wns-9-1)

<a id="trace-validation"></a>

#### Kiểm tra tính hợp lệ

- **FR:** [FR-VAL-01](../SRS_Detail.md#fr-val-01), [FR-VAL-02](../SRS_Detail.md#fr-val-02), [FR-VAL-03](../SRS_Detail.md#fr-val-03), [FR-VAL-04](../SRS_Detail.md#fr-val-04), [FR-VAL-05](../SRS_Detail.md#fr-val-05), [FR-VAL-06](../SRS_Detail.md#fr-val-06), [FR-VAL-07](../SRS_Detail.md#fr-val-07), [FR-VAL-08](../SRS_Detail.md#fr-val-08), [FR-AI-04](../SRS_Detail.md#fr-ai-04), [FR-CODE-04](../SRS_Detail.md#fr-code-04), [FR-ACC-06](../SRS_Detail.md#fr-acc-06)
- **AC:** [AC-VAL-01](../SRS_Detail.md#ac-val-01), [AC-VAL-02](../SRS_Detail.md#ac-val-02), [AC-VAL-03](../SRS_Detail.md#ac-val-03), [AC-VAL-04](../SRS_Detail.md#ac-val-04), [AC-VAL-05](../SRS_Detail.md#ac-val-05), [AC-VAL-06](../SRS_Detail.md#ac-val-06), [AC-VAL-07](../SRS_Detail.md#ac-val-07), [AC-VAL-08](../SRS_Detail.md#ac-val-08), [AC-VAL-09](../SRS_Detail.md#ac-val-09), [AC-VAL-10](../SRS_Detail.md#ac-val-10), [AC-VAL-11](../SRS_Detail.md#ac-val-11), [AC-VAL-12](../SRS_Detail.md#ac-val-12), [AC-VAL-13](../SRS_Detail.md#ac-val-13), [AC-VAL-14](../SRS_Detail.md#ac-val-14), [AC-EDGE-02](../SRS_Detail.md#ac-edge-02), [AC-EDGE-03](../SRS_Detail.md#ac-edge-03), [AC-EDGE-08](../SRS_Detail.md#ac-edge-08), [AC-CODE-05](../SRS_Detail.md#ac-code-05), [AC-CODE-06](../SRS_Detail.md#ac-code-06), [AC-AI-02](../SRS_Detail.md#ac-ai-02), [AC-AI-09](../SRS_Detail.md#ac-ai-09), [AC-AI-11](../SRS_Detail.md#ac-ai-11), [AC-ACC-06](../SRS_Detail.md#ac-acc-06)
- **Mục WNS:** [§3](#wns-3), [§4](#wns-4), [§8](#wns-8), [§9.2–§9.3](#wns-9-2)

<a id="trace-execution-monitoring"></a>

#### Thực thi và theo dõi Run

- **FR:** [FR-EXEC-01](../SRS_Detail.md#fr-exec-01), [FR-EXEC-02](../SRS_Detail.md#fr-exec-02), [FR-EXEC-03](../SRS_Detail.md#fr-exec-03), [FR-EXEC-04](../SRS_Detail.md#fr-exec-04), [FR-EXEC-05](../SRS_Detail.md#fr-exec-05), [FR-EXEC-06](../SRS_Detail.md#fr-exec-06), [FR-EXEC-07](../SRS_Detail.md#fr-exec-07), [FR-EXEC-08](../SRS_Detail.md#fr-exec-08), [FR-EXEC-09](../SRS_Detail.md#fr-exec-09), [FR-EXEC-10](../SRS_Detail.md#fr-exec-10), [FR-MON-01](../SRS_Detail.md#fr-mon-01), [FR-MON-02](../SRS_Detail.md#fr-mon-02), [FR-MON-03](../SRS_Detail.md#fr-mon-03), [FR-MON-04](../SRS_Detail.md#fr-mon-04), [FR-MON-05](../SRS_Detail.md#fr-mon-05), [FR-MON-06](../SRS_Detail.md#fr-mon-06), [FR-WM-05](../SRS_Detail.md#fr-wm-05), [FR-VER-04](../SRS_Detail.md#fr-ver-04), [FR-VER-05](../SRS_Detail.md#fr-ver-05), [FR-VER-06](../SRS_Detail.md#fr-ver-06)
- **AC:** [AC-EXEC-01](../SRS_Detail.md#ac-exec-01), [AC-EXEC-02](../SRS_Detail.md#ac-exec-02), [AC-EXEC-03](../SRS_Detail.md#ac-exec-03), [AC-EXEC-04](../SRS_Detail.md#ac-exec-04), [AC-EXEC-05](../SRS_Detail.md#ac-exec-05), [AC-EXEC-06](../SRS_Detail.md#ac-exec-06), [AC-EXEC-07](../SRS_Detail.md#ac-exec-07), [AC-EXEC-08](../SRS_Detail.md#ac-exec-08), [AC-EXEC-09](../SRS_Detail.md#ac-exec-09), [AC-EXEC-10](../SRS_Detail.md#ac-exec-10), [AC-EXEC-11](../SRS_Detail.md#ac-exec-11), [AC-EXEC-12](../SRS_Detail.md#ac-exec-12), [AC-EXEC-13](../SRS_Detail.md#ac-exec-13), [AC-EXEC-14](../SRS_Detail.md#ac-exec-14), [AC-EXEC-15](../SRS_Detail.md#ac-exec-15), [AC-EXEC-16](../SRS_Detail.md#ac-exec-16), [AC-EXEC-17](../SRS_Detail.md#ac-exec-17), [AC-EXEC-18](../SRS_Detail.md#ac-exec-18), [AC-MON-01](../SRS_Detail.md#ac-mon-01), [AC-MON-02](../SRS_Detail.md#ac-mon-02), [AC-MON-03](../SRS_Detail.md#ac-mon-03), [AC-MON-04](../SRS_Detail.md#ac-mon-04), [AC-MON-05](../SRS_Detail.md#ac-mon-05), [AC-MON-06](../SRS_Detail.md#ac-mon-06), [AC-MON-07](../SRS_Detail.md#ac-mon-07), [AC-MON-08](../SRS_Detail.md#ac-mon-08), [AC-MON-09](../SRS_Detail.md#ac-mon-09), [AC-MON-10](../SRS_Detail.md#ac-mon-10), [AC-WM-03](../SRS_Detail.md#ac-wm-03), [AC-VER-03](../SRS_Detail.md#ac-ver-03), [AC-VER-05](../SRS_Detail.md#ac-ver-05)
- **Mục WNS:** [§2.2](#wns-2-2), [§5](#wns-5), [§6](#wns-6), [§7](#wns-7), [§10](#wns-10)

<a id="trace-code"></a>

#### Mã nguồn Action Node

- **FR:** [FR-CODE-01](../SRS_Detail.md#fr-code-01), [FR-CODE-02](../SRS_Detail.md#fr-code-02), [FR-CODE-03](../SRS_Detail.md#fr-code-03), [FR-CODE-04](../SRS_Detail.md#fr-code-04), [FR-CODE-05](../SRS_Detail.md#fr-code-05), [FR-CODE-06](../SRS_Detail.md#fr-code-06), [FR-NODE-11](../SRS_Detail.md#fr-node-11), [FR-EXEC-09](../SRS_Detail.md#fr-exec-09)
- **AC:** [AC-CODE-01](../SRS_Detail.md#ac-code-01), [AC-CODE-02](../SRS_Detail.md#ac-code-02), [AC-CODE-03](../SRS_Detail.md#ac-code-03), [AC-CODE-04](../SRS_Detail.md#ac-code-04), [AC-CODE-05](../SRS_Detail.md#ac-code-05), [AC-CODE-06](../SRS_Detail.md#ac-code-06), [AC-CODE-07](../SRS_Detail.md#ac-code-07), [AC-CODE-08](../SRS_Detail.md#ac-code-08), [AC-VER-01](../SRS_Detail.md#ac-ver-01), [AC-VER-02](../SRS_Detail.md#ac-ver-02), [AC-EXEC-06](../SRS_Detail.md#ac-exec-06), [AC-EXEC-07](../SRS_Detail.md#ac-exec-07), [AC-EXEC-14](../SRS_Detail.md#ac-exec-14), [AC-UI-06](../SRS_Detail.md#ac-ui-06), [AC-UI-09](../SRS_Detail.md#ac-ui-09), [AC-AI-10](../SRS_Detail.md#ac-ai-10), [AC-AI-11](../SRS_Detail.md#ac-ai-11)
- **Mục WNS:** [§5.5](#wns-5-5), [§6](#wns-6), [§7.4–§7.5](#wns-7-4), [§8.1](#wns-8-1), [§9.2–§9.3](#wns-9-2)

<a id="trace-editor-ai"></a>

#### Sinh Workflow bằng LLM

- **FR:** [FR-AI-01](../SRS_Detail.md#fr-ai-01), [FR-AI-02](../SRS_Detail.md#fr-ai-02), [FR-AI-03](../SRS_Detail.md#fr-ai-03), [FR-AI-04](../SRS_Detail.md#fr-ai-04), [FR-AI-05](../SRS_Detail.md#fr-ai-05), [FR-AI-06](../SRS_Detail.md#fr-ai-06), [FR-AI-07](../SRS_Detail.md#fr-ai-07), [FR-AI-08](../SRS_Detail.md#fr-ai-08), [FR-UI-06](../SRS_Detail.md#fr-ui-06), [FR-EXEC-10](../SRS_Detail.md#fr-exec-10), [FR-VAL-08](../SRS_Detail.md#fr-val-08)
- **AC:** [AC-WM-04](../SRS_Detail.md#ac-wm-04), [AC-AI-01](../SRS_Detail.md#ac-ai-01), [AC-AI-02](../SRS_Detail.md#ac-ai-02), [AC-AI-03](../SRS_Detail.md#ac-ai-03), [AC-AI-04](../SRS_Detail.md#ac-ai-04), [AC-AI-05](../SRS_Detail.md#ac-ai-05), [AC-AI-06](../SRS_Detail.md#ac-ai-06), [AC-AI-08](../SRS_Detail.md#ac-ai-08), [AC-AI-09](../SRS_Detail.md#ac-ai-09), [AC-AI-10](../SRS_Detail.md#ac-ai-10), [AC-AI-11](../SRS_Detail.md#ac-ai-11), [AC-VAL-14](../SRS_Detail.md#ac-val-14), [AC-EXEC-17](../SRS_Detail.md#ac-exec-17)
- **Mục WNS:** [§8.1–§8.3](#wns-8-1), [§9.1–§9.3](#wns-9-1), [§10](#wns-10)

<a id="trace-account-ownership"></a>

#### Quyền sở hữu Workflow

- **FR:** [FR-ACC-06](../SRS_Detail.md#fr-acc-06)
- **AC:** [AC-ACC-06](../SRS_Detail.md#ac-acc-06)
- **Mục WNS:** [§2.1](#wns-2-1), [§8.2](#wns-8-2)

<a id="wns-12-3"></a>

### 12.3. Truy vết BR, DR, NFR và OI

| Nhóm mã | Mục WNS liên quan |
| --- | --- |
| [BR-01](../SRS_Detail.md#br-01), [BR-03](../SRS_Detail.md#br-03), [BR-05](../SRS_Detail.md#br-05), [BR-10](../SRS_Detail.md#br-10), [BR-11](../SRS_Detail.md#br-11), [BR-14](../SRS_Detail.md#br-14) | [§2](#wns-2), [§7](#wns-7), [§9](#wns-9). |
| [BR-02](../SRS_Detail.md#br-02), [BR-06](../SRS_Detail.md#br-06), [BR-07](../SRS_Detail.md#br-07), [BR-08](../SRS_Detail.md#br-08), [BR-09](../SRS_Detail.md#br-09) | [§3](#wns-3)–[§9](#wns-9). |
| [DR-01](../SRS_Detail.md#dr-01), [DR-02](../SRS_Detail.md#dr-02) | [§2](#wns-2). |
| [DR-03](../SRS_Detail.md#dr-03), [DR-04](../SRS_Detail.md#dr-04), [DR-05](../SRS_Detail.md#dr-05) | [§4](#wns-4)–[§6](#wns-6). |
| [DR-06](../SRS_Detail.md#dr-06) | [§3](#wns-3), [§7](#wns-7). |
| [DR-08](../SRS_Detail.md#dr-08), [DR-09](../SRS_Detail.md#dr-09) | [§7](#wns-7). |
| [DR-10](../SRS_Detail.md#dr-10) | [§8](#wns-8). |
| [DR-13](../SRS_Detail.md#dr-13) | [§5.5](#wns-5-5)–[§6](#wns-6). |
| [NFR-02](../SRS_Detail.md#nfr-02), [NFR-05](../SRS_Detail.md#nfr-05), [NFR-08](../SRS_Detail.md#nfr-08) | [§6](#wns-6)–[§7](#wns-7). |
| [NFR-03](../SRS_Detail.md#nfr-03) | [§6](#wns-6), [§8](#wns-8). |
| [NFR-04](../SRS_Detail.md#nfr-04) | [§6](#wns-6)–[§7](#wns-7), [§9](#wns-9). |
| [NFR-06](../SRS_Detail.md#nfr-06) | [§8](#wns-8)–[§9](#wns-9). |
| [OI-01](../SRS_Detail.md#oi-01) | [§10](#wns-10), [§11](#wns-11). |
| [OI-02](../SRS_Detail.md#oi-02), [OI-03](../SRS_Detail.md#oi-03) | [§2](#wns-2), [§7.3](#wns-7-3). |
| [OI-04](../SRS_Detail.md#oi-04), [OI-05](../SRS_Detail.md#oi-05) | [§3.5](#wns-3-5), [§5.1](#wns-5-1)–[§5.3](#wns-5-3), [§8](#wns-8). |
| [OI-06](../SRS_Detail.md#oi-06), [OI-07](../SRS_Detail.md#oi-07), [OI-08](../SRS_Detail.md#oi-08), [OI-14](../SRS_Detail.md#oi-14) | [§3](#wns-3)–[§5](#wns-5), [§7](#wns-7). |
| [OI-09](../SRS_Detail.md#oi-09), [OI-13](../SRS_Detail.md#oi-13), [OI-16](../SRS_Detail.md#oi-16) | [§6](#wns-6)–[§7](#wns-7), [§11](#wns-11). |
| [OI-10](../SRS_Detail.md#oi-10), [OI-15](../SRS_Detail.md#oi-15) | [§9.2](#wns-9-2)–[§9.3](#wns-9-3); chi tiết nhà cung cấp LLM thuộc SDD. |
| [OI-11](../SRS_Detail.md#oi-11) | [§10](#wns-10)–[§11](#wns-11); phương pháp và ngưỡng đánh giá thuộc kế hoạch kiểm thử riêng. |

<a id="wns-12-4"></a>

### 12.4. Phần không đặc tả chi tiết trong WNS

- Các chức năng tài khoản như đăng ký, đăng nhập, đăng xuất, xem tài khoản và đổi mật khẩu ([FR-ACC-01](../SRS_Detail.md#fr-acc-01)–[FR-ACC-05](../SRS_Detail.md#fr-acc-05), [AC-ACC-01](../SRS_Detail.md#ac-acc-01)–[AC-ACC-05](../SRS_Detail.md#ac-acc-05)) thuộc SRS và đặc tả API/thiết kế tài khoản; WNS chỉ nhắc quy tắc quyền sở hữu tại §2.1 và §8.2.
- Thao tác liệt kê/tra cứu Workflow và các chi tiết CRUD/giao diện tương ứng ([FR-WM-02](../SRS_Detail.md#fr-wm-02), [AC-WM-05](../SRS_Detail.md#ac-wm-05), [AC-WM-06](../SRS_Detail.md#ac-wm-06)) thuộc SRS và đặc tả API/UI; WNS tập trung vào cấu trúc Definition và vòng đời kỹ thuật.
- Chi tiết giao diện, giao thức API, mô hình lưu trữ vật lý, kiến trúc module, thời hạn lưu giữ và giá trị giới hạn tài nguyên được đặc tả trong SRS, SDD, ERD hoặc API Specification tương ứng; WNS chỉ quy định hợp đồng kỹ thuật và các bất biến cần được những tài liệu đó tuân thủ. [NFR-01](../SRS_Detail.md#nfr-01)/[NFR-07](../SRS_Detail.md#nfr-07) và chi tiết provider của OI-10 cũng không được đặc tả triển khai tại đây.
- Các mã Registered Tool đã Retired (FR-TOOL, AC-TOOL, DR-07 và OI-12) không thuộc hợp đồng Phase 1 hiện hành. AC-AI-07 cũng đã Retired; không đưa các mã này trở lại ma trận như yêu cầu đang hiệu lực.
- AC là tiêu chí chấp nhận dùng để kiểm chứng yêu cầu, không phải bằng chứng rằng chức năng đã được triển khai hoặc kiểm thử thành công.

---

<a id="wns-13"></a>

## 13. Lịch sử phiên bản

| Phiên bản | Nội dung thay đổi | Trạng thái |
| --- | --- | --- |
| 0.1 | Khởi tạo hợp đồng kỹ thuật dùng chung, dựa trên Scope v1.1 và SRS v0.4. | Bản dự thảo |
| 0.2 | Rút gọn phần diễn giải, giữ nguyên hợp đồng kỹ thuật, các đề xuất thiết kế và hai ví dụ Workflow JSON. | Bản dự thảo — Chờ nhóm rà soát |
| 0.3 | Chuẩn hóa cách diễn đạt sang tiếng Việt; thống nhất thuật ngữ và cách trình bày; cập nhật tài liệu cơ sở theo Scope v1.2 và SRS chi tiết v0.10. Không chủ ý thay đổi cấu trúc dữ liệu, quy tắc thực thi hoặc phạm vi kỹ thuật đã mô tả ở v0.2. | Bản dự thảo — Chờ nhóm rà soát |
| 0.4 | Đồng bộ SRS v0.10, kiểm tra quyền sở hữu theo tài khoản, đặt tên cho tham chiếu AC và bỏ schema đầu vào/đầu ra khỏi Workflow Definition. | Bản dự thảo — Chờ nhóm rà soát |
| 0.5 | Đồng bộ Scope v1.4 và SRS v0.11: thay Registered Tool bằng mã nguồn tùy chỉnh trong Action Node; bổ sung lưu mã nguồn theo Draft/Version, Data Binding input, JSON-compatible output, kiểm tra cú pháp, sandbox, giới hạn tài nguyên và xử lý lỗi. Tích hợp các quyết định review R1-05–R1-20 về JSON Schema Subset, Missing/Null/exists, VariableSpec, Expression, 19 operator và contract Editor/LLM. Không chọn ngôn ngữ, runtime hoặc sandbox technology; các chi tiết đó thuộc SDD/OI-16. | Bản dự thảo — Chờ nhóm rà soát |
| 0.6 | Chuẩn hóa mục lục, điều hướng, bảng tra cứu và quy ước trình bày; thống nhất cách mô tả sáu loại Node; rút gọn phần Action Node bị lặp; chuyển JSON dài sang phụ lục; bổ sung ma trận truy vết FR/AC hai chiều; sửa các nội dung còn sót về Registered Tool và ví dụ nullable theo nhật ký review. Không chủ ý thay đổi phạm vi Phase 1 hoặc ngữ nghĩa hợp đồng kỹ thuật đã thống nhất. | Bản dự thảo — Chờ nhóm rà soát |

---

<a id="wns-appendix-a"></a>

# Phụ lục A. Ví dụ JSON đầy đủ

Các ví dụ dưới đây minh họa cách biểu diễn hợp đồng. Chúng không phải Workflow mẫu đã được kiểm chứng từ SOP-Bench, không phải kết quả kiểm thử thực tế và không bổ sung yêu cầu ngoài các quy tắc tại phần đặc tả chính.

<a id="wns-appendix-a-1"></a>

## A.1. Action, Control và nhánh lỗi

``` json
{
  "schemaVersion": "1.0",
  "name": "Inventory decision",
  "variables": {},
  "nodes": [
    { "id": "trigger", "type": "trigger", "config": {} },
    {
      "id": "inventory",
      "type": "action",
      "config": {
        "sourceCode": "// Ví dụ minh họa; cú pháp phụ thuộc runtime được chọn trong SDD.\nreturn { available: input.productId === \"A\" };",
        "inputs": {
          "kind": "object",
          "fields": {
            "productId": {
              "kind": "ref",
              "source": "input",
              "path": ["productId"]
            }
          }
        }
      }
    },
    {
      "id": "check",
      "type": "control",
      "config": {
        "condition": {
          "kind": "ref",
          "source": "nodeOutput",
          "nodeId": "inventory",
          "occurrence": { "kind": "root" },
          "path": ["available"]
        }
      }
    },
    {
      "id": "approved",
      "type": "output",
      "config": {
        "value": {
          "kind": "literal",
          "value": { "decision": "APPROVED" }
        }
      }
    },
    {
      "id": "rejected",
      "type": "output",
      "config": {
        "value": {
          "kind": "literal",
          "value": { "decision": "REJECTED" }
        }
      }
    },
    {
      "id": "unavailable",
      "type": "output",
      "config": {
        "value": {
          "kind": "literal",
          "value": { "decision": "UNAVAILABLE" }
        }
      }
    }
  ],
  "edges": [
    {
      "id": "e1",
      "source": "trigger",
      "sourcePort": "next",
      "target": "inventory",
      "targetPort": "in"
    },
    {
      "id": "e2",
      "source": "inventory",
      "sourcePort": "next",
      "target": "check",
      "targetPort": "in"
    },
    {
      "id": "e3",
      "source": "check",
      "sourcePort": "true",
      "target": "approved",
      "targetPort": "in"
    },
    {
      "id": "e4",
      "source": "check",
      "sourcePort": "false",
      "target": "rejected",
      "targetPort": "in"
    },
    {
      "id": "e5",
      "source": "inventory",
      "sourcePort": "error",
      "target": "unavailable",
      "targetPort": "in"
    }
  ]
}
```

<a id="wns-appendix-a-2"></a>

## A.2. For Each và biến tích lũy

``` json
{
  "schemaVersion": "1.0",
  "name": "Sum prices",
  "variables": {
    "total": {
      "schema": { "type": "number" },
      "initialValue": 0
    }
  },
  "nodes": [
    { "id": "trigger", "type": "trigger", "config": {} },
    {
      "id": "eachPrice",
      "type": "loop",
      "config": {
        "collection": {
          "kind": "ref",
          "source": "input",
          "path": ["prices"]
        }
      }
    },
    {
      "id": "sum",
      "type": "transform",
      "scope": "eachPrice",
      "config": {
        "value": {
          "kind": "op",
          "op": "add",
          "args": [
            {
              "kind": "ref",
              "source": "variable",
              "name": "total",
              "path": []
            },
            {
              "kind": "ref",
              "source": "loopItem",
              "loopId": "eachPrice",
              "path": []
            }
          ]
        },
        "assignTo": "total"
      }
    },
    {
      "id": "output",
      "type": "output",
      "config": {
        "value": {
          "kind": "object",
          "fields": {
            "total": {
              "kind": "ref",
              "source": "variable",
              "name": "total",
              "path": []
            },
            "count": {
              "kind": "ref",
              "source": "nodeOutput",
              "nodeId": "eachPrice",
              "occurrence": { "kind": "root" },
              "path": ["iterationsCompleted"]
            }
          }
        }
      }
    }
  ],
  "edges": [
    {
      "id": "e1",
      "source": "trigger",
      "sourcePort": "next",
      "target": "eachPrice",
      "targetPort": "in"
    },
    {
      "id": "e2",
      "source": "eachPrice",
      "sourcePort": "body",
      "target": "sum",
      "targetPort": "in"
    },
    {
      "id": "e3",
      "source": "sum",
      "sourcePort": "next",
      "target": "eachPrice",
      "targetPort": "return"
    },
    {
      "id": "e4",
      "source": "eachPrice",
      "sourcePort": "done",
      "target": "output",
      "targetPort": "in"
    }
  ]
}
```

**Expression đọc output của Node `sum` tại iteration 0:**

``` json
{
  "kind": "ref",
  "source": "nodeOutput",
  "nodeId": "sum",
  "occurrence": { "kind": "iteration", "index": 0 },
  "path": []
}
```

---

*Kết thúc tài liệu Đặc tả Workflow và Node.*
