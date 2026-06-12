# Workflow: Tư vấn sản phẩm (Usecase 1)

> **Mục tiêu:** Chatbot tư vấn laptop cho khách hàng Phú Anh — trả lời thông tin, gợi ý cá nhân hóa, so sánh SP, ghi nhận lead qua Bravo (mock).

## Map use case → chức năng

| # | Use case | Sub-agent | Nguồn data |
|---|----------|-----------|------------|
| 1 | Cung cấp thông tin (quy trình, KM, SP) | **Info Agent** | KB: products, promotions, categories |
| 2 | Tư vấn cá nhân hóa | **Consult Agent** | KB: products, recommended_configurations, selection_criteria |
| 3 | So sánh SP chi tiết | **Compare Agent** | KB: products (giá, specs, URL) |
| 4 | Ghi nhận yêu cầu KH → Bravo | **Lead Agent** | Tool `create_bravo_ticket` (mock) |

**Lựa chọn đã xác nhận:**
- Chat tự do (một ô `user_query`)
- Supervisor + 4 sub-agent
- Data laptop specs + mở rộng sau
- Bravo = tool placeholder

---

## Sơ đồ workflow

```mermaid
flowchart LR
    Start --> KR[Knowledge Retrieval]
    KR --> Sup[Supervisor]
    Sup --> Info[Info Agent]
    Sup --> Consult[Consult Agent]
    Sup --> Compare[Compare Agent]
    Sup --> Lead[Lead Agent]
    Info --> Answer
    Consult --> Answer
    Compare --> Answer
    Lead --> Answer
```

**Luồng:** Mỗi lượt chat → Supervisor chọn **một** sub-agent → Answer trả kết quả.

---

## Danh sách node

| # | Label | Catalog |
|---|-------|---------|
| 1 | Start | [start.md](../../nodes/start.md) |
| 2 | Knowledge Retrieval | [knowledge-retrieval.md](../../nodes/knowledge-retrieval.md) |
| 3 | Supervisor | [supervisor.md](../../nodes/supervisor.md) |
| 4 | Info Agent | [agent.md](../../nodes/agent.md) |
| 5 | Consult Agent | [agent.md](../../nodes/agent.md) |
| 6 | Compare Agent | [agent.md](../../nodes/agent.md) |
| 7 | Lead Agent | [agent.md](../../nodes/agent.md) |
| 8 | Answer | [answer.md](../../nodes/answer.md) |

---

## Kết nối trên canvas

```
Start
  └─→ Knowledge Retrieval
        └─→ Supervisor
              ├─→ Info Agent      ──→ Answer
              ├─→ Consult Agent   ──→ Answer
              ├─→ Compare Agent   ──→ Answer
              └─→ Lead Agent      ──→ Answer
```

- Knowledge Retrieval **upstream** của Supervisor và các sub-agent (context RAG).
- Mỗi sub-agent **downstream** → Answer.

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

### 2. Knowledge Retrieval

```yaml
label: Knowledge Retrieval
type: knowledge_retrieval

query_variable: "{{#Start/user_query#}}"
knowledge_bases:
  - id: phuc-anh-laptop-kb
    name: Phú Anh Laptop KB
top_k: 8
threshold: 0.45
search_mode: Hybrid Search
```

> Upload folder [data/kb/](data/kb/) lên Knowledge Base — xem [data/README.md](data/README.md).

### 3. Supervisor

```yaml
label: Supervisor
type: agent

model: GPT-4.1 Mini (default)
strategy: Supervisor (Router)
enable_ltm: false
skill_retrieval: false
thinking_mode: OFF
instruction_prompt: |
  Bạn là supervisor tư vấn bán hàng laptop Phú Anh.
  Phân tích câu hỏi khách và chuyển đúng sub-agent:

  1. **Info Agent** — hỏi thông tin chung:
     - Chính sách bảo hành, đổi trả
     - Khuyến mãi, chương trình ưu đãi
     - Thông tin sản phẩm, thương hiệu, phân loại laptop
     - "Có gì hot?", "chính sách gì?", "laptop gaming là gì?"

  2. **Consult Agent** — cần gợi ý / tư vấn chọn máy:
     - Ngân sách, mục đích (học tập, gaming, đồ họa, văn phòng...)
     - CPU, RAM, GPU, màn hình, thương hiệu ưa thích
     - "Tôi cần laptop 20 triệu học IT", "gợi ý máy gaming"
     - (Mở rộng sau: màu sắc, kích thước khi có data)

  3. **Compare Agent** — so sánh 2+ sản phẩm:
     - "So sánh Dell X và Acer Y"
     - "Máy nào rẻ hơn / mạnh hơn?"
     - Cần tên SP, giá, specs, link

  4. **Lead Agent** — khách muốn để lại liên hệ / đặt hàng / hỗ trợ:
     - Cung cấp hoặc sẵn sàng cung cấp tên, SĐT, email
     - "Tư vấn viên gọi lại", "đặt mua", "báo giá"
     - Agent này sẽ thu thập thông tin và tạo ticket

  Nếu không rõ intent → hỏi lại ngắn gọn (1 câu) qua Info Agent.

input_query: /Start/user_query
temperature: 0.2
max_iterations: 5

advanced:
  inherit_messages: false
  timeout_seconds: 300
  use_shared_thread: False (recommended)
```

### 4. Info Agent

```yaml
label: Info Agent
type: agent
model: GPT-4.1 Mini (default)
strategy: ReAct (Reasoning task)
enable_ltm: false
thinking_mode: OFF
instruction_prompt: |
  Bạn là nhân viên tư vấn thông tin laptop Phú Anh.
  Trả lời về sản phẩm, thương hiệu, khuyến mãi, bảo hành từ context.
  Tiếng Việt, ngắn gọn. Nhắc SP → kèm giá VNĐ và link.
input_query: /Start/user_query
temperature: 0.4
max_iterations: 8
```

### 5. Consult Agent

```yaml
label: Consult Agent
type: agent
model: GPT-4.1 Mini (default)
strategy: ReAct (Reasoning task)
enable_ltm: false
thinking_mode: OFF
instruction_prompt: |
  Bạn là chuyên viên tư vấn chọn laptop cá nhân hóa tại Phú Anh.
  Phân tích ngân sách, mục đích (gaming/văn phòng/đồ họa...), gợi ý 2–3 SP từ context.
  Mỗi SP: tên, giá, 3–4 spec, link. Hỏi thêm nếu thiếu ngân sách/mục đích.
input_query: /Start/user_query
temperature: 0.5
max_iterations: 10
```

### 6. Compare Agent

```yaml
label: Compare Agent
type: agent
model: GPT-4.1 Mini (default)
strategy: ReAct (Reasoning task)
enable_ltm: false
thinking_mode: OFF
instruction_prompt: |
  Bạn là chuyên viên so sánh laptop tại Phú Anh.
  So sánh 2+ SP: giá, CPU, RAM, GPU, màn hình, bảo hành, link.
  Trình bày bảng/bullet. Kết luận ngắn nếu khách nêu nhu cầu.
input_query: /Start/user_query
temperature: 0.3
max_iterations: 10
```

### 7. Lead Agent

```yaml
label: Lead Agent
type: agent
model: GPT-4.1 Mini (default)
strategy: Function Calling (Simple task)
enable_ltm: false
thinking_mode: OFF
instruction_prompt: |
  Thu thập: họ tên, SĐT (bắt buộc), email, nội dung yêu cầu.
  Đủ thông tin → gọi tool create_bravo_ticket. Xác nhận với khách.
input_query: /Start/user_query
temperature: 0.2
max_iterations: 6
tools:
  - name: create_bravo_ticket
    description: Tạo ticket Bravo (mock)
```

**Tool `create_bravo_ticket` (mock):** input `customer_name`, `phone`, `email`, `request_summary` → output `ticket_id`, `message`. Thay API Bravo thật sau.

### 8. Answer

```yaml
label: Answer
type: answer

output_key: answer
response: |
  {{sub_agent_output}}

  ---
  💡 Bạn có thể hỏi thêm: thông tin sản phẩm, gợi ý theo nhu cầu, so sánh máy, hoặc để lại SĐT để được tư vấn.
return_messages_history: False
```

> Thay `{{sub_agent_output}}` bằng output node sub-agent thực tế trên Studio (vd: `/Info Agent/output`).

---

## Prompt đầy đủ (copy một lượt)

Xem **[prompt-guidelines.md](prompt-guidelines.md)** — instruction prompt hoàn chỉnh cho Supervisor + 4 sub-agent, kèm quy tắc theo từng loại câu hỏi.

---

## Quy tắc trả lời chung (áp dụng mọi sub-agent)

1. Trả lời **tiếng Việt**, ngắn gọn, thân thiện.
2. Chỉ dùng thông tin từ **context Knowledge Retrieval** — không bịa giá/spec.
3. Nếu thiếu data → nói rõ và gợi ý khách để lại liên hệ (Lead Agent).
4. Luôn kèm **link sản phẩm** (`product_url`) khi nhắc tới SP cụ thể.
5. Giá hiển thị từ `promotion_price_vnd` hoặc `promotion_price` — ghi rõ đơn vị VNĐ.

---

## Checklist triển khai trên LangGraph Studio

- [ ] Tạo Knowledge Base `phuc-anh-laptop-kb`, upload folder [data/kb/](data/kb/)
- [ ] Tạo 8 node theo sơ đồ
- [ ] Kết nối Start → KR → Supervisor → sub-agents → Answer
- [ ] Gắn tool `create_bravo_ticket` vào Lead Agent (mock — xem mục 7)
- [ ] Test 4 intent: hỏi KM, gợi ý máy, so sánh 2 SP, để lại SĐT
- [ ] Khi có API Bravo → thay mock tool

---

## Ví dụ hội thoại

| User nói | Route | Kỳ vọng |
|----------|-------|---------|
| "Laptop gaming nào đang giảm giá?" | Info Agent | Liệt kê SP gaming + KM từ KB |
| "Tôi có 18 triệu, học lập trình, cần máy nhẹ" | Consult Agent | Gợi ý 2–3 SP + lý do |
| "So sánh Dell Pro 14 và Acer Aspire Lite 14" | Compare Agent | Bảng so sánh giá/spec/link |
| "Gọi lại giúp tôi, tên Nam, 0901234567, muốn mua Dell" | Lead Agent | Xác nhận + gọi create_bravo_ticket |
