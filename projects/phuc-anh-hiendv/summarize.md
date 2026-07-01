# Phương án Workflow: Phúc Anh sonnn — AI Tư Vấn Laptop

> **Nguồn UC:** [Phân rã UC_Phúc Anh.md](../../Phân%20rã%20UC_Phúc%20Anh.md) — 4 UC cha gốc + **UC 5 Hậu mãi** (bổ sung)
> **Nguồn dữ liệu sản phẩm:** MCP server `products` (realtime)
> **Tri thức nghiệp vụ:** [knowledge_hub/](../../knowledge_hub/KNOWLEDGE_HUB.md) — project này dùng DOC (uc1–4) + SKILL (search/get)

---

## 1. Tóm tắt yêu cầu nghiệp vụ

| UC cha | Nội dung | Cần gì |
|--------|----------|--------|
| UC 1 — Thông tin sản phẩm | Tra cứu cấu hình, giá, tồn kho, KM, bảo hành, trả góp | Query MCP theo tên/mã/link |
| UC 2 — Tư vấn cá nhân hóa | Theo ngân sách, nhu cầu (học, gaming, lập trình, ưu tiên cá nhân) | Hỏi → lọc → gợi ý 2–3 SP |
| UC 3 — So sánh | 2–3 máy cụ thể, cùng tầm giá, theo cấu hình/tác vụ, thay thế hết hàng | Lấy nhiều SP → bảng so sánh |
| UC 4 — Ghi nhận lead | Thu liên hệ, đặt giữ hàng, báo giá DN, trả góp, chăm sóc lại | Ghi memories + tóm tắt cho sales |
| UC 5 — Hậu mãi (mới) | Bảo hành, đổi trả, lỗi kỹ thuật, chăm sóc sau mua | Đọc memories (máy đã mua) + `get_product` warranty |

---

## 2. Quyết định kiến trúc: **1 Agent + Knowledge Hub** (đã tối ưu)

> **Thay đổi so với bản nháp trước:** từ *Supervisor + 4 sub-agent (7 node)* → **1 Agent (3 node)**.

### Vì sao gộp được về 1 agent?

Knowledge Hub cho phép tách tri thức 5 UC ra thành **tài liệu DOC/SKILL độc lập**. Agent **tự tra cứu** (`skill_retrieval`) đúng tài liệu theo ngữ cảnh câu hỏi — **không cần Supervisor route** và **không cần mỗi UC một agent**.

| | Supervisor + 4 agent (cũ) | **1 Agent + Knowledge Hub (chọn)** |
|---|---|---|
| Số node | 7 | **3** |
| Logic mỗi UC nằm ở | Instruction prompt từng agent | **DOC trong Knowledge Hub** |
| Định tuyến UC | Supervisor (1 node + 1 prompt) | **Agent tự retrieve DOC** |
| Sửa nghiệp vụ 1 UC | Sửa prompt + redeploy | **Sửa 1 DOC, không đụng workflow** |
| Tune model/temp riêng từng UC | Có | Không (chấp nhận) |
| Rủi ro | Supervisor route sai nhánh | Agent retrieve sai DOC (giảm bằng tags tốt) |

**Kết luận:** dùng **1 Agent**. Tri thức 5 UC sống trong Knowledge Hub; agent điều hướng bằng retrieval thay vì bằng node.

### Sơ đồ

```
Start → Agent (skill_retrieval ON + MCP products) → Answer
```

```mermaid
flowchart LR
    Start --> Agent --> Answer
    Agent -.retrieve.-> KH[(Knowledge Hub<br/>DOC + SKILL)]
    Agent -.query.-> MCP[(MCP products)]
```

---

## 3. Danh sách node (3)

| # | Label | Type | Strategy | Ghi chú |
|---|-------|------|----------|---------|
| 1 | Start | `input` | — | 1 field `user_query` |
| 2 | Agent | `agent` | Deep Agent (Most complex task) | `skill_retrieval` ON, gắn MCP `products`, prompt mỏng |
| 3 | Answer | `answer` | — | Exit |

> Dùng **Deep Agent** vì 1 agent phải xử lý 4 luồng nghiệp vụ + retrieve tri thức + gọi MCP nhiều bước. Có thể hạ về **ReAct** nếu muốn nhẹ hơn — sẽ test.

---

## 4. Knowledge Hub — tri thức tách khỏi Agent

Team: `sonnn`. Cấu trúc đường dẫn `{team}/{loại}/{tên}`.

### DOC (nghiệp vụ — "cái gì / tại sao")

> **Quy tắc chung KHÔNG để trong KH.** Giọng tư vấn viên, ZERO HALLUCINATION, độ dài, định tuyến UC **luôn áp dụng mọi lượt** → nằm trong **instruction prompt** ([prompts/agent.txt](prompts/agent.txt)), không cần retrieve chọn lọc. KH chỉ chứa tri thức tra theo ngữ cảnh.

| Đường dẫn | Phủ UC | Nội dung |
|-----------|--------|----------|
| `sonnn/docs/uc1_thong_tin.md` | UC 1.1–1.5 | Quy trình tra cứu cấu hình, giá, tồn kho, KM, bảo hành, trả góp |
| `sonnn/docs/uc2_tuvan.md` | UC 2.1–2.5 | Tư vấn theo ngân sách + nhu cầu; khung hỏi tối thiểu; gợi ý 2–3 nhóm |
| `sonnn/docs/uc3_sosanh.md` | UC 3.1–3.5 | Lập bảng so sánh; so cùng tầm giá; thay thế khi hết hàng |
| `sonnn/docs/uc4_lead.md` | UC 4.1–4.5 | Ghi nhận lead + memories; tóm tắt cho sales; không ép SĐT |
| `sonnn/docs/uc5_haumai.md` | UC 5.1–5.4 | Hậu mãi: bảo hành, đổi trả, lỗi kỹ thuật, chăm sóc sau mua |

### SKILL (kỹ thuật — "làm như thế nào")

| Đường dẫn | Mô tả |
|-----------|-------|
| `sonnn/skills/search_products.md` | Cách gọi MCP `products` tìm laptop theo filter/query, đọc kết quả |
| `sonnn/skills/get_product.md` | Cách lấy chi tiết 1 SP theo id/url |
| `sonnn/skills/memories.md` | Ghi nhớ khách theo SĐT (read/write/edit file) — UC4 + UC5 |

> DOC trỏ sang SKILL ở bước cần thao tác (vd UC1 bước "tra cứu" → `sonnn/skills/search_products.md`).

---

## 5. MCP Server — nguồn dữ liệu sản phẩm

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

- Gắn vào **Agent**: UC1/2/3 dùng `search_products`/`get_product`; UC4 không search SP mới; UC5 dùng `get_product` (bảo hành) từ memories.
- **Ghi nhớ khách:** bật **LTM** + tools `read_file`/`write_file`/`edit` cho UC4 (lead) + UC5 (khách quay lại).
- **Cần xác nhận tool MCP thực tế** (search / get / filter?) trước khi chốt SKILL.

---

## 6. Quy tắc trả lời chung (nằm trong instruction prompt — áp dụng mọi lượt)

> Các quy tắc luôn áp dụng → đặt thẳng trong [prompts/agent.txt](prompts/agent.txt) thay vì KH (không cần retrieve chọn lọc, tránh tool call thừa mỗi lượt).

1. **ZERO HALLUCINATION** — chỉ dùng dữ liệu từ MCP; không bịa spec/giá/KM.
2. **Giọng tư vấn viên** — xưng *em / bên em*; khách *anh/chị*; không nhắc MCP/tool/DOC/retrieve với khách.
3. **Luôn có SP cụ thể** — UC1/2/3 kết thúc bằng tên SP + giá + link.
4. **Hỏi tối đa 1–2 câu** làm rõ trước khi đề xuất.
5. **UC4 Lead** — không ép để lại thông tin; tóm tắt + xác nhận trước khi chốt.

---

## 7. Danh sách file project

| File | Nội dung |
|------|----------|
| `workflow.md` | Cấu hình 3 node (YAML) + sơ đồ + checklist Studio |
| `prompts/agent.txt` | Instruction prompt: quy tắc chung (giọng, zero hallucination, độ dài) + định tuyến UC |
| `knowledge_hub/docs/uc1_thong_tin.md` | DOC UC1 — thông tin SP |
| `knowledge_hub/docs/uc2_tuvan.md` | DOC UC2 — tư vấn |
| `knowledge_hub/docs/uc3_sosanh.md` | DOC UC3 — so sánh |
| `knowledge_hub/docs/uc4_lead.md` | DOC UC4 — ghi nhận lead + memories |
| `knowledge_hub/docs/uc5_haumai.md` | DOC UC5 — hậu mãi (mới) |
| `knowledge_hub/skills/search_products.md` | SKILL gọi MCP search (+ CPU mới nhất, fallback) |
| `knowledge_hub/skills/get_product.md` | SKILL gọi MCP get chi tiết |
| `knowledge_hub/skills/memories.md` | SKILL ghi nhớ khách theo SĐT |
| `test-checklist.md` | Kịch bản test 5 UC + memories |

---

## 8. Cần xác nhận trước khi build

- [ ] **MCP tools** — endpoint `products` expose tool gì? (`search_products`, `get_product`, filter…) hay REST thuần?
- [x] **LTM / ghi nhớ khách theo SĐT** — **đã bật** (UC4 lead + UC5 hậu mãi)
- [ ] **UC4 Lead** — chỉ tóm tắt hội thoại, hay phải tạo lead/ticket trên CRM/Bravo?
- [ ] **Deep Agent vs ReAct** — chốt strategy cho Agent (đề xuất Deep Agent, test rồi hạ nếu được)
