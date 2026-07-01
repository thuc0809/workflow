# Workflow: Phúc Anh sonnn — Laptop Advisor (1 Agent + Knowledge Hub)

> **Mục tiêu:** Chatbot tư vấn laptop Phúc Anh — phủ 5 UC (thông tin, tư vấn, so sánh, ghi nhận lead, hậu mãi) bằng **1 Agent** tra cứu realtime qua **MCP `products`** + ghi nhớ khách theo SĐT (**memories/LTM**), tri thức nghiệp vụ tách vào **Knowledge Hub**.

> **Phương án & lý do chọn:** xem [summarize.md](summarize.md).

---

## Vì sao chỉ 1 Agent

Tri thức 5 UC **không** nhồi vào instruction prompt và **không** tách thành nhiều agent. Thay vào đó:

- Mỗi UC = **1 DOC** trong Knowledge Hub (`sonnn/docs/uc*.md`).
- Cách gọi MCP + ghi nhớ khách = **SKILL** (`sonnn/skills/*.md`).
- Agent bật **Skill Retrieval** → tự tra đúng DOC/SKILL theo ngữ cảnh câu hỏi → không cần Supervisor route.

Sửa nghiệp vụ 1 UC = sửa 1 DOC, **không đụng** workflow.

---

## Sơ đồ workflow

```mermaid
flowchart LR
    Start --> Agent --> Answer
    Agent -.skill retrieval.-> KH[(Knowledge Hub<br/>5 DOC · 3 SKILL)]
    Agent -.query.-> MCP[(MCP products)]
    Agent -.read/write.-> MEM[(memories<br/>customers/SĐT)]
```

**Luồng:** User hỏi → Agent (retrieve DOC/SKILL + gọi MCP + ghi nhớ khách) → Answer.

---

## Danh sách node (3)

| # | Label | Catalog | Ghi chú |
|---|-------|---------|---------|
| 1 | Start | [start.md](../../nodes/start.md) | Entry — 1 field `user_query` |
| 2 | Agent | [agent.md](../../nodes/agent.md) | Deep Agent + Skill Retrieval + MCP `products` + LTM/memories |
| 3 | Answer | [answer.md](../../nodes/answer.md) | Exit |

---

## Kết nối trên canvas

```
Start → Agent → Answer
```

- **Agent** nhận `Start/user_query` — **không** nối Knowledge Retrieval upstream (dùng MCP + Skill Retrieval thay thế).

---

## MCP, Knowledge Hub

### MCP server: `products`

```json
{
  "mcpServers": {
    "products": {
      "url": "http://chat-mcp.dev.k8s.bizfly.internal/products",
      "headers": { "Authorization": "Bearer S$QCVCNAIFQ13sdOS*$fca2313d" }
    }
  }
}
```

| Tool (giả định theo pattern catalog) | Mục đích |
|------|----------|
| `list_categories` | Liệt kê category |
| `get_category_schema` | Schema field `laptop` (lần đầu session) |
| `search_products` | Tìm laptop theo filter/query |
| `get_product` | Chi tiết SP theo `id` / `url` |

> ⚠️ **Cần xác nhận tool thực tế** của endpoint `products`. Nếu tên/tham số khác → cập nhật SKILL [search_products.md](knowledge_hub/skills/search_products.md), [get_product.md](knowledge_hub/skills/get_product.md).

### Tools memories (LTM file) — UC4 + UC5

| Tool | Mục đích |
|------|----------|
| `read_file` | Đọc `/memories/customers/{SĐT}.txt` — **luôn** trước khi ghi |
| `write_file` | Tạo file memory mới (khách chưa có file) |
| `edit` | Merge cập nhật file đã tồn tại |

> Cách dùng: [knowledge_hub/skills/memories.md](knowledge_hub/skills/memories.md).

### Knowledge Hub (team `sonnn`)

> Quy tắc chung **luôn áp dụng** (giọng, zero hallucination, độ dài, định tuyến UC) nằm trong **instruction prompt** ([prompts/agent.txt](prompts/agent.txt)) — **không** để trong KH vì không cần retrieve chọn lọc. KH chỉ chứa tri thức tra theo ngữ cảnh.

| Path server | File repo | Loại |
|-------------|-----------|------|
| `sonnn/docs/uc1_thong_tin.md` | [knowledge_hub/docs/uc1_thong_tin.md](knowledge_hub/docs/uc1_thong_tin.md) | DOC |
| `sonnn/docs/uc2_tuvan.md` | [knowledge_hub/docs/uc2_tuvan.md](knowledge_hub/docs/uc2_tuvan.md) | DOC |
| `sonnn/docs/uc3_sosanh.md` | [knowledge_hub/docs/uc3_sosanh.md](knowledge_hub/docs/uc3_sosanh.md) | DOC |
| `sonnn/docs/uc4_lead.md` | [knowledge_hub/docs/uc4_lead.md](knowledge_hub/docs/uc4_lead.md) | DOC |
| `sonnn/docs/uc5_haumai.md` | [knowledge_hub/docs/uc5_haumai.md](knowledge_hub/docs/uc5_haumai.md) | DOC |
| `sonnn/skills/search_products.md` | [knowledge_hub/skills/search_products.md](knowledge_hub/skills/search_products.md) | SKILL |
| `sonnn/skills/get_product.md` | [knowledge_hub/skills/get_product.md](knowledge_hub/skills/get_product.md) | SKILL |
| `sonnn/skills/memories.md` | [knowledge_hub/skills/memories.md](knowledge_hub/skills/memories.md) | SKILL |

> "CPU mới nhất" (xếp hạng thế hệ CPU thủ công) nằm trong SKILL `search_products` mục 9 — không tách REF riêng.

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

model: GPT-4.1 Mini (default)   # cân nhắc GPT-4.1 cho định tuyến + retrieval ổn định hơn
transcription_model: GPT-4o Mini (Fast/Cheap)
strategy: Deep Agent (Most complex task)
enable_ltm: true             # ghi nhớ khách theo SĐT (UC4 lead, UC5 hậu mãi)
ltm_ingest: true
ltm_stm_analysis: false
skill_retrieval: true        # tự tra cứu Knowledge Hub theo ngữ cảnh
thinking_mode: OFF
instruction_prompt: |
  # Copy full từ prompts/agent.txt
input_query: /Start/user_query
max_iterations: 20

tools:
  - list_categories
  - get_category_schema
  - search_products
  - get_product
  - read_file       # memories
  - write_file      # memories
  - edit            # memories

advanced:
  inherit_messages: true        # giữ ngữ cảnh nhiều lượt (lead, so sánh tiếp)
  timeout_seconds: 300
  use_shared_thread: True       # khách trả lời "đúng/rồi" qua nhiều lượt (UC4)
```

> **Skill Retrieval:** **bật** — đây là cơ chế thay Supervisor. Agent tự tra `sonnn/docs/*.md` + `sonnn/skills/*.md`.
>
> **LTM:** **bật** + **Ingest** (ghi nhớ khách theo SĐT cho UC4/UC5); tắt **STM analysis**.
>
> **Tools:** gắn **7 tool** qua Advanced Options → Tools (nút **+**): 4 MCP product + 3 file memories (`read_file`, `write_file`, `edit`).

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

### Knowledge Hub → upload qua giao diện Quản lý Tri thức

Tạo từng tài liệu, chọn đúng **loại** (DOC / SKILL / REF), dán nội dung Markdown từ bảng **Knowledge Hub** ở trên. Hệ thống tự đọc frontmatter để đánh chỉ mục.

### MCP → cấu hình server

Kết nối MCP server **`products`**; gắn 4 tool vào Agent.

---

## Quy tắc trả lời (tóm tắt — chi tiết trong Knowledge Hub)

1. **Quy tắc chung** (giọng, zero hallucination, độ dài, định tuyến UC) — nằm sẵn trong instruction prompt, áp dụng mọi lượt.
2. **SEARCH RULE** — trước mỗi `search_products` tra `sonnn/skills/search_products.md` (detect spec → filters → search).
3. **Luôn gợi ý SP** — UC1/2/3 sau khi **đủ điều kiện search** (UC2: có **NS hoặc mục đích**; thiếu **cả hai** → hỏi trước, cấm list) phải có **1–3 laptop**; `total: 0` → fallback, **cấm** trả lời trống.
4. **ZERO HALLUCINATION** — chỉ nói SP từ MCP.
5. **Giọng tư vấn viên** — xưng **em** / **bên em**; khách **anh/chị**; cấm catalog/MCP/filter/fallback.
6. **UC4 Lead** — không search SP mới; thu liên hệ + ghi memories + tóm tắt cho sales; không ép SĐT.
7. **UC5 Hậu mãi** — đọc memories (máy đã mua) → `get_product` bảo hành; lỗi/đổi trả → chuyển sales/kỹ thuật.
8. **Memories** — có SĐT → `read_file` trước, `edit`/`write_file`; với khách chỉ nói *"em ghi nhận"* (xem `sonnn/skills/memories.md`).

---

## Checklist triển khai trên LangGraph Studio

- [ ] Upload Knowledge Hub: **5 DOC** (uc1–uc5) + **3 SKILL** (search/get/memories) (team `sonnn`)
- [ ] Kết nối MCP server `products`; xác nhận tên 4 tool
- [ ] Tạo **3 node**: Start → Agent → Answer
- [ ] Agent: **Deep Agent**, bật **Skill Retrieval**, **bật LTM + Ingest**
- [ ] Agent: paste **Instruction Prompt** từ [prompts/agent.txt](prompts/agent.txt)
- [ ] Agent: gắn **7 tool** (4 MCP product + `read_file`/`write_file`/`edit`); `max_iterations` = **20**; `use_shared_thread: True`
- [ ] Answer: chèn output Agent
- [ ] Chạy [test-checklist.md](test-checklist.md)

---

## Ví dụ hội thoại

| User nói | UC | Kỳ vọng |
|----------|----|---------|
| "Dell Pro 14 Essential PV14250 cấu hình gì?" | 1.1 | retrieve uc1 + search skill → `get_product` → spec gọn + link |
| Paste link MacBook Air M5 Sky Blue + hỏi chi tiết | 1.1 | uc1 nhánh A → `get_product { url }` — **không** search |
| "Em có 20 triệu, học lập trình" | 2.4 | retrieve uc2 + search skill → 1–3 SP + giá + link; xưng em |
| "So sánh Asus Vivobook và Lenovo IdeaPad" | 3.1 | retrieve uc3 → 2 lần search/get → bảng so sánh + kết luận |
| "Gọi lại giúp em, Nam 0901234567, muốn mua Dell" | 4.1 | retrieve uc4 → `read_file` → ghi memories + tóm tắt lead cho sales |
| "Lấy cho anh máy Dell Pro 14 Essential PV14250" | 4.1 | uc4 → memories — xin SĐT; **cấm** search/list |
| "Em lấy …71092351" (sau khi đã list) | 4.1b | uc4 — xác nhận chốt + xin SĐT; **cấm** get_product dump spec |
| "Tầm 10 triệu học văn phòng" | 2.1 | L1 `0` → L2; máy lệch NS → tư vấn trước (7.4), list khi khách đồng ý |
| "Máy em mua còn bảo hành không? 0901234567" | 5.1 | retrieve uc5 → `read_file` → `get_product { url }` đọc `warranty` |
