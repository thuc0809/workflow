# Node: Agent

> Loại node trên LangGraph Studio: `agent`  
> Vai trò: Sub-agent thực thi nhiệm vụ suy luận (ReAct), gọi tool, trả lời dựa trên prompt và context.

---

## Tổng quan

Node **Agent** là đơn vị xử lý chính trong workflow. Mỗi Agent có model riêng, chiến lược thực thi, prompt hướng dẫn, và có thể gắn tool.

**Khi nào dùng:**
- Cần LLM suy luận nhiều bước (ReAct)
- Cần gọi tool (search, API, v.v.)
- Cần tách nhiệm vụ thành sub-agent độc lập

**Kết nối:**
- **Upstream:** có thể nhận context từ node **Knowledge Retrieval**
- **Downstream:** output của Agent có thể được node sau tham chiếu bằng `/` (insert prior node outputs)

---

## Cấu hình cơ bản

| Trường | Kiểu | Mặc định | Mô tả |
|--------|------|----------|-------|
| `label` | text | — | Tên hiển thị trên canvas (vd: `Agent 2`) |
| `type` | text | `agent` | Loại node, cố định |
| `model` | select | `GPT-4.1 Mini (default)` | Model LLM chính |
| `transcription_model` | select | `GPT-4o Mini (Fast/Cheap)` | Chỉ dùng khi xử lý **audio** |
| `strategy` | select | `ReAct (Reasoning task)` | Chiến lược thực thi agent |
| `enable_ltm` | checkbox | `false` | Bật bộ nhớ dài hạn (Long-Term Memory) |
| `skill_retrieval` | checkbox | `false` | Skill Retrieval (catalog path) |
| `thinking_mode` | select | `OFF` | Chế độ thinking |
| `instruction_prompt` | textarea | *(trống)* | Mô tả sub-agent nên làm gì |

### Giá trị `model` và `transcription_model`

Xem đầy đủ tại [models.md](../references/models.md).

### Giá trị `strategy`

Xem đầy đủ tại [agent-strategies.md](../references/agent-strategies.md).

| Strategy | Mô tả ngắn |
|----------|------------|
| `Function Calling (Simple task)` | Gọi tool trực tiếp — task đơn giản |
| `ReAct (Reasoning task)` | Suy luận + hành động theo vòng lặp *(mặc định)* |
| `Deep Agent (Most complex task)` | Xử lý task phức tạp nhất |
| `Supervisor (Router)` | Điều phối, route tới sub-agent |

### Giá trị `thinking_mode`

- `OFF`
- `ON`
- `AUTO` *(nếu server hỗ trợ)*

---

## Input & runtime

| Trường | Kiểu | Mặc định | Mô tả |
|--------|------|----------|-------|
| `context` | auto | — | Context từ **Knowledge Retrieval** node upstream. Nếu chưa kết nối: *"No Knowledge Retrieval nodes connected"* |
| `input_query` | textarea | *(trống)* | Query đầu vào. Dùng `/` để chèn output node trước |
| `max_iterations` | number | server default | Giới hạn số vòng lặp agent |
| `temperature` | number | *(trống)* | Độ ngẫu nhiên của output (0–2) |
| `top_p` | number | *(trống)* | Nucleus sampling |
| `tools` | list | `[]` | Danh sách tool gắn vào agent (nút **+** trên UI) |

---

## Advanced Options

| Trường | Kiểu | Mặc định | Mô tả |
|--------|------|----------|-------|
| `inherit_messages` | checkbox | `false` | Kế thừa toàn bộ messages từ node trước. Tắt = **stateless** |
| `presence_penalty` | number | *(trống)* | Phạt token đã xuất hiện |
| `frequency_penalty` | number | *(trống)* | Phạt token lặp lại |
| `max_tokens` | number | *(trống)* | Giới hạn token output |
| `stop_tokens` | text | *(trống)* | Token dừng, phân cách bằng dấu phẩy (vd: `END,STOP`) |
| `response_format` | select | `text (default)` | Định dạng response |
| `sub_agent_id` | text | auto UUID | ID duy nhất của sub-agent |
| `agent_name` | text | auto | Tên nội bộ sub-agent |
| `timeout_seconds` | number | `300` | Timeout thực thi (giây) |
| `use_shared_thread` | select | `False (recommended)` | Dùng shared thread hay không |

### Giá trị `response_format`

- `text (default)`
- `json`
- `json_schema` *(nếu server hỗ trợ)*

### Giá trị `use_shared_thread`

- `False (recommended)`
- `True`

---

## Ví dụ cấu hình

### Ví dụ 1 — Agent cơ bản (khớp UI mặc định)

```yaml
label: Agent 2
type: agent

model: GPT-4.1 Mini (default)
transcription_model: GPT-4o Mini (Fast/Cheap)
strategy: ReAct (Reasoning task)
enable_ltm: false
skill_retrieval: false
thinking_mode: OFF
instruction_prompt: ""

input_query: ""
max_iterations: null          # dùng default server
temperature: null
top_p: null
tools: []

advanced:
  inherit_messages: false
  presence_penalty: null
  frequency_penalty: null
  max_tokens: null
  stop_tokens: ""
  response_format: text (default)
  sub_agent_id: 019ebaf5-1c72-7d51-9ac5-bddcb8f0e32e
  agent_name: sub-agent-1781253086285-4
  timeout_seconds: 300
  use_shared_thread: False (recommended)
```

### Ví dụ 2 — Agent có prompt và tool

```yaml
label: Research Agent
type: agent

model: GPT-4.1 Mini (default)
strategy: ReAct (Reasoning task)
instruction_prompt: |
  Tìm kiếm thông tin liên quan đến câu hỏi người dùng,
  tổng hợp ngắn gọn bằng tiếng Việt.

input_query: /user-input/output
context: knowledge-retrieval-1    # node upstream
temperature: 0.7
top_p: 0.9
max_iterations: 15

tools:
  - name: web_search
    description: Tìm kiếm thông tin trên web

advanced:
  inherit_messages: false
  timeout_seconds: 300
  use_shared_thread: False (recommended)
```

---

## Ghi chú cho agent đọc file này

1. **Ưu tiên giá trị mặc định** nếu user không chỉ định rõ.
2. `instruction_prompt` là nơi mô tả **vai trò và hành vi** của sub-agent — nên viết rõ ràng, cụ thể.
3. `input_query` có thể tham chiếu output node trước bằng cú pháp `/` trên Studio UI.
4. Bật `inherit_messages` khi cần agent nhớ toàn bộ hội thoại từ node trước; tắt khi muốn chạy **stateless**.
5. `context` chỉ có hiệu lực khi đã kết nối node **Knowledge Retrieval** upstream.
6. `transcription_model` chỉ cần quan tâm khi workflow xử lý **audio**.
