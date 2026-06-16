# Workflow: Tư vấn sản phẩm (Usecase 1)

> **Mục tiêu:** Chatbot tư vấn laptop cho khách hàng Phúc Anh — trả lời thông tin, gợi ý cá nhân hóa, so sánh SP, ghi nhận lead.

## Map use case → chức năng

| # | Use case | Route | KR + KB | Agent |
|---|----------|-------|---------|-------|
| 1 | Thông tin, KM, SP, hãng, phân loại | Supervisor → Info | **KR Info** → `phuc-anh-kb-info` | Info Agent |
| 2 | Gợi ý chọn máy (ngân sách + nhu cầu) | Supervisor → Consult | **KR Consult** → `phuc-anh-kb-consult` | Consult Agent |
| 3 | So sánh 2+ SP | Supervisor → Compare | **KR Compare** → `phuc-anh-kb-compare` | Compare Agent |
| 4 | Ghi nhận liên hệ / đặt mua | Supervisor → Lead | *(không KR)* | Lead Agent |

**Lựa chọn đã xác nhận:**
- Chat tự do (một ô `user_query`)
- Supervisor route trước → **KR riêng từng nhánh** (Info / Consult / Compare)
- Lead **không** dùng Knowledge Base
- Data: [data/kb/](data/kb/) — upload theo [data/kb-by-node/](data/kb-by-node/)

---

## Sơ đồ workflow

```mermaid
flowchart TB
    Start --> Sup[Supervisor]
    Sup -->|Info| KR_I[KR Info]
    Sup -->|Consult| KR_C[KR Consult]
    Sup -->|Compare| KR_P[KR Compare]
    Sup -->|Lead| Lead[Lead Agent]
    KR_I --> Info[Info Agent]
    KR_C --> Consult[Consult Agent]
    KR_P --> Compare[Compare Agent]
    Info --> Answer
    Consult --> Answer
    Compare --> Answer
    Lead --> Answer
```

**Luồng:** Mỗi lượt chat → Supervisor chọn **một** nhánh → (KR nếu có) → sub-agent → Answer.

---

## Danh sách node (10)

| # | Label | Catalog | Ghi chú |
|---|-------|---------|---------|
| 1 | Start | [start.md](../../nodes/start.md) | Entry |
| 2 | Supervisor | [supervisor.md](../../nodes/supervisor.md) | Router — **không** nối KR |
| 3 | KR Info | [knowledge-retrieval.md](../../nodes/knowledge-retrieval.md) | KB: `phuc-anh-kb-info` |
| 4 | Info Agent | [agent.md](../../nodes/agent.md) | |
| 5 | KR Consult | [knowledge-retrieval.md](../../nodes/knowledge-retrieval.md) | KB: `phuc-anh-kb-consult` |
| 6 | Consult Agent | [agent.md](../../nodes/agent.md) | |
| 7 | KR Compare | [knowledge-retrieval.md](../../nodes/knowledge-retrieval.md) | KB: `phuc-anh-kb-compare` |
| 8 | Compare Agent | [agent.md](../../nodes/agent.md) | |
| 9 | Lead Agent | [agent.md](../../nodes/agent.md) | Không KR |
| 10 | Answer | [answer.md](../../nodes/answer.md) | Exit |

---

## Kết nối trên canvas

```
Start
  └─→ Supervisor
        ├─→ KR Info     → Info Agent     ──→ Answer
        ├─→ KR Consult  → Consult Agent  ──→ Answer
        ├─→ KR Compare  → Compare Agent  ──→ Answer
        └─→ Lead Agent (không KR)        ──→ Answer
```

- **Supervisor** chỉ nhận `Start/user_query` — không upstream KR.
- **KR Info / Consult / Compare** upstream của agent tương ứng.
- **Lead Agent** không nối Knowledge Retrieval.

---

## Knowledge Base theo nhánh KR

Nguồn file: [data/kb/](data/kb/). Hướng dẫn upload: [data/kb-by-node/](data/kb-by-node/).

| KB id (Studio) | File upload | KR node |
|----------------|-------------|---------|
| `phuc-anh-kb-info` | `products.md`, `brands.md`, `categories.md` | KR Info |
| `phuc-anh-kb-consult` | `products.md`, `recommended-configurations.md`, `selection-criteria.md` | KR Consult |
| `phuc-anh-kb-compare` | `products.md` | KR Compare |

`products.md` có trong cả 3 KB — sau khi sửa phải **re-index cả 3**.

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

### 2. Supervisor

```yaml
label: Supervisor
type: agent

model: GPT-4.1 Mini (default)
strategy: Supervisor (Router)
enable_ltm: false
skill_retrieval: false
thinking_mode: OFF
instruction_prompt: |
  # Copy full từ prompts/supervisor.txt
input_query: /Start/user_query
temperature: 0.2
max_iterations: 5

advanced:
  inherit_messages: true
  timeout_seconds: 300
  use_shared_thread: True
```

> Supervisor **không** kết nối upstream KR. Không rõ intent → route **Info Agent** (theo `supervisor.txt`). Cần `use_shared_thread: True` + `inherit_messages: true` để route lại **Lead** khi khách trả lời "đúng"/"rồi sao".

> **Node Knowledge Retrieval** trên Studio **không có Instruction Prompt** — chỉ cấu hình `query_variable`, `knowledge_bases`, `top_k`, `threshold`, `search_mode`. Nội dung file `prompts/kr-*-query.txt` paste vào **`query_variable`**.

### 3. KR Info

```yaml
label: KR Info
type: knowledge_retrieval
# Không có instruction_prompt — chỉ các trường dưới đây

query_variable: |
  # Paste nội dung prompts/kr-info-query.txt (toàn bộ) vào đây trên Studio
knowledge_bases:
  - id: phuc-anh-kb-info
    name: Phúc Anh KB — Info
top_k: 8
threshold: 0.45
search_mode: Hybrid Search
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
  # Copy full từ prompts/info-agent.txt
input_query: /Start/user_query
temperature: 0.3
max_iterations: 8
```

### 5. KR Consult

```yaml
label: KR Consult
type: knowledge_retrieval
# Không có instruction_prompt

query_variable: |
  # Paste nội dung prompts/kr-consult-query.txt (toàn bộ)
knowledge_bases:
  - id: phuc-anh-kb-consult
    name: Phúc Anh KB — Consult
top_k: 10
threshold: 0.45
search_mode: Hybrid Search
```

### 6. Consult Agent

```yaml
label: Consult Agent
type: agent
model: GPT-4.1 Mini (default)
strategy: ReAct (Reasoning task)
enable_ltm: false
thinking_mode: OFF
instruction_prompt: |
  # Copy full từ prompts/consult-agent.txt
input_query: /Start/user_query
temperature: 0.3
max_iterations: 10
```

### 7. KR Compare

```yaml
label: KR Compare
type: knowledge_retrieval
# Không có instruction_prompt

query_variable: |
  # Paste nội dung prompts/kr-compare-query.txt (toàn bộ)
knowledge_bases:
  - id: phuc-anh-kb-compare
    name: Phúc Anh KB — Compare
top_k: 12
threshold: 0.40
search_mode: Hybrid Search
```

### 8. Compare Agent

```yaml
label: Compare Agent
type: agent
model: GPT-4.1 Mini (default)
strategy: ReAct (Reasoning task)
enable_ltm: false
thinking_mode: OFF
instruction_prompt: |
  # Copy full từ prompts/compare-agent.txt
input_query: /Start/user_query
temperature: 0.3
max_iterations: 10
```

### 9. Lead Agent

```yaml
label: Lead Agent
type: agent
model: GPT-4.1 Mini (default)
strategy: ReAct (Reasoning task)
enable_ltm: false
thinking_mode: OFF
instruction_prompt: |
  # Copy full từ prompts/lead-agent.txt
input_query: /Start/user_query
temperature: 0.2
max_iterations: 6

advanced:
  inherit_messages: true
  use_shared_thread: True
```

> Lead: **không** nối KR. Không tool. **Bắt buộc** `use_shared_thread: True` + `inherit_messages: true` — nhiều lượt (thu thông tin → xác nhận → "đúng" → cảm ơn).

### 10. Answer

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

## Copy lên Studio

### Agent / Supervisor → **Instruction Prompt**

| Node | File → Instruction Prompt |
|------|---------------------------|
| Supervisor | [prompts/supervisor.txt](prompts/supervisor.txt) |
| Info Agent | [prompts/info-agent.txt](prompts/info-agent.txt) |
| Consult Agent | [prompts/consult-agent.txt](prompts/consult-agent.txt) |
| Compare Agent | [prompts/compare-agent.txt](prompts/compare-agent.txt) |
| Lead Agent | [prompts/lead-agent.txt](prompts/lead-agent.txt) |

### Knowledge Retrieval → **`query_variable` only** (không có Instruction Prompt)

| Node KR | File → paste vào trường **Query** / `query_variable` |
|---------|--------------------------------------------------------|
| KR Info | [prompts/kr-info-query.txt](prompts/kr-info-query.txt) |
| KR Consult | [prompts/kr-consult-query.txt](prompts/kr-consult-query.txt) |
| KR Compare | [prompts/kr-compare-query.txt](prompts/kr-compare-query.txt) |

Paste **full** nội dung — không rút gọn.

---

## Quy tắc trả lời chung

1. **ZERO HALLUCINATION** — trong từng `prompts/*-agent.txt`.
2. Chỉ dùng context từ KR **cùng nhánh**; thiếu thông tin → giọng tư vấn viên Phúc Anh. **Cấm** nói với khách: dữ liệu, context, KB, catalog, tham khảo.
3. Giá/% phải từ **cùng chunk** với tên SP — không gán giá máy A cho máy B.
4. `temperature` Info/Consult/Compare: **0.3**.
5. Lead: không KB; **Supervisor + Lead** bật `use_shared_thread: True` và `inherit_messages: true` (ghi nhận nhiều lượt).

---

## Checklist triển khai trên LangGraph Studio

- [ ] Tạo **3 Knowledge Base** theo [data/kb-by-node/](data/kb-by-node/) (info / consult / compare)
- [ ] Upload đúng file từ `data/kb/` vào từng KB (xem bảng trên)
- [ ] Tạo **10 node** theo sơ đồ
- [ ] `Start → Supervisor` (Supervisor **không** nối KR)
- [ ] Mỗi nhánh: `Supervisor → KR * → Agent → Answer`; Lead bỏ qua KR
- [ ] Paste **Instruction Prompt** (5 agent) từ [prompts/*-agent.txt](prompts/) và [supervisor.txt](prompts/supervisor.txt)
- [ ] Paste **`query_variable`** (3 node KR) từ [prompts/kr-*-query.txt](prompts/) — **không** có Instruction Prompt trên node KR
- [ ] Chạy [test-checklist.md](test-checklist.md)

---

## Ví dụ hội thoại

| User nói | Route | Kỳ vọng |
|----------|-------|---------|
| "Laptop gaming nào đang giảm giá?" | KR Info → Info | LOQ 15ARP10E — 24.390.000 ₫, 33%; Legion 15IRX10 — 41.990.000 ₫, 25% |
| "Tôi có 18 triệu, học lập trình, cần máy nhẹ" | KR Consult → Consult | Gợi ý 1–3 SP + giá KM copy đúng từ chunk |
| "So sánh Dell Pro 14 và Acer Aspire Lite 14" | KR Compare → Compare | Bảng spec/giá — mỗi ô từ chunk đúng SP |
| "Gọi lại giúp tôi, tên Nam, 0901234567, muốn mua Dell" | Lead (no KR) | Tóm tắt + hỏi xác nhận |
| "đúng" (lượt sau, đang ghi nhận lead) | Lead | "Em đã ghi nhận… sẽ liên hệ sớm nhất" |
| "không" / "số sai" (sau khi bot hỏi xác nhận) | Lead | Hỏi phần cần sửa; chưa nói "đã ghi nhận" |
| "rồi sao" (sau khi đã xác nhận) | Lead | Vẫn trả lời đã ghi nhận + sẽ liên hệ |
