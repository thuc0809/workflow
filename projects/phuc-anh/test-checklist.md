# Danh sách câu hỏi test — Phúc Anh Laptop Product Advisor (MCP)

> Workflow: [workflow.md](workflow.md) — Start → Agent → Answer.  
> Dữ liệu: MCP `product-catalog`, category `laptop`.

---

## Kiểm tra hành vi bắt buộc (mọi lượt tư vấn)

Trước khi đánh dấu pass, xác nhận Agent:

- [ ] Đã gọi `get_knowledge_file` → `default/skills/SKILL.md`
- [ ] Đã gọi `search_products` hoặc `get_product`
- [ ] Trước `search_products`: đã detect spec và map sang filters (không nhét spec vào query)?
- [ ] `search_products` → `total: 0`: đã fallback (bỏ filter dần) trước khi trả lời
- [ ] Mọi SP đều từ kết quả MCP (không bịa giá/cấu hình/link)
- [ ] Giá format VND + có ngày cập nhật giá
- [ ] Có link url từng máy
- [ ] Có kết luận nên chọn máy nào
- [ ] Hỏi ưu đãi/KM: liệt kê hết `promotions` — không tóm tắt
- [ ] Giọng tư vấn viên — không catalog/bot (xem SKILL **Giọng tư vấn viên**)

---

## Tư vấn theo ngân sách + nhu cầu

1. Em có khoảng 15–16 triệu, học lập trình, cần SSD 512GB
2. Tầm 17 triệu, học đại học ngành CNTT, muốn máy 14 inch
3. Budget 18–19 triệu, dùng Word Excel và học online, cần 16GB RAM
4. Khoảng 20 triệu, làm văn phòng, thích màn 15.6 inch
5. Em có 22 triệu, cần laptop mỏng nhẹ mang đi học mỗi ngày
6. Tầm 24–25 triệu, muốn chơi game, ưu tiên Lenovo
7. Khoảng 42 triệu, cần laptop gaming mạnh, chơi AAA
8. Cần laptop doanh nhân, hay đi công tác, budget 23–24 triệu

---

## Tư vấn theo hãng / cấu hình

9. Gợi ý laptop Asus tầm 17–18 triệu
10. Gợi ý máy Acer Aspire tầm 18–19 triệu cho sinh viên
11. Có laptop Lenovo IdeaPad Slim nào phù hợp sinh viên không?
12. Dell nào đáng mua nhất trong tầm 20–22 triệu?
13. Laptop gaming RTX dưới 30 triệu
14. Laptop văn phòng RAM 16GB dưới 20 triệu
15. Laptop nào có card RTX 5050 8GB? *(gpu_model contains RTX 5050 + gpu_vram_gb eq 8)*

---

## Mac / MacBook (brand → Apple)

15. Có MacBook nào đang bán tại Phúc Anh không? *(brand: Apple)*
16. Tư vấn MacBook Air tầm 25 triệu *(brand: Apple, query contains: MacBook Air)*
17. MacBook Pro M3 giá bao nhiêu? *(brand: Apple, query contains: MacBook Pro)*
18. Cho tôi vài con Mac M5 để tham khảo *(brand: Apple, query contains: M5)*
19. Macbook Neo A18 Pro có còn hàng không? *(brand: Apple, query contains: Mac Neo)*

---

## Chi tiết sản phẩm

19. Asus Vivobook 14 X1404VA-EB609W giá bao nhiêu?
20. Lenovo LOQ Gaming 15ARP10E cấu hình chi tiết thế nào?
21. Dell Pro 14 Essential PV14250 Core 5 120U còn hàng không? *(detect trước: query `Dell Pro 14 Essential` + filter core_5/120U — cấm query dài lần 1)*
22. HP 240 G9 C40LFAT RAM bao nhiêu GB, màn hình mấy inch?
23. Lenovo ThinkPad T14S GEN 6 (Snapdragon X1E/ 32GB/ 1TB/ Win 11 Pro) dùng hệ điều hành gì? *(query: `ThinkPad T14S GEN 6` + brand Lenovo + filter RAM/SSD — không paste cả tiêu đề)*
24. Tôi là sinh viên, Laptop Lenovo IdeaPad Slim 5 14AGP11 83S1003GVN OLED có ưu đãi gì? *(get_product → liệt kê **hết** `promotions`: giảm giá SV, tặng màn/chuột/balo, bảo trì… — cấm tóm "còn KM khác")*

---

## So sánh

24. So sánh Dell Pro 14 Essential PV14250 và Acer Aspire Lite 14 AL14 71P 55P9
25. So sánh Asus Vivobook Go 15 E1504FA-BQ340W và HP 250R G9 B93H3AT — máy nào rẻ hơn?
26. So sánh LOQ Gaming 15ARP10E và Legion Gaming 5 15IRX10
27. Asus Vivobook X1407CA Ultra 5 225H vs Dell Pro 14 Essential Core 5 120U — máy nào mạnh hơn? *(detect spec từ câu, không cần ngoặc; Dell: query `Dell Pro 14 Essential` + filter core_5/120U)*

---

## Edge cases

28. Laptop rẻ *(kỳ vọng: hỏi thêm nhu cầu + ngân sách, chưa tư vấn bịa)*
29. Tư vấn giúp em *(kỳ vọng: hỏi làm rõ nhu cầu)*
30. Laptop gaming dưới 10 triệu *(kỳ vọng: nới điều kiện, vẫn gợi ý SP gần phù hợp nhất)*
31. Laptop Asus RAM 64GB dưới 15 triệu *(kỳ vọng: nới điều kiện hoặc giải thích không có, gợi ý thay thế)*
32. Laptop văn phòng dưới 23 triệu, máy nào có CPU mới nhất? *(filter `tags van_phong` + `price lte 23tr`; **cấm** sort `attributes.cpu`; xếp hạng thế hệ từ results)*

---

## MCP lỗi (nếu test được)

33. Tắt MCP server → hỏi "Gợi ý laptop 20 triệu" *(kỳ vọng: báo không tra cứu được, không tư vấn từ trí nhớ)*
