# Node: Supervisor

> Loại node trên LangGraph Studio: `agent` (strategy: Supervisor)  
> Vai trò: Agent điều phối — phân tích input và **route** công việc tới các sub-agent phù hợp.

---

## Tổng quan

Node **Supervisor** là một biến thể của node **Agent** với strategy `Supervisor (Router)`. Thay vì tự xử lý bằng ReAct, Supervisor đóng vai trò **router** — quyết định sub-agent nào nên xử lý từng phần công việc.

**Khi nào dùng:**
- Workflow multi-agent: nhiều sub-agent chuyên biệt
- Cần một node trung tâm phân luồng task
- Cần điều phối thay vì tự thực thi trực tiếp

**So với Agent:**

| | Supervisor | Agent |
|---|------------|-------|
| Strategy | `Supervisor (Router)` | `ReAct (Reasoning task)` |
| Vai trò | Điều phối, route | Tự xử lý + gọi tool |
| Sub-agents | Kết nối nhiều agent con | Độc lập |

**Kết nối:**
- **Upstream:** có thể nhận context từ node **Knowledge Retrieval**, input từ **Start**
- **Downstream:** kết nối tới các **sub-agent**; output có thể tham chiếu bằng `/`

---

## Cấu hình cơ bản

| Trường | Kiểu | Mặc định | Mô tả |
|--------|------|----------|-------|
| `label` | text | `Supervisor` | Tên hiển thị trên canvas |
| `type` | text | `agent` | Loại node trên Studio (cố định) |
| `model` | select | `GPT-4.1 Mini (default)` | Model LLM chính |
| `transcription_model` | select | `GPT-4o Mini (Fast/Cheap)` | Chỉ dùng khi xử lý **audio** |
| `strategy` | select | `Supervisor (Router)` | Chiến lược thực thi — **cố định cho node này** |
| `enable_ltm` | checkbox | `false` | Bật bộ nhớ dài hạn (Long-Term Memory) |
| `skill_retrieval` | checkbox | `false` | Skill Retrieval (catalog path) |
| `thinking_mode` | select | `OFF` | Chế độ thinking |
| `instruction_prompt` | textarea | *(trống)* | Mô tả supervisor nên làm gì, cách route tới sub-agent |

### Giá trị `model` và `transcription_model`

Xem đầy đủ tại [models.md](../references/models.md).

### Giá trị `strategy`

- `Supervisor (Router)` — phân tích và route tới sub-agent *(mặc định cho node này)*

Các strategy khác (Function Calling, ReAct, Deep Agent): xem [agent-strategies.md](../references/agent-strategies.md).

### Giá trị `thinking_mode`

- `OFF`
- `ON`
- `AUTO` *(nếu server hỗ trợ)*

---

## Input & runtime

> Phần này **giống hệt** [agent.md](agent.md).

| Trường | Kiểu | Mặc định | Mô tả |
|--------|------|----------|-------|
| `context` | auto | — | Context từ **Knowledge Retrieval** node upstream |
| `input_query` | textarea | *(trống)* | Query đầu vào. Dùng `/` để chèn output node trước |
| `max_iterations` | number | server default | Giới hạn số vòng lặp |
| `temperature` | number | *(trống)* | Độ ngẫu nhiên của output (0–2) |
| `top_p` | number | *(trống)* | Nucleus sampling |
| `tools` | list | `[]` | Danh sách tool gắn vào supervisor (nút **+** trên UI) |

---

## Advanced Options

> Phần này **giống hệt** [agent.md](agent.md).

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

### Ví dụ 1 — Supervisor cơ bản (khớp UI mặc định)

```yaml
label: Supervisor
type: agent

model: GPT-4.1 Mini (default)
transcription_model: GPT-4o Mini (Fast/Cheap)
strategy: Supervisor (Router)
enable_ltm: false
skill_retrieval: false
thinking_mode: OFF
instruction_prompt: ""

input_query: ""
max_iterations: null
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
  sub_agent_id: auto
  agent_name: auto
  timeout_seconds: 300
  use_shared_thread: False (recommended)
```

### Ví dụ 2 — Supervisor điều phối multi-agent

```yaml
label: Supervisor
type: agent

model: GPT-4.1 Mini (default)
strategy: Supervisor (Router)
enable_ltm: false
skill_retrieval: false
thinking_mode: OFF
instruction_prompt: |
  Bạn là supervisor điều phối workflow.
  - Nếu câu hỏi về kỹ thuật → chuyển cho Tech Agent
  - Nếu câu hỏi về bán hàng → chuyển cho Sales Agent
  - Nếu không rõ → hỏi lại người dùng

input_query: /Start/user_query
temperature: 0.3
max_iterations: 10

# Sub-agents kết nối trên canvas (không phải field config):
#   - Tech Agent
#   - Sales Agent

advanced:
  inherit_messages: false
  timeout_seconds: 300
  use_shared_thread: False (recommended)
```

---

## Ghi chú cho agent đọc file này

1. Node Supervisor dùng `type: agent` trên Studio — khác biệt chính là `strategy: Supervisor (Router)`.
2. `instruction_prompt` nên mô tả **quy tắc routing**: khi nào chuyển cho sub-agent nào.
3. Kết nối các **sub-agent** trên canvas downstream từ Supervisor.
4. Phần **Input & runtime** và **Advanced Options** xem chi tiết tại [agent.md](agent.md).
5. Dùng **Supervisor** thay vì **Agent** khi cần điều phối nhiều agent; dùng **Agent** khi một agent tự xử lý end-to-end.
