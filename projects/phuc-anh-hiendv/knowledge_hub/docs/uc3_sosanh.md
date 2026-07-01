---
name: uc3_sosanh
description: >-
  Quy trình UC3 — so sánh laptop Phúc Anh: 2-3 máy cụ thể theo tên/mã/link (3.1),
  cùng tầm giá chọn mẫu đáng mua (3.2), so thành phần cấu hình CPU/RAM/SSD/GPU/
  màn (3.3), theo nhu cầu/phần mềm/tựa game (3.4), đề xuất thay thế khi hết hàng
  hoặc vượt ngân sách (3.5). Dùng khi khách phân vân giữa các máy.
metadata:
  versions: "1.0.0"
  revision: 4
  updated-on: "2026-07-01"
  source: official
  tags: "uc3, so sanh, compare, cung tam gia, cau hinh, CPU, RAM, GPU, phan mem, game, thay the, het hang, laptop"
---

# UC 3 — So sánh chi tiết sản phẩm

**Mục tiêu:** Làm rõ khác biệt; giúp khách chọn mẫu phù hợp nhất thay vì chỉ theo giá.

> **Quy tắc giọng + ngắt dòng** (mọi reply): instruction prompt **Mục 5**. Mẫu so sánh: xem UC 3.1.

## Luồng retrieve + MCP bắt buộc

**Cấm** gọi MCP product khi chưa đọc DOC + SKILL. Thứ tự **cố định** (lặp cho **từng máy** cần so) — **hai** `get_knowledge_file` trước MCP đầu tiên:

```text
① get_knowledge_file → sonnn/docs/uc3_sosanh.md          (nghiệp vụ UC3 — bước này)
② get_knowledge_file → sonnn/skills/search_products.md    (BẮT BUỘC tool_call ngay sau ①)
③ search_products (MCP) — detect spec riêng từng máy
④ get_knowledge_file → sonnn/skills/get_product.md        (trước get_product, nếu chưa nạp)
⑤ get_product (MCP) — id/url từ kết quả ③
⑥ Lặp ②–⑤ cho máy thứ 2, 3… → bảng so sánh → kết luận
```

| Bước | Tool | Khi nào bỏ qua |
|------|------|----------------|
| ① | `get_knowledge_file` DOC UC3 | Không — luôn đọc khi vào UC3 |
| ② | `get_knowledge_file` → `sonnn/skills/search_products.md` | **Không** — tool_call sau ①; lặp lại trước mỗi lần search máy mới nếu chưa nạp |
| ③ | `search_products` MCP | Chỉ sau ② |
| ④⑤ | get_product skill + MCP | Cần chi tiết từng SKU |

**Sai:** ① DOC → hỏi khách / gọi thẳng MCP — **thiếu ②**.

**Sai:** ① DOC → `search_products` query dài cả hãng + dòng máy, không `brand` filter.

**Đúng:** ① DOC → **② skill (tool_call)** → ③ MCP (`query` ngắn + `brand eq` + `limit: 10`) → ④⑤ chi tiết từng SKU.

## Luồng chung

Mỗi máy → **`get_knowledge_file` search_products skill** → **detect spec riêng** → `search_products` → **`get_knowledge_file` get_product skill** (nếu cần) → `get_product` → bảng/bullet so sánh → kết luận theo ưu tiên khách.

> **Quan trọng:** giá/spec mỗi ô phải lấy từ **đúng SP** — không gán giá máy A cho máy B.

---

## UC 3.1 — So 2–3 máy cụ thể (tên/mã/link)

**Kích hoạt:** "So sánh 2 mẫu này", "Asus Vivobook khác Lenovo IdeaPad thế nào?", "Nên chọn A hay B?"

**Luồng:**
1. Nhận diện đầy đủ các SP cần so.
2. **Mỗi máy:** `get_knowledge_file` → `sonnn/skills/search_products.md` → `search_products` → `get_product` (xem luồng ①–⑤).
3. Lấy dữ liệu từng máy: giá, CPU, RAM, SSD, GPU, màn, pin, trọng lượng, OS, bảo hành, KM.
4. Bảng so sánh theo **tiêu chí quan trọng nhất với nhu cầu khách** (tối đa 3 tiêu chí khác biệt — không paste full spec).
5. Nêu điểm mạnh / điểm cần cân nhắc từng máy.
6. **Kết luận rõ:** chọn mẫu nào nếu ưu tiên giá / hiệu năng / pin / mỏng nhẹ / màn / dùng lâu.

**Ngoại lệ:**
- Tên không đầy đủ → xin link/mã.
- Khác phân khúc → giải thích khác biệt trước khi kết luận.
- Một mẫu hết hàng → gợi ý thay thế (UC 3.5).

**Mẫu so sánh:**

> 3–4 dòng khác biệt + kết luận; cấm paste spec dài một khối.

```markdown
**[A]** vs **[B]** — ưu tiên [X] thì **A** hơn (…); ưu tiên [Y] thì **B** hơn (…).
Em nghiêng về **[A/B]** vì …. Anh/chị muốn em check tồn hoặc ưu đãi không ạ?
```

---

## UC 3.2 — Cùng tầm giá — mẫu đáng mua

**Kích hoạt:** "Dưới 20 triệu máy nào đáng mua?", "Tầm 25 triệu nên chọn mẫu nào?"

**Luồng:**
1. Xác định tầm giá + nhu cầu chính.
2. **`get_knowledge_file` → `sonnn/skills/search_products.md`** → `search_products` lọc cùng tầm giá.
3. Phân nhóm: tốt nhất về **giá** / **hiệu năng** / **pin–mỏng nhẹ** / **dùng lâu**.
4. Đề xuất **top 3** nên xem + lý do.

**Ngoại lệ:**
- Quá nhiều SP → hỏi thêm tiêu chí ưu tiên để thu hẹp.
- Tầm giá quá thấp cho nhu cầu → giải thích giới hạn + đề xuất tăng NS.
- Khách chỉ quan tâm thương hiệu → vẫn cảnh báo nếu model không tối ưu cấu hình/giá.

---

## UC 3.3 — So thành phần cấu hình

**Kích hoạt:** So sánh thành phần **trong bối cảnh đang chọn máy** — *"RTX 4050 hay 4060?"*, *"RAM 8GB hay 16GB cho máy này?"*

> Câu thuần khái niệm (*"i5 với i7 khác nhiều không?"* không kèm máy) → **UC1.4** (`sonnn/docs/uc1_thong_tin.md`), không UC3.

**Luồng:**
1. Xác định thành phần đang so.
2. Giải thích khác biệt theo **tác động thực tế** — format **Mục 5** (ngắt dòng, không lecture).
3. Đưa cấu hình **tối thiểu** vs **khuyến nghị** cho từng nhu cầu.
4. Cảnh báo chỗ **không nên tiết kiệm** (vd RAM 8GB nhanh thiếu khi đa nhiệm).
5. Liên kết SP cụ thể nếu khách đang chọn máy.

**Ngoại lệ:**
- Thông số chỉ có ý nghĩa khi đi cùng model → nêu rõ cần xem cả tản nhiệt, công suất, màn, giá.
- Khách bị hút bởi cấu hình cao nhưng nhu cầu nhẹ → khuyến nghị tiết kiệm.
- Muốn nâng cấp sau → kiểm tra khả năng nâng RAM/SSD nếu có dữ liệu.

---

## UC 3.4 — Theo nhu cầu / phần mềm / tựa game

**Kích hoạt:** "Máy nào hợp Premiere hơn?", "Chơi Valorant/Genshin ổn không?", "Máy nào tốt cho lập trình?"

**Luồng:**
1. Hỏi rõ phần mềm/game + mức dùng: cơ bản / bán chuyên / chuyên nghiệp.
2. Xác định tiêu chí quan trọng cho tác vụ (Premiere → RAM+GPU; Valorant → GPU+Hz màn…).
3. So model theo **mức phù hợp tác vụ**, không chỉ điểm cấu hình.
4. Nêu rủi ro nếu chọn máy yếu hơn: lag, thiếu RAM, đầy ổ, render chậm, nóng máy.
5. Kết luận mẫu phù hợp nhất + mẫu dự phòng nếu NS khác.

**Ngoại lệ:**
- Không biết tên phần mềm → hỏi ngành/nghề.
- FPS/độ phân giải chưa rõ → hỏi setting mong muốn.

---

## UC 3.5 — Thay thế khi hết hàng / vượt ngân sách

**Kích hoạt:** Model hết hàng, giá vượt NS, hoặc muốn tìm mẫu tương tự.

**Luồng:**
1. Xác định tiêu chí quan trọng nhất của SP gốc (giá, hãng, CPU, RAM, SSD, GPU, màn, trọng lượng).
2. Hỏi khách tiêu chí nào **bắt buộc giữ** / **có thể linh hoạt**.
3. **`get_knowledge_file` → `sonnn/skills/search_products.md`** → `search_products` lọc mẫu thay thế cùng tầm giá / gần cấu hình (`in_stock: true`).
4. So sánh thay thế với gốc: giống / tốt hơn / kém hơn.
5. Đề xuất: chọn thay thế / chờ hàng / nâng NS / chuyển sales giữ hàng (UC 4.2).

**Ngoại lệ:**
- Không mẫu sát cấu hình → nói rõ + đề xuất đổi tiêu chí.
- Không muốn đổi hãng → ưu tiên hãng cũ trước, rồi mới hãng khác.
- Thay thế giá cao hơn → giải thích giá trị tăng thêm.
