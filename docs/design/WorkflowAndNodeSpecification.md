# GENIE — ĐẶC TẢ WORKFLOW VÀ NODE

**Giai đoạn:** Phase 1 — Nền tảng Workflow  
**Phiên bản tài liệu:** 0.4  
**Trạng thái:** Bản dự thảo — Chờ nhóm rà soát  
**Tài liệu cơ sở:** [Scope v1.2](../Scope.md), SRS chi tiết v0.7 ([bản v0.6 hiện có trong repo](../SRS_Detail.md)), nhánh `docs/project-docs` **Vai trò:** Hợp đồng kỹ thuật dùng chung cho Trình soạn thảo, Bộ kiểm tra tính hợp lệ, Execution Engine, thành phần sinh Workflow bằng LLM và hệ thống kiểm thử.

---

## Mục lục nhanh

- [Hướng dẫn đọc và tra cứu](#guide)
- [1. Mục đích và nguyên tắc áp dụng](#section-1)
- [2. Định nghĩa Workflow](#section-2)
- [3. Mô hình dữ liệu và biểu thức](#section-3)
- [4. Node, Edge và quy tắc cấu trúc đồ thị](#section-4)
- [5. Các loại Node được hỗ trợ](#section-5)
- [6. Hợp đồng Registered Tool](#section-6)
- [7. Execution Context, lỗi và quy tắc thực thi Run](#section-7)
- [8. Hợp đồng kiểm tra tính hợp lệ](#section-8)
- [9. Hợp đồng dùng chung cho Trình soạn thảo và LLM](#section-9)
- [10. Workflow Definition tham chiếu](#section-10)
- [11. Các đề xuất thiết kế và nội dung bàn giao](#section-11)
- [12. Truy vết yêu cầu](#section-12)
- [13. Lịch sử phiên bản](#section-13)

---

<a id="guide"></a>

## Hướng dẫn đọc và tra cứu

### Bản đồ tài liệu

Tài liệu gồm 13 mục. Mỗi mục có một phạm vi trách nhiệm riêng. Khi một quy tắc đã được định nghĩa ở mục khác, mục hiện tại chỉ dẫn chiếu thay vì định nghĩa lại.

| Mục | Mục này trả lời câu hỏi gì? | Nội dung chính |
| --- | --- | --- |
| [1. Mục đích và nguyên tắc áp dụng](#section-1) | Vì sao có tài liệu này và tài liệu có thẩm quyền đến đâu? | Mục đích, thứ tự ưu tiên, phạm vi hỗ trợ và giới hạn Phase 1. |
| [2. Định nghĩa Workflow](#section-2) | Workflow được lưu dưới dạng dữ liệu nào và có vòng đời ra sao? | Hợp đồng JSON, Draft, Version, Restore và Run. |
| [3. Mô hình dữ liệu và biểu thức](#section-3) | Dữ liệu được mô tả, đọc, chuyển đổi và lưu biến như thế nào? | TypeSpec, Missing/Null, VariableSpec, Expression, Data Binding và Operator. |
| [4. Node, Edge và đồ thị](#section-4) | Node được định danh, kết nối và tổ chức thành Workflow như thế nào? | Cấu trúc Node, ControlEdge, port, Data Connection, scope và quy tắc Loop. |
| [5. Các loại Node](#section-5) | Mỗi loại Node nhận cấu hình gì và thực hiện hành vi nào? | Hợp đồng của Start, Output, Conditional, Loop, Tool và Transformation. |
| [6. Registered Tool](#section-6) | Tool được đăng ký và được Node gọi theo hợp đồng nào? | Tool Definition, schema đầu vào/đầu ra, Invocation Result và giới hạn an toàn. |
| [7. Thực thi Workflow](#section-7) | Engine thực thi một Run và quản lý trạng thái như thế nào? | Execution Context, trình tự thực thi, trạng thái, lỗi và giới hạn thực thi. |
| [8. Kiểm tra tính hợp lệ](#section-8) | Khi nào Workflow được xem là hợp lệ và được phép chạy? | Quy tắc kiểm tra tĩnh, các giai đoạn kiểm tra và Diagnostics. |
| [9. Hợp đồng giữa các thành phần](#section-9) | Trình soạn thảo, LLM và Engine phải phối hợp theo quy tắc nào? | Trách nhiệm và giới hạn của từng thành phần. |
| [10. Ví dụ Workflow](#section-10) | Các hợp đồng kỹ thuật phối hợp với nhau trong trường hợp cụ thể ra sao? | Workflow mẫu, kết quả kỳ vọng và tình huống kiểm tra. |
| [11. Đề xuất thiết kế và nội dung bàn giao](#section-11) | Đề xuất nào cần nhóm xem xét và phần nào thuộc tài liệu khác? | WNS-01–11 và ranh giới SDD, ERD, API, kiểm thử. |
| [12. Truy vết yêu cầu](#section-12) | Đặc tả này liên hệ với những yêu cầu nguồn nào? | Quy tắc truy vết FR, AC, NFR, DR, BR và OI. |
| [13. Lịch sử phiên bản](#section-13) | Tài liệu đã thay đổi như thế nào? | Các phiên bản và nội dung thay đổi. |

### Đọc theo vai trò

| Vai trò | Các mục nên đọc trước | Mục đích |
| --- | --- | --- |
| Người phát triển Trình soạn thảo | [§2](#section-2), [§4](#section-4), [§5](#section-5), [§8](#section-8), [§9](#section-9) | Hiểu cấu trúc JSON, cách vẽ đồ thị, cấu hình Node và hiển thị lỗi. |
| Người phát triển Backend/Execution Engine | [§2](#section-2)–8 | Hiểu hợp đồng dữ liệu, thực thi, Tool, biến, lỗi và kiểm tra tính hợp lệ. |
| Người phát triển thành phần sinh Workflow bằng LLM | [§2](#section-2)–6, [§8](#section-8)–9 | Hiểu JSON được phép sinh, Node/Tool Catalog và quy tắc kiểm tra. |
| Người viết kiểm thử | [§2](#section-2)–10, [§12](#section-12) | Xác định cấu trúc hợp lệ, hành vi kỳ vọng, tình huống lỗi và truy vết yêu cầu. |
| Người duyệt thiết kế | Hướng dẫn này, [§1](#section-1), các mục thuộc phần được giao, [§11](#section-11)–12 | Xác định phạm vi, nội dung cần duyệt, đề xuất còn mở và căn cứ yêu cầu. |

### Quy ước đọc và diễn giải

- **Tên kỹ thuật:** Giữ nguyên tên trường JSON, giá trị enum, mã lỗi, mã Node, mã Tool và tên toán tử. Không dịch hoặc tự đổi tên các định danh này.
- **Tên trường JSON:** Viết đúng như hợp đồng và dùng định dạng mã nội tuyến, ví dụ `schemaVersion`, `inputSchema`, `assignTo`.
- **Kiểu và giá trị:** Ghi rõ kiểu dữ liệu, trường bắt buộc hay tùy chọn, giá trị mặc định và ràng buộc khi áp dụng.
- **Quy tắc bắt buộc:** Các từ “phải”, “không được”, “chỉ được” và “bắt buộc” mô tả điều kiện của hợp đồng kỹ thuật.
- **Quyền tùy chọn:** “Có thể” mô tả hành vi được phép nhưng không bắt buộc.
- **Khuyến nghị:** “Nên” là khuyến nghị, không tự động trở thành điều kiện hợp lệ hay điều kiện thực thi.
- **Ví dụ:** Ví dụ chỉ có mục đích minh họa phải được ghi rõ. Ví dụ không tự tạo thêm quy tắc ngoài phần đặc tả.
- **Tham chiếu:** Dẫn liên kết đến mục định nghĩa gốc thay vì chép lại nguyên văn quy tắc.
- **Truy vết:** Giữ nguyên mã FR/AC/DR/NFR/BR/OI để đối chiếu với SRS và tài liệu quyết định.
- **Một nơi định nghĩa:** Mỗi cấu trúc hoặc quy tắc chỉ có một vị trí định nghĩa chính thức trong WNS. Các mục khác chỉ nêu phần áp dụng và dẫn chiếu về vị trí đó.

### Mẫu trình bày một nội dung đặc tả

Tùy loại nội dung, sử dụng các thành phần phù hợp dưới đây. Không bắt buộc mục nào cũng phải có đủ mọi thành phần.

| Thành phần | Cần mô tả |
| --- | --- |
| Mục đích | Khái niệm hoặc chức năng giải quyết vấn đề gì? |
| Phạm vi | Áp dụng ở đâu, cho đối tượng nào và có giới hạn gì? |
| Cấu trúc | JSON, trường, kiểu dữ liệu, enum hoặc hình dạng dữ liệu được phép. |
| Quy ước | Giá trị mặc định, trường bắt buộc/tùy chọn, quy tắc đặt tên và điều kiện ràng buộc. |
| Hành vi | Điều kiện đầu vào, trình tự xử lý, kết quả và trạng thái sau xử lý. |
| Trường hợp lỗi | Điều kiện phát sinh lỗi, kết quả lỗi và cách định tuyến hoặc từ chối. |
| Ví dụ | Dữ liệu minh họa và kết quả kỳ vọng; phải phù hợp với hợp đồng. |
| Truy vết | FR, AC, DR, NFR, BR và OI liên quan. |

### Mẫu riêng cho đặc tả Node

Mỗi Node trong [§5](#section-5) được trình bày theo cùng một thứ tự để người đọc có thể so sánh và tra cứu:

1.  **Mục đích:** Node dùng để làm gì.
2.  **Cấu hình:** Các trường trong `config`, kiểu dữ liệu, điều kiện bắt buộc và giá trị mặc định.
3.  **Đầu vào:** Dữ liệu hoặc Expression mà Node đọc.
4.  **Đầu ra:** Giá trị được tạo khi Node thực thi thành công.
5.  **Cổng kết nối:** Các port được hỗ trợ và ý nghĩa của từng port; số lượng kết nối hợp lệ được định nghĩa tập trung tại [§4.2](#section-4-2).
6.  **Quy tắc thực thi:** Điều kiện bắt đầu, trình tự xử lý, kết quả và tác động lên biến hoặc Run.
7.  **Xử lý lỗi:** Điều kiện lỗi, trạng thái Node/Run và port lỗi nếu được hỗ trợ.
8.  **Truy vết:** Các FR/AC liên quan.

### Quy ước trạng thái nội dung

Tài liệu đang ở trạng thái **Bản dự thảo — Chờ nhóm rà soát**. Vì vậy, cách diễn đạt mang tính bắt buộc trong các mục đặc tả mô tả hợp đồng dự kiến của bản dự thảo, không tự nó chứng minh rằng nhóm đã chính thức phê duyệt từng quyết định.

| Phân loại | Cách hiểu |
| --- | --- |
| Hợp đồng kỹ thuật trong các mục [2](#section-2)–10 | Nội dung đặc tả mà nhóm cần rà soát và thống nhất. Các từ “phải/không được/chỉ được” mô tả quy tắc dự kiến của hợp đồng. |
| Đề xuất WNS-01–11 tại [§11](#section-11) | Các đề xuất thiết kế cần đối chiếu với Decision Log và trạng thái OI. Không tự động xem là quyết định đã được phê duyệt. |
| Nội dung bàn giao tại [§11](#section-11) | Chi tiết được xác định thuộc SDD, ERD, API hoặc tài liệu kiểm thử; không nên mở rộng WNS thành tài liệu kiến trúc hay triển khai. |
| Truy vết tại [§12](#section-12) và cuối từng mục | Căn cứ để kiểm tra đặc tả có đáp ứng yêu cầu hay không; không thay thế việc duyệt nội dung kỹ thuật. |

Nếu trạng thái trong Decision Log khác với cách diễn đạt trong WNS, phải ghi nhận để nhóm đối chiếu. Không tự ý đổi trạng thái quyết định trong quá trình chỉnh sửa cách trình bày.

---

<a id="section-1"></a>

## 1. Mục đích và nguyên tắc áp dụng

<a id="section-1-1"></a>

### 1.1. Mục đích

Tài liệu này xác định hợp đồng kỹ thuật chung cho cấu trúc Workflow, mô hình dữ liệu, Node, Edge, Tool, biểu thức, quy tắc kiểm tra tính hợp lệ và cơ chế thực thi trong Genie.

Mục tiêu là bảo đảm các thành phần của hệ thống cùng hiểu và xử lý một Workflow theo những quy tắc thống nhất. Workflow được tạo thủ công và Workflow được sinh bằng mô hình ngôn ngữ lớn (LLM) phải sử dụng cùng cấu trúc, cùng quy tắc kiểm tra và cùng cơ chế thực thi.

<a id="section-1-2"></a>

### 1.2. Thứ tự ưu tiên tài liệu

- SRS chi tiết là nguồn chuẩn xác định các yêu cầu phần mềm. [SRS List](../SRS_List.md) chỉ phục vụ tra cứu nhanh.
- Scope xác định ranh giới và phạm vi của Phase 1.
- Tài liệu này cụ thể hóa hợp đồng kỹ thuật để đáp ứng các yêu cầu trong SRS và Scope.
- Nếu phát hiện mâu thuẫn giữa tài liệu này với SRS hoặc Scope, phải ghi nhận để nhóm rà soát. Không tự ý dùng tài liệu này để thay đổi yêu cầu đã được thống nhất.

Các mã FR, AC, DR, NFR và OI được giữ nguyên nhằm bảo đảm khả năng truy vết giữa các tài liệu.

<a id="section-1-3"></a>

### 1.3. Phạm vi hỗ trợ

Phase 1 hỗ trợ đúng sáu loại Node:

- `start`: bắt đầu Workflow.
- `output`: trả kết quả và kết thúc Workflow.
- `conditional`: đánh giá điều kiện và chọn nhánh thực thi.
- `loop`: lặp tuần tự qua một danh sách phần tử.
- `tool`: gọi Tool đã được đăng ký.
- `transformation`: chuyển đổi, ánh xạ dữ liệu và tùy chọn cập nhật một biến.

Không bổ sung loại Node độc lập cho Extract Value, Error Handling, Merge, LLM hoặc Code.

Các giới hạn khác:

- Không thực thi mã tùy ý.
- Không thực thi Workflow song song hoặc phân tán.
- Không hỗ trợ vòng lặp lồng nhau hoặc Workflow con (Sub-workflow).
- Không tự động thử lại (retry) hoặc hoàn tác (rollback).
- Không quy định Framework, cơ sở dữ liệu, API, nhà cung cấp LLM/Tool (provider), giá trị timeout, thời hạn lưu giữ dữ liệu hoặc phương pháp đánh giá benchmark. Các nội dung này thuộc tài liệu thiết kế và kiểm thử tương ứng ([§11](#section-11)).

---

<a id="section-2"></a>

## 2. Định nghĩa Workflow (Workflow Definition)

<a id="section-2-1"></a>

### 2.1. Hợp đồng JSON

Các trường trong bảng và hợp đồng bên dưới là bắt buộc, trừ khi được ghi rõ là tùy chọn (optional). Cấu trúc JSON này được dùng chung cho Workflow tạo thủ công và Workflow do LLM sinh ra.

| Trường | Kiểu dữ liệu / quy tắc |
| --- | --- |
| `schemaVersion` | Chuỗi có giá trị `"1.0"`. Đây là phiên bản của định dạng dữ liệu, không phải phiên bản Workflow. |
| `name` | Chuỗi không được rỗng. |
| `description` | Chuỗi, tùy chọn; chỉ dùng để mô tả Workflow. |
| `inputSchema`, `outputSchema` | TypeSpec có kiểu gốc là `object`, không cho phép `null`; lần lượt mô tả dữ liệu đầu vào của Workflow và kết quả nghiệp vụ (Business Result). |
| `variables` | Map ánh xạ tên biến sang VariableSpec; có thể là `{}`. |
| `nodes` | Mảng Node (`Node[]`); mỗi Node phải có ID duy nhất. |
| `edges` | Mảng ControlEdge (`ControlEdge[]`); mỗi Edge phải có ID duy nhất. Data Binding được khai báo trong cấu hình Node, không lưu trong mảng này. |

Các thông tin `workflowId`, `versionId`, `runId`, trạng thái xóa, thời điểm tạo và lịch sử quản lý thuộc metadata của hệ thống; không nằm trong Workflow Definition.

<a id="section-2-2"></a>

### 2.2. Vòng đời Workflow

- **Draft:** Có thể lưu ngay cả khi chưa hợp lệ. Hệ thống phải giữ nguyên nội dung người dùng đang chỉnh sửa. Lưu Draft không tạo Version.
- **Tạo Version:** Tạo một ảnh chụp bất biến (immutable snapshot) của toàn bộ Workflow Definition, bao gồm cả thông tin bố cục. Version chưa hợp lệ vẫn có thể được lưu, nhưng không được phép thực thi.
- **Khôi phục Version (Restore):** Tạo một Version mới từ ảnh chụp của Version được chọn, đồng thời cập nhật Draft. Không ghi đè Version cũ.
- **Thực thi (Run):** Yêu cầu thực thi phải chỉ định `workflowId`, `versionId` và dữ liệu đầu vào. Không nhận trực tiếp một graph tùy ý. Hệ thống phải thực hiện kiểm tra trước khi chạy (preflight) theo [§8.2](#section-8-2). Nếu sai quyền sở hữu, Workflow đã bị xóa mềm, Definition không hợp lệ, Tool không khả dụng hoặc dữ liệu đầu vào không hợp lệ thì phải từ chối trước khi thực hiện tác vụ nghiệp vụ; trường hợp này không tạo một business run.
- Run đã được tiếp nhận phải tiếp tục sử dụng snapshot và Execution Context của chính nó, kể cả khi Draft được sửa, Version được khôi phục hoặc Workflow bị xóa sau đó. Việc tham chiếu cùng một Tool không bảo đảm kết quả từ hệ thống bên ngoài luôn giống nhau. Không tự động thay Tool được tham chiếu.

**Truy vết:** [BR-01](../SRS_Detail.md#br-01)/03/05/10, [FR-WM-01](../SRS_Detail.md#fr-wm-01)–07, [FR-VER-01](../SRS_Detail.md#fr-ver-01)–06, [FR-EXEC-01](../SRS_Detail.md#fr-exec-01)/02/04, [DR-01](../SRS_Detail.md#dr-01)/02, [AC-VER-01](../SRS_Detail.md#ac-ver-01)–05.

---

<a id="section-3"></a>

## 3. Mô hình dữ liệu và biểu thức

<a id="section-3-1"></a>

### 3.1. TypeSpec

TypeSpec mô tả kiểu dữ liệu và các ràng buộc của một giá trị JSON.

| Trường | Quy tắc |
| --- | --- |
| `type` | Một trong các giá trị `string`, `number`, `boolean`, `object`, `array`, `null`. |
| `nullable` | Boolean, tùy chọn, mặc định là `false`. Nếu là `true`, giá trị được phép có thêm `null`. Nếu `type` là `null`, giá trị chỉ có thể là `null`. |
| `properties` | Tùy chọn, chỉ dùng cho `object`; là map ánh xạ tên trường sang TypeSpec. Nếu trường đã được khai báo xuất hiện trong dữ liệu thì giá trị của trường đó phải đúng kiểu. |
| `required` | Tùy chọn, chỉ dùng cho `object` có `properties`; liệt kê tên các trường bắt buộc. Tên phải duy nhất và phải tồn tại trong `properties`. Mặc định là `[]`. |
| `additionalProperties` | Tùy chọn, chỉ dùng cho `object`; kiểu Boolean, mặc định là `true`. Nếu là `false`, object không được chứa trường ngoài danh sách `properties`. |
| `items` | Tùy chọn, chỉ dùng cho `array`; mô tả TypeSpec của từng phần tử. Nếu bỏ qua, mọi giá trị JSON hợp lệ đều được chấp nhận. |

Ví dụ:

```json
{
  "type": "object",
  "properties": {
    "customerId": { "type": "string" },
    "note": { "type": "string", "nullable": true }
  },
  "required": ["customerId"],
  "additionalProperties": false
}
```

Các quy tắc bổ sung:

- Không tự động chuyển đổi kiểu dữ liệu (implicit coercion): `"42"` khác `42`; `0` khác `false`.
- Tên khóa JSON phân biệt chữ hoa và chữ thường, không được trùng lặp.
- Thứ tự khóa trong object không có ý nghĩa. Array có thứ tự và chỉ số phần tử bắt đầu từ `0`.
- Kiểu `number` phải là số hữu hạn theo chuẩn IEEE 754 binary64; không chấp nhận `NaN` hoặc `Infinity`.
- Nếu nghiệp vụ cần số thập phân có độ chính xác tuyệt đối, phải biểu diễn bằng chuỗi và sử dụng Registered Tool phù hợp.
- Không có kiểu Date riêng. Giá trị ngày giờ được biểu diễn bằng chuỗi theo hợp đồng của Tool tương ứng.

<a id="section-3-2"></a>

### 3.2. Giá trị thiếu (Missing) và giá trị rỗng (Null)

`Missing` và `Null` là hai trạng thái khác nhau, không được tự động chuyển đổi qua lại.

- **Missing:** Trường không xuất hiện trong object, biến chưa được gán, Node chưa chạy hoặc chỉ số truy cập nằm ngoài phạm vi của array. Missing không phải là một giá trị JSON.
- **Null:** Giá trị `null` được khai báo tường minh. Giá trị này chỉ hợp lệ nếu schema cho phép.
- Truy cập vào một giá trị scalar hoặc `null` bằng key/index không phù hợp sẽ gây lỗi binding.
- Trường input không bắt buộc có thể vắng mặt. Tuy nhiên, nếu một expression cố đọc giá trị đang Missing thì phải phát sinh lỗi Missing trước khi thực hiện tác vụ.
- `isNull` chỉ kiểm tra giá trị có thực sự là `null` hay không; không dùng để kiểm tra một giá trị có tồn tại hay không.
- Không được ghi hoặc tạo literal đại diện cho Missing.
- Không có toán tử fallback hoặc `exists` mặc định trong hợp đồng hiện tại. Nếu nghiệp vụ cần hành vi tương ứng, phải cấu hình rõ ràng bằng những khả năng đã được hỗ trợ và thống nhất.

<a id="section-3-3"></a>

### 3.3. VariableSpec

Cấu trúc VariableSpec:

```json
{
  "schema": "TypeSpec",
  "initialValue": "JSONValue"
}
```

Trong đó `initialValue` là trường tùy chọn.

Ví dụ:

```json
{
  "total": {
    "schema": { "type": "number" },
    "initialValue": 0
  },
  "customerName": {
    "schema": { "type": "string", "nullable": true }
  }
}
```

Các quy tắc:

- Biến phải được khai báo trong Workflow Definition.
- Nếu có `initialValue`, giá trị khởi tạo phải phù hợp với schema của biến.
- Nếu bỏ qua `initialValue`, biến bắt đầu ở trạng thái Missing; trạng thái này khác với việc khởi tạo biến bằng `null`.
- Mỗi Run khởi tạo một bản sao độc lập của các biến. Phạm vi tồn tại của biến là toàn bộ Run; không có biến cục bộ riêng cho từng Loop.
- Các lượt thực thi tiếp theo đọc giá trị hiện tại của biến.
- Chỉ Node `transformation` được phép ghi vào biến đã khai báo.
- `loopItem` và `loopIndex` thuộc Loop frame, không phải Workflow variable.
- Expression phải được phân giải và kiểm tra kiểu trước khi commit. Nếu có lỗi thì không ghi biến.
- Output đã lưu là bất biến và không được chia sẻ tham chiếu có thể thay đổi (mutable reference) với biến.

<a id="section-3-4"></a>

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
| `error` | `nodeId`, `occurrence` | ErrorRecord đã được định tuyến đến nhánh lỗi, nếu khả dụng ([§7.4](#section-7-4)). |

**Quy tắc của `occurrence`:**

- `{"kind":"root"}`: tham chiếu lượt thực thi ở phạm vi root. Output của Loop chỉ khả dụng sau khi Loop hoàn tất bình thường.
- `{"kind":"current"}`: tham chiếu Node nguồn và Node đích nằm trong cùng Loop body, tại cùng một iteration. Không được dùng bên ngoài body.
- `{"kind":"iteration","index":0}`: tham chiếu Node nguồn trong body tại iteration có chỉ số được chỉ định. `index` phải là số nguyên không âm và là giá trị literal. Có thể đọc một iteration đã chạy, kể cả sau khi Loop kết thúc hoặc từ một Loop khác. Nếu Loop nguồn vẫn đang chạy, chỉ được đọc iteration không vượt quá iteration hiện tại. Không tự động hiểu là iteration trước đó; iteration trong tương lai hoặc chưa chạy được xem là Missing.

Ví dụ tham chiếu output của Node:

```json
{
  "kind": "ref",
  "source": "nodeOutput",
  "nodeId": "getCustomer",
  "occurrence": { "kind": "root" },
  "path": ["customer", "balance"]
}
```

Ví dụ tạo object từ nhiều nguồn:

```json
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

- Expression phải được phân giải trước khi gọi Tool hoặc ghi biến.
- Expression không được tạo tác động phụ (side effect).
- Nếu một giá trị đã được cấu hình nhưng không tồn tại, toàn bộ expression phải báo lỗi; không tự động bỏ qua trường đó.
- Nếu muốn bỏ qua một tham số tùy chọn, không đưa trường tương ứng vào mapping.
- Binding có thể đọc dữ liệu từ nhiều nguồn, kể cả các Node không nằm liền kề nhau trong luồng điều khiển.
- Binding không kích hoạt Node, không chạy lại Node và không ghi biến.
- Bộ kiểm tra tĩnh (static validator) phải từ chối những tham chiếu chắc chắn không hợp lệ. Những tham chiếu chỉ có thể xác định khi chạy sẽ được kiểm tra tại thời điểm sử dụng ([§8](#section-8)).

<a id="section-3-5"></a>

### 3.5. Danh sách toán tử được phép (Operator Allowlist)

| `op` | Số lượng / kiểu đối số và quy tắc kết quả |
| --- | --- |
| `eq`, `ne` | Nhận 2 giá trị JSON, trả về Boolean. So sánh theo đúng kiểu; hai giá trị khác kiểu được xem là không bằng nhau. Object được so sánh theo tập key/value; array được so sánh theo thứ tự phần tử. |
| `gt`, `gte`, `lt`, `lte` | Nhận 2 số, trả về Boolean. |
| `and`, `or` | Nhận 2 Boolean, trả về Boolean. Đánh giá ngắn mạch (short-circuit) từ trái sang phải; không phân giải vế phải nếu kết quả đã xác định được. |
| `not` | Nhận 1 Boolean, trả về giá trị phủ định. |
| `isNull` | Nhận 1 giá trị, trả về Boolean; chỉ trả về `true` khi giá trị là `null`. |
| `add` | Nhận 2 số, trả về một số hữu hạn. |
| `toString` | Nhận 1 giá trị kiểu string/number/boolean, trả về string. Number không phụ thuộc locale; Boolean được chuyển thành chữ thường. |
| `toNumber` | Nhận 1 number hoặc chuỗi đúng cú pháp số JSON, trả về số hữu hạn. Không tự động loại bỏ khoảng trắng hoặc dùng dấu phân cách theo locale. |
| `toBoolean` | Nhận 1 Boolean hoặc chuỗi chính xác `"true"`/`"false"`, trả về Boolean. |

Các quy tắc bổ sung:

- Sai số lượng đối số, sai kiểu, chuyển đổi thất bại hoặc dùng toán tử không được hỗ trợ đều phải gây lỗi.
- Missing không được tham gia phép so sánh.
- Mọi chuyển đổi kiểu phải được khai báo tường minh.
- Dùng `object` và `array` để ánh xạ hoặc tổng hợp cấu trúc dữ liệu.
- Các xử lý phức tạp hơn phải được thực hiện thông qua Registered Tool.
- Việc bổ sung toán tử phải được rà soát và đồng bộ trong catalog, validator, engine và thành phần sinh Workflow bằng LLM.

**Truy vết:** [BR-04](../SRS_Detail.md#br-04)/05/06, [FR-WM-06](../SRS_Detail.md#fr-wm-06), [FR-NODE-05](../SRS_Detail.md#fr-node-05)/08/10/12, [FR-EDGE-04](../SRS_Detail.md#fr-edge-04), [FR-EXEC-03](../SRS_Detail.md#fr-exec-03)/04, [DR-06](../SRS_Detail.md#dr-06), [AC-NODE-04](../SRS_Detail.md#ac-node-04)/05/12/13/14, [AC-EDGE-05](../SRS_Detail.md#ac-edge-05)/06; [OI-08](../SRS_Detail.md#oi-08).

---

<a id="section-4"></a>

## 4. Node, Edge và quy tắc cấu trúc đồ thị

<a id="section-4-1"></a>

### 4.1. Mô hình Node

| Trường | Kiểu dữ liệu / quy tắc |
| --- | --- |
| `id` | Chuỗi duy nhất và ổn định trong quá trình chỉnh sửa. |
| `type` | Một trong sáu giá trị `start`, `output`, `conditional`, `loop`, `tool`, `transformation`. |
| `label` | Chuỗi tùy chọn, chỉ phục vụ hiển thị; không được dùng làm tham chiếu. |
| `scope` | Chuỗi tùy chọn. Nếu bỏ qua thì Node thuộc phạm vi root; nếu có thì giá trị phải là ID của Loop sở hữu body. Không chấp nhận `null` hoặc chuỗi rỗng. |
| `config` | Object cấu hình theo loại Node ([§5](#section-5)). |
| `position` | Tùy chọn, có dạng `{ "x": number, "y": number }`; chỉ phục vụ bố cục hiển thị. |

Các quy tắc:

- ID của Node, Edge và Tool phải là chuỗi không rỗng, phân biệt chữ hoa và chữ thường.
- Tên biến và tên khóa object không được rỗng.
- Không tái sử dụng ID của Node đã xóa nếu Draft vẫn còn tham chiếu cũ đến ID đó.
- Node Catalog phải cung cấp loại Node, mô tả, cấu hình, đầu vào/đầu ra, port và quy tắc tham chiếu. Mọi thành phần của hệ thống phải sử dụng cùng catalog.

<a id="section-4-2"></a>

### 4.2. ControlEdge và port

Ví dụ:

```json
{
  "id": "e1",
  "source": "start",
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
| `start` | 0 | `next`: đúng 1 |
| `output` | `in`: ít nhất 1 | 0 |
| `conditional` | `in`: ít nhất 1 | `true`: đúng 1, `false`: đúng 1, `error`: 0 hoặc 1 |
| `loop` | `in`: ít nhất 1, `return`: ít nhất 1 | `body`: đúng 1, `done`: đúng 1, `error`: 0 hoặc 1 |
| `tool` | `in`: ít nhất 1 | `next`: đúng 1, `error`: 0 hoặc 1 |
| `transformation` | `in`: ít nhất 1 | `next`: đúng 1, `error`: 0 hoặc 1 |

Các quy tắc bổ sung:

- Các giới hạn số lượng kết nối được áp dụng khi kiểm tra Workflow có đủ điều kiện thực thi hay không. Draft vẫn được phép lưu khi còn thiếu Edge.
- `start` và `loop` chỉ được đặt ở phạm vi root.
- Dữ liệu đầu vào của Start phải được kiểm tra trước khi Run bắt đầu.
- Start và Output không có port lỗi.
- **Quy tắc hội tụ:** Khi một token đi vào port `in` từ nhánh đã được chọn, Node đích được phép thực thi ngay. Node không phải chờ các nhánh khác đi vào cùng điểm hội tụ.
- Không có cơ chế chờ hội tụ (merge barrier).
- Node ở phạm vi root được thực thi tối đa một lần trong mỗi Run; Node trong body được thực thi tối đa một lần trong mỗi iteration.

<a id="section-4-3"></a>

### 4.3. Kết nối dữ liệu (Data Connection)

- Data Flow được biểu diễn bằng `ref` trong expression của Node đích. Không lưu Data Edge trùng lặp trong mảng `edges`.
- Trình soạn thảo có thể hiển thị một Data Edge ảo (virtual data edge) với định danh `(targetNodeId, configExpressionPath, sourceReference)`.
- Input, variable và Loop frame không cần có Node nguồn riêng.
- Thêm, sửa hoặc xóa Data Connection tương ứng với việc sửa hoặc xóa binding. Thao tác này không làm thay đổi Control Edge.
- Draft vẫn có thể được lưu khi Data Binding chưa hợp lệ.
- Khi xóa Node, hệ thống phải xóa hoặc đánh dấu không hợp lệ các Control Edge liên quan. Validator phải phát hiện binding vẫn tham chiếu đến ID đã bị xóa.
- Không tự động thay đổi nguồn dữ liệu hoặc tự nối lại graph.
- Data Connection không tạo token và không tạo cơ chế chờ hội tụ.

<a id="section-4-4"></a>

### 4.4. Phạm vi Loop và quy tắc hội tụ

- Edge từ port `loop.body` phải đi đến Node có `scope = loop.id`.
- Edge từ `loop.done` hoặc `loop.error` phải đi đến Node thuộc phạm vi root.
- Edge trong cùng phạm vi phải nối vào port `in`.
- Từ root đi vào body chỉ được thực hiện thông qua port `body` của Loop sở hữu body đó.
- Từ body quay về root chỉ được thực hiện thông qua port `return` của Loop sở hữu body đó.
- Không cho phép nối chéo giữa hai Loop body.
- Nếu loại bỏ các Edge đi vào port `return`, mỗi phạm vi phải tạo thành một đồ thị có hướng không chu trình (DAG).
- Mọi Node thuộc root hoặc body phải có thể được tiếp cận từ Start hoặc điểm bắt đầu body tương ứng.
- Mọi đường đi trong root phải kết thúc tại Output, xét cả các đường `done`/`error` của Loop.
- Mọi đường đi trong body phải kết thúc tại `return` hoặc Output; trong đó phải tồn tại ít nhất một đường đi đến `return`.
- `return` kết thúc iteration hiện tại và yêu cầu Loop chuyển sang iteration tiếp theo. Nó không tạo một lần thực thi Loop mới.
- Nếu Output được thực thi bên trong body, toàn bộ Run kết thúc sớm; những iteration còn lại không được thực thi.
- Conditional chỉ phát token qua `true` hoặc `false`.
- Tool và Transformation chỉ phát token qua `next` hoặc `error`.
- Khi có lỗi, Node không được phát token qua port thành công.
- Không hỗ trợ nhiều token thực thi song song.
- Trong body, Error Edge chỉ được nối đến Node cùng phạm vi hoặc port `return` của Loop sở hữu body. Không được nhảy tùy ý từ body ra root.
- Lỗi trong body chưa được xử lý sẽ làm Run chuyển sang Failed. Loop không tự động bắt lỗi.

Ví dụ luồng:

```text
Start → Loop ──done──→ Output
          │ body
          ▼
       Transformation ──next → return──→ Loop
          └──error (optional)──→ Output trong body
```

**Truy vết:** [BR-02](../SRS_Detail.md#br-02)/04/08, [FR-NODE-01](../SRS_Detail.md#fr-node-01)–08/10–12, [FR-EDGE-01](../SRS_Detail.md#fr-edge-01)–06, [FR-VAL-02](../SRS_Detail.md#fr-val-02)/04/05, [FR-UI-01](../SRS_Detail.md#fr-ui-01)–04, [DR-03](../SRS_Detail.md#dr-03)–05, [AC-EDGE-01](../SRS_Detail.md#ac-edge-01)–06; [OI-07](../SRS_Detail.md#oi-07)/14.

---

<a id="section-5"></a>

## 5. Các loại Node được hỗ trợ

Mục này quy định hợp đồng riêng của sáu loại Node được hỗ trợ trong Phase 1. Cấu trúc Node chung nằm tại [§4.1](#section-4-1); số lượng và tên port hợp lệ nằm tại [§4.2](#section-4-2); quy tắc thực thi và trạng thái Run nằm tại [§7](#section-7); quy tắc kiểm tra nằm tại [§8](#section-8).

Mỗi Node được mô tả theo cùng một mẫu: mục đích, cấu hình, đầu vào, đầu ra, cổng kết nối, quy tắc thực thi, xử lý lỗi và truy vết. Những quy tắc dùng chung chỉ được định nghĩa tại mục gốc tương ứng.

<a id="section-5-1"></a>

### 5.1. Start (`start`) — [FR-NODE-06](../SRS_Detail.md#fr-node-06)

**Mục đích**

Bắt đầu một Run và đưa dữ liệu đầu vào của Workflow vào luồng thực thi.

**Cấu hình**

- `config`: object rỗng `{}`.
- Không có trường cấu hình riêng.

**Đầu vào**

- Version được chọn để thực thi.
- Dữ liệu đầu vào đã vượt qua preflight.
- Run được khởi tạo thủ công (Manual Trigger).

**Đầu ra**

- Output của Start là bản sao dữ liệu đầu vào Workflow.
- Expression tham chiếu `source: "input"` đọc cùng nội dung dữ liệu đầu vào này.

**Cổng kết nối**

- `next`: phát đúng một lần để chuyển sang Node tiếp theo.
- Start không có port lỗi.

**Quy tắc thực thi**

- Mỗi Workflow phải có đúng một Start thuộc phạm vi root.
- Không tự động kích hoạt Workflow khi mở, lưu, kiểm tra tính hợp lệ hoặc sinh Workflow.
- Không hỗ trợ lịch chạy (schedule) hoặc webhook trong hợp đồng này.

**Xử lý lỗi**

- Dữ liệu đầu vào không hợp lệ phải bị từ chối ở giai đoạn preflight; không bắt đầu tác vụ nghiệp vụ.
- Start không có Error Edge.

<a id="section-5-2"></a>

### 5.2. Output (`output`) — [FR-NODE-07](../SRS_Detail.md#fr-node-07)

**Mục đích**

Tạo kết quả nghiệp vụ cuối cùng của một Run và kết thúc luồng thực thi.

**Cấu hình**

- `value`: Expression dùng để tạo kết quả đầu ra.

**Đầu vào**

- Expression được phân giải từ dữ liệu đầu vào, biến, output Node hoặc các nguồn hợp lệ khác theo [§3.4](#section-3-4).

**Đầu ra**

- Kết quả của Expression phải là object phù hợp với `outputSchema`.
- Tất cả Output Node trong cùng Workflow sử dụng chung một `outputSchema`.

**Cổng kết nối**

- `in`: nhận luồng thực thi.
- Output không có port đi ra và không có port lỗi.

**Quy tắc thực thi**

- Khi Expression được phân giải và kiểm tra thành công, giá trị thu được trở thành kết quả nghiệp vụ (Business Result).
- Run chuyển sang `Completed`; không phát token tiếp theo.
- Một Workflow có thể có nhiều Output Node, nhưng mỗi Run chỉ được kết thúc một lần.
- Output nằm trong Loop body cũng kết thúc toàn bộ Run.

**Xử lý lỗi**

- Nếu binding hoặc kiểu dữ liệu không hợp lệ, Run phải chuyển sang `Failed`.
- Không được tạo kết quả giả hoặc kết quả không phù hợp với `outputSchema`.

<a id="section-5-3"></a>

### 5.3. Conditional (`conditional`) — [FR-NODE-08](../SRS_Detail.md#fr-node-08)

**Mục đích**

Đánh giá một điều kiện Boolean và chọn đúng một trong hai nhánh thực thi.

**Cấu hình**

- `condition`: Expression phải được đánh giá thành Boolean.

**Đầu vào**

- Expression điều kiện.
- Các nguồn dữ liệu được Expression tham chiếu theo quy tắc tại [§3.4](#section-3-4).

**Đầu ra**

- Output có dạng `{"result": true}` hoặc `{"result": false}`.

**Cổng kết nối**

- `in`: nhận luồng thực thi.
- `true`: nhánh được chọn khi điều kiện là `true`.
- `false`: nhánh được chọn khi điều kiện là `false`.
- `error`: tùy chọn, dùng khi Expression hoặc kết quả điều kiện không hợp lệ.

**Quy tắc thực thi**

- Kết quả Expression phải là Boolean.
- Không áp dụng quy tắc chuyển đổi truthy/falsy.
- Nếu kết quả là `true`, chỉ phát token qua port `true`.
- Nếu kết quả là `false`, chỉ phát token qua port `false`.

**Xử lý lỗi**

- Nếu phân giải Expression thất bại hoặc kết quả không phải Boolean, Node chuyển sang `Failed`.
- Nếu có Error Edge hợp lệ, định tuyến lỗi qua port `error`.
- Không phát token qua `true` hoặc `false` khi xảy ra lỗi.

<a id="section-5-4"></a>

### 5.4. Loop (`loop`) — [FR-NODE-10](../SRS_Detail.md#fr-node-10)

**Mục đích**

Duyệt tuần tự từng phần tử của một Array và thực thi phần thân Loop (body) cho từng phần tử.

**Cấu hình**

- `collection`: Expression phải được đánh giá thành Array.

**Đầu vào**

- Một luồng thực thi đi vào port `in`.
- Expression `collection` dùng để xác định danh sách phần tử cần duyệt.

**Đầu ra**

- Khi hoàn tất bình thường, output có dạng `{"iterationsCompleted": n}`.
- Output của Loop chỉ khả dụng sau khi Loop hoàn tất bình thường.

**Cổng kết nối**

- `in`: bắt đầu Loop.
- `body`: chuyển luồng vào phần thân cho iteration hiện tại.
- `return`: kết thúc iteration hiện tại và trả quyền điều phối về Loop.
- `done`: phát khi đã xử lý hết collection.
- `error`: tùy chọn, dùng cho lỗi có thể định tuyến của Loop.

**Quy tắc thực thi**

- Khi token đi vào port `in`, Loop phân giải Expression và tạo snapshot của collection đúng một lần.
- Loop thực hiện For Each tuần tự theo chỉ số từ `0` đến `length - 1`.
- Mỗi iteration cung cấp `loopItem` và `loopIndex` ở chế độ chỉ đọc (read-only).
- Transformation có thể cập nhật biến tích lũy trong quá trình lặp.
- Execution Record của các Node trong body được lưu riêng theo từng iteration.
- Khi token đi vào `return`, Loop ghi nhận một iteration đã hoàn tất.
- Nếu vẫn còn phần tử, Loop chuyển token sang `body` để thực hiện iteration tiếp theo.
- Khi đã xử lý hết phần tử, Loop đóng frame, tạo output `{"iterationsCompleted": n}` và phát port `done` đúng một lần.
- Nếu collection rỗng, Loop đi thẳng đến `done` với `iterationsCompleted = 0`.
- Loop không tự động tổng hợp output của các Node trong body. Muốn đọc output của một iteration cụ thể, sử dụng `occurrence.iteration`; muốn tổng hợp kết quả, sử dụng biến tích lũy.
- Không tự động tham chiếu output của iteration trước.
- Execution Record của Loop ở phạm vi root giữ trạng thái `Running` trong khi body thực thi.

**Xử lý lỗi và kết thúc sớm**

- Nếu collection không hợp lệ, body không được thực thi. Loop đi qua port `error` nếu có; nếu không, Run chuyển sang `Failed`.
- Nếu vượt giới hạn iteration, đây là lỗi nghiêm trọng (fatal); không định tuyến qua Error Edge.
- Khi Run kết thúc sớm hoặc xảy ra lỗi, frame được đóng theo [§7.3](#section-7-3).
- Không phát `done` và không tạo output thành công giả khi Run kết thúc sớm hoặc xảy ra lỗi.

<a id="section-5-5"></a>

### 5.5. Tool (`tool`) — [FR-NODE-11](../SRS_Detail.md#fr-node-11)

**Mục đích**

Gọi một Tool đã được đăng ký để thực hiện một tác vụ bên ngoài hoặc một tác vụ nghiệp vụ được cung cấp bởi hệ thống.

**Cấu hình**

- `toolId`: ID của Tool đã đăng ký.
- `arguments`: Expression tạo object arguments gửi cho Tool.

**Đầu vào**

- Giá trị `arguments` sau khi Expression được phân giải.
- Tool tương ứng trong Registry.
- Runtime Context cần thiết cho handler theo hợp đồng Tool.

**Đầu ra**

- Khi thành công, output của Node bằng giá trị trả về của Tool.
- Giá trị phải phù hợp với output schema của Tool.

**Cổng kết nối**

- `in`: nhận luồng thực thi.
- `next`: phát khi Tool thực thi thành công và output hợp lệ.
- `error`: tùy chọn, dùng khi xảy ra lỗi có thể định tuyến.

**Quy tắc thực thi**

- Kết quả của `arguments` phải là object phù hợp với input schema của Tool.
- Trước khi gọi Tool, hệ thống phải kiểm tra Tool đã đăng ký, được phép sử dụng, đang khả dụng và dữ liệu arguments hợp lệ.
- Quá trình kiểm tra tính hợp lệ của Workflow không được gọi Tool.
- Mỗi Node chỉ được gọi Tool tối đa một lần trong một lượt thực thi.
- Không tự động retry.
- Kết quả nghiệp vụ như `{"approved": false}` vẫn có thể là một lần gọi Tool thành công. Conditional chịu trách nhiệm xử lý kết quả nghiệp vụ; Engine không tự xem kết quả này là lỗi kỹ thuật.

**Xử lý lỗi**

- Nếu handler trả lỗi, phát sinh exception, timeout hoặc trả output không hợp lệ, Node phải đi qua port `error` nếu có.
- Nếu không có Error Edge hợp lệ, Run chuyển sang `Failed`.
- Không tạo output thành công giả khi Tool thất bại.

<a id="section-5-6"></a>

### 5.6. Transformation (`transformation`) — [FR-NODE-12](../SRS_Detail.md#fr-node-12)

**Mục đích**

Tạo một giá trị mới bằng cách trích xuất, chuyển đổi kiểu, ánh xạ dữ liệu hoặc tính toán; có thể đồng thời cập nhật một Workflow Variable.

**Cấu hình**

- `value`: Expression tạo giá trị kết quả.
- `assignTo`: tên biến tùy chọn cần cập nhật.

**Đầu vào**

- Expression `value`.
- Nếu có `assignTo`, biến đích phải được khai báo trong Workflow Definition.

**Đầu ra**

- Output của Transformation luôn là kết quả Expression, kể cả khi Node có thực hiện gán biến.

**Cổng kết nối**

- `in`: nhận luồng thực thi.
- `next`: phát khi Expression được phân giải và xử lý thành công.
- `error`: tùy chọn, dùng khi Expression hoặc thao tác gán biến thất bại.

**Quy tắc thực thi**

- `value` trả về một giá trị JSON.
- Nếu có `assignTo`, giá trị phải là tên một biến đã khai báo.
- Khi gán biến, Engine phải kiểm tra giá trị phù hợp với schema của biến trước khi ghi hoặc ghi đè.
- Mỗi Transformation chỉ được gán tối đa một biến trong một lượt thực thi. Nếu cần cập nhật nhiều biến, phải nối tiếp nhiều Transformation Node.
- Nếu không có `assignTo`, Transformation chỉ tạo output và không thay đổi biến.
- Không tự động gán biến dựa trên `label` hoặc ID của Node.
- Output và thay đổi biến phải được commit nhất quán.
- Không sửa đổi input hoặc output đã được lưu trước đó.

**Xử lý lỗi**

- Nếu phân giải Expression hoặc kiểm tra kiểu thất bại, không được ghi nhận thay đổi thành công.
- Node đi qua Error Edge nếu hợp lệ; nếu không, Run chuyển sang `Failed`.
- Khi thành công, Node phát port `next`.

**Truy vết chung cho các loại Node:** [FR-NODE-03](../SRS_Detail.md#fr-node-03)/04/06/07/08/10/11/12, [FR-EXEC-03](../SRS_Detail.md#fr-exec-03)/05/07, [AC-NODE-02](../SRS_Detail.md#ac-node-02)–14. [FR-NODE-09](../SRS_Detail.md#fr-node-09)/13 đã được loại bỏ (Retired).

---

<a id="section-6"></a>

## 6. Hợp đồng Registered Tool

<a id="section-6-1"></a>

### 6.1. Định nghĩa Tool (Tool Definition)

Ví dụ:

```json
{
  "id": "checkInventory",
  "description": "Kiểm tra tồn kho của một sản phẩm.",
  "inputSchema": {
    "type": "object",
    "properties": { "productId": { "type": "string" } },
    "required": ["productId"],
    "additionalProperties": false
  },
  "outputSchema": {
    "type": "object",
    "properties": { "available": { "type": "boolean" } },
    "required": ["available"],
    "additionalProperties": false
  }
}
```

Các quy tắc:

- Tool Definition có đúng bốn trường bắt buộc: `id`, `description`, `inputSchema`, `outputSchema`.
- `inputSchema` phải là object không nullable.
- `outputSchema` có thể là bất kỳ TypeSpec hợp lệ nào.
- `description` phải mô tả đủ ý nghĩa nghiệp vụ để người dùng và LLM hiểu được chức năng của Tool.
- Registry được khai báo thông qua mã nguồn hoặc cấu hình. Mỗi ID duy nhất ánh xạ đến một implementation được phép và trạng thái khả dụng tương ứng.
- Catalog chỉ công bố những Tool được phép sử dụng và đang khả dụng.
- Không đưa thông tin xác thực (credential), mã triển khai (implementation) hoặc endpoint nội bộ vào Workflow Definition hay catalog gửi cho LLM.
- Tool Definition độc lập với Tool Node. Nhiều Node hoặc nhiều Workflow có thể dùng chung một Tool Definition, nhưng mỗi Node có arguments riêng.
- Tool giả lập (mock) phải tuân theo cùng hợp đồng và vòng đời như Tool thực.
- Không thay đổi hợp đồng hoặc ý nghĩa không tương thích của Tool dưới cùng một ID. Nếu có thay đổi không tương thích, phải sử dụng ID khác.
- Không có cơ chế quản lý phiên bản Tool riêng trong phạm vi hiện tại.
- Nếu Tool cũ bị gỡ hoặc không còn khả dụng, hệ thống phải phát hiện lỗi trong quá trình kiểm tra hoặc thực thi. Không tự động di chuyển (migrate) snapshot sang Tool khác.

<a id="section-6-2"></a>

### 6.2. Kết quả gọi Tool (Invocation Result)

Ví dụ gọi Tool thành công:

```json
{
  "ok": true,
  "value": {
    "available": false
  }
}
```

Ví dụ gọi Tool thất bại:

```json
{
  "ok": false,
  "error": {
    "code": "TOOL_UNAVAILABLE",
    "message": "Tool temporarily unavailable"
  }
}
```

Các quy tắc:

- Khi `ok: true`, kết quả phải có `value` và không có `error`. `value` có thể là `null` nếu schema cho phép. Engine phải kiểm tra output theo schema của Tool.
- Khi `ok: false`, kết quả phải có `error.code` và `error.message`; không được có `value` thành công.
- Giá trị nghiệp vụ như `available: false` trong một kết quả thành công vẫn là kết quả hợp lệ.
- Handler nhận arguments đã được kiểm tra và Runtime Context cần thiết, chẳng hạn timeout và cancellation.
- Handler không được trực tiếp sửa đổi Execution Context.
- Workflow không được phép cung cấp handler, URL để tải mã tùy ý hoặc mã nguồn có thể thực thi.
- Các chi tiết về adapter, Dependency Injection (DI), I/O, credential và cancellation thuộc SDD. Hợp đồng tại đây quy định logic trao đổi, không bắt buộc một định dạng truyền tải cụ thể.

**Truy vết:** [FR-TOOL-01](../SRS_Detail.md#fr-tool-01)–06, [FR-NODE-11](../SRS_Detail.md#fr-node-11), [FR-EXEC-09](../SRS_Detail.md#fr-exec-09), [AC-TOOL-01](../SRS_Detail.md#ac-tool-01)–05, [BR-06](../SRS_Detail.md#br-06), [DR-07](../SRS_Detail.md#dr-07), [NFR-03](../SRS_Detail.md#nfr-03)/04; [OI-12](../SRS_Detail.md#oi-12).

---

<a id="section-7"></a>

## 7. Execution Context, lỗi và quy tắc thực thi Run

<a id="section-7-1"></a>

### 7.1. Mô hình Execution Context

Execution Context là vùng dữ liệu riêng của một Run. Mỗi Run có context độc lập, không chia sẻ trạng thái thực thi với Run khác.

| Dữ liệu | Định danh / vòng đời |
| --- | --- |
| Input | Object chỉ đọc sau preflight; tồn tại riêng trong từng Run. |
| Variables | Map tên biến sang giá trị hiện tại hoặc Missing; tồn tại riêng trong từng Run. |
| Node outputs | Ánh xạ `(nodeId, occurrence)` sang giá trị bất biến; chỉ được tạo sau khi Node thực thi thành công. |
| Node errors | Ánh xạ `(nodeId, occurrence)` sang ErrorRecord; lượt thực thi bị lỗi không có success output. |
| Loop frame | Gồm Loop ID, snapshot collection, index hiện tại và số iteration đã hoàn tất; chỉ tồn tại khi Loop đang chạy. |
| Execution records | Gồm Run/version/node ID, sequence, occurrence, status, input/output/error, tham chiếu Tool nếu có và timestamp tùy chọn. |

Các quy tắc:

- Execution Record ở phạm vi root sử dụng `root`.
- Execution Record trong body sử dụng `iteration` cùng index của Loop sở hữu body.
- Reference đọc dữ liệu từ context nội bộ, không đọc dữ liệu log đã được che hoặc lược bỏ (redacted).
- Cách lưu trữ vật lý và thời hạn lưu giữ dữ liệu thuộc SDD/ERD.

<a id="section-7-2"></a>

### 7.2. Trình tự thực thi

1.  Thực hiện preflight theo [§8.2](#section-8-2). Nếu thất bại, từ chối Run trước khi thực hiện tác vụ nghiệp vụ.
2.  Gắn cố định Version được chọn (pin version), tạo Run ở trạng thái `Running` và khởi tạo Execution Context mới. Sau đó cấp một token tại Start.
3.  Với mỗi lượt thực thi Node:
    - Kiểm tra giới hạn thực thi.
    - Tạo Execution Record.
    - Phân giải và kiểm tra dữ liệu đầu vào.
    - Thực thi Node.
    - Kiểm tra kết quả.
    - Commit output hoặc thay đổi biến.
    - Chọn đúng một port tiếp theo.
    - Nếu xảy ra lỗi, xử lý theo [§7.4](#section-7-4).
4.  Loop điều phối `body`, `return` và `done` theo [§5.4](#section-5-4). Tại một thời điểm chỉ có một token và tối đa một tác vụ nghiệp vụ được thực hiện.
5.  Khi Output hợp lệ được tạo, Run chuyển sang `Completed`. Nếu có lỗi chưa được xử lý hoặc lỗi nghiêm trọng, Run chuyển sang `Failed`. Token phải dừng khi Run đạt trạng thái kết thúc. Lịch sử thực thi được lưu cùng Version và Execution Record tương ứng; không tái sử dụng Execution Context cho Run khác.

Không suy ra thứ tự thực thi từ thứ tự phần tử trong mảng `nodes`/`edges`, vị trí hiển thị hoặc quan hệ phụ thuộc dữ liệu. Workflow tạo thủ công và Workflow do LLM sinh phải sử dụng cùng một luồng kiểm tra và thực thi.

<a id="section-7-3"></a>

### 7.3. Trạng thái và giám sát thực thi

| Đối tượng | Trạng thái / ý nghĩa |
| --- | --- |
| Run | `Running`, `Completed` (đã tạo Business Result phù hợp schema), `Failed` (không tạo được Business Result hoàn chỉnh). |
| Node Execution | `Running`, `Completed`, `Failed`. Loop có thêm `EndedEarly` khi Output trong body kết thúc Run hợp lệ trước khi Loop hoàn tất. |
| Node chưa được thực thi | Không tạo Execution Record giả. Trình soạn thảo suy ra trạng thái `Not executed` từ Workflow Definition và Execution Record theo từng iteration. |

Các quy tắc:

- Khi Loop hoàn tất bình thường, Loop có trạng thái `Completed` và output chứa `iterationsCompleted`.
- Nếu body gặp lỗi nghiêm trọng hoặc lỗi chưa được xử lý, Loop chuyển sang `Failed`.
- Nếu Output trong body kết thúc Run hợp lệ, Loop chuyển sang `EndedEarly`.
- Hai trường hợp `Failed` và `EndedEarly` không tạo Loop success output.
- Khi Run đã kết thúc, không được để lại Execution Record ở trạng thái `Running`.
- Node đang chờ Tool nhưng bị dừng phải chuyển sang `Failed`.
- `sequence` thể hiện thứ tự bắt đầu lượt thực thi. Loop ở trạng thái `Running` trong khi body chạy không có nghĩa là hệ thống đang thực thi song song.
- Lịch sử phải phân biệt lỗi kỹ thuật, lỗi đã được định tuyến/xử lý và trường hợp nghiệp vụ từ chối.
- Không lưu hoặc hiển thị secrets/API keys trong history, log, error hoặc catalog.
- Dữ liệu nhạy cảm phải được che theo [NFR-04](../SRS_Detail.md#nfr-04). Chi tiết về thời hạn lưu giữ và chính sách dữ liệu thuộc [OI-13](../SRS_Detail.md#oi-13).

<a id="section-7-4"></a>

### 7.4. Xử lý lỗi

Ví dụ ErrorRecord:

```json
{
  "code": "TOOL_TIMEOUT",
  "message": "Tool did not complete within its allowed time",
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
| Tool không khả dụng, exception/lỗi từ Tool hoặc output không hợp lệ | Node chuyển sang `Failed`; định tuyến qua port `error` nếu hợp lệ. Không tạo output giả. |
| Tool timeout | Ngừng chờ, ghi nhận lỗi và định tuyến qua port `error` nếu hợp lệ. Bỏ qua kết quả trả về muộn; không giả định rằng tác động phụ đã được hoàn tác. |
| Run timeout hoặc vượt giới hạn Loop | Lỗi nghiêm trọng, Run chuyển sang `Failed`; không định tuyến qua Error Edge và không thực hiện tác vụ tiếp theo. |
| Output lỗi, context không an toàn hoặc lỗi không có Error Edge hợp lệ | Run chuyển sang `Failed` và ghi nhận nguyên nhân. |

**Các mã lỗi đề xuất:**

- `BINDING_MISSING`
- `BINDING_PATH_INVALID`
- `TYPE_MISMATCH`
- `EXPRESSION_INVALID`
- `TOOL_UNAVAILABLE`
- `TOOL_EXECUTION_FAILED`
- `TOOL_OUTPUT_INVALID`
- `TOOL_TIMEOUT`
- `RUN_TIMEOUT`
- `LOOP_LIMIT_EXCEEDED`
- `INTERNAL_ERROR`

Nếu được phép, mã lỗi từ Tool có thể được giữ trong metadata đã làm sạch dữ liệu. Engine phải phân loại lỗi theo các nhóm ổn định. Khi mở rộng, mã lỗi và thông điệp phải được đồng bộ với API.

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

<a id="section-7-5"></a>

### 7.5. Giới hạn thực thi ([OI-09](../SRS_Detail.md#oi-09))

- SDD phải xác định các giá trị hữu hạn và cơ chế cancellation cho Run timeout, Tool timeout và giới hạn số iteration của Loop.
- Run deadline bắt đầu từ thời điểm hệ thống tiếp nhận yêu cầu và bao gồm cả thời gian thực thi Tool/body.
- Run deadline có mức ưu tiên cao hơn Tool deadline. Tool deadline không được kéo dài Run deadline.
- Nếu Tool timeout xảy ra trước Run deadline, lỗi có thể được định tuyến qua Error Edge hợp lệ.
- Số iteration được tính theo số lượt đã bắt đầu trên từng Loop trong một Run. Hệ thống kiểm tra giới hạn trước khi bắt đầu lượt tiếp theo.
- Collection rỗng không tiêu thụ iteration.
- Nếu vẫn còn phần tử nhưng đã đạt giới hạn, Run chuyển sang `Failed` trước khi bắt đầu iteration vượt giới hạn.
- Khi xảy ra lỗi nghiêm trọng, không được tạo token hoặc gọi Tool mới; không commit kết quả thành công trả về muộn.
- Không bảo đảm có thể rollback các tác động phụ đã xảy ra ở hệ thống bên ngoài.

**Truy vết:** [BR-03](../SRS_Detail.md#br-03)/05/07/08/09, [FR-EXEC-01](../SRS_Detail.md#fr-exec-01)–10, [FR-MON-01](../SRS_Detail.md#fr-mon-01)–06, [DR-06](../SRS_Detail.md#dr-06)/08/09, [NFR-02](../SRS_Detail.md#nfr-02)/04/05/08, [AC-EXEC-01](../SRS_Detail.md#ac-exec-01)–10, [AC-MON-01](../SRS_Detail.md#ac-mon-01)–06; [OI-07](../SRS_Detail.md#oi-07)/09/13.

---

<a id="section-8"></a>

## 8. Hợp đồng kiểm tra tính hợp lệ (Validation Contract)

Validator phải sử dụng cùng một bộ quy tắc cho Trình soạn thảo, Workflow do LLM sinh và preflight. Quá trình validation không được gọi Tool hoặc tạo Run.

Draft và Version vẫn có thể được lưu dù validation thất bại, nhưng không được đánh dấu là có thể thực thi nếu chưa vượt qua preflight.

<a id="section-8-1"></a>

### 8.1. Các quy tắc kiểm tra tĩnh

| ID | Nội dung kiểm tra | Truy vết SRS |
| --- | --- | --- |
| V-01 | `schemaVersion`, cấu trúc JSON, trường bắt buộc, discriminator, kiểu dữ liệu trường, ID/khóa; không chấp nhận khóa trùng hoặc trường thực thi nằm ngoài hợp đồng. | [FR-VAL-02](../SRS_Detail.md#fr-val-02)/03 |
| V-02 | Chỉ sử dụng sáu loại Node; ID Node/Edge duy nhất; có đúng một Start ở root và ít nhất một Output. | [FR-VAL-02](../SRS_Detail.md#fr-val-02) |
| V-03 | Kiểm tra `source`/`target`, port, số lượng kết nối và phạm vi (scope). | [FR-EDGE-05](../SRS_Detail.md#fr-edge-05)/06, [FR-VAL-02](../SRS_Detail.md#fr-val-02)/04 |
| V-04 | Kiểm tra khả năng tiếp cận, điều kiện kết thúc, DAG theo từng scope và back-edge chỉ quay về `return` của Loop sở hữu; không có vòng lặp lồng nhau hoặc chu trình tùy ý. | [FR-VAL-04](../SRS_Detail.md#fr-val-04) |
| V-05 | Kiểm tra config, TypeSpec, biến/`initialValue`, cú pháp expression, số lượng và kiểu đối số của operator ở mức tĩnh. | [FR-VAL-03](../SRS_Detail.md#fr-val-03)/05 |
| V-06 | Kiểm tra Tool đã đăng ký, được phép sử dụng và đang khả dụng; kiểm tra arguments theo schema nếu có thể xác định tĩnh. | [FR-VAL-05](../SRS_Detail.md#fr-val-05), [FR-TOOL-04](../SRS_Detail.md#fr-tool-04)/06 |
| V-07 | Kiểm tra nguồn binding, occurrence, path, tham chiếu Loop, biến đích của assignment và kiểu output; từ chối tham chiếu không tồn tại hoặc chắc chắn không khả dụng. | [FR-VAL-03](../SRS_Detail.md#fr-val-03)/05, [FR-NODE-05](../SRS_Detail.md#fr-node-05) |
| V-08 | Kiểm tra condition là Boolean, collection là Array, Output/assignment phù hợp schema nếu có thể xác định tĩnh. | [FR-VAL-03](../SRS_Detail.md#fr-val-03)/05 |
| V-09 | Kiểm tra Error Edge đúng port/target/scope; Error Reference không trỏ đến lỗi chắc chắn chưa được định tuyến trước thời điểm đọc. | [FR-VAL-04](../SRS_Detail.md#fr-val-04)/05, [FR-EXEC-07](../SRS_Detail.md#fr-exec-07) |

Các quy tắc bổ sung:

- Phải phân biệt lỗi schema, lỗi graph và trường hợp chỉ có thể xác định khi chạy (runtime-dependent).
- TypeSpec mở hoặc chưa xác định không được mặc định xem là tương thích; phải kiểm tra tại runtime.
- Phải phân tích khả năng tiếp cận và thứ tự thực thi.
- Nếu một tham chiếu chắc chắn không tồn tại, validation phải thất bại.
- Nếu một tham chiếu chỉ tồn tại trên một số nhánh, validator có thể phát cảnh báo (warning); nếu luồng thực tế đi vào nhánh không có giá trị thì runtime phải phát sinh lỗi.
- Phân tích phải tôn trọng quy tắc short-circuit.
- Validation không được tạo tác động phụ.
- Ví dụ `Start → A → B → C`: C đọc output của A là hợp lệ; A đọc output của C chắc chắn không hợp lệ. Sau điểm hội tụ, output chỉ tồn tại ở nhánh `true` có thể bị Missing nếu luồng thực thi đến từ nhánh `false`. Không cần Merge Node.

<a id="section-8-2"></a>

### 8.2. Các giai đoạn kiểm tra

| Giai đoạn | Nội dung kiểm tra / xử lý khi thất bại |
| --- | --- |
| Kiểm tra Draft/Version | Thực hiện V-01–09; không cần dữ liệu đầu vào của Run; trả về diagnostics và không thực thi Workflow. |
| Preflight | Thực hiện lại V-01–09 trên Version được chọn; kiểm tra quyền sở hữu, trạng thái xóa mềm và `inputSchema`; từ chối trước khi thực hiện tác vụ nghiệp vụ nếu thất bại. |
| Runtime trước khi thực hiện tác vụ | Kiểm tra ref/path/occurrence, Missing, kiểu expression/arguments, trạng thái khả dụng của Tool và giới hạn thực thi; xử lý theo quy tắc Node error/fatal tại [§7.4](#section-7-4). |
| Runtime trước khi commit | Kiểm tra kết quả handler, schema output/assignment và deadline; nếu lỗi thì không ghi nhận thành công. |

Việc vượt qua validation không chứng minh Workflow sẽ thực hiện SOP đúng hoặc Tool bên ngoài chắc chắn thành công. Đánh giá hiệu quả thuộc [OI-11](../SRS_Detail.md#oi-11).

<a id="section-8-3"></a>

### 8.3. Diagnostics

Ví dụ:

```json
{
  "valid": false,
  "diagnostics": [
    {
      "severity": "error",
      "code": "NODE_CONFIG_REQUIRED",
      "message": "Tool node requires toolId",
      "nodeId": "checkInventory",
      "path": ["nodes", 1, "config", "toolId"]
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

**Truy vết:** [FR-VAL-01](../SRS_Detail.md#fr-val-01)–08, [AC-VAL-01](../SRS_Detail.md#ac-val-01)–08, [AC-EDGE-02](../SRS_Detail.md#ac-edge-02)/03/06, [FR-AI-04](../SRS_Detail.md#fr-ai-04), [DR-10](../SRS_Detail.md#dr-10), [NFR-03](../SRS_Detail.md#nfr-03)/06.

---

<a id="section-9"></a>

## 9. Hợp đồng dùng chung cho Trình soạn thảo và LLM

<a id="section-9-1"></a>

### 9.1. Trình soạn thảo

- Phải giữ đầy đủ Workflow Definition và thông tin bố cục.
- Hỗ trợ sáu loại Node được quy định trong tài liệu.
- Cung cấp biểu mẫu cấu hình Node, port và binding theo Node Catalog.
- Cho phép lưu Draft chưa hợp lệ.
- Hiển thị diagnostics theo ID và path để người dùng xác định vị trí cần sửa.

<a id="section-9-2"></a>

### 9.2. Thành phần sinh Workflow bằng LLM

- Nhận nội dung SOP hoặc yêu cầu bằng văn bản, `schemaVersion`, hợp đồng Workflow, Node Catalog và Tool Catalog được phép sử dụng.
- Sinh ra Workflow Definition có khả năng tái sử dụng, bao gồm input schema và các binding cần thiết.
- Không hard-code Workflow cho một test case cụ thể.
- Không được tự tạo Tool implementation.
- Kết quả do LLM sinh ra mặc định không được xem là đáng tin cậy.
- Hệ thống phải phân tích cú pháp (parse) và kiểm tra kết quả bằng cùng một bộ quy tắc validation.
- Nếu cấu trúc không hợp lệ hoặc sử dụng Node/Tool không được hỗ trợ, phải trả về lỗi.
- Người dùng phải xem xét, chỉnh sửa và lưu Version trước khi chủ động yêu cầu thực thi.
- Quá trình sinh Workflow không được gọi business Tool hoặc tự động Run.
- Nếu quá trình sinh Workflow thất bại, người dùng vẫn phải có khả năng tiếp tục tạo Workflow thủ công.

<a id="section-9-3"></a>

### 9.3. Execution Engine

- Dùng cùng quy trình preflight và thực thi cho Workflow tạo thủ công và Workflow do LLM sinh.
- Một Version có thể được thực thi nhiều lần với các bộ dữ liệu đầu vào hợp lệ khác nhau mà không cần sinh lại Workflow.
- Không yêu cầu gọi LLM trong thời gian Workflow đang thực thi.
- Provider, prompt, cơ chế truyền tải (transport) và lưu trữ dữ liệu liên quan thuộc SDD/API.

**Truy vết:** [BR-01](../SRS_Detail.md#br-01)/09, [FR-WM-07](../SRS_Detail.md#fr-wm-07), [FR-UI-01](../SRS_Detail.md#fr-ui-01)–07, [FR-AI-01](../SRS_Detail.md#fr-ai-01)–08, [FR-TOOL-05](../SRS_Detail.md#fr-tool-05)/06, [AC-AI-01](../SRS_Detail.md#ac-ai-01)–07.

<a id="section-10"></a>

## 10. Workflow Definition tham chiếu

Hai ví dụ dưới đây chỉ nhằm minh họa hợp đồng kỹ thuật; không phải SOP đã được kiểm chứng từ SOP-Bench. Workflow phải được lưu thành Version trước khi thực thi. Kết quả kỳ vọng trong ví dụ không phải kết quả kiểm thử thực tế.

<a id="section-10-1"></a>

### 10.1. Ví dụ A — Tool, Conditional và nhánh lỗi

Tool `checkInventory` được đăng ký theo [§6](#section-6).

```json
{
  "schemaVersion": "1.0",
  "name": "Inventory decision",
  "inputSchema": {
    "type": "object",
    "properties": { "productId": { "type": "string" } },
    "required": ["productId"],
    "additionalProperties": false
  },
  "outputSchema": {
    "type": "object",
    "properties": { "decision": { "type": "string" } },
    "required": ["decision"],
    "additionalProperties": false
  },
  "variables": {},
  "nodes": [
    { "id": "start", "type": "start", "config": {} },
    {
      "id": "inventory",
      "type": "tool",
      "config": {
        "toolId": "checkInventory",
        "arguments": {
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
      "type": "conditional",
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
      "source": "start",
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

| Dữ liệu đầu vào / hành vi giả lập | Kết quả kỳ vọng |
| --- | --- |
| `{"productId":"A"}`, `available=true` | start → inventory → check → approved; Run `Completed` với `{"decision":"APPROVED"}`. |
| `{"productId":"B"}`, `available=false` | start → inventory → check → rejected; Run `Completed` với `{"decision":"REJECTED"}`; không có lỗi kỹ thuật. |
| `{"productId":"C"}`, Tool trả lỗi | start → inventory(`Failed`) → unavailable; Run `Completed` với `{"decision":"UNAVAILABLE"}`; vẫn lưu lỗi của inventory. |
| C, bỏ e5 và Node unavailable khỏi Definition | start → inventory(`Failed`); Run `Failed`, không có Business Result cuối cùng. |
| `{"productId":42}` | Preflight từ chối; không gọi Tool. |

<a id="section-10-2"></a>

### 10.2. Ví dụ B — For Each và biến tích lũy

```json
{
  "schemaVersion": "1.0",
  "name": "Sum prices",
  "inputSchema": {
    "type": "object",
    "properties": {
      "prices": {
        "type": "array",
        "items": { "type": "number" }
      }
    },
    "required": ["prices"],
    "additionalProperties": false
  },
  "outputSchema": {
    "type": "object",
    "properties": {
      "total": { "type": "number" },
      "count": { "type": "number" }
    },
    "required": ["total", "count"],
    "additionalProperties": false
  },
  "variables": {
    "total": {
      "schema": { "type": "number" },
      "initialValue": 0
    }
  },
  "nodes": [
    { "id": "start", "type": "start", "config": {} },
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
      "type": "transformation",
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
      "source": "start",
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

- Với `{"prices":[1,2,3]}` và giới hạn đủ lớn: `total` lần lượt có giá trị 1, 3, 6. Output của Loop là `{"iterationsCompleted":3}`. Run `Completed` với `{"total":6,"count":3}`. Output của Node sum tại các index 0/1/2 lần lượt vẫn là 1/3/6.
- Đọc lại output của Node sum tại iteration 0 bằng expression:

```json
{
  "kind": "ref",
  "source": "nodeOutput",
  "nodeId": "sum",
  "occurrence": { "kind": "iteration", "index": 0 },
  "path": []
}
```

- Với một Run mới có `{"prices":[]}`, kết quả là `Completed` với `{"total":0,"count":0}` và không có body record.
- Nếu input sai kiểu, preflight phải từ chối.
- Giả sử giới hạn iteration là 2 và input là `[1,2,3]`, Run chuyển sang `Failed` trước iteration thứ 3 và không chạy Output. Không được xem `total=3` là Business Result cuối cùng. Giá trị giới hạn 2 chỉ nhằm minh họa.

<a id="section-10-3"></a>

### 10.3. Các trường hợp kiểm tra hợp đồng

| Tình huống | Kết quả kỳ vọng / truy vết |
| --- | --- |
| Transformation không có `assignTo` | Chỉ tạo output; biến không thay đổi ([AC-NODE-14](../SRS_Detail.md#ac-node-14)). |
| Gán sai kiểu hoặc biến chưa được khai báo | Validation tĩnh thất bại nếu xác định được; nếu không thì runtime phát sinh lỗi và không ghi biến ([AC-NODE-14](../SRS_Detail.md#ac-node-14), [AC-VAL-06](../SRS_Detail.md#ac-val-06)). |
| `isNull` với giá trị null thật / Missing | Lần lượt trả về `true` / phát sinh lỗi ([DR-06](../SRS_Detail.md#dr-06), [FR-EXEC-04](../SRS_Detail.md#fr-exec-04)). |
| C đọc input và output của A/B đã thực thi | Đọc đúng giá trị; không chạy lại A/B ([AC-EDGE-05](../SRS_Detail.md#ac-edge-05)). |
| Nhánh false đọc output chỉ tồn tại ở nhánh true sau điểm hội tụ | Nếu expression được phân giải thì giá trị Missing dẫn đến định tuyến lỗi hoặc Run Failed ([AC-EDGE-06](../SRS_Detail.md#ac-edge-06)). |
| Error → Transformation → Output hợp lệ | Run `Completed`; giữ lỗi gốc và không chạy nhánh thành công ([AC-EXEC-10](../SRS_Detail.md#ac-exec-10)). |
| LLM sinh `extractValue`, `errorHandling` hoặc Tool chưa đăng ký | Validation/preflight thất bại; không thực thi ([AC-NODE-01](../SRS_Detail.md#ac-node-01), [AC-AI-02](../SRS_Detail.md#ac-ai-02)). |

---

<a id="section-11"></a>

## 11. Các đề xuất thiết kế và nội dung bàn giao

Các mã WNS được giữ nguyên từ v0.1 để thuận tiện truy vết. Những nội dung trong bảng là đề xuất/hợp đồng của tài liệu này, không tự động thay đổi trạng thái OI trong SRS. Sau khi nhóm rà soát và thống nhất, quyết định tương ứng cần được cập nhật tại tài liệu quản lý quyết định của dự án.

| ID | Nội dung đề xuất | OI / đơn vị phụ trách |
| --- | --- | --- |
| WNS-01 | Sử dụng `schemaVersion` trong JSON; tách snapshot Workflow khỏi metadata quản lý. | [OI-02](../SRS_Detail.md#oi-02) |
| WNS-02 | Sử dụng TypeSpec, phân biệt nullable/Missing, giới hạn number ở finite binary64 và yêu cầu chuyển đổi kiểu tường minh. | [OI-08](../SRS_Detail.md#oi-08) |
| WNS-03 | Biểu diễn Expression bằng AST theo danh sách cho phép; binding chỉ đọc; Transformation được ghi tối đa một biến trong mỗi lượt; biến có phạm vi toàn Run. | [OI-08](../SRS_Detail.md#oi-08) |
| WNS-04 | Output bất biến, được định danh theo occurrence `root`/`current`/`iteration`; không tự động tham chiếu iteration trước. | [OI-08](../SRS_Detail.md#oi-08) |
| WNS-05 | Tách Control Edge khỏi Data Connection; Data Connection được suy ra từ binding; điểm hội tụ không phải cơ chế chờ tất cả nhánh. | [OI-14](../SRS_Detail.md#oi-14) |
| WNS-06 | Loop có `scope`/`body`/`return`/`done`; không hỗ trợ Loop lồng nhau; Output trong body kết thúc Run và Loop có thể ở trạng thái `EndedEarly`. | [OI-06](../SRS_Detail.md#oi-06)/14 |
| WNS-07 | Conditional/Loop/Tool/Transformation có thể có Error Port; lỗi trong body không được nhảy tùy ý ra root; ErrorRecord phải được làm sạch dữ liệu. | [OI-07](../SRS_Detail.md#oi-07)/14 |
| WNS-08 | Tool contract độc lập với Node; không thay đổi hợp đồng không tương thích dưới cùng Tool ID; không có cơ chế quản lý phiên bản Tool riêng. | [OI-12](../SRS_Detail.md#oi-12) |
| WNS-09 | Preflight thất bại thì từ chối trước khi tạo business run; diagnostics có ID/path/code; Execution Record được phân biệt theo occurrence. | FR-VAL/EXEC/MON |
| WNS-10 | Quy định ngữ nghĩa của các giới hạn thực thi; giá trị cụ thể và cơ chế cancellation được chốt trong SDD. | [OI-09](../SRS_Detail.md#oi-09) / SDD |
| WNS-11 | Quy định ranh giới Execution Context và việc che dữ liệu; thời hạn lưu giữ, quota và chính sách dữ liệu được chốt trong SDD/ERD. | [OI-13](../SRS_Detail.md#oi-13) / SDD |

### Nội dung bàn giao cho các tài liệu khác

- **SDD:** Kiến trúc và phân chia module; hợp đồng dùng chung; thuật toán Engine/Validation; Tool/LLM adapter; tính nguyên tử và lưu trữ; xử lý Draft đồng thời và xóa mềm; giới hạn hữu hạn/cancellation; quyền riêng tư và thời hạn lưu giữ. Thiết kế phải bảo đảm chỉ có một token, không chấp nhận kết quả thành công trả về muộn và giữ snapshot bất biến.
- **ERD:** Các thực thể Workflow/Draft/Version/Run/Node Execution và metadata Tool nếu cần; cách lưu Definition/lịch sử, khóa, quan hệ và thời hạn lưu giữ. Không mặc định mỗi object JSON tương ứng với một bảng dữ liệu.
- **API:** CRUD, Draft/Version/Restore, Validate, Run/History, Catalog và Generation. Request/response/error phải dùng hợp đồng này, không tạo một Workflow Definition thứ hai.
- **Phân tích SOP/Kiểm thử/Đánh giá:** Lựa chọn SOP theo khả năng được hỗ trợ và phạm vi Scope ([OI-01](../SRS_Detail.md#oi-01)). Nhóm tự xác định phương pháp, metric và threshold theo [OI-11](../SRS_Detail.md#oi-11). Các ví dụ tại [§10](#section-10) không phải yêu cầu benchmark.

---

<a id="section-12"></a>

## 12. Truy vết yêu cầu

- Sử dụng các mã truy vết ở cuối [§2](#section-2)–9 và các AC trong [§10.3](#section-10-3).
- [FR-NODE-09](../SRS_Detail.md#fr-node-09)/13 và EV-01–07 đã được loại bỏ (Retired); không triển khai lại các khả năng này dưới tên gọi khác.
- Các AC/NFR trong SRS vẫn có hiệu lực, kể cả khi không được lặp lại trong tài liệu này.
- [NFR-01](../SRS_Detail.md#nfr-01)/02/07 và các chi tiết [NFR-04](../SRS_Detail.md#nfr-04)/08 tiếp tục được thiết kế trong SDD.

---

<a id="section-13"></a>

## 13. Lịch sử phiên bản

| Phiên bản | Nội dung thay đổi | Trạng thái |
| --- | --- | --- |
| 0.1 | Khởi tạo hợp đồng kỹ thuật dùng chung, dựa trên Scope v1.1 và SRS v0.4. | Bản dự thảo |
| 0.2 | Rút gọn phần diễn giải, giữ nguyên hợp đồng kỹ thuật, các đề xuất thiết kế và hai ví dụ Workflow JSON. | Bản dự thảo — Chờ nhóm rà soát |
| 0.3 | Chuẩn hóa cách diễn đạt sang tiếng Việt; thống nhất thuật ngữ và cách trình bày; cập nhật tài liệu cơ sở theo Scope v1.2 và SRS chi tiết v0.6. Không chủ ý thay đổi cấu trúc dữ liệu, quy tắc thực thi hoặc phạm vi kỹ thuật đã mô tả ở v0.2. | Bản dự thảo — Chờ nhóm rà soát |
| 0.4 | Bổ sung bản đồ nội dung, trách nhiệm từng mục, hướng dẫn đọc theo vai trò và quy ước viết đặc tả; chuẩn hóa cách trình bày sáu loại Node theo cùng một mẫu; bổ sung điểm neo và liên kết điều hướng nội bộ; cập nhật tham chiếu SRS chi tiết v0.7. Không chủ ý thay đổi hợp đồng dữ liệu, hành vi thực thi hoặc phạm vi kỹ thuật. | Bản dự thảo — Chờ nhóm rà soát |

---

*Kết thúc tài liệu Đặc tả Workflow và Node.*
