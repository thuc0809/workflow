# Workflow: Phúc Anh v2 — Laptop Product Advisor (Deep Agent + Memories)

> **Mục tiêu:** Chatbot tư vấn laptop Phúc Anh qua MCP `product-catalog` — tra cứu realtime, gợi ý 1–3 SP, ghi nhớ khách theo SĐT (LTM + file memories).

**Khác với** [phuc-anh](../phuc-anh/workflow.md) (v1):

| | v1 | v2 |
|---|----|----|
| Strategy | ReAct | **Deep Agent (Most complex task)** |
| Skill Retrieval | Bật (catalog path) | **Tắt** — lấy skill qua `get_knowledge_file` |
| LTM | Tắt | **Bật** + Ingest |
| Memories file | Không | `read_file` / `write_file` / `edit` → `/memories/customers/{SĐT}.txt` |
| Skill path | `default/skills/SKILL.md` | `sonnn/default/skills/SKILL.md` |
| Search rule doc | `default/docs/reference` | `sonnn/default/docs/DOC.md` |

---

## Sơ đồ workflow

```mermaid
flowchart LR
    Start --> Agent --> Answer
```

**Luồng:** User hỏi → Agent (Deep Agent + MCP + memories) → Answer.

---

## Danh sách node (3)

| # | Label | Catalog | Ghi chú |
|---|-------|---------|---------|
| 1 | Start | [start.md](../../nodes/start.md) | Entry |
| 2 | Agent | [agent.md](../../nodes/agent.md) | Tư vấn laptop — MCP + LTM + memories |
| 3 | Answer | [answer.md](../../nodes/answer.md) | Exit |

---

## Kết nối trên canvas

```
Start → Agent → Answer
```

- **Agent** nhận `Start/user_query` — **không** nối Knowledge Retrieval upstream.
- Dữ liệu sản phẩm qua **MCP tools**; ghi nhớ khách qua **LTM** + tools file.

---

## MCP, Skill & Docs

### MCP server: `product-catalog`

| Tool | Mục đích |
|------|----------|
| `get_knowledge_file` | Lấy skill / DOC trước khi tư vấn (**GOLDEN RULE**, **SEARCH RULE**) |
| `get_category_schema` | Schema category `laptop` (lần đầu session) |
| `list_categories` | Liệt kê category |
| `search_products` | Tìm laptop theo filter/query |
| `get_product` | Chi tiết SP theo `id` hoặc `url` |

### Tools memories (LTM file)

| Tool | Mục đích |
|------|----------|
| `read_file` | Đọc `/memories/customers/{SĐT}.txt` — **luôn** trước khi ghi |
| `write_file` | Tạo file memory mới (khách chưa có file) |
| `edit` | Merge cập nhật file đã tồn tại |

### Skill & docs → upload server

| Path trên server | File trong repo |
|------------------|-----------------|
| `sonnn/default/skills/SKILL.md` | [skills/SKILL.md](skills/SKILL.md) |
| `sonnn/default/docs/DOC.md` | [docs/DOC.md](docs/DOC.md) |

Agent **bắt buộc** gọi:

- `get_knowledge_file` → `sonnn/default/skills/SKILL.md` trước mỗi lượt tư vấn
- `get_knowledge_file` → `sonnn/default/docs/DOC.md` trước mỗi lần filter / `search_products`

---

## Cấu hình node

### 1. Start

```yaml
label: Start
type: input

input_fields:
  - type: Văn bản ngắn (string)
    variable_name: user_query
    display_name: Câu hỏi / yêu cầu của bạn
    max_length: 2000
    default_value: ""
    required: true
```

### 2. Agent

```yaml
label: Agent
type: agent

model: GPT-4.1 Mini (default)
transcription_model: GPT-4o Mini (Fast/Cheap)
strategy: Deep Agent (Most complex task)
enable_ltm: true
ltm_ingest: true
ltm_stm_analysis: false
skill_retrieval: false
thinking_mode: OFF
instruction_prompt: |
  # Copy full từ prompts/agent.txt
input_query: /Start/user_query
max_iterations: 20

tools:
  - get_knowledge_file
  - get_category_schema
  - get_product
  - list_categories
  - search_products
  - read_file
  - write_file
  - edit

advanced:
  inherit_messages: false
  timeout_seconds: 300
  use_shared_thread: False (recommended)
```

> **LTM:** bật **Bộ nhớ dài hạn** + **Ghi vào bộ nhớ dài hạn (Ingest)**; tắt **Phân tích bộ nhớ ngắn hạn (STM)**.

> **Skill Retrieval:** **tắt** — skill lấy qua `get_knowledge_file` theo GOLDEN RULE.

> **Tools:** thêm 8 tool qua Advanced Options → Tools (nút **+**).

### 3. Answer

```yaml
label: Answer
type: answer

output_key: answer
response: |
  {{#Agent/output#}}
return_messages_history: False
```

> Thay `{{#Agent/output#}}` bằng output node Agent thực tế trên Studio (dùng `/` chèn).

---

## Copy lên Studio

### Agent → **Instruction Prompt**

| Node | File |
|------|------|
| Agent | [prompts/agent.txt](prompts/agent.txt) |

### Skill & docs → upload server

| Path server | File repo |
|-------------|-----------|
| `sonnn/default/skills/SKILL.md` | [skills/SKILL.md](skills/SKILL.md) |
| `sonnn/default/docs/DOC.md` | [docs/DOC.md](docs/DOC.md) |

### MCP → cấu hình server

Đảm bảo MCP server **`product-catalog`** đã kết nối và 8 tool ở bảng trên được gắn vào Agent.

---

## Quy tắc trả lời (tóm tắt)

1. **GOLDEN RULE** — `get_knowledge_file` → `sonnn/default/skills/SKILL.md` trước khi tư vấn.
2. **SEARCH RULE** — `get_knowledge_file` → `sonnn/default/docs/DOC.md` trước khi filter; detect spec → filters → `search_products`.
3. **Luôn gợi ý SP** — tư vấn/gợi ý phải có **1–3 laptop** (tên + giá + link); `total: 0` → fallback nội bộ, **cấm** trả lời trống.
4. **ZERO HALLUCINATION** — chỉ nói SP từ MCP.
5. **Giọng tư vấn viên** — xưng **em** / **bên em**; khách **anh/chị**; cấm catalog/MCP/filter/fallback.
6. **Memories** — chốt đơn + có SĐT → `read_file` → `edit`/`write_file` `/memories/customers/{SĐT}.txt`; cấm nhắc file với khách.
7. Giá VND + ngày cập nhật; mỗi SP có **url**; kết luận nên chọn máy nào.

---

## Checklist triển khai trên LangGraph Studio

- [ ] Upload skill + docs: [skills/SKILL.md](skills/SKILL.md), [docs/DOC.md](docs/DOC.md) → path `sonnn/default/...`
- [ ] Kết nối MCP server `product-catalog`
- [ ] Tạo **3 node**: Start → Agent → Answer
- [ ] Agent: **Deep Agent**, bật LTM + Ingest, tắt Skill Retrieval
- [ ] Agent: paste **Instruction Prompt** từ [prompts/agent.txt](prompts/agent.txt)
- [ ] Agent: gắn 8 tools (5 MCP + 3 file memories)
- [ ] Agent: `max_iterations` = **20**
- [ ] Answer: chèn output Agent
- [ ] Chạy [test-checklist.md](test-checklist.md)

---

## Ví dụ hội thoại

| User nói | Kỳ vọng |
|----------|---------|
| "Em có 20 triệu, cần laptop học lập trình" | Skill + DOC → `search_products` → 1–3 SP + giá + link; xưng em/bên em |
| "Lấy cho anh máy Asus Vivobook đó" (chưa có SĐT) | Xin SĐT 1 câu → chưa ghi file |
| "Sơn 0972227047" (sau chốt) | `read_file` → `edit` memories; hỏi địa chỉ 1 câu, không hỏi trùng tên |
| "Tầm 10 triệu học văn phòng" | Fallback nếu `total: 0`; gợi ý máy gần nhất, không nói ±triệu |
| Khách quay lại có SĐT | `read_file` memories → `get_product` theo URL trong bảng SP |
