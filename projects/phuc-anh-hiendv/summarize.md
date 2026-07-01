# Phương án Workflow: Phúc Anh sonnn — AI Tư Vấn Laptop

> **Nguồn UC:** [Phân rã UC_Phúc Anh.md](../../Phân%20rã%20UC_Phúc%20Anh.md) — 4 UC cha gốc + **UC 5 Hậu mãi** (bổ sung)
> **Nguồn dữ liệu sản phẩm:** MCP server `products` (realtime)
> **Tri thức nghiệp vụ:** [knowledge_hub/](../../knowledge_hub/KNOWLEDGE_HUB.md) — project này dùng DOC (uc1–4) + SKILL (search/get)
>
> **Nhật ký cập nhật:** mỗi lần chỉnh DOC/SKILL/prompt → ghi vào **[§9 Nhật ký thay đổi](#9-nhật-ký-thay-đổi-changelog)** bên dưới.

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

1. **ZERO HALLUCINATION** — chỉ dùng dữ liệu từ MCP; không bịa spec/giá/KM (kể cả *"~17tr"*, *GTX* khi `results: []`).
2. **Giọng tư vấn viên** — xưng *em / bên em*; khách *anh/chị*; không nhắc MCP/tool/DOC/retrieve với khách.
3. **SP từ MCP** — UC1/2/3 sau khi đủ điều kiện search → tên + giá + link; UC2 **thiếu cả NS lẫn mục đích** → hỏi trước, cấm list; `total: 0` → **bắt buộc** fallback L2/L3/L4 cùng lượt trước khi trả lời.
4. **Hỏi tối đa 1–2 câu** làm rõ (gộp mục đích + NS khi cả hai thiếu).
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
| `summarize.md` | Tóm tắt kiến trúc + **nhật ký thay đổi** (file này) |

---

## 8. Cần xác nhận trước khi build

- [ ] **MCP tools** — endpoint `products` expose tool gì? (`search_products`, `get_product`, filter…) hay REST thuần?
- [x] **LTM / ghi nhớ khách theo SĐT** — **đã bật** (UC4 lead + UC5 hậu mãi)
- [ ] **UC4 Lead** — chỉ tóm tắt hội thoại, hay phải tạo lead/ticket trên CRM/Bravo?
- [ ] **Deep Agent vs ReAct** — chốt strategy cho Agent (đề xuất Deep Agent, test rồi hạ nếu được)

---

## 9. Nhật ký thay đổi (changelog)

> Agent ghi mục mới **đầu bảng** sau mỗi lần chỉnh sửa project. Gồm: file, revision, tóm tắt *vì sao*, hành vi kỳ vọng.

### 2026-07-01 — UC1 link, UC2 mơ hồ, fallback 7.3/7.4, Mac query rút

| File | Rev | Thay đổi chính |
|------|-----|----------------|
| `knowledge_hub/docs/uc1_thong_tin.md` | 6 | Nhánh A/B: có URL `phucanh.vn` → `get_product { url }`, bỏ search; mục **Khách paste link** + ví dụ MacBook Air M5 |
| `knowledge_hub/skills/get_product.md` | 3 | Mục **1.1** paste link; fallback slug → `query` rút (`Air` + filters) |
| `knowledge_hub/docs/uc2_tuvan.md` | 10 | **Câu mơ hồ**: thiếu **cả** NS+mục đích → hỏi, cấm search/list; có **một trong hai** → được search; **Mẫu hỏi làm rõ** (Dạ + 1 câu gộp + cam kết gửi mẫu) |
| `knowledge_hub/skills/search_products.md` | 15 | **Quy tắc vàng** L1 `0` → cấm reply, bắt buộc L2–L4 cùng lượt; **7.4** chỉ khi có `results`, cấm bịa Y/spec; ví dụ gaming 15tr; **Mac 6.3** rút `query`: `Neo`/`Air`/`Pro`/`M3`… — **cấm** `Mac Neo`, `MacBook Air` |
| `prompts/agent.txt` | — | UC2 mơ hồ; `total:0` → nhiều MCP cùng lượt; few-shot Mac Neo; mẫu hỏi làm rõ |
| `test-checklist.md` | — | Link UC1; UC2 mơ hồ; gaming 15tr fallback; Mac Neo rẻ; Mac Air `query: "Air"` |
| `workflow.md` | — | Nguyên tắc SP + ví dụ paste link Mac |

**Hành vi kỳ vọng sau deploy:**

| Tình huống | Agent phải |
|------------|------------|
| Paste link Phúc Anh + hỏi chi tiết | `get_product { url }` — không search |
| Tư vấn chung (thiếu cả NS + mục đích) | Hỏi 3 dòng (mẫu uc2) — không MCP |
| *20tr nên mua gì* / *em học lập trình* | Search ngay (chỉ NS hoặc chỉ mục đích) |
| *15tr chơi game*, L1 `total:0` | L2 (10–20tr) → L3 (bỏ giá, giữ tag) — **cấm** bịa *17tr/GTX* |
| *Mac Neo rẻ* | `query: "Neo"` + `brand Apple` + sort giá — **cấm** `Mac Neo` |

**Lỗi thực tế đã sửa (root cause):**

1. Agent list catalog ~15tr khi chưa hỏi NS/mục đích → siết UC2 + mẫu reply.
2. Agent reply 7.4 sau 1 lần search `0` (bịa giá) → quy tắc vàng + điều kiện 7.4.
3. `query: "Mac Neo"` → `total:0` → rule rút `Neo`/`Air`/`Pro`.

**Việc tiếp theo (chưa làm):**

- [ ] Deploy KH + `agent.txt` lên Studio; test lại checklist UC2.3 gaming 15tr + Mac Neo.
- [ ] Cân nhắc model `GPT-4.1` (thay Mini) nếu agent vẫn skip fallback multi-step.
