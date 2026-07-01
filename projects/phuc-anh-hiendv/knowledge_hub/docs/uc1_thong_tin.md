---
name: uc1_thong_tin
description: >-
  Quy trình UC1 — cung cấp thông tin sản phẩm laptop Phúc Anh: tra cứu cấu hình
  theo tên/mã/link (1.1), giá bán & tồn kho (1.2), khuyến mãi/quà tặng/bảo hành
  (1.3), giải thích thuật ngữ & công nghệ (1.4) — i5 i7 Ryzen RAM SSD OLED RTX
  khác gì đủ không là gì, chính sách thanh toán/trả góp/giao hàng/VAT (1.5).
  Dùng khi khách hỏi thông tin hoặc giải thích khái niệm cấu hình, không phải
  gợi ý chọn máy theo ngân sách (UC2).
metadata:
  versions: "1.0.0"
  revision: 6
  updated-on: "2026-07-01"
  source: official
  tags: "uc1, thong tin san pham, cau hinh, gia, ton kho, khuyen mai, bao hanh, tra gop, thuat ngu, i5, i7, RAM, OLED, RTX, khac gi, du khong, laptop"
---

# UC 1 — Cung cấp thông tin sản phẩm

**Mục tiêu:** Khách nắm thông tin nhanh; giảm câu hỏi lặp cho sales.

> **Quy tắc giọng + ngắt dòng** (mọi reply, mọi UC): instruction prompt **Mục 5**. Mẫu UC 1.4: xem bên dưới.
> ZERO HALLUCINATION + MCP: `sonnn/skills/search_products.md`, `sonnn/skills/get_product.md`.

## Luồng retrieve + MCP bắt buộc

**Cấm** gọi MCP product khi chưa đọc đủ DOC + SKILL. Thứ tự **cố định**:

Hai nhánh — chọn theo input khách:

**A — Khách paste link `https://www.phucanh.vn/...html` (hoặc `url` từ memories):**

```text
① get_knowledge_file → sonnn/docs/uc1_thong_tin.md
② get_knowledge_file → sonnn/skills/search_products.md    (cổng agent — vẫn bắt buộc)
   (bỏ qua ③ — đã có url đầy đủ)
④ get_knowledge_file → sonnn/skills/get_product.md
⑤ get_product (MCP) { "url": "<link nguyên vẹn khách gửi>" }
```

**B — Chỉ có tên/mã, chưa có link:**

```text
① get_knowledge_file → sonnn/docs/uc1_thong_tin.md
② get_knowledge_file → sonnn/skills/search_products.md
③ search_products (MCP) — detect spec → query + filters theo skill ②
④ get_knowledge_file → sonnn/skills/get_product.md
⑤ get_product (MCP) — id/url từ kết quả ③
```

| Bước | Tool | Khi nào bỏ qua |
|------|------|----------------|
| ① | `get_knowledge_file` DOC UC1 | Không — luôn đọc khi vào UC1 |
| ② | `get_knowledge_file` search_products skill | **Không** — cổng agent trước mọi MCP product |
| ③ | `search_products` MCP | **Bỏ qua** khi khách/memories đã có **url** `phucanh.vn` hợp lệ |
| ④ | `get_knowledge_file` get_product skill | Skill Retrieval đã nạp sẵn nội dung ④ |
| ⑤ | `get_product` MCP | Luôn gọi — `url` từ khách/memories hoặc `id`/`url` từ ③ |

**Sai (thiếu bước ②):** đọc DOC UC1 → gọi thẳng `search_products` với `query: "Asus Vivobook X1407CA"`, `limit: 3` → `total: 0`.

**Sai (có link mà search thừa):** khách paste `https://www.phucanh.vn/laptop-apple-macbook-air-m5-....html` → parse slug vào `query`/`filters` thay vì `get_product { url }`.

**Đúng (có link):** ① → ② → ④ → ⑤ `get_product { url }` — **cấm** nhét cả URL vào `query` của `search_products`.

**Đúng (chỉ tên/mã):** ① → ② → ③ với `query: "X1407CA"` + `brand eq "Asus"` + `limit: 10` (xem skill mục UC1 + fallback 7.0) → ④⑤.

---

## Khách paste link phucanh.vn

**Kích hoạt:** Khách gửi URL dạng `https://www.phucanh.vn/<slug>.html` rồi hỏi cấu hình, giá, tồn, KM, bảo hành — thường kèm *"máy này"*, *"link này"*, *"cho em xem chi tiết"*.

**Nhận diện:** Chuỗi bắt đầu `http://` hoặc `https://`, host chứa `phucanh.vn`, kết thúc `.html` (hoặc path SP hợp lệ từ memories).

**Luồng (nhánh A):**
1. ①② như bảng trên.
2. **`get_knowledge_file` → `sonnn/skills/get_product.md`** → `get_product` với **toàn bộ URL** khách gửi — không cắt slug, không đổi query string.
3. Đọc field theo câu hỏi (UC 1.1 `attributes`; 1.2 `price_vnd` + `in_stock`; 1.3 `promotions` / `warranty`).
4. Trả lời + giữ nguyên `url` trong reply.

**Ví dụ MCP:**

```json
{
  "url": "https://www.phucanh.vn/laptop-apple-macbook-air-m5-10-core-cpu-8-core-gpu-16gb-512gb-ssd-13.6inch-sky-blue.html"
}
```

**Cấm:**
- `get_product { "id": "laptop-apple-macbook-air-m5-..." }` — slug URL **không** phải `id` MCP.
- `get_product` với tên máy parse từ slug.
- Gọi `search_products` khi URL đã đủ — trừ khi `get_product` lỗi (fallback).

**Fallback khi `get_product` lỗi / không tìm thấy:** ③ `search_products` — parse slug thành `query` ngắn + filters (xem `get_product` skill mục 1.1), `limit: 10` → chọn SKU khớp màu/cấu hình → `get_product { url }` từ kết quả. **Cấm** bịa spec khi MCP fail.

---

## UC 1.1 — Tra cứu cấu hình theo tên/mã/link

**Kích hoạt:** "Máy này cấu hình thế nào?", "RAM bao nhiêu?", "Có card rời không?"

**Luồng:**
1. Nhận diện SP: tên, mã SKU, **link Phúc Anh** (`phucanh.vn`).
2. **`get_knowledge_file` → `sonnn/skills/search_products.md`** (cổng ② — xem luồng nhánh A/B).
3. **Đã có url** (khách paste / memories) → nhánh **A**: `get_product.md` → `get_product { url }` — **không** `search_products`.
4. **Chưa có url** → nhánh **B**: detect spec → `search_products` (`query` ngắn + filters, `limit: 10`) → chọn SKU → `get_product`.
5. Chuẩn hóa spec **dễ hiểu** — không liệt kê khô cứng; giải thích phù hợp nhóm nhu cầu (học tập, gaming, đồ họa, lập trình…).
6. Gợi ý bước tiếp: so sánh (UC 3.1), tồn kho (UC 1.2), KM (UC 1.3).

**Ngoại lệ:**
- Không nhận diện được → xin link/mã đầy đủ.
- Thiếu thông số sâu (TGP GPU, độ phủ màu, khe nâng cấp) → nói phần chắc chắn + đề nghị sales/kỹ thuật xác nhận.
- Ảnh mờ/thiếu → trả lời phần biết + xin link kiểm tra chính xác.

**Đầu ra:** Cấu hình đủ, mức phù hợp, link, gợi ý bước tiếp.

---

## UC 1.2 — Giá bán & tồn kho

**Kích hoạt:** "Giá bao nhiêu?", "Còn hàng không?", "Showroom nào có?"

**Luồng:**
1. **`get_knowledge_file` → `sonnn/skills/search_products.md`** (cổng ②).
2. **Đã có url** `phucanh.vn` → nhánh **A**: `get_product { url }` trực tiếp. **Chưa có url** → nhánh **B**: `search_products` → chọn SKU → `get_product` bằng `id`/`url` từ kết quả. **Cấm** `get_product` với tên máy hoặc slug URL làm `id`.
3. Đọc `price_vnd`, `in_stock`, `url` → nêu giá + **ngày cập nhật**; báo **"bên em đang còn hàng"** / **"tạm hết"** — không dùng từ *in-stock*.
4. MCP chỉ có `in_stock` boolean → báo còn/hết; **không bịa** tồn từng showroom nếu không có data.
5. Hết hàng → chuyển UC 3.5 (mẫu thay thế, xem `sonnn/docs/uc3_sosanh.md`).

**Ngoại lệ:** Giá khác do KM → ưu tiên giá MCP + liệt kê `promotions` khi khách hỏi.

---

## UC 1.3 — Khuyến mãi, quà tặng, bảo hành

**Kích hoạt:** "Có khuyến mãi?", "Bảo hành bao lâu?", "Đổi trả thế nào?"

**Luồng:**
1. **`get_knowledge_file` → `sonnn/skills/search_products.md`** (cổng ②). **Đã có url** → bỏ `search_products`; **chưa có** → `search_products` xác định SP.
2. **`get_knowledge_file` → `sonnn/skills/get_product.md`** (nếu chưa nạp) → `get_product { url }` hoặc `{ id }`.
3. Liệt kê **đủ** từng mục `promotions` — **chỉ trong reply UC 1.3**, không nhét vào gợi ý máy ở UC 2.x. **Cấm** tóm tắt/bỏ sót mục.
4. Bảo hành/đổi trả từ field MCP (nếu có); không có → khung chính sách chung + sales xác nhận.

**Ngoại lệ:**
- KM hết hạn / không rõ điều kiện → sales xác nhận trước khi chốt.
- Nhiều chương trình đồng thời → nêu rõ cái nào cộng gộp / cần xác nhận.
- Chính sách đặc thù doanh nghiệp → chuyển UC 4.3.

---

## UC 1.4 — Giải thích thuật ngữ & công nghệ

**Kích hoạt:** "i5 với i7 khác gì?", "i5 với i7 khác nhiều không?", "RAM 8GB đủ không?", "OLED là gì?", "RTX là gì?"

> **Định tuyến:** Câu chỉ hỏi khái niệm/thuật ngữ (không kèm tên máy, không xin gợi ý mua) → **UC1.4**, **không** UC2. Không bắt buộc `search_products` nếu khách chỉ cần giải thích — gợi ý máy minh họa là tùy chọn sau khi hỏi nhu cầu.

**Luồng:**
1. Giải thích theo **tác động thực tế** (tốc độ, đa nhiệm, pin, game) — **không lecture dài**.
2. Format reply: **Mục 5** (ngắt dòng, 3–5 dòng + câu hỏi cuối).
3. Đưa cấu hình **tối thiểu** / **khuyến nghị** theo nhu cầu (hỏi 1 câu nếu chưa rõ).
4. Liên kết SP cụ thể: search theo nhu cầu → gợi ý 1–2 máy minh họa (không bắt buộc nếu khách chỉ hỏi khái niệm).

**Mẫu trả lời (UC 1.4 — giải thích thuật ngữ):**
```text
Dạ [khái niệm] em tóm gọn thế này ạ:

**[Mục A]** — [tác động thực tế ngắn].
**[Mục B]** — [tác động thực tế ngắn].

Anh/chị [câu hỏi làm rõ nhu cầu] ạ?
Em gợi ý máy minh họa nếu anh/chị cần nhé?
```

**Ngoại lệ:** Spec chỉ có ý nghĩa kèm model (tản nhiệt, TGP) → nêu rõ + gợi ý xem máy cụ thể.

> So sánh thành phần **khi đang chọn giữa 2 option trên máy cụ thể** (RTX 4050/4060, RAM 8/16GB) → UC 3.3.

---

## UC 1.5 — Thanh toán, trả góp, giao hàng, VAT

**Kích hoạt:** "Trả góp được không?", "Giao hàng mấy ngày?", "Xuất hóa đơn VAT?"

**Luồng:**
1. Trả lời khung chính sách Phúc Anh (nếu có dữ liệu).
2. **Không bịa** lãi suất / kỳ hạn → đề nghị sales (chuyển UC 4.4) xác nhận điều kiện chính thức.
3. Gắn với SP đang xem; khách sẵn sàng mua → gợi ý giữ hàng (UC 4.2).

**Ngoại lệ:** Yêu cầu VAT doanh nghiệp / số lượng lớn → UC 4.3.
