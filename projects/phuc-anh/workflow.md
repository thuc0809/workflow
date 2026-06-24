# Workflow: Phúc Anh — Laptop Product Advisor (MCP)

> **Mục tiêu:** Chatbot tư vấn laptop Phúc Anh qua MCP `product-catalog` — tra cứu realtime, gợi ý theo nhu cầu, so sánh SP, xem chi tiết.

**Khác với** [tu-van-san-pham](../tu-van-san-pham/workflow.md): workflow này **đơn giản hơn** (1 Agent), **không dùng Knowledge Retrieval**, dữ liệu sản phẩm lấy trực tiếp từ MCP MongoDB.

---

## Sơ đồ workflow

```mermaid
flowchart LR
    Start --> Agent --> Answer
```

**Luồng:** User hỏi → Agent (ReAct + MCP tools) → Answer.

---

## Danh sách node (3)

| # | Label | Catalog | Ghi chú |
|---|-------|---------|---------|
| 1 | Start | [start.md](../../nodes/start.md) | Entry |
| 2 | Agent | [agent.md](../../nodes/agent.md) | Tư vấn laptop — MCP + skill |
| 3 | Answer | [answer.md](../../nodes/answer.md) | Exit |

---

## Kết nối trên canvas

```
Start → Agent → Answer
```

- **Agent** nhận `Start/user_query` — **không** nối Knowledge Retrieval upstream.
- Dữ liệu sản phẩm qua **MCP tools** (Advanced Options → Tools).

---

## MCP & Skill

### MCP server: `product-catalog`

| Tool | Mục đích |
|------|----------|
| `get_category_schema` | Lấy schema category (gọi lần đầu session với `category: laptop`) |
| `list_categories` | Liệt kê category có sẵn |
| `search_products` | Tìm laptop theo filter/query |
| `get_product` | Chi tiết SP theo `id` hoặc `url` |
| `get_knowledge_file` | Lấy skill trước khi tư vấn (**GOLDEN RULE**) |

### Skill & docs → upload server

| Path trên server | File trong repo |
|------------------|-----------------|
| `default/skills/SKILL.md` | [skills/SKILL.md](skills/SKILL.md) |
| `default/docs/reference` | [docs/reference.md](docs/reference.md) |
| `default/docs/examples` | [docs/examples.md](docs/examples.md) |

Agent **bắt buộc** gọi `get_knowledge_file` → `default/skills/SKILL.md` trước mỗi lượt tư vấn (theo Instruction Prompt). Có thể đọc thêm `default/docs/reference` và `default/docs/examples` khi cần.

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
strategy: ReAct (Reasoning task)
enable_ltm: false
skill_retrieval: true
skill_retrieval_top_k: 3
skill_retrieval_threshold: 0.5
skill_retrieval_tags: ""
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

advanced:
  inherit_messages: false
  timeout_seconds: 300
  use_shared_thread: False (recommended)
```

> **Skill Retrieval (catalog path):** bật — Top K **3**, Threshold **0.5**, Tags trống (theo screenshot Studio).

> **Tools:** thêm 5 tool qua Advanced Options → Tools (nút **+**).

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
| `default/skills/SKILL.md` | [skills/SKILL.md](skills/SKILL.md) |
| `default/docs/reference` | [docs/reference.md](docs/reference.md) |
| `default/docs/examples` | [docs/examples.md](docs/examples.md) |

### MCP → cấu hình server

Đảm bảo MCP server **`product-catalog`** đã kết nối và 5 tool ở bảng trên được gắn vào Agent.

---

## Quy tắc trả lời

1. **GOLDEN RULE** — luôn `get_knowledge_file` → `default/skills/SKILL.md` trước khi tư vấn.
2. **ZERO HALLUCINATION** — chỉ nói về SP từ `search_products` / `get_product`.
3. Giá format VND (vd. `23.990.000 ₫`) + kèm ngày cập nhật giá.
4. Mỗi SP phải có **link url** từ MCP.
5. **SEARCH RULE:** detect spec → filters **trước** `search_products`; `total: 0` → fallback (xem skill).
6. Kết thúc bằng **gợi ý chọn** máy nào + hỏi lọc thêm.
7. **Giọng tư vấn viên** — không nói catalog/MCP/“em sẽ tra cứu”; vào thẳng nội dung (xem SKILL **Giọng tư vấn viên**).
8. **Ưu đãi:** khách hỏi KM → liệt kê **toàn bộ** `promotions`, cấm tóm tắt (xem SKILL **Khuyến mãi**).
9. MCP lỗi → báo chưa tra cứu được, **không** tư vấn từ trí nhớ.

---

## Checklist triển khai trên LangGraph Studio

- [ ] Upload skill + docs: [skills/SKILL.md](skills/SKILL.md), [docs/reference.md](docs/reference.md), [docs/examples.md](docs/examples.md)
- [ ] Kết nối MCP server `product-catalog`
- [ ] Tạo **3 node**: Start → Agent → Answer
- [ ] Agent: paste **Instruction Prompt** từ [prompts/agent.txt](prompts/agent.txt)
- [ ] Agent: bật **Skill Retrieval** — Top K 3, Threshold 0.5
- [ ] Agent: gắn 5 tools (`get_knowledge_file`, `get_category_schema`, `get_product`, `list_categories`, `search_products`)
- [ ] Agent: `max_iterations` = **20**
- [ ] Answer: chèn output Agent
- [ ] Chạy [test-checklist.md](test-checklist.md)

---

## Ví dụ hội thoại

| User nói | Kỳ vọng |
|----------|---------|
| "Em có 20 triệu, cần laptop học lập trình, RAM 16GB" | Gọi skill → `search_products` → gợi ý 1–3 SP + giá VND + link + kết luận |
| "Laptop gaming RTX dưới 30 triệu" | Filter `gpu_type=rtx`, `price_vnd lte 30000000` |
| "So sánh Dell Pro 14 và Acer Aspire Lite 14" | `get_product` cả hai → bảng so sánh |
| "Dell Pro 14 Essential Core 5 120U còn hàng?" | Detect trước → lần 1: `query` `Dell Pro 14 Essential` + filter `core_5`/`120U` |
| "Asus Vivobook 14 X1404VA giá bao nhiêu?" | Detect → search → `get_product` → giá + ngày cập nhật |
| "Laptop rẻ" | Hỏi thêm nhu cầu + ngân sách (chưa gọi MCP cho đến khi đủ thông tin) |
| "Tư vấn giúp em" | Hỏi làm rõ nhu cầu (ngân sách / cấu hình / mục đích) |
| "Văn phòng dưới 23tr, CPU mới nhất?" | Filter `van_phong` + `price lte`; **cấm** sort `attributes.cpu` → xếp hạng thế hệ từ results |
