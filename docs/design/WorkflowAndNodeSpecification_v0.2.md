# GENIE — WORKFLOW & NODE SPECIFICATION

**Phase:** Phase 1 — Workflow Foundation  
**Version:** 0.2  
**Status:** Draft — Pending Team Review  
**Baseline:** [Scope v1.1](https://github.com/Geninee/Genie/blob/5e1c463ea8d9139572d36df10d53f4f9851f33b8/docs/Scope_v1.1.md), [SRS Detail](../SRS_Detail.md), branch `docs/project-docs`.  
**Role:** Shared workflow contract for Editor, Validator, Engine, LLM Generation and Tester.

## 1. Purpose & reading rules

- SRS chi tiết là Single Source of Truth cho yêu cầu. [SRS List](../SRS_List.md) chỉ để đọc nhanh.
- Tài liệu này đề xuất contract kỹ thuật cho OI-08, OI-14 và phần nhánh lỗi của OI-07. Chưa thay trạng thái OI. Sau khi duyệt, các module dùng đúng contract chung. Nếu mâu thuẫn SRS/Scope, đưa ra review.
- Chỉ hỗ trợ `start`, `output`, `conditional`, `loop`, `tool`, `transformation`. Không Extract Value, Error Handling, Merge, LLM hay Code Node. Không arbitrary code, parallel/distributed execution, nested loop, sub-workflow, auto retry/rollback.
- Framework, DB, API, provider, timeout/retention và phương pháp benchmark thuộc tài liệu khác (§11).

## 2. Workflow Definition

### 2.1. JSON contract

Mọi field trong các bảng/contract là bắt buộc trừ khi ghi optional. JSON dùng chung cho workflow thủ công và LLM.

| Field | Type / rule |
|---|---|
| `schemaVersion` | String `"1.0"`; version định dạng, không phải version workflow. |
| `name` | String không rỗng. |
| `description` | String, optional; chỉ mô tả. |
| `inputSchema`, `outputSchema` | TypeSpec root object, không nullable; lần lượt là workflow input và Business Result. |
| `variables` | Map tên → VariableSpec; có thể `{}`. |
| `nodes` | Node[]; ID duy nhất. |
| `edges` | ControlEdge[]; ID duy nhất. Data Binding nằm trong node. |

`workflowId`, `versionId`, `runId`, trạng thái xóa, thời điểm tạo và history thuộc metadata quản lý, không nằm trong definition.

### 2.2. Lifecycle

- Draft lưu được dù chưa hợp lệ. Giữ nguyên dữ liệu chỉnh sửa. Lưu Draft không tạo Version.
- Tạo Version là snapshot bất biến của toàn definition, kể cả layout. Version chưa hợp lệ vẫn lưu được, không được chạy.
- Restore tạo Version mới từ snapshot nguồn và cập nhật Draft. Không ghi đè version cũ.
- Run nhận `workflowId`, `versionId`, input; không nhận graph tùy ý. Preflight theo §8.2. Từ chối trước tác vụ nếu sai ownership, soft delete, definition, tool hoặc input; đề xuất không tạo business run.
- Run đã tiếp nhận giữ nguyên snapshot/context dù Draft sửa, restore hoặc workflow bị xóa. Tool reference không đảm bảo kết quả bên ngoài luôn giống nhau. Không tự đổi tool.

**Trace:** BR-01/03/05/10, FR-WM-01–07, FR-VER-01–06, FR-EXEC-01/02/04, DR-01/02, AC-VER-01–05.

## 3. Data model & expressions

### 3.1. TypeSpec

| Field | Rule |
|---|---|
| `type` | `string`, `number`, `boolean`, `object`, `array`, `null`. |
| `nullable` | Boolean, optional, default false. True cho phép thêm null; kiểu `null` chỉ nhận null. |
| `properties` | Optional, chỉ object; map field → TypeSpec. Field khai báo phải đúng kiểu nếu xuất hiện. |
| `required` | Optional, chỉ object có `properties`; tên field bắt buộc, duy nhất và thuộc `properties`; default `[]`. |
| `additionalProperties` | Optional, chỉ object; boolean, default true. False cấm field ngoài `properties`. |
| `items` | Optional, chỉ array; TypeSpec của phần tử. Bỏ qua: mọi JSON value hợp lệ. |

```json
{"type":"object","properties":{"customerId":{"type":"string"},"note":{"type":"string","nullable":true}},"required":["customerId"],"additionalProperties":false}
```

- Không implicit coercion: `"42"` khác `42`, `0` khác `false`.
- JSON key phân biệt hoa thường, không trùng. Object không phụ thuộc thứ tự key. Array có thứ tự, index từ 0.
- `number`: finite IEEE 754 binary64; không NaN/Infinity. Nghiệp vụ cần decimal chính xác dùng string và registered tool phù hợp. Không kiểu Date riêng; dùng string theo tool contract.

### 3.2. Missing và Null

- Missing: field vắng, biến chưa gán, node chưa chạy, index ngoài array. Không phải JSON value. Không tự chuyển thành null/default.
- Null: giá trị tường minh, chỉ hợp lệ nếu schema cho phép.
- Đọc qua scalar/null hoặc dùng sai loại key/index: binding error.
- Input optional có thể vắng. Khi expression đọc giá trị vắng: Missing error trước tác vụ.
- `isNull` chỉ kiểm tra null thật, không kiểm tra existence. Không ghi/literal Missing. Không có fallback/exists operator mặc định; cấu hình nghiệp vụ rõ ràng bằng khả năng được hỗ trợ.

### 3.3. VariableSpec

`{ "schema": TypeSpec, "initialValue": JSONValue? }` (`initialValue` optional).

```json
{"total":{"schema":{"type":"number"},"initialValue":0},"customerName":{"schema":{"type":"string","nullable":true}}}
```

- Khai báo trong definition. Initial value nếu có phải đúng schema; bỏ field = Missing, khác null.
- Mỗi run khởi tạo bản sao. Scope là toàn run, không có biến cục bộ loop. Lượt sau đọc giá trị hiện tại.
- Chỉ Transformation ghi biến đã khai báo. Loop item/index thuộc frame, không phải workflow variable.
- Resolve và kiểm tra kiểu trước commit. Lỗi không ghi biến. Output đã lưu bất biến; không chia sẻ mutable reference với biến.

### 3.4. Expression / Data Binding

JSON có discriminator `kind`. Không template string, eval, arbitrary code hoặc tự parse literal thành expression.

| `kind` | Fields | Result |
|---|---|---|
| `literal` | `value`: JSONValue | Giá trị cố định. |
| `ref` | `source`, `path`, fields theo bảng dưới | Đọc nguồn. |
| `object` | `fields`: map tên → Expression | Object mới. |
| `array` | `items`: Expression[] | Array mới theo thứ tự. |
| `op` | `op`, `args`: Expression[] | Operator allowlist. |

`path`: array segment; string = object key, integer không âm = array index; `[]` đọc toàn nguồn. Không wildcard, dynamic path hay dot-path parsing.

| `source` | Fields bổ sung | Giá trị |
|---|---|---|
| `input` | — | Workflow input. |
| `variable` | `name` | Giá trị hiện tại của biến. |
| `nodeOutput` | `nodeId`, `occurrence` | Output immutable của lượt thành công. |
| `loopItem` | `loopId` | Item hiện tại; chỉ trong body tương ứng. |
| `loopIndex` | `loopId` | Index hiện tại; chỉ trong body tương ứng. |
| `error` | `nodeId`, `occurrence` | ErrorRecord đã route, nếu khả dụng (§7.4). |

`occurrence`:

- `{"kind":"root"}`: node root; output Loop chỉ có khi hoàn tất bình thường.
- `{"kind":"current"}`: node nguồn và đích cùng loop body, cùng iteration. Không dùng ngoài body.
- `{"kind":"iteration","index":0}`: node nguồn trong body; index literal integer không âm của loop sở hữu nguồn. Đọc lượt đã chạy, kể cả sau loop hoặc từ loop khác. Nếu cùng loop đang chạy, index không vượt lượt hiện tại. Không tự dùng lượt trước; lượt tương lai/chưa chạy là Missing.

```json
{"kind":"ref","source":"nodeOutput","nodeId":"getCustomer","occurrence":{"kind":"root"},"path":["customer","balance"]}
```

```json
{
  "kind": "object",
  "fields": {
    "customerId": { "kind": "ref", "source": "input", "path": ["customerId"] },
    "total": { "kind": "ref", "source": "variable", "name": "total", "path": [] },
    "currency": { "kind": "literal", "value": "USD" }
  }
}
```

- Resolve expression trước gọi tool/ghi biến. Không side effect trong expression. Thiếu giá trị đã cấu hình → lỗi toàn expression; không tự bỏ field. Muốn bỏ tham số optional, không đưa field vào mapping.
- Binding đọc nhiều nguồn, kể cả node không liền kề. Không kích hoạt node, chạy lại node hoặc ghi biến.
- Static validator từ chối reference chắc chắn sai. Reference phụ thuộc runtime kiểm tra lúc sử dụng (§8).

### 3.5. Operator allowlist

| `op` | Args → result / rule |
|---|---|
| `eq`, `ne` | 2 JSON values → boolean; đúng kiểu, khác kiểu không bằng; object so theo key/value, array theo thứ tự. |
| `gt`, `gte`, `lt`, `lte` | 2 numbers → boolean. |
| `and`, `or` | 2 booleans → boolean; short-circuit trái sang phải. Không resolve vế phải nếu đã biết kết quả. |
| `not` | 1 boolean → boolean phủ định. |
| `isNull` | 1 value → boolean; true chỉ với null. |
| `add` | 2 numbers → finite number. |
| `toString` | 1 string/number/boolean → string; number không phụ thuộc locale, boolean lowercase. |
| `toNumber` | 1 number hoặc string đúng cú pháp số JSON → finite number; không trim ngầm, không dấu phân cách locale. |
| `toBoolean` | 1 boolean hoặc string chính xác `"true"`/`"false"` → boolean. |

Sai arity/kiểu/conversion/operator → error. Missing không tham gia so sánh. Conversion phải explicit. Mapping/tổng hợp cấu trúc dùng `object`/`array`; xử lý phức tạp dùng registered tool. Bổ sung operator phải review và đồng bộ catalog, validator, engine, LLM.

**Trace:** BR-04/05/06, FR-WM-06, FR-NODE-05/08/10/12, FR-EDGE-04, FR-EXEC-03/04, DR-06, AC-NODE-04/05/12/13/14, AC-EDGE-05/06; OI-08.

## 4. Node, Edge & graph semantics

### 4.1. Node model

| Field | Type / rule |
|---|---|
| `id` | String duy nhất, ổn định khi sửa. |
| `type` | `start`, `output`, `conditional`, `loop`, `tool`, `transformation`. |
| `label` | String optional; chỉ hiển thị, không dùng làm reference. |
| `scope` | String optional; bỏ qua = root; nếu có = ID Loop sở hữu body. Không null/rỗng. |
| `config` | Object theo loại (§5). |
| `position` | Optional `{ "x": number, "y": number }`; chỉ layout. |

- Node/edge/tool ID là string không rỗng, case-sensitive. Tên biến và object key không rỗng. Không tái dùng ID node đã xóa nếu Draft còn reference cũ.
- Node Catalog cung cấp type, mô tả, config, input/output, port và reference rules. Mọi module dùng cùng catalog.

### 4.2. ControlEdge & ports

```json
{"id":"e1","source":"start","sourcePort":"next","target":"getCustomer","targetPort":"in"}
```

- Source/target tồn tại trong cùng definition; port hợp lệ. ID và tuple `(source, sourcePort, target, targetPort)` duy nhất. True/false có thể cùng đích qua hai edge riêng.
- Không priority, không dùng thứ tự array để chạy. `edges` chỉ chứa control edges.

| Type | Incoming | Outgoing |
|---|---|---|
| `start` | 0 | `next`: 1 |
| `output` | `in`: ≥1 | 0 |
| `conditional` | `in`: ≥1 | `true`: 1, `false`: 1, `error`: 0..1 |
| `loop` | `in`: ≥1, `return`: ≥1 | `body`: 1, `done`: 1, `error`: 0..1 |
| `tool` | `in`: ≥1 | `next`: 1, `error`: 0..1 |
| `transformation` | `in`: ≥1 | `next`: 1, `error`: 0..1 |

- Cardinality áp dụng khi validate để chạy, không cấm lưu Draft thiếu edge.
- Start/Loop chỉ ở root. Start input kiểm tra trước run. Start/Output không có error port.
- Hội tụ: token tới `in` từ nhánh được chọn thì chạy; không đợi các predecessor khác. Không merge barrier. Root node chạy tối đa một lần/run; body node tối đa một lần/iteration.

### 4.3. Data connections

- Data Flow lưu bằng `ref` tại expression node đích. Không lưu data edge trùng lặp trong `edges`.
- Editor có thể hiển thị virtual data edge với identity `(targetNodeId, configExpressionPath, sourceReference)`. Input/variable/loop frame không cần source node riêng.
- Thêm/sửa/xóa data connection = sửa/xóa binding. Không đổi control edge. Draft có thể chưa hợp lệ.
- Xóa node: xóa hoặc đánh dấu invalid control edge liên quan. Validator báo binding còn trỏ ID cũ. Không tự đổi nguồn/nối lại graph.
- Data connection không tạo token hoặc barrier.

### 4.4. Loop scope & convergence

- `loop.body` → node có `scope = loop.id`. `loop.done/error` → root node.
- Edge cùng scope nối vào `in`. Root → body chỉ qua `body` của Loop sở hữu. Body → root chỉ qua `return` của Loop sở hữu. Không nối chéo hai body.
- Bỏ các edge vào `return`: mỗi scope là DAG. Mọi root/body node phải reachable từ Start/body entry.
- Mọi đường root kết thúc tại Output (xét Loop qua `done/error`). Mọi đường body kết thúc tại `return` hoặc Output; ít nhất một đường `return`.
- `return` kết thúc iteration, không gọi lại Loop như node mới. Output trong body kết thúc toàn run sớm; không chạy lượt còn lại.
- Conditional chọn true/false; Tool/Transformation chọn next/error. Lỗi không phát success port. Không parallel token.
- Error edge trong body chỉ đến cùng scope hoặc `return` của Loop sở hữu. Không nhảy tùy ý ra root. Lỗi body chưa xử lý làm run Failed; Loop không tự bắt.

```text
Start → Loop ──done──→ Output
          │ body
          ▼
       Transformation ──next → return──→ Loop
          └──error (optional)──→ Output trong body
```

**Trace:** BR-02/04/08, FR-NODE-01–08/10–12, FR-EDGE-01–06, FR-VAL-02/04/05, FR-UI-01–04, DR-03–05, AC-EDGE-01–06; OI-07/14.

## 5. Supported Node Types

Config dùng field bên dưới. Port theo §4.2. Lỗi và trạng thái theo §7.

### 5.1. Start (`start`) — FR-NODE-06

- Config `{}`. Đúng một Start root. Manual run với version/input hợp lệ.
- Output = bản sao workflow input; phát `next` một lần. `ref input` đọc cùng nội dung.
- Không tự trigger khi mở/save/validate/generate. Không schedule/webhook trong contract này.

### 5.2. Output (`output`) — FR-NODE-07

- Config `value: Expression` → object đúng `outputSchema`. Mọi Output dùng cùng schema.
- Resolve/validate thành công: output = Business Result; run Completed. Không token tiếp theo.
- Binding/type lỗi → Failed, không kết quả giả. Nhiều Output hợp lệ, chỉ một kết thúc/run. Trong body cũng kết thúc toàn run.

### 5.3. Conditional (`conditional`) — FR-NODE-08

- Config `condition: Expression` → boolean; không truthy/falsy.
- Output `{"result": true}` hoặc `{"result": false}`. Phát đúng port `true`/`false` tương ứng.
- Resolve/sai kiểu → node Failed, route error nếu có; không phát true/false.

### 5.4. Loop (`loop`) — FR-NODE-10

- Config `collection: Expression` → Array. Resolve và snapshot một lần khi vào `in`. Lỗi → error hoặc Failed; không chạy body.
- For Each theo index 0..length−1; cung cấp `loopItem`/`loopIndex` read-only. Transformation cập nhật biến tích lũy; record body theo iteration.
- Tới `return`: tăng số lượt hoàn tất. Còn phần tử → `body`; hết → đóng frame, output `{"iterationsCompleted": n}`, phát `done` một lần. Array rỗng đi thẳng `done` với n=0.
- Loop output chưa có khi body chạy. Không tự gom body outputs; đọc bằng `occurrence.iteration` hoặc dùng biến tích lũy. Không implicit previous.
- Vượt iteration limit: fatal, không route error. Một Loop root record Running trong body; kết thúc sớm/lỗi đóng frame theo §7.3, không phát `done` hoặc tạo success output giả.

### 5.5. Tool (`tool`) — FR-NODE-11

- Config `toolId: string`, `arguments: Expression` → object đúng tool input schema.
- Kiểm tra registered/allowed/available và arguments trước gọi. Không gọi tool khi validate.
- Success đúng output schema → node output = value, phát `next`. Handler error/throw/timeout/sai output → error hoặc Failed.
- Business result `{"approved":false}` có thể là success. Conditional xử lý nghiệp vụ; không tự route error. Tối đa một invocation/lượt; không retry tự động.

### 5.6. Transformation (`transformation`) — FR-NODE-12

- Config `value: Expression` → JSON value; trích xuất, chuyển kiểu, mapping hoặc tính toán.
- `assignTo: string` optional; tên một biến đã khai báo. Nếu có, validate schema rồi gán/ghi đè. Tối đa một biến/lượt; cần nhiều biến thì nối nhiều Transformation.
- Không `assignTo` → chỉ tạo output. Không implicit assignment theo label/ID.
- Output = kết quả expression kể cả khi gán. Commit output và variable nhất quán. Lỗi resolve/type không ghi thành công; route error hoặc Failed. Không sửa input/output cũ. Success → `next`.

**Trace:** FR-NODE-03/04/06/07/08/10/11/12, FR-EXEC-03/05/07, AC-NODE-02–14. FR-NODE-09/13 Retired.

## 6. Registered Tool contract

### 6.1. Tool Definition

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

- Bốn field bắt buộc: `id`, `description`, `inputSchema` (non-null object), `outputSchema` (TypeSpec bất kỳ). Mô tả đủ ý nghĩa nghiệp vụ cho người/LLM.
- Registry qua code/configuration; ID duy nhất → implementation được phép + availability. Catalog chỉ công bố tool được phép và khả dụng. Không đưa credential, implementation, endpoint nội bộ vào workflow/LLM catalog.
- Tool Definition độc lập node; nhiều node/workflow dùng chung, arguments riêng. Mock dùng cùng contract/lifecycle.
- Không đổi contract/ý nghĩa không tương thích dưới cùng ID; dùng ID khác. Không Tool Version Management riêng. Tool cũ bị gỡ/không khả dụng → validation/runtime error; không tự migrate snapshot.

### 6.2. Invocation result

```json
{"ok":true,"value":{"available":false}}
```
```json
{"ok":false,"error":{"code":"TOOL_UNAVAILABLE","message":"Tool temporarily unavailable"}}
```

- `ok: true`: bắt buộc `value`, không `error`; null nếu schema cho phép. Engine validate output.
- `ok: false`: bắt buộc `error.code`, `error.message`, không success `value`. `available: false` trong success vẫn là business result hợp lệ.
- Handler nhận arguments đã validate và runtime context cần thiết (timeout/cancellation). Không sửa Execution Context trực tiếp.
- Không cho workflow cung cấp handler, URL tải code tùy ý hoặc executable source. Adapter/DI/I/O/credential/cancellation thuộc SDD; đây là contract logic, không ép wire format.

**Trace:** FR-TOOL-01–06, FR-NODE-11, FR-EXEC-09, AC-TOOL-01–05, BR-06, DR-07, NFR-03/04; OI-12.

## 7. Execution Context, error & run semantics

### 7.1. Context logic

| Data | Identity / lifetime |
|---|---|
| Input | Object read-only sau preflight, riêng run. |
| Variables | Map tên → current value hoặc Missing, riêng run. |
| Node outputs | `(nodeId, occurrence)` → immutable value; chỉ sau success. |
| Node errors | `(nodeId, occurrence)` → ErrorRecord; lượt lỗi không có success output. |
| Loop frame | Loop ID, collection snapshot, index, completed count; chỉ mở khi Loop chạy. |
| Execution records | Run/version/node ID, sequence, occurrence, status, input/output/error, tool reference nếu có; optional timestamps. |

Root record dùng `root`; body record dùng `iteration` với index loop sở hữu. Reference đọc context nội bộ, không đọc log đã redact. Lưu vật lý/retention thuộc SDD/ERD.

### 7.2. Execution sequence

1. Preflight (§8.2). Lỗi → reject trước business action.
2. Pin version, tạo run Running và context mới; cấp một token tại Start.
3. Mỗi lượt: kiểm tra limit → tạo record → resolve/validate input → execute → validate result → commit output/assignment → chọn một port. Nếu lỗi, §7.4.
4. Loop chuyển `body/return/done` theo §5.4. Một token, một tác vụ nghiệp vụ tại một thời điểm.
5. Output hợp lệ → Completed. Lỗi chưa xử lý/fatal → Failed. Dừng token ở terminal state. Lưu history gắn version/records; không tái dùng context.

Không suy ra thứ tự từ nodes/edges array, layout hoặc data dependency. Cùng execution path cho manual và LLM workflow.

### 7.3. Status & monitoring

| Object | Status / meaning |
|---|---|
| Run | `Running`, `Completed` (Business Result hợp schema), `Failed` (không final Business Result hoàn chỉnh). |
| Node execution | `Running`, `Completed`, `Failed`; Loop thêm `EndedEarly` khi Output trong body kết thúc run hợp lệ trước Loop hoàn tất. |
| Node chưa chạy | Không tạo record giả. Editor suy ra Not executed từ definition/records theo iteration. |

- Loop hoàn tất tự nhiên → Completed + `iterationsCompleted`. Body lỗi fatal/chưa xử lý → Loop Failed. Output trong body kết thúc hợp lệ → Loop EndedEarly. Hai trường hợp sau không tạo Loop success output.
- Không record đang chạy nào được giữ Running sau khi run kết thúc; node chờ tool bị dừng → Failed. `sequence` là thứ tự bắt đầu lượt; Loop Running trong body không phải parallel execution.
- History phân biệt technical failure, routed/handled error và business rejection. Không lưu/hiển thị secrets/API keys trong history/log/error/catalog. Che dữ liệu nhạy cảm theo NFR-04; chi tiết OI-13.

### 7.4. Error handling

```json
{"code":"TOOL_TIMEOUT","message":"Tool did not complete within its allowed time","nodeId":"getInventory","occurrence":{"kind":"root"}}
```

- ErrorRecord gắn node bắt buộc `code`, `message`, `nodeId`, `occurrence`. Body record dùng `{"kind":"iteration","index":n}`; `current` chỉ là selector. Lỗi toàn run có thể không gắn node.
- Error ref chỉ đọc record đã sanitize và route. Không stack/secret. Code không phải HTTP status.

| Error | Behavior |
|---|---|
| Missing/path/type, expression/conversion, input/assignment sai schema | Node Failed trước tác vụ/ghi biến; route error nếu hợp lệ. |
| Tool unavailable, exception/error, sai output | Node Failed; route error nếu hợp lệ. Không giả output. |
| Tool timeout | Ngừng chờ, ghi lỗi, route error nếu hợp lệ. Bỏ late result; không giả rollback side effect. |
| Run timeout / loop limit | Fatal → Failed; không route error, không tác vụ tiếp. |
| Output error, context không an toàn, lỗi không có error edge hợp lệ | Run Failed; ghi nguyên nhân. |

Error code đề xuất: `BINDING_MISSING`, `BINDING_PATH_INVALID`, `TYPE_MISMATCH`, `EXPRESSION_INVALID`, `TOOL_UNAVAILABLE`, `TOOL_EXECUTION_FAILED`, `TOOL_OUTPUT_INVALID`, `TOOL_TIMEOUT`, `RUN_TIMEOUT`, `LOOP_LIMIT_EXCEEDED`, `INTERNAL_ERROR`. Giữ tool code trong metadata đã sanitize nếu được phép; engine phân loại theo nhóm ổn định. Đồng bộ code/messages với API khi mở rộng.

Khi route lỗi:

- Ghi node Failed + error record. Không commit biến/output thành công của lượt lỗi. Chỉ phát `error`, không success.
- Nhánh lỗi đọc `source: "error"`. Sau hội tụ chỉ khả dụng nếu lỗi thực sự đã route; nếu không là Missing. Không implicit assignment.
- Output hợp lệ → mọi lỗi đã route trên luồng đó được xem là handled, run Completed; giữ record Failed/error ban đầu. Lỗi mới áp dụng cùng quy tắc. Lỗi chưa xử lý hoặc fatal → Failed.
- Không tự bỏ qua, retry hoặc rollback. Business rejection đúng contract vẫn có thể Completed; không tự route error.

### 7.5. Limits (OI-09)

- SDD chốt giá trị hữu hạn và cancellation cho run/tool timeout, loop iteration limit.
- Run deadline từ lúc tiếp nhận, gồm tool/body; ưu tiên hơn tool deadline. Tool deadline không kéo dài run deadline. Tool timeout trước run deadline là lỗi có thể route.
- Đếm iteration đã bắt đầu trên mỗi Loop/run; kiểm tra trước lượt tiếp. Array rỗng không dùng lượt. Còn phần tử nhưng đạt limit → Failed trước lượt vượt giới hạn.
- Fatal: không token/tool mới, không commit late success. Không đảm bảo rollback side effect ngoài hệ thống.

**Trace:** BR-03/05/07/08/09, FR-EXEC-01–10, FR-MON-01–06, DR-06/08/09, NFR-02/04/05/08, AC-EXEC-01–10, AC-MON-01–06; OI-07/09/13.

## 8. Validation contract

Validator dùng cùng rule cho Editor, LLM, preflight. Không gọi tool hoặc tạo run. Draft/version lưu được dù fail; không đánh dấu executable khi chưa pass preflight.

### 8.1. Static rules

| ID | Check | SRS trace |
|---|---|---|
| V-01 | schemaVersion, JSON structure, required fields, discriminator, field types, IDs/keys; không duplicate key/field thực thi ngoài contract. | FR-VAL-02/03 |
| V-02 | Chỉ 6 node types; ID node/edge duy nhất; đúng một Start root, ≥1 Output. | FR-VAL-02 |
| V-03 | Source/target, port, cardinality, scope hợp lệ. | FR-EDGE-05/06, FR-VAL-02/04 |
| V-04 | Reachability, termination, DAG theo scope, back-edge chỉ vào return của Loop sở hữu; không nested/arbitrary cycle. | FR-VAL-04 |
| V-05 | Config, TypeSpec, variable/initialValue, expression grammar, operator arity/kiểu tĩnh. | FR-VAL-03/05 |
| V-06 | Tool registered/allowed/available; arguments đúng schema nếu xác định tĩnh được. | FR-VAL-05, FR-TOOL-04/06 |
| V-07 | Binding source, occurrence, path, loop refs, assign target, output type; reject reference không tồn tại/chắc chắn unavailable. | FR-VAL-03/05, FR-NODE-05 |
| V-08 | Condition boolean, collection array, Output/assignment phù hợp schema nếu xác định tĩnh được. | FR-VAL-03/05 |
| V-09 | Error edge đúng port/target/scope; error ref không trỏ lỗi chắc chắn chưa route trước điểm đọc. | FR-VAL-04/05, FR-EXEC-07 |

- Phân biệt schema invalid, graph invalid và runtime-dependent. TypeSpec mở/unknown không mặc định tương thích; kiểm tra runtime.
- Phân tích reachability/order. Reference chắc chắn không có → fail. Có thể có trên một số đường → có thể warning; đường thực tế thiếu vẫn runtime error. Tôn trọng short-circuit khi suy luận; không side effect khi validate.
- Ví dụ `Start → A → B → C`: C đọc A hợp lệ; A đọc C chắc chắn fail. Sau hội tụ, output chỉ có ở nhánh true có thể Missing. Không cần Merge Node.

### 8.2. Validation phases

| Phase | Check / on failure |
|---|---|
| Validate Draft/version | V-01–09; không cần run input; trả diagnostics, không chạy. |
| Preflight | V-01–09 lại trên selected version, ownership, soft delete, inputSchema; reject trước business action. |
| Runtime trước tác vụ | Ref/path/occurrence, Missing, expression/arguments type, tool availability, limits; node error/fatal theo §7.4. |
| Runtime trước commit | Handler outcome, output/assignment schema, deadline; lỗi không ghi success. |

Pass validation không chứng minh đúng SOP/tool sẽ thành công. Evaluation thuộc OI-11.

### 8.3. Diagnostics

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

- `valid`: true nếu không có diagnostic severity `error`. `diagnostics`: array.
- Diagnostic: `severity` (`error`/`warning`), `code`, `message`; `nodeId`, `edgeId`, `path` optional. Path trỏ definition/input đang validate.
- ID/version sai, khác workflow hoặc soft delete → lỗi quản lý tương ứng. HTTP status thuộc API.
- Editor highlight theo ID/path. LLM báo generation invalid; không executable, không yêu cầu auto-repair.

**Trace:** FR-VAL-01–08, AC-VAL-01–08, AC-EDGE-02/03/06, FR-AI-04, DR-10, NFR-03/06.

## 9. Shared Editor & LLM contract

- Editor: giữ đầy đủ definition/layout; 6 loại node; form config, port, binding theo catalog; lưu Draft chưa hợp lệ; hiển thị diagnostics theo ID.
- LLM: nhận SOP/text, schemaVersion, contract, node/tool catalogs được phép. Sinh reusable definition có input schema/bindings; không hard-code một test case hoặc tạo tool implementation.
- LLM response không đáng tin mặc định. Parse, validate cùng rule; lỗi cấu trúc/unsupported tool/node → báo lỗi. Người dùng review/sửa/lưu version trước manual run. Generation không gọi business tool hoặc tự run; thất bại không chặn editor thủ công.
- Engine: cùng preflight/execution cho hai nguồn workflow. Một version chạy nhiều input hợp lệ, không sinh lại. Không yêu cầu runtime LLM. Provider, prompt/transport/persistence thuộc SDD/API.

**Trace:** BR-01/09, FR-WM-07, FR-UI-01–07, FR-AI-01–08, FR-TOOL-05/06, AC-AI-01–07.

## 10. Reference workflow definitions

Hai ví dụ minh họa contract, không phải SOP-Bench đã kiểm chứng. Lưu thành version trước chạy. Expected results không phải kết quả test thực tế.

### 10.1. A — Tool, Conditional, Error branch

Tool `checkInventory` đăng ký theo §6.

```json
{
  "schemaVersion": "1.0",
  "name": "Inventory decision",
  "inputSchema": {
    "type": "object",
    "properties": { "productId": { "type": "string" } },
    "required": ["productId"], "additionalProperties": false
  },
  "outputSchema": {
    "type": "object",
    "properties": { "decision": { "type": "string" } },
    "required": ["decision"], "additionalProperties": false
  },
  "variables": {},
  "nodes": [
    { "id": "start", "type": "start", "config": {} },
    { "id": "inventory", "type": "tool", "config": {
      "toolId": "checkInventory",
      "arguments": { "kind": "object", "fields": {
        "productId": { "kind": "ref", "source": "input", "path": ["productId"] }
      } }
    } },
    { "id": "check", "type": "conditional", "config": {
      "condition": { "kind": "ref", "source": "nodeOutput", "nodeId": "inventory", "occurrence": { "kind": "root" }, "path": ["available"] }
    } },
    { "id": "approved", "type": "output", "config": {
      "value": { "kind": "literal", "value": { "decision": "APPROVED" } }
    } },
    { "id": "rejected", "type": "output", "config": {
      "value": { "kind": "literal", "value": { "decision": "REJECTED" } }
    } },
    { "id": "unavailable", "type": "output", "config": {
      "value": { "kind": "literal", "value": { "decision": "UNAVAILABLE" } }
    } }
  ],
  "edges": [
    { "id": "e1", "source": "start", "sourcePort": "next", "target": "inventory", "targetPort": "in" },
    { "id": "e2", "source": "inventory", "sourcePort": "next", "target": "check", "targetPort": "in" },
    { "id": "e3", "source": "check", "sourcePort": "true", "target": "approved", "targetPort": "in" },
    { "id": "e4", "source": "check", "sourcePort": "false", "target": "rejected", "targetPort": "in" },
    { "id": "e5", "source": "inventory", "sourcePort": "error", "target": "unavailable", "targetPort": "in" }
  ]
}
```

| Input / mock behavior | Expected result |
|---|---|
| `{"productId":"A"}`, available=true | start → inventory → check → approved; Completed + `{"decision":"APPROVED"}`. |
| `{"productId":"B"}`, available=false | start → inventory → check → rejected; Completed + `{"decision":"REJECTED"}`; không technical error. |
| `{"productId":"C"}`, tool error | start → inventory(Failed) → unavailable; Completed + `{"decision":"UNAVAILABLE"}`; giữ lỗi inventory. |
| C, bỏ e5 và node unavailable khỏi definition | start → inventory(Failed); run Failed, không final Business Result. |
| `{"productId":42}` | Preflight reject; không gọi tool. |

### 10.2. B — For Each, accumulator

```json
{
  "schemaVersion": "1.0",
  "name": "Sum prices",
  "inputSchema": {
    "type": "object",
    "properties": { "prices": { "type": "array", "items": { "type": "number" } } },
    "required": ["prices"], "additionalProperties": false
  },
  "outputSchema": {
    "type": "object",
    "properties": {
      "total": { "type": "number" },
      "count": { "type": "number" }
    },
    "required": ["total", "count"], "additionalProperties": false
  },
  "variables": {
    "total": { "schema": { "type": "number" }, "initialValue": 0 }
  },
  "nodes": [
    { "id": "start", "type": "start", "config": {} },
    { "id": "eachPrice", "type": "loop", "config": {
      "collection": { "kind": "ref", "source": "input", "path": ["prices"] }
    } },
    { "id": "sum", "type": "transformation", "scope": "eachPrice", "config": {
      "value": { "kind": "op", "op": "add", "args": [
        { "kind": "ref", "source": "variable", "name": "total", "path": [] },
        { "kind": "ref", "source": "loopItem", "loopId": "eachPrice", "path": [] }
      ] },
      "assignTo": "total"
    } },
    { "id": "output", "type": "output", "config": {
      "value": { "kind": "object", "fields": {
        "total": { "kind": "ref", "source": "variable", "name": "total", "path": [] },
        "count": { "kind": "ref", "source": "nodeOutput", "nodeId": "eachPrice", "occurrence": { "kind": "root" }, "path": ["iterationsCompleted"] }
      } }
    } }
  ],
  "edges": [
    { "id": "e1", "source": "start", "sourcePort": "next", "target": "eachPrice", "targetPort": "in" },
    { "id": "e2", "source": "eachPrice", "sourcePort": "body", "target": "sum", "targetPort": "in" },
    { "id": "e3", "source": "sum", "sourcePort": "next", "target": "eachPrice", "targetPort": "return" },
    { "id": "e4", "source": "eachPrice", "sourcePort": "done", "target": "output", "targetPort": "in" }
  ]
}
```

- `{"prices":[1,2,3]}` với limit đủ lớn: total lần lượt 1, 3, 6. Loop output `{"iterationsCompleted":3}`. Run Completed + `{"total":6,"count":3}`. Output của sum ở index 0/1/2 vẫn là 1/3/6.
- Đọc lại output sum của iteration 0:

```json
{"kind":"ref","source":"nodeOutput","nodeId":"sum","occurrence":{"kind":"iteration","index":0},"path":[]}
```

- Run mới `{"prices":[]}` → Completed + `{"total":0,"count":0}`, không body record. Input sai kiểu → preflight reject.
- Giả sử limit 2, input [1,2,3] → Failed trước lượt 3, không chạy Output. Không coi total=3 là final Business Result. Limit 2 chỉ minh họa.

### 10.3. Contract checks

| Situation | Expected / trace |
|---|---|
| Transformation không assignTo | Chỉ output; biến không đổi (AC-NODE-14). |
| Gán sai kiểu/biến chưa khai báo | Static fail nếu xác định được; nếu không, runtime error, không ghi biến (AC-NODE-14, AC-VAL-06). |
| isNull với null thật / Missing | true / error (DR-06, FR-EXEC-04). |
| C đọc input và A/B đã chạy | Đúng giá trị; không chạy lại A/B (AC-EDGE-05). |
| Nhánh false đọc output chỉ có ở true sau hội tụ | Nếu resolve, Missing → route error hoặc Failed (AC-EDGE-06). |
| Error → Transformation → Output hợp lệ | Completed; giữ lỗi gốc, không chạy success branch (AC-EXEC-10). |
| LLM sinh extractValue/errorHandling/tool chưa đăng ký | Validation/preflight fail; không chạy (AC-NODE-01, AC-AI-02). |

## 11. Design decisions & handoff

Các WNS ID giữ nguyên từ v0.1. Đề xuất cần review; không tự đổi OI trong SRS. Sau duyệt, cập nhật Decision Log hoặc link quyết định.

| ID | Proposal | OI / owner |
|---|---|---|
| WNS-01 | JSON schemaVersion; snapshot tách metadata. | OI-02 |
| WNS-02 | TypeSpec, nullable/Missing, finite binary64, explicit conversions. | OI-08 |
| WNS-03 | Expression AST allowlist; binding read-only; Transformation ghi một biến/lượt; run scope. | OI-08 |
| WNS-04 | Immutable output theo occurrence root/current/iteration; không implicit previous. | OI-08 |
| WNS-05 | Control edges riêng; data connection dẫn xuất từ binding; hội tụ không barrier. | OI-14 |
| WNS-06 | Loop scope/body/return/done; không nested; Output trong body kết thúc run; EndedEarly. | OI-06/14 |
| WNS-07 | Error port ở Conditional/Loop/Tool/Transformation; body không nhảy ra root; sanitized ErrorRecord. | OI-07/14 |
| WNS-08 | Tool contract độc lập, ID không đổi contract không tương thích; không tool version management. | OI-12 |
| WNS-09 | Preflight reject không tạo business run; diagnostics ID/path/code; record theo occurrence. | FR-VAL/EXEC/MON |
| WNS-10 | Limit semantics; giá trị và cancellation chưa chốt. | OI-09 / SDD |
| WNS-11 | Context logic/redaction boundary; retention/quota/policy chưa chốt. | OI-13 / SDD, ERD |

Handoff:

- **SDD:** architecture/module, shared contract, engine/validation algorithms, tool/LLM adapters, atomicity/persistence, concurrent Draft/soft delete, finite limits/cancellation, privacy/retention. Bảo đảm một token, không late success, immutable snapshot.
- **ERD:** Workflow/Draft/Version/Run/Node Execution, tool metadata nếu cần; definition/history storage, keys/relations/retention. Không mặc định mỗi JSON object là bảng.
- **API:** CRUD, draft/version/restore, validate, run/history, catalog/generation; request/response/error dùng contract này, không tạo definition thứ hai.
- **SOP Analysis/Test/Evaluation:** chọn SOP theo khả năng/Scope (OI-01). OI-11 tự quyết phương pháp/metric/threshold. Ví dụ §10 không phải benchmark requirement.

## 12. Traceability

Dùng các Trace ID ở cuối §2–9 và các AC tại §10.3. FR-NODE-09/13 và EV-01–07 đã Retired; không triển khai lại dưới tên khác. SRS AC/NFR vẫn có hiệu lực dù không lặp lại. NFR-01/02/07 và chi tiết NFR-04/08 thiết kế tiếp trong SDD.

## 13. Revision history

| Version | Change | Status |
|---|---|---|
| 0.1 | Initial shared contract (Scope v1.1 / SRS v0.4). | Draft |
| 0.2 | Rút gọn diễn giải, giữ contract, decisions và hai JSON workflow examples. | Draft — Pending Team Review |
