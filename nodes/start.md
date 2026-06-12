# Node: Start

> Loại node trên LangGraph Studio: `input`  
> Vai trò: Điểm bắt đầu workflow — định nghĩa các biến đầu vào mà người dùng cần nhập trước khi chạy.

---

## Tổng quan

Node **Start** là node đầu tiên trong workflow. Nó không xử lý logic mà chỉ khai báo **các trường nhập** (input fields) để thu thập dữ liệu từ người dùng trước khi workflow chạy.

**Khi nào dùng:**
- Workflow cần người dùng cung cấp thông tin trước khi chạy (tên, câu hỏi, file, v.v.)
- Làm entry point cho mọi workflow

**Kết nối:**
- **Upstream:** không có (luôn là node đầu tiên)
- **Downstream:** output của Start (các biến đã nhập) có thể được node sau tham chiếu bằng `/` (insert prior node outputs)

---

## Cấu hình cơ bản

| Trường | Kiểu | Mặc định | Mô tả |
|--------|------|----------|-------|
| `label` | text | `Start` | Tên hiển thị trên canvas |
| `type` | text | `input` | Loại node, cố định |

---

## Trường đầu vào (Input fields)

Mỗi workflow có thể khai báo **nhiều trường nhập**. Nhấn nút **+** trên UI để thêm từng trường.

> *"Định nghĩa các biến mà người dùng cần nhập trước khi chạy Workflow."*

### Cấu hình một trường nhập

| Trường | Kiểu | Mặc định | Mô tả |
|--------|------|----------|-------|
| `type` | select | `Văn bản ngắn (string)` | Kiểu dữ liệu của biến |
| `variable_name` | text | — | Tên biến nội bộ (vd: `brand_name`) |
| `display_name` | text | — | Tên hiển thị cho người dùng (vd: `Tên thương hiệu`) |
| `max_length` | number | *(trống)* | Độ dài tối đa (vd: `256`) |
| `default_value` | text | *(trống)* | Giá trị mặc định |
| `required` | checkbox | `true` | Bắt buộc nhập hay không |

### Giá trị `type` (tham khảo)

- `Văn bản ngắn (string)` — chuỗi ngắn
- *(các kiểu khác tùy server: số, file, textarea, v.v.)*

---

## Ví dụ cấu hình

### Ví dụ 1 — Start cơ bản (không có trường nhập)

```yaml
label: Start
type: input

input_fields: []
```

### Ví dụ 2 — Start với một trường nhập

```yaml
label: Start
type: input

input_fields:
  - type: Văn bản ngắn (string)
    variable_name: brand_name
    display_name: Tên thương hiệu
    max_length: 256
    default_value: ""
    required: true
```

### Ví dụ 3 — Start với nhiều trường nhập

```yaml
label: Start
type: input

input_fields:
  - type: Văn bản ngắn (string)
    variable_name: brand_name
    display_name: Tên thương hiệu
    max_length: 256
    default_value: ""
    required: true

  - type: Văn bản ngắn (string)
    variable_name: user_query
    display_name: Câu hỏi của bạn
    max_length: 1000
    default_value: ""
    required: true
```

---

## Ghi chú cho agent đọc file này

1. Node **Start** luôn là **entry point** — mọi workflow nên bắt đầu bằng node này.
2. `variable_name` là key dùng để tham chiếu output ở node sau (vd: `/Start/brand_name`).
3. `display_name` chỉ là nhãn hiển thị trên UI cho người dùng.
4. Đặt `required: true` cho các trường bắt buộc; workflow không chạy nếu thiếu.
5. `max_length` chỉ áp dụng cho kiểu văn bản (string).
6. Dùng `/` trong textarea của node sau để chèn output từ Start.
