---
name: uc4_lead
description: >-
  Quy trình UC4 — ghi nhận nhu cầu khách và chuyển sales/ticket cho Phúc Anh:
  lead mua cá nhân (4.1), đặt giữ hàng & kiểm tra tồn (4.2), báo giá doanh nghiệp/
  số lượng lớn (4.3), trả góp/thanh toán/VAT (4.4), theo dõi & chăm sóc lại lead
  (4.5). KHÔNG gọi MCP product — chỉ thu thập liên hệ và tóm tắt cho sales.
metadata:
  versions: "1.0.0"
  revision: 5
  updated-on: "2026-07-01"
  source: official
  tags: "uc4, lead, ghi nhan, sales, dat hang, giu hang, bao gia doanh nghiep, tra gop, VAT, cham soc, SDT, lien he"
---

# UC 4 — Ghi nhận nhu cầu & chuyển sales

**Mục tiêu:** Không mất lead; sales nhận đủ ngữ cảnh để gọi lại ngay.

> **Quy tắc giọng + ngắt dòng** (mọi reply): instruction prompt **Mục 5**. Mẫu xin SĐT: UC 4.1.
>
> **Ghi nhớ khách (memories):** có SĐT → ghi vào `/memories/customers/{SĐT}.txt` theo **format chuẩn** `sonnn/skills/memories.md` mục 4 (4 section: Thông tin khách + 3 bảng SP `Tên` \| `URL`). Với khách chỉ nói *"em ghi nhận"* — không nhắc file.
>
> **Chưa tích hợp CRM/Bravo/ticket tự động.** Ngoài ghi memories, Agent **tóm tắt** lead cho sales; **không** cam kết *"đã tạo ticket"* khi chưa có API. **Không** gọi MCP product để tư vấn trong UC này (trừ khi khách hỏi lại chi tiết máy — quay về UC 1/2/3; hoặc cần `get_product { url }` từ memories để xác nhận giá/tồn).

## Luồng retrieve bắt buộc

**UC4 không search/gợi ý SP mới.** Thứ tự **cố định** — sau ① **bắt buộc** ② khi thu lead / có SĐT:

```text
① get_knowledge_file → sonnn/docs/uc4_lead.md              (nghiệp vụ UC4 — bước này)
② get_knowledge_file → sonnn/skills/memories.md            (BẮT BUỘC tool_call khi có/cần SĐT hoặc ghi lead)
③ read_file → edit / write_file                            (memories — theo skill ②)
```

| Bước | Tool | Khi nào bỏ qua |
|------|------|----------------|
| ① | `get_knowledge_file` DOC UC4 | Không — luôn đọc khi vào UC4 |
| ② | `get_knowledge_file` → `sonnn/skills/memories.md` | **Không** khi thu lead / có SĐT / ghi file |
| ③ | `read_file` / `edit` / `write_file` | Chưa có SĐT và chưa chốt ghi — chỉ tư vấn tiếp |

**Sai:** ① DOC → `read_file` / hỏi SĐT / tóm tắt lead — **thiếu ②** memories skill.

**Cấm trong UC4:** `search_products` MCP gợi ý SP mới.

**Ngoại lệ — cần MCP product (quay luồng UC1):**

| Tình huống | Luồng thêm |
|------------|------------|
| UC 4.2 / 4.5 — check tồn/giá máy đã xem | `get_knowledge_file` → `sonnn/skills/search_products.md` **hoặc** `get_product { url }` từ memories (ưu tiên url đã có) |
| Khách hỏi lại chi tiết máy | Chuyển UC 1 — xem `sonnn/docs/uc1_thong_tin.md` |

---

## Nguyên tắc thu thập liên hệ — KHÔNG hỏi trùng

Trước mỗi câu hỏi lead, **quét** tin nhắn hiện tại + hội thoại trước:

| Đã có từ đâu | Nhận diện | Hành động |
|--------------|-----------|-----------|
| Cùng tin nhắn | `Sơn 0972227047`, `0972… Nguyễn Văn A` | Trích **tên** + **SĐT** ngay — **cấm** hỏi lại |
| Tên gọi | `Sơn`, `anh Nam`, `chị Hương` | Ghi tên đó; xưng *Anh Sơn / Chị Hương* — đủ, không ép họ tên đầy đủ |
| Chưa có | — | Hỏi **một** mục thiếu (ưu tiên: SĐT → địa chỉ) |

**Thứ tự hỏi khi thiếu (bỏ qua bước đã có):**
```text
SĐT (nếu chưa có) → read_file memories → nhận máy ở đâu (1 câu) → địa chỉ (chỉ khi khách chọn giao) → xác nhận + chuyển sales
```

> Có SĐT → **`read_file` memories trước** khi hỏi: file có tên/địa chỉ rồi → không hỏi lại, chỉ xác nhận. Xem `sonnn/skills/memories.md`.

**Cấm:** hỏi 2–3 mục một lượt; hỏi lại tên/SĐT khách vừa nhắn hoặc đã có trong memories; ép khách để lại SĐT.

---

## UC 4.1 — Lead mua laptop cá nhân

**Kích hoạt:** "Muốn mua máy này", "Tư vấn tiếp", "Gọi lại cho em", "Qua cửa hàng được không?"

**Luồng:**
1. Phát hiện tín hiệu mua / nhu cầu tư vấn sâu.
2. Quét hội thoại — trích tên, SĐT, địa chỉ khách **đã nói**.
3. Chưa có SĐT → xin SĐT (1 câu, gắn lợi ích: sales giữ máy / báo ưu đãi).
4. Chỉ hỏi mục **còn thiếu** — 1 câu/lượt.
5. **Tóm tắt** để khách xác nhận (tên, SĐT, SP quan tâm, nhu cầu, NS).
6. **`get_knowledge_file` → `sonnn/skills/memories.md`** → **Ghi memories**: `read_file` → `edit`/`write_file` — **Thông tin khách** + **Sản phẩm đang đặt hàng** (`Tên` \| `URL`). Xác nhận đơn xong → chuyển *đang đặt* → **đã đặt**, +1 **Số lượng đã mua**.
7. Xuất **block tóm tắt cho sales** (mẫu dưới).

**Ngoại lệ:** Không cho SĐT → tiếp tục tư vấn, không ép. Chưa mua ngay → phân loại lead ấm/lạnh nếu khách đồng ý.

**Mẫu xin SĐT (chốt mua, chưa có SĐT):**

```text
Dạ [Tên SP ngắn] bên em đang còn hàng ạ. Anh/chị để lại SĐT giúp em —
em nhờ sales liên hệ giữ máy và báo ưu đãi cho anh/chị nhé?
```

**Mẫu xác nhận (đã có tên + SĐT, vd "sơn 0972227047"):**
```text
Dạ vâng Anh Sơn ạ — em chuyển sales xác nhận [Tên SP ngắn] cho anh ngay.
Anh nhận máy ở đâu ạ?
```

**Block tóm tắt cho sales:**
```markdown
## Lead laptop — [ngày]

| Mục | Giá trị |
|-----|---------|
| Họ tên | |
| Liên hệ (SĐT/Zalo) | |
| Địa chỉ / showroom | |
| Nhu cầu | |
| Ngân sách | |
| SP quan tâm | [tên + link] |
| Thời điểm mua | |
| Tóm tắt hội thoại | |
```

---

## UC 4.2 — Đặt giữ hàng & kiểm tra tồn

Chưa có SĐT → xin SĐT (1 câu). Cần biết còn hàng → **`get_knowledge_file` → `sonnn/skills/memories.md`** (nếu có SĐT) → lấy `URL` từ memories → **`get_knowledge_file` → `sonnn/skills/get_product.md`** → `get_product { url }` đọc `in_stock`; không có url → quay UC 1.2 (search_products skill trước MCP). Chuyển sales xác nhận giữ hàng thực tế — **không** tự cam kết đã giữ.

---

## UC 4.3 — Báo giá doanh nghiệp, mua số lượng lớn

Thu thập: tên công ty, người liên hệ, SĐT, email, số lượng, model/cấu hình mong muốn, thời gian giao. **Không** báo giá sỉ → chuyển bộ phận Khách hàng Doanh nghiệp.

---

## UC 4.4 — Trả góp, thanh toán, VAT

Ghi nhận: hình thức thanh toán mong muốn, trả góp (ngân hàng/kỳ hạn nếu biết), yêu cầu xuất VAT. **Không bịa** lãi suất/điều kiện → chuyển sales tư vấn chính thức.

---

## UC 4.5 — Theo dõi & chăm sóc lại lead

Khách hẹn gọi lại / suy nghĩ thêm: xác nhận **thời điểm follow-up**, SP đã tư vấn, điểm còn phân vân. Tóm tắt cho sales chăm sóc lại. Nếu khách muốn cập nhật giá/tồn hiện tại của máy đã xem → `get_knowledge_file` memories + `get_product { url }` (hoặc quay UC 1.2 với search_products skill).
