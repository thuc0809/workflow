# Node: Answer

> Loại node trên LangGraph Studio: `answer`  
> Vai trò: Điểm kết thúc workflow — định dạng và trả về response cuối cùng cho người dùng.

---

## Tổng quan

Node **Answer** là node cuối trong workflow. Nó nhận output từ các node trước, định dạng theo template tùy chỉnh, rồi trả về kết quả cuối cùng.

**Khi nào dùng:**
- Cần trả kết quả cuối cùng cho người dùng sau khi workflow chạy xong
- Cần format lại output từ Agent hoặc node xử lý trước đó
- Làm exit point cho mọi workflow

**Kết nối:**
- **Upstream:** nhận output từ bất kỳ node nào (Agent, Start, v.v.)
- **Downstream:** không có (luôn là node cuối)

> Dùng `/` trong textarea để chèn output từ node trước.

---

## Cấu hình cơ bản

| Trường | Kiểu | Mặc định | Mô tả |
|--------|------|----------|-------|
| `label` | text | `Answer` | Tên hiển thị trên canvas |
| `type` | text | `answer` | Loại node, cố định |

---

## Cấu hình output

| Trường | Kiểu | Mặc định | Mô tả |
|--------|------|----------|-------|
| `output_key` | text | `answer` | Tên biến lưu output của node này |
| `response` | textarea | *(trống)* | Template response tùy chỉnh. Dùng `/` để chèn output node trước |
| `return_messages_history` | select | `False` | Có trả về toàn bộ lịch sử messages hay không |

### Giá trị `return_messages_history`

- `False` — chỉ trả response đã định dạng
- `True` — trả kèm lịch sử messages

---

## Ví dụ cấu hình

### Ví dụ 1 — Answer cơ bản (khớp UI mặc định)

```yaml
label: Answer
type: answer

output_key: answer
response: ""
return_messages_history: False
```

### Ví dụ 2 — Answer trả thẳng output từ Agent

```yaml
label: Answer
type: answer

output_key: answer
response: /Agent 2/output
return_messages_history: False
```

### Ví dụ 3 — Answer với template tùy chỉnh

```yaml
label: Answer
type: answer

output_key: answer
response: |
  ## Kết quả

  /Agent 2/output

  ---
  *Workflow hoàn tất.*
return_messages_history: False
```

### Ví dụ 4 — Answer trả kèm lịch sử messages

```yaml
label: Answer
type: answer

output_key: answer
response: /Agent 2/output
return_messages_history: True
```

---

## Ghi chú cho agent đọc file này

1. Node **Answer** luôn là **exit point** — mọi workflow nên kết thúc bằng node này.
2. `response` là template — dùng `/` để chèn output từ node upstream (vd: `/Agent 2/output`, `/Start/user_query`).
3. Nếu `response` để trống, hệ thống có thể dùng output mặc định từ node trước (tùy server).
4. `output_key` là tên biến lưu kết quả cuối; mặc định là `answer`.
5. Chỉ bật `return_messages_history: True` khi client cần toàn bộ lịch sử hội thoại, không chỉ câu trả lời cuối.
