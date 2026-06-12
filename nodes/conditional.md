# Node: Conditional

> Loại node trên LangGraph Studio: `conditional`  
> Vai trò: Phân nhánh workflow — đánh giá điều kiện IF/ELIF/ELSE và route tới node tiếp theo tương ứng.

---

## Tổng quan

Node **Conditional** kiểm tra điều kiện dựa trên output từ node trước, rồi chọn nhánh thực thi. Hỗ trợ nhiều case IF / ELIF / ELSE và có thể override bằng Python.

**Khi nào dùng:**
- Cần rẽ nhánh workflow theo nội dung output (vd: chứa từ khóa, bằng giá trị)
- Cần logic IF / ELIF / ELSE với nhiều nhánh
- Cần điều kiện phức tạp hơn UI — dùng **Condition Code (Python)**

**Kết nối:**
- **Upstream:** nhận output từ bất kỳ node nào (tham chiếu qua Variable)
- **Downstream:** mỗi nhánh (IF True / ELSE) trỏ tới một node khác nhau trên canvas

> Dùng `/` trong trường Variable để chèn output node trước.  
> Cú pháp tham chiếu: `{{#node.content#}}`

---

## Cấu hình cơ bản

| Trường | Kiểu | Mặc định | Mô tả |
|--------|------|----------|-------|
| `label` | text | `Conditional` | Tên hiển thị trên canvas |
| `type` | text | `conditional` | Loại node, cố định |

---

## Điều kiện (IF / ELIF)

> *"Use / in Variable field to insert node outputs. All conditions in a case must match (AND)."*  
> Tất cả điều kiện trong một case phải **cùng đúng** (logic AND).

Mỗi case gồm một hoặc nhiều **condition**. Nhấn **+ Add Condition (AND)** để thêm điều kiện trong cùng case. Nhấn **+ Add ELIF Case** để thêm nhánh ELIF.

### Cấu hình một điều kiện

| Trường | Kiểu | Mặc định | Mô tả |
|--------|------|----------|-------|
| `variable` | textarea | — | Biến cần kiểm tra (vd: `{{#node.content#}}`). Dùng `/` để chèn output |
| `operator` | select | `chứa` | Toán tử so sánh |
| `value` | text | *(trống)* | Giá trị so sánh |

### Giá trị `operator` (tham khảo)

- `chứa` — contains
- *(các toán tử khác tùy server: bằng, khác, bắt đầu bằng, kết thúc bằng, v.v.)*

### Cấu trúc case

| Case | Mô tả |
|------|-------|
| `IF` | Case đầu tiên — đánh giá trước |
| `ELIF` | Case thay thế — thêm bằng **+ Add ELIF Case** |
| `ELSE` | Mặc định khi không case nào khớp |

---

## Routing

Chọn node tiếp theo cho từng kết quả đánh giá.

| Trường | Kiểu | Mặc định | Mô tả |
|--------|------|----------|-------|
| `if_true` | select | *(chưa chọn)* | Node chạy khi điều kiện IF/ELIF **đúng** |
| `else` | select | *(chưa chọn)* | Node chạy khi **không** case nào khớp (ELSE) |

> Placeholder trên UI: `-- Chọn Node tiếp theo --`

---

## Custom Override

Ghi đè logic điều kiện bằng Python khi UI không đủ.

| Trường | Kiểu | Mặc định | Mô tả |
|--------|------|----------|-------|
| `condition_code` | textarea | *(trống)* | Code Python trả về `True`/`False`. Biến `state` có sẵn |

> Placeholder: *"Viết code Python trả về True/False (biến 'state' có sẵn)"*

Khi có `condition_code`, code Python có thể **ghi đè** logic IF/ELIF trên UI (tùy server).

---

## Ví dụ cấu hình

### Ví dụ 1 — Conditional cơ bản (khớp UI mặc định)

```yaml
label: Conditional
type: conditional

cases:
  - type: IF
    conditions:
      - variable: "{{#node.content#}}"
        operator: chứa
        value: ""
    if_true: null          # -- Chọn Node tiếp theo --

else: null                 # -- Chọn Node tiếp theo --

condition_code: ""
```

### Ví dụ 2 — IF chứa từ khóa, route 2 nhánh

```yaml
label: Conditional
type: conditional

cases:
  - type: IF
    conditions:
      - variable: "{{#Agent 2/output#}}"
        operator: chứa
        value: "lỗi"
    if_true: Error Handler

else: Success Answer

condition_code: ""
```

### Ví dụ 3 — IF + ELIF + ELSE

```yaml
label: Route by intent
type: conditional

cases:
  - type: IF
    conditions:
      - variable: "{{#Start/user_query#}}"
        operator: chứa
        value: "kỹ thuật"
    if_true: Tech Agent

  - type: ELIF
    conditions:
      - variable: "{{#Start/user_query#}}"
        operator: chứa
        value: "bán hàng"
    if_true: Sales Agent

else: General LLM

condition_code: ""
```

### Ví dụ 4 — Nhiều điều kiện AND trong một IF

```yaml
label: Conditional
type: conditional

cases:
  - type: IF
    conditions:
      - variable: "{{#node.content#}}"
        operator: chứa
        value: "urgent"
      - variable: "{{#node.content#}}"
        operator: chứa
        value: "vip"
    if_true: Priority Handler

else: Normal Handler

condition_code: ""
```

### Ví dụ 5 — Custom Override bằng Python

```yaml
label: Conditional
type: conditional

cases: []

else: Default Node

condition_code: |
  return len(state.get("messages", [])) > 5
```

---

## Ghi chú cho agent đọc file này

1. Mỗi case IF/ELIF có thể có **nhiều condition** — tất cả phải đúng (AND).
2. `variable` dùng cú pháp `{{#node.field#}}` hoặc `/` trên UI để tham chiếu output node trước.
3. `if_true` và `else` là **tên/ID node** trên canvas, không phải loại node.
4. Thứ tự đánh giá: IF → ELIF (theo thứ tự) → ELSE.
5. Chỉ dùng `condition_code` khi logic UI không đủ; biến `state` chứa state workflow hiện tại.
6. Node Conditional **không tạo output nội dung** — chỉ quyết định nhánh chạy tiếp.
