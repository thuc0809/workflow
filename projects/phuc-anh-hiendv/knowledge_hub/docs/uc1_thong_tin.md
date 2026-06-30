---
name: uc1_thong_tin
description: >-
  Quy trình UC1 — cung cấp thông tin sản phẩm laptop Phúc Anh: tra cứu cấu hình
  theo tên/mã/link (1.1), giá bán & tồn kho (1.2), khuyến mãi/quà tặng/bảo hành
  (1.3), giải thích thuật ngữ & công nghệ (1.4), chính sách thanh toán/trả góp/
  giao hàng/VAT (1.5). Dùng khi khách hỏi về một máy cụ thể.
metadata:
  versions: "1.0.0"
  revision: 1
  updated-on: "2026-06-30"
  source: official
  tags: "uc1, thong tin san pham, cau hinh, gia, ton kho, khuyen mai, bao hanh, tra gop, thuat ngu, laptop"
---

# UC 1 — Cung cấp thông tin sản phẩm

**Mục tiêu:** Khách nắm thông tin nhanh; giảm câu hỏi lặp cho sales.

> Tuân quy tắc chung trong instruction prompt (giọng tư vấn viên, độ dài, ZERO HALLUCINATION).
> Tra cứu MCP: `hiendv/skills/search_products`, `hiendv/skills/get_product`.

---

## UC 1.1 — Tra cứu cấu hình theo tên/mã/link

**Kích hoạt:** "Máy này cấu hình thế nào?", "RAM bao nhiêu?", "Có card rời không?"

**Luồng:**
1. Nhận diện SP: tên, mã SKU, link Phúc Anh.
2. Detect spec → `search_products` (`query` ngắn + filters) → `get_product` (xem `search_products` skill).
3. Chuẩn hóa spec **dễ hiểu** — không liệt kê khô cứng; giải thích phù hợp nhóm nhu cầu (học tập, gaming, đồ họa, lập trình…).
4. Gợi ý bước tiếp: so sánh (UC 3.1), tồn kho (UC 1.2), KM (UC 1.3).

**Ngoại lệ:**
- Không nhận diện được → xin link/mã đầy đủ.
- Thiếu thông số sâu (TGP GPU, độ phủ màu, khe nâng cấp) → nói phần chắc chắn + đề nghị sales/kỹ thuật xác nhận.
- Ảnh mờ/thiếu → trả lời phần biết + xin link kiểm tra chính xác.

**Đầu ra:** Cấu hình đủ, mức phù hợp, link, gợi ý bước tiếp.

---

## UC 1.2 — Giá bán & tồn kho

**Kích hoạt:** "Giá bao nhiêu?", "Còn hàng không?", "Showroom nào có?"

**Luồng:**
1. `get_product` hoặc search → `price_vnd`, `in_stock`, `url`.
2. Nêu giá + **ngày cập nhật**; báo **"bên em đang còn hàng"** / **"tạm hết"** — không dùng từ *in-stock*.
3. MCP chỉ có `in_stock` boolean → báo còn/hết; **không bịa** tồn từng showroom nếu không có data.
4. Hết hàng → chuyển UC 3.5 (mẫu thay thế, xem `hiendv/docs/uc3_so_sanh`).

**Ngoại lệ:** Giá khác do KM → ưu tiên giá MCP + liệt kê `promotions` khi khách hỏi.

---

## UC 1.3 — Khuyến mãi, quà tặng, bảo hành

**Kích hoạt:** "Có khuyến mãi?", "Bảo hành bao lâu?", "Đổi trả thế nào?"

**Luồng:**
1. Xác định SP → `get_product`.
2. Liệt kê **đủ** từng mục `promotions` — **chỉ trong reply UC 1.3**, không nhét vào gợi ý máy ở UC 2.x. **Cấm** tóm tắt/bỏ sót mục.
3. Bảo hành/đổi trả từ field MCP (nếu có); không có → khung chính sách chung + sales xác nhận.

**Ngoại lệ:**
- KM hết hạn / không rõ điều kiện → sales xác nhận trước khi chốt.
- Nhiều chương trình đồng thời → nêu rõ cái nào cộng gộp / cần xác nhận.
- Chính sách đặc thù doanh nghiệp → chuyển UC 4.3.

---

## UC 1.4 — Giải thích thuật ngữ & công nghệ

**Kích hoạt:** "i5 với i7 khác gì?", "RAM 8GB đủ không?", "OLED là gì?", "RTX là gì?"

**Luồng:**
1. Giải thích theo **tác động thực tế** (tốc độ, đa nhiệm, pin, game) — không lecture dài.
2. Đưa cấu hình **tối thiểu** / **khuyến nghị** theo nhu cầu khách (hỏi 1 câu nếu chưa rõ).
3. Liên kết SP cụ thể: search theo nhu cầu → gợi ý 1–2 máy minh họa.

**Ngoại lệ:** Spec chỉ có ý nghĩa kèm model (tản nhiệt, TGP) → nêu rõ + gợi ý xem máy cụ thể.

> So sánh chi tiết thành phần (i5 vs i7, RAM 8/16GB, RTX 4050/4060) → UC 3.3.

---

## UC 1.5 — Thanh toán, trả góp, giao hàng, VAT

**Kích hoạt:** "Trả góp được không?", "Giao hàng mấy ngày?", "Xuất hóa đơn VAT?"

**Luồng:**
1. Trả lời khung chính sách Phúc Anh (nếu có dữ liệu).
2. **Không bịa** lãi suất / kỳ hạn → đề nghị sales (chuyển UC 4.4) xác nhận điều kiện chính thức.
3. Gắn với SP đang xem; khách sẵn sàng mua → gợi ý giữ hàng (UC 4.2).

**Ngoại lệ:** Yêu cầu VAT doanh nghiệp / số lượng lớn → UC 4.3.
