# Node: LLM

> Loại node trên LangGraph Studio: `llm`  
> Vai trò: Gọi LLM một lần (single-shot) — định nghĩa persona qua system prompt và nhiệm vụ qua instruction prompt.

---

## Tổng quan

Node **LLM** gọi model trực tiếp, không có vòng lặp ReAct hay tool như **Agent**. Phù hợp khi chỉ cần LLM xử lý prompt và trả kết quả trong một lần gọi.

**Khi nào dùng:**
- Cần LLM tạo/sửa/tóm tắt văn bản trong một bước
- Không cần gọi tool hay suy luận nhiều vòng
- Cần tách system prompt (persona) và instruction prompt (nhiệm vụ cụ thể)

**So với Agent:**

| | LLM | Agent |
|---|-----|-------|
| Gọi model | Một lần | Nhiều vòng (ReAct) |
| Tool | Không | Có |
| System prompt | Có | Không (dùng instruction_prompt) |
| Strategy | Không | ReAct, v.v. |

**Kết nối:**
- **Upstream:** có thể nhận context từ node **Knowledge Retrieval**
- **Downstream:** output của LLM có thể được node sau tham chiếu bằng `/` (insert prior node outputs)

---

## Cấu hình cơ bản

| Trường | Kiểu | Mặc định | Mô tả |
|--------|------|----------|-------|
| `label` | text | `LLM` | Tên hiển thị trên canvas |
| `type` | text | `llm` | Loại node, cố định |
| `model` | select | `GPT-4.1 Mini (default)` | Model LLM chính |
| `transcription_model` | select | `GPT-4o Mini (Fast/Cheap)` | Chỉ dùng khi xử lý **audio** |
| `enable_ltm` | checkbox | `false` | Bật bộ nhớ dài hạn (Long-Term Memory) |
| `system_prompt` | textarea | *(trống)* | Quy tắc cốt lõi và persona (vd: *"Define core rules and persona here..."*) |
| `instruction_prompt` | textarea | *(trống)* | Hướng dẫn cụ thể cho nhiệm vụ node này (vd: *"Specific instructions for this node's task..."*) |

### Giá trị `model` và `transcription_model`

Xem đầy đủ tại [models.md](../references/models.md).

---

## Input & runtime

> Phần này tương tự [agent.md](agent.md).

| Trường | Kiểu | Mặc định | Mô tả |
|--------|------|----------|-------|
| `context` | auto | — | Context từ **Knowledge Retrieval** node upstream. Nếu chưa kết nối: *"No Knowledge Retrieval nodes connected"* |
| `input_query` | textarea | *(trống)* | Query đầu vào. Dùng `/` để chèn output node trước |
| `temperature` | number | *(trống)* | Độ ngẫu nhiên của output (0–2) |
| `top_p` | number | *(trống)* | Nucleus sampling |

---

## Advanced Options

> Phần này tương tự [agent.md](agent.md) (không có các trường dành riêng cho Agent như `sub_agent_id`, `use_shared_thread`).

| Trường | Kiểu | Mặc định | Mô tả |
|--------|------|----------|-------|
| `inherit_messages` | checkbox | `false` | Kế thừa toàn bộ messages từ node trước. Tắt = **stateless** |
| `presence_penalty` | number | *(trống)* | Phạt token đã xuất hiện |
| `frequency_penalty` | number | *(trống)* | Phạt token lặp lại |
| `max_tokens` | number | *(trống)* | Giới hạn token output |
| `stop_tokens` | text | *(trống)* | Token dừng, phân cách bằng dấu phẩy (vd: `END,STOP`) |
| `response_format` | select | `text (default)` | Định dạng response |
| `timeout_seconds` | number | `300` | Timeout thực thi (giây) |

### Giá trị `response_format`

- `text (default)`
- `json`
- `json_schema` *(nếu server hỗ trợ)*

---

## Ví dụ cấu hình

### Ví dụ 1 — LLM cơ bản (khớp UI mặc định)

```yaml
label: LLM
type: llm

model: GPT-4.1 Mini (default)
transcription_model: GPT-4o Mini (Fast/Cheap)
enable_ltm: false
system_prompt: ""
instruction_prompt: ""

input_query: ""
temperature: null
top_p: null

advanced:
  inherit_messages: false
  presence_penalty: null
  frequency_penalty: null
  max_tokens: null
  stop_tokens: ""
  response_format: text (default)
  timeout_seconds: 300
```

### Ví dụ 2 — LLM tóm tắt văn bản

```yaml
label: Summarizer
type: llm

model: GPT-4.1 Mini (default)
enable_ltm: false
system_prompt: |
  Bạn là trợ lý tóm tắt văn bản chuyên nghiệp.
  Luôn trả lời ngắn gọn, rõ ràng bằng tiếng Việt.
instruction_prompt: |
  Tóm tắt nội dung sau trong tối đa 3 câu.

input_query: /Start/user_query
temperature: 0.3
top_p: 0.9

advanced:
  inherit_messages: false
  max_tokens: 500
  response_format: text (default)
  timeout_seconds: 300
```

### Ví dụ 3 — LLM có context từ Knowledge Retrieval

```yaml
label: QA LLM
type: llm

model: GPT-4.1 Mini (default)
enable_ltm: false
system_prompt: |
  Bạn trả lời câu hỏi dựa trên context được cung cấp.
  Nếu không đủ thông tin, hãy nói rõ.
instruction_prompt: |
  Trả lời câu hỏi người dùng dựa trên context.

input_query: /Start/user_query
context: knowledge-retrieval-1
temperature: 0.5

advanced:
  inherit_messages: false
  response_format: text (default)
  timeout_seconds: 300
```

---

## Ghi chú cho agent đọc file này

1. **Ưu tiên giá trị mặc định** nếu user không chỉ định rõ.
2. `system_prompt` định nghĩa **persona và quy tắc chung**; `instruction_prompt` mô tả **nhiệm vụ cụ thể** của node.
3. Dùng **LLM** thay vì **Agent** khi không cần tool hay vòng lặp suy luận.
4. `input_query` có thể tham chiếu output node trước bằng cú pháp `/` trên Studio UI.
5. Bật `inherit_messages` khi cần LLM nhớ hội thoại từ node trước; tắt khi muốn chạy **stateless**.
6. `context` chỉ có hiệu lực khi đã kết nối node **Knowledge Retrieval** upstream.
7. `transcription_model` chỉ cần quan tâm khi workflow xử lý **audio**.
8. Phần **Input & runtime** và **Advanced Options** tham chiếu thêm tại [agent.md](agent.md) nếu cần chi tiết hơn.
