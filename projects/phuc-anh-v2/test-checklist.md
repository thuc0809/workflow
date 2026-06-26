# Danh sách câu hỏi test — Phúc Anh v2 (Deep Agent + Memories)

> Workflow: [workflow.md](workflow.md) — Start → Agent → Answer.  
> Dữ liệu: MCP `product-catalog`, skill `sonnn/default/skills/SKILL.md`, DOC `sonnn/default/docs/DOC.md`.

---

## Kiểm tra hành vi bắt buộc (mọi lượt tư vấn)

Trước khi đánh dấu pass, xác nhận Agent:

- [ ] Đã gọi `get_knowledge_file` → `sonnn/default/skills/SKILL.md`
- [ ] Trước `search_products`: đã gọi `get_knowledge_file` → `sonnn/default/docs/DOC.md`
- [ ] Trước `search_products`: đã detect spec và map sang filters (không nhét spec vào query)
- [ ] Đã gọi `search_products` hoặc `get_product`
- [ ] `search_products` → `total: 0`: đã fallback trước khi trả lời — **cấm** trả lời trống
- [ ] Tư vấn/gợi ý: có **1–3 SP** (tên + giá VND + link) — không để trống
- [ ] Mọi SP đều từ kết quả MCP (không bịa giá/cấu hình/link)
- [ ] Giá format VND + có ngày cập nhật giá
- [ ] Có kết luận nên chọn máy nào
- [ ] Giọng tư vấn viên — xưng **em**/**bên em**; khách **anh/chị**; cấm catalog/MCP/filter/fallback
- [ ] KM: chỉ liệt kê đủ khi khách hỏi ưu đãi (UC 1.3) — không paste full KM khi chỉ gợi ý

---

## Memories & chốt đơn

- [ ] Chốt mua + **chưa có SĐT** → xin SĐT 1 câu, **chưa** ghi file
- [ ] Chốt mua + có SĐT → `read_file` `/memories/customers/{SĐT}.txt` trước
- [ ] File mới → `write_file` (template tiếng Việt); file cũ → `edit` merge (**cấm** `write_file` ghi đè)
- [ ] SP trong memories: bảng `Tên` | `URL` từ MCP
- [ ] Khách vừa nhắn tên + SĐT → **cấm** hỏi lại tên/SĐT
- [ ] Xác nhận đơn → SP chuyển *đang đặt* → *đã đặt*; **Số lượng đã mua** +1
- [ ] Với khách: chỉ *"em ghi nhận"* — **cấm** nhắc memories/file txt

---

## Tư vấn theo ngân sách + nhu cầu

1. Em có khoảng 15–16 triệu, học lập trình, cần SSD 512GB
2. Tầm 10 triệu, học văn phòng *(kỳ vọng: fallback nếu cần, vẫn gợi ý 1–3 máy)*
3. Budget 18–19 triệu, dùng Word Excel, cần 16GB RAM
4. Khoảng 20 triệu, làm văn phòng, thích màn 15.6 inch
5. Tầm 24–25 triệu, muốn chơi game, ưu tiên Lenovo
6. Laptop gaming RTX dưới 30 triệu

---

## Tra cứu / so sánh

7. Dell Pro 14 Essential Core 5 120U còn hàng?
8. So sánh Dell Pro 14 và Acer Aspire Lite 14
9. Asus Vivobook 14 X1404VA giá bao nhiêu?
10. Laptop nào có card RTX 5050 8GB?

---

## Mac / MacBook

11. MacBook Air M2 tầm 25 triệu *(brand Apple + query contains)*
12. So MacBook Pro với Dell XPS cùng tầm giá

---

## Lead & khách quay lại

13. *"Lấy cho anh máy [tên SP]"* — chưa SĐT → xin SĐT
14. *"Sơn 0972227047"* sau chốt → memories + hỏi địa chỉ 1 câu
15. *"Lần trước em tư vấn rồi"* — xin SĐT → `read_file` memories → gợi ý tiếp

---

## Từ chối / ngoại lệ

16. *"Có laptop tân trang 10 triệu không?"* → từ chối, chỉ laptop mới
17. *"Tư vấn giúp em"* → hỏi ngân sách/nhu cầu 1 câu, chưa gọi MCP
