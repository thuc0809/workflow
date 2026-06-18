# Node: Function

> Loại node trên LangGraph Studio: `function`  
> Vai trò: Chạy code Python tùy chỉnh — nhận biến đầu vào, xử lý logic xác định, trả biến đầu ra.

---

## Tổng quan

Node **Function** thực thi hàm Python `main(...)` do bạn viết. Không gọi LLM — phù hợp cho transform dữ liệu, parse/format, merge output node trước, hoặc logic nghiệp vụ cố định.

**Khi nào dùng:**
- Cần xử lý dữ liệu **xác định** (không cần suy luận LLM)
- Cần transform output node trước thành format node sau cần
- Cần parse JSON, lọc danh sách, tính toán, ghép chuỗi
- Logic phức tạp hơn UI **Conditional** nhưng vẫn là code thuần

**So với node khác:**

| | Function | Conditional | LLM/Agent |
|---|----------|-------------|-----------|
| Gọi LLM | Không | Không | Có |
| Mục đích | Xử lý + tạo output | Chỉ route nhánh | Sinh/xử lý ngôn ngữ |
| Output | Dict biến đầu ra | Không có nội dung | Text / structured |

**Kết nối:**
- **Upstream:** map **biến đầu vào** từ output node trước (dùng `/` hoặc `{{#node.field#}}`)
- **Downstream:** node sau tham chiếu **biến đầu ra** qua `/` hoặc `{{#Function/result#}}`

> Dùng `/` trong textarea để chèn output node trước.  
> Cú pháp tham chiếu: `{{#node.field#}}`

---

## Cấu hình cơ bản

| Trường | Kiểu | Mặc định | Mô tả |
|--------|------|----------|-------|
| `label` | text | `Function` | Tên hiển thị trên canvas |
| `type` | text | `function` | Loại node, cố định |

---

## Biến đầu vào (Input Variables)

Nhấn **+ Thêm biến** để khai báo từng tham số truyền vào `main(...)`.

| Trường | Kiểu | Mặc định | Mô tả |
|--------|------|----------|-------|
| `name` | text | — | Tên tham số trong hàm `main` (vd: `arg`, `user_query`) |
| `value` | textarea | *(trống)* | Giá trị — dùng `/` để chèn output node trước (vd: `{{#Start/user_query#}}`) |

Mỗi biến đầu vào tương ứng **một tham số** của `main`. Thứ tự tham số theo thứ tự khai báo trên UI (hoặc theo tên — tùy server; ưu tiên đặt tên rõ ràng).

---

## Code (Python)

| Trường | Kiểu | Mặc định | Mô tả |
|--------|------|----------|-------|
| `code` | textarea | *(mẫu mặc định)* | Hàm `main(...)` — **bắt buộc** `return` dict |

### Mẫu mặc định trên UI

```python
def main(arg):
    result = 'hello ' + arg
    return {'result': result}
```

### Quy ước

- Entry point: hàm **`main`**
- Tham số: khớp với **biến đầu vào** đã khai báo
- Return: **dict** — key là tên **biến đầu ra**
- Không gọi LLM trong node này; giữ code ngắn, deterministic

---

## Biến đầu ra (Output Variables)

Nhấn **+ Thêm biến đầu ra** để khai báo output mà node sau có thể tham chiếu.

| Trường | Kiểu | Mặc định | Mô tả |
|--------|------|----------|-------|
| `name` | text | — | Tên biến output (vd: `result`) — phải khớp key trong `return` |

Khai báo biến đầu ra giúp Studio biết schema output; key trong `return {'result': ...}` phải trùng tên đã khai báo.

---

## Ví dụ cấu hình

### Ví dụ 1 — Function cơ bản (khớp UI mặc định)

```yaml
label: Function
type: function

input_variables:
  - name: arg
    value: "{{#Start/user_query#}}"

code: |
  def main(arg):
      result = 'hello ' + arg
      return {'result': result}

output_variables:
  - name: result
```

### Ví dụ 2 — Chuẩn hóa user query

```yaml
label: Normalize Query
type: function

input_variables:
  - name: user_query
    value: "{{#Start/user_query#}}"

code: |
  def main(user_query):
      normalized = user_query.strip().lower()
      return {'normalized_query': normalized}

output_variables:
  - name: normalized_query
```

### Ví dụ 3 — Parse JSON từ output Agent

```yaml
label: Parse Agent JSON
type: function

input_variables:
  - name: raw_output
    value: "{{#Agent/output#}}"

code: |
  import json

  def main(raw_output):
      data = json.loads(raw_output)
      items = data.get('items', [])
      return {
          'item_count': len(items),
          'first_item': items[0] if items else None,
      }

output_variables:
  - name: item_count
  - name: first_item
```

### Ví dụ 4 — Ghép context trước khi đưa vào LLM

```yaml
label: Build Prompt Context
type: function

input_variables:
  - name: user_query
    value: "{{#Start/user_query#}}"
  - name: kb_context
    value: "{{#Knowledge Retrieval/context#}}"

code: |
  def main(user_query, kb_context):
      combined = f"Câu hỏi: {user_query}\n\nContext:\n{kb_context}"
      return {'prompt_context': combined}

output_variables:
  - name: prompt_context
```

Luồng gợi ý:

```
Start → Knowledge Retrieval → Function (ghép context) → LLM → Answer
```

---

## Ghi chú cho agent đọc file này

1. **Ưu tiên Function** khi logic có thể viết bằng Python thuần — rẻ hơn và ổn định hơn LLM.
2. `return` **luôn là dict**; key phải khớp **biến đầu ra** đã khai báo.
3. Tham số `main` khớp **biến đầu vào** — map giá trị bằng `/` hoặc `{{#node.field#}}`.
4. Khác **Conditional**: Function **tạo output** để node sau dùng; Conditional chỉ **route nhánh**.
5. Khác **condition_code** trong Conditional: Function là bước xử lý độc lập với input/output rõ ràng, không chỉ trả `True`/`False`.
6. Giữ code ngắn; logic dài hoặc phụ thuộc thư viện ngoài cần xác nhận server Studio hỗ trợ.
