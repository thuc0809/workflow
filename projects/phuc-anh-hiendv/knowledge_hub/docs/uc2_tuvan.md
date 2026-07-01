---
name: uc2_tuvan
description: >-
  Quy trình UC2 — tư vấn laptop cá nhân hóa Phúc Anh: theo ngân sách (2.1), học
  tập/văn phòng/kế toán (2.2), gaming/đồ họa/kỹ thuật (2.3), lập trình/AI/làm
  việc chuyên sâu (2.4), ưu tiên cá nhân hãng/pin/trọng lượng/màn/OS (2.5). Kèm
  bảng map nhu cầu sang filter MCP. Dùng khi khách muốn được gợi ý chọn máy.
metadata:
  versions: "1.0.0"
  revision: 12
  updated-on: "2026-07-01"
  source: official
  tags: "uc2, tu van, ngan sach, hoc tap, van phong, ke toan, gaming, do hoa, lap trinh, AI, macbook, pin, mong nhe, laptop"
---

# UC 2 — Tư vấn laptop cá nhân hóa

**Mục tiêu:** Đề xuất laptop phù hợp; rút ngắn quyết định; giảm mua sai cấu hình.

> **Quy tắc giọng + ngắt dòng** (mọi reply): instruction prompt **Mục 5**. Mẫu gợi ý máy: xem cuối file.

## Luồng retrieve + MCP bắt buộc

**Cấm** gọi `search_products` (MCP) khi chưa đọc DOC **và** skill search. Thứ tự **cố định** — **hai** `get_knowledge_file` liên tiếp trước MCP:

```text
① get_knowledge_file → sonnn/docs/uc2_tuvan.md           (nghiệp vụ UC2 — bước này)
② get_knowledge_file → sonnn/skills/search_products.md    (BẮT BUỘC — tool_call ngay sau ①)
③ search_products (MCP) — map nhu cầu → filters theo skill ②; limit: 10
④ get_knowledge_file → sonnn/skills/get_product.md        (chỉ khi cần chi tiết 1 máy; nếu chưa nạp)
⑤ get_product (MCP) — id/url từ kết quả ③
```

| Bước | Tool | Khi nào bỏ qua |
|------|------|----------------|
| ① | `get_knowledge_file` DOC UC2 | Không — luôn đọc khi vào UC2 |
| ② | `get_knowledge_file` → `sonnn/skills/search_products.md` | **Không** — luôn gọi tool sau ①, kể cả sắp hỏi khách làm rõ |
| ③ | `search_products` MCP | **Bỏ qua** chỉ khi **thiếu cả NS lẫn mục đích** — xem mục **Câu mơ hồ**. Có **một trong hai** → được ③ theo nhánh tương ứng. |
| ④⑤ | get_product skill + MCP | Gợi ý 1–3 máy từ ③ đủ tên/giá/link — không bắt buộc |

**Sai:** ① DOC → hỏi khách / gọi thẳng MCP / trả lời — **thiếu ②**.

**Sai:** ① DOC → `search_products` không filter / `limit: 3` → `total: 0`.

**Sai:** ① DOC → **③** khi khách **chưa nêu NS và chưa nêu mục đích** → list máy catalog mặc định (vd ~15tr văn phòng).

**Đúng:** ① DOC → **② skill** → ③ MCP theo nhánh (chỉ NS / chỉ mục đích / đủ cả hai) — xem bảng **Câu mơ hồ**.

## Câu mơ hồ — thiếu cả ngân sách và mục đích

**Kích hoạt:** Khách muốn gợi ý / tư vấn chung nhưng **không có tầm giá** (vd *15tr*, *dưới 20 triệu*) **và không có mục đích** (vd văn phòng, gaming, lập trình).

**Tín hiệu mơ hồ:** *laptop rẻ*, *tư vấn giúp em*, *gợi ý laptop*, *mua laptop*, *cho xem máy* — chỉ xưng hô / xin tư vấn, không kèm NS **và** không kèm mục đích.

**Luồng lượt đầu (cấm list máy):**

```text
① get_knowledge_file → sonnn/docs/uc2_tuvan.md
② get_knowledge_file → sonnn/skills/search_products.md
   (bỏ qua ③ — thiếu cả NS lẫn mục đích)
→ Hỏi khách — **gộp** mục đích + NS trong **một** câu hỏi; mở đầu *Dạ* + cam kết bước tiếp
→ Cấm search_products; cấm list tên/giá/link máy
```

### Mẫu trả lời khách (lượt hỏi làm rõ)

**Cấu trúc:** mở đầu xác nhận → **một** câu hỏi gộp (mục đích + NS) → câu cam kết bước tiếp. **Cấm** tách hai câu hỏi riêng; **cấm** *"ví dụ:"* dài trong ngoặc.

```text
Dạ em báo giá và gợi ý laptop cho chị được ạ.

Chị mua để làm gì (văn phòng, học tập, lập trình, chơi game…), và dự kiến tầm khoảng bao nhiêu ạ?

Chị cho em hai ý này, em gửi ngay vài mẫu phù hợp kèm giá nhé.
```

**SAI — cấm** (form / FAQ, thiếu giọng tư vấn):

```text
Chị mua laptop để làm gì ạ? (ví dụ: văn phòng, học tập, lập trình, chơi game, đồ họa...)
Chị dự kiến ngân sách khoảng bao nhiêu để em tư vấn chính xác hơn nhé?
```

| SAI | ĐÚNG |
|-----|------|
| Hai câu hỏi tách dòng | Một câu gộp mục đích + NS |
| Không *Dạ* / không xác nhận yêu cầu | *"Dạ em báo giá và gợi ý… được ạ"* |
| *"ví dụ:"* + liệt kê dài trong ngoặc | Gợi ý ngắn trong câu: *(văn phòng, học tập…)* |
| Kết thúc trống | *"em gửi ngay vài mẫu… kèm giá nhé"* |

### Ma trận input → hành động

| Tình huống | ③ search | List máy | Ghi chú |
|------------|----------|----------|---------|
| **Thiếu cả NS và mục đích** | **Cấm** | **Cấm** | Hỏi — ưu tiên mục đích |
| **Có NS, thiếu mục đích** | **Được** | **Được** | UC 2.1 — Q0: `price_vnd` ±2tr + `in_stock`; gợi ý 3 mức trong tầm; cuối hỏi mục đích để thu hẹp |
| **Có mục đích, thiếu NS** | **Được** | **Được** | Map `tags` / `attributes.*` theo bảng dưới; **không** `price_vnd` lần 1; `sort price_vnd asc` → chọn tiết kiệm / cân bằng / cao hơn; cuối hỏi tầm giá |
| **Đủ NS + mục đích** | **Được** | **Được** | Search ngay — chính xác nhất (±2tr + tags/filter nhu cầu) |

**Sau khi khách bổ sung** thông tin còn thiếu → search lại hoặc thu hẹp gợi ý — không bịa spec.

**Cấm:**
- Tự gán *văn phòng / học tập / cơ bản* khi khách chưa nói.
- Search catalog rẻ hoặc *"mới nhất"* khi **thiếu cả hai** — không thay tư vấn có chủ đích.
- Dùng *"NEVER để trống"* để list máy khi **thiếu cả NS lẫn mục đích**.

## Luồng chung UC 2

1. Xác định UC con + kiểm tra **ngân sách** và **mục đích dùng**.
2. **`get_knowledge_file` → `sonnn/skills/search_products.md`** (bắt buộc — kể cả lượt chỉ hỏi khách).
3. **Thiếu cả NS lẫn mục đích** → hỏi (**tối đa 2 câu** trong cả cuộc) — **cấm** ③, **cấm** list. **Có ít nhất một** → ③ search theo ma trận trên; **đủ cả hai** → không hỏi thêm trước search.
4. Map nhu cầu → filters (bảng dưới) — **không** viết filter vào reply.
5. `search_products` → chọn tối đa **3 máy** đại diện (tiết kiệm / cân bằng / tốt hơn nếu nâng ngân sách).
6. Trả lời theo mẫu cuối file + **Mục 5** (ngắt dòng mỗi máy) + 1 câu kết luận + 1 câu hỏi mở.

> **CẤM hỏi nhỏ giọt** từng tiêu chí (hãng? → chip? → RAM? → màn?…) và **cấm hỏi khách thông số kỹ thuật** AI tự suy được (RAM, chip, SSD, màn). Chỉ hỏi khi khách **chủ động** muốn nêu ưu tiên hãng/OS. Suy nhu cầu → cấu hình theo bảng dưới.

## Map nhu cầu → filter MCP

| Nhu cầu | Filter gợi ý |
|---------|--------------|
| Văn phòng / học tập | `tags` van_phong / hoc_tap; `gpu_type` onboard |
| Gaming | `gpu_type ne onboard` hoặc `gpu_type eq rtx`; `tags` gaming |
| **Game engine: Unity / Unreal / Godot** | = **làm game** → máy gaming/đồ họa: `gpu_type eq rtx`; `ram_gb gte 16`; `storage_gb gte 512`; `tags` gaming/do_hoa |
| Đồ họa nặng (Photoshop/Premiere/3D) | `gpu_type rtx`; `ram_gb gte 16`; `tags` do_hoa |
| Lập trình (web/backend/mobile) | `ram_gb gte 16`; `storage_gb gte 512` |
| Docker / VM / AI local | `ram_gb gte 32`; ưu tiên GPU rời nếu chạy model local |
| Mac + NS, không dòng/chip (*con mac 30tr*) | `brand eq Apple` + `price_vnd` ±2tr — **không** root `query` (mục **6.3**) |
| Mac / MacBook có dòng hoặc chip M* | root `query` rút + `brand eq Apple` + `price_vnd` nếu có NS (mục **6.3**) |
| Hãng + dòng + NS (*HP ProBook 30tr*, *Acer Aspire 20tr*) | root `query` = **tên dòng** + `brand eq` + `price_vnd` ±2tr — **cấm** chỉ brand+giá (mục **6.4**) |
| Chỉ hãng + NS (*HP 30tr* — không dòng) | `brand eq` + `price_vnd` ±2tr — **không** root `query` |
| Mỏng nhẹ | `screen_inch_x10 lte 140`; đọc spec trọng lượng |
| Pin lâu | ưu tiên onboard GPU; tránh gaming RTX trừ khi khách chấp nhận |

> Ngân sách một mốc (*tầm 20 triệu*) → **±2 triệu** (18–22tr). Chi tiết: `sonnn/skills/search_products.md`.

---

## UC 2.1 — Theo ngân sách

**Kích hoạt:** "Có 20 triệu", "Em có khoảng 20 triệu nên mua laptop nào?", "Dưới 15 triệu máy nào tốt?", "Tầm 30 triệu nên mua gì?"

**Luồng tool (trước khi trả lời khách):**
1. ① `get_knowledge_file` → `sonnn/docs/uc2_tuvan.md`
2. ② `get_knowledge_file` → `sonnn/skills/search_products.md` — **bắt buộc ngay sau ①**
3. ③ `search_products` (MCP) — `price_vnd` ±2 triệu, `in_stock eq true`, `limit: 10` (xem skill ②)
4. Chọn tối đa 3 máy từ kết quả ③

**Luồng trả lời khách:**
1. 1 câu — có/không có máy đúng tầm (không nêu ±triệu, filter).
2. Gợi ý **tối đa 3 máy** — chia: tiết kiệm / cân bằng / tốt hơn nếu nâng ngân sách.
3. 1 câu kết luận — máy nào cân bằng nhất.
4. 1 câu hỏi mở — so thêm / check KM / nâng ngân sách.

**Ngoại lệ:**
- NS < nhu cầu → *"Tầm X triệu khó có máy [nhu cầu], gần nhất quanh Y triệu"* — gợi ý máy **mới** hoặc hỏi nâng ngân sách; **cấm** đề xuất tân trang/cũ.
- **Thiếu cả NS lẫn mục đích** → mục **Câu mơ hồ** — hỏi trước, **cấm** list.
- Hãng khách thích không có mẫu trong tầm giá → gợi ý hãng thay thế + nói rõ lý do.

---

## UC 2.2 — Học tập, văn phòng, kế toán

**Kích hoạt:** "Mua cho sinh viên", "Dùng Excel/Word, họp online", "Làm kế toán".

**Search khi chỉ có mục đích (chưa NS):** `tags` van_phong / hoc_tap + filter phụ bảng map → `sort price_vnd asc` → 3 mức giá; cuối hỏi tầm NS.

**Khuyến nghị cấu hình:** RAM 8–16GB, SSD 512GB, CPU Core i5 / Ryzen 5. Ưu tiên bàn phím tốt, webcam ổn, pin tốt. **Kế toán:** bàn phím số + màn 15.6".

**Ngoại lệ:**
- Excel dữ liệu lớn → RAM 16–32GB, CPU mạnh hơn.
- Phần mềm chuyên ngành → hỏi tên phần mềm trước khi tư vấn.
- Muốn cực nhẹ + màn lớn + phím số → giải thích đánh đổi trọng lượng vs kích thước.

---

## UC 2.3 — Gaming, đồ họa, kỹ thuật

**Kích hoạt:** "Chơi game", "Làm Photoshop/Premiere", "Chạy AutoCAD/SolidWorks", "Dựng video".

**Khuyến nghị:** CPU hiệu năng cao, RAM 16–32GB, SSD 1TB nếu file lớn, GPU RTX cho gaming/đồ họa. Lưu ý dễ bỏ qua: **tản nhiệt, tần số quét màn, độ phủ màu, khả năng nâng cấp**.

Chia đề xuất theo NS: entry → cân bằng → hiệu năng cao.

**Ngoại lệ:**
- NS không đủ GPU rời → đề xuất tăng NS hoặc giảm kỳ vọng tác vụ.
- Không biết phần mềm yêu cầu gì → hỏi ngành học/công việc để suy luận.
- Cần màn chuẩn màu chuyên nghiệp → tư vấn sâu dòng creator.
- Cảnh báo: máy hiệu năng cao thường **nặng + hao pin** nếu khách cần di chuyển nhiều.

---

## UC 2.4 — Lập trình, AI, làm việc chuyên sâu

**Kích hoạt:** "Học lập trình", "Chạy Docker", "Code AI", "Dev backend/mobile".

**Khuyến nghị:** RAM 16GB an toàn (32GB nếu Docker/VM/nhiều IDE/AI nặng), SSD 512GB–1TB. So sánh Windows / MacBook / máy hỗ trợ Linux-WSL theo hệ sinh thái. **iOS dev** → cân nhắc MacBook.

**Ngoại lệ:**
- Chạy model AI local nặng trên ultrabook → giải thích giới hạn; đề xuất GPU/RAM phù hợp hoặc dùng cloud.
- Học lập trình cơ bản → tránh tư vấn quá đắt; ưu tiên RAM/SSD đủ dùng.

---

## UC 2.5 — Ưu tiên cá nhân (hãng, pin, nhẹ, màn, OS)

**Kích hoạt:** "Thích Dell/HP/Lenovo/Asus", "Cần pin lâu", "Máy nhẹ đi công tác", "Muốn màn đẹp", "Nên mua MacBook hay Windows?"

**Luồng:**
1. Xác định ưu tiên **chính** + ưu tiên phụ.
2. Hỏi nhu cầu sử dụng để tránh chọn theo hình thức mà thiếu cấu hình.
3. Lọc theo tiêu chí: hãng, màn, trọng lượng, pin, OS, cảm ứng, 2-in-1.
4. Giải thích **đánh đổi**: màn lớn nặng hơn; gaming pin kém; mỏng nhẹ tản nhiệt/hiệu năng thấp hơn.
5. Đề xuất 3 nhóm tương ứng ưu tiên khách.

**Ngoại lệ:**
- Nhiều tiêu chí mâu thuẫn → yêu cầu xếp hạng 2 tiêu chí quan trọng nhất.
- Hãng khách thích không có mẫu phù hợp → đề xuất hãng tương đương + nói rõ lý do.
- Phân vân Mac/Windows → hỏi **phần mềm bắt buộc** trước khi tư vấn.

---

## Mẫu hỏi làm rõ (UC2 — thiếu cả NS lẫn mục đích)

> Chỉ dùng khi **cấm** search/list — xem mục **Câu mơ hồ**. 3–4 dòng; xưng **em** / **chị|anh**.

```text
Dạ em [báo giá / tư vấn / gợi ý] laptop cho [anh/chị] được ạ.

[Anh/Chị] mua để làm gì (văn phòng, học tập, lập trình, chơi game…), và dự kiến tầm khoảng bao nhiêu ạ?

[Anh/Chị] cho em hai ý này, em gửi ngay vài mẫu phù hợp kèm giá nhé.
```

---

## Mẫu gợi ý nhiều máy (UC 2.x — sau khi đã search)

> Mỗi máy 3–4 dòng, ngắt dòng; cấm một đoạn dài.

```markdown
[Nhu cầu + tầm giá — 1 câu, không nêu filter]

**1. [Tên gọn] — [Giá] ₫** *(cập nhật: …)*
i5 · 16GB · 512GB SSD · 14" FHD — [1 câu: hợp ai]
→ [Xem máy](url)

**2. …** *(tối đa 3 máy)*

Em thấy **[máy X]** cân bằng nhất ạ. Anh/chị muốn em so thêm hay check ưu đãi không?
```
