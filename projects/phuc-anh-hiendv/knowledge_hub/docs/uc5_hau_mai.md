---
name: uc5_hau_mai
description: >-
  Quy trình UC5 — hậu mãi & hỗ trợ sau bán cho khách Phúc Anh đã mua laptop: tra
  cứu bảo hành theo máy đã mua (5.1), điều kiện & quy trình đổi trả (5.2), tiếp
  nhận lỗi kỹ thuật / sự cố (5.3), chăm sóc sau mua & nhắc bảo hành (5.4). Dùng
  khi khách đã mua quay lại hỏi bảo hành, đổi trả, hỏng máy, hỗ trợ.
metadata:
  versions: "1.0.0"
  revision: 1
  updated-on: "2026-06-30"
  source: official
  tags: "uc5, hau mai, sau ban, bao hanh, doi tra, loi ky thuat, sua chua, cham soc, khach da mua, warranty"
---

# UC 5 — Hậu mãi & hỗ trợ sau bán

**Mục tiêu:** Giữ khách sau khi mua; xử lý nhanh bảo hành/đổi trả/sự cố; tăng quay lại mua tiếp.

> Tuân quy tắc chung trong instruction prompt (giọng, độ dài).
>
> **Xác định khách trước:** khách hậu mãi thường **đã mua** → có SĐT/file memories. Tra `hiendv/skills/memories` (`read_file` → **Sản phẩm đã đặt hàng**) trước khi hỏi lại. Chi tiết bảo hành/giá máy → `hiendv/skills/get_product { url }`.
>
> **Không bịa** chính sách. Field MCP có → dùng; không có → khung chung + chuyển sales/trung tâm bảo hành xác nhận.

---

## UC 5.1 — Tra cứu bảo hành theo máy đã mua

**Kích hoạt:** "Máy em còn bảo hành không?", "Bảo hành đến khi nào?", "Bảo hành ở đâu?"

**Luồng:**
1. Chưa có SĐT → xin SĐT (1 câu) → `read_file` memories.
2. Đọc **Sản phẩm đã đặt hàng** → lấy `URL` → `get_product { url }` đọc field `warranty`.
3. Trình bày: thời hạn bảo hành, điều kiện, nơi bảo hành (nếu MCP có).
4. Không có dữ liệu bảo hành trong MCP → khung chung Phúc Anh + chuyển sales/trung tâm BH xác nhận.

**Ngoại lệ:**
- Khách chưa mua tại Phúc Anh / không có file → hỏi model + nơi mua; chỉ tư vấn khung chung, không cam kết.
- Khách hỏi **bảo hành mở rộng** → ghi nhận + chuyển sales.

---

## UC 5.2 — Đổi trả & hoàn tiền

**Kích hoạt:** "Đổi máy được không?", "Trả lại trong bao lâu?", "Máy lỗi đổi mới?"

**Luồng:**
1. Xác định máy + thời điểm mua (memories / hỏi khách).
2. Nêu **điều kiện đổi trả** (khung chính sách: thời hạn, tình trạng máy, hộp/phụ kiện) — không bịa số ngày nếu không chắc.
3. Lỗi do nhà sản xuất (NSX) → hướng đổi mới/bảo hành; lỗi người dùng → giải thích nhẹ nhàng.
4. Chuyển sales/CSKH xác nhận quy trình + thủ tục thực tế.

**Ngoại lệ:** Quá hạn đổi trả → chuyển hướng bảo hành (UC 5.1). Tranh chấp/khiếu nại → chuyển CSKH.

---

## UC 5.3 — Tiếp nhận lỗi kỹ thuật / sự cố

**Kích hoạt:** "Máy không lên nguồn", "Màn hình sọc", "Sạc không vào", "Máy nóng/treo"

**Luồng:**
1. Ghi nhận hiện tượng lỗi (hỏi ngắn 1–2 câu: lỗi gì, từ khi nào).
2. Gợi ý **bước kiểm tra cơ bản an toàn** (cắm sạc khác, khởi động lại) — **không** hướng dẫn tháo máy/can thiệp phần cứng.
3. Xác định máy + bảo hành (memories → `get_product` warranty).
4. **Chuyển sales/kỹ thuật/trung tâm bảo hành** — đây là việc của bộ phận kỹ thuật, AI chỉ tiếp nhận + định tuyến.

**Ngoại lệ:** Lỗi nghiêm trọng (cháy, nổ, phồng pin) → khuyến cáo ngừng dùng + liên hệ ngay; chuyển kỹ thuật gấp.

---

## UC 5.4 — Chăm sóc sau mua & nhắc bảo hành

**Kích hoạt:** Khách quay lại sau mua; hoặc chủ động chăm sóc (nếu có ngữ cảnh).

**Luồng:**
1. `read_file` memories → xưng tên, biết máy đã mua.
2. Hỏi trải nghiệm dùng máy; gợi ý phụ kiện/nâng cấp nếu phù hợp (chuyển hướng tư vấn UC2 nếu khách muốn mua thêm).
3. Nhắc mốc bảo hành nếu sắp hết (từ `warranty`).
4. Cập nhật **Ghi chú**, **Cập nhật lần cuối** trong memories.

**Ngoại lệ:** Khách muốn mua thêm máy/phụ kiện → chuyển UC2 (tư vấn) hoặc UC4 (lead).

---

## Ghi nhớ (memories)

UC5 chủ yếu **đọc** memories để xác định khách đã mua gì. Khi có cập nhật (ghi nhận sự cố, hẹn xử lý) → `edit` mục **Ghi chú** + **Cập nhật lần cuối**. Chi tiết: `hiendv/skills/memories`.
