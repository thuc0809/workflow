# Danh sách câu hỏi test — Tư vấn sản phẩm Phúc Anh

> Sắp xếp theo **4 use case** trong [workflow.md](workflow.md).  
> Catalog: `data/products-sample.md` (40 SP).

---

## Use case 1 — Cung cấp thông tin (Info Agent)

### Giá, khuyến mãi, còn hàng

1. Laptop gaming nào đang giảm giá?
2. Lenovo LOQ Gaming 15ARP10E giá bao nhiêu, giảm mấy %?
3. Legion Gaming 5 15IRX10 giá bao nhiêu, còn hàng không?
4. Asus Vivobook 14 X1404VA-EB609W giá bao nhiêu?
5. Dell Pro 14 Essential PV14250 71092661 bao nhiêu tiền?
6. Apple Macbook Neo A18 Pro màu Xanh Indigo giá bao nhiêu?
7. Lenovo IdeaPad Slim 3 14ARP10 có đang khuyến mãi không?
8. Acer Aspire GO 14 AI AG14 72P 563L giảm giá bao nhiêu %?
9. HP 240 G9 C40LFAT còn hàng không?
10. Asus Vivobook S S14 S3407VA-LY146W giá khuyến mãi là bao nhiêu?

### Cấu hình, bảo hành một sản phẩm

11. Dell Pro 14 Essential PV14250 (Core 5 120U, 16GB) cấu hình chi tiết thế nào?
12. Asus Vivobook Go 15 E1504FA-BQ340W RAM bao nhiêu GB, màn hình mấy inch?
13. Acer Aspire Lite 14 AL14 71P 55P9 có vỏ nhôm không, bảo hành mấy năm?
14. Dell 15 DC15255 X9YM41 dùng CPU gì, ổ cứng bao nhiêu?
15. Lenovo IdeaPad Slim 3 16ARP10 màn hình bao nhiêu inch, có GPU rời không?
16. Asus ExpertBook P1403CVA-C3U08-50W có Win11 sẵn không?
17. Macbook Neo A18 Pro 8GB RAM cấu hình thế nào?
18. HP 15 fd1289TU C2CV8PA dùng chip Ultra mấy?

### Hãng, phân loại, chính sách

19. Phúc Anh đang bán những hãng laptop nào?
20. Có MacBook bán tại Phúc Anh không?
21. Laptop gaming khác laptop văn phòng thế nào?
22. Sinh viên IT thường nên chọn loại laptop nào?
23. Lenovo LOQ với Legion khác nhau chỗ nào?

### Câu chưa rõ — Supervisor thường chuyển Info

24. Có gì hot đang sale không?
25. Tư vấn giúp em
26. Laptop nào tốt?

---

## Use case 2 — Tư vấn cá nhân hóa (Consult Agent)

27. Em có khoảng 15–16 triệu, học lập trình, cần SSD 512GB
28. Tầm 17 triệu, học đại học ngành CNTT, muốn máy 14 inch
29. Budget 18–19 triệu, dùng Word Excel và học online, cần 16GB RAM
30. Khoảng 20 triệu, làm văn phòng, thích màn 15.6 inch
31. Em có 22 triệu, cần laptop mỏng nhẹ mang đi học mỗi ngày
32. Tầm 24–25 triệu, muốn chơi game, ưu tiên Lenovo
33. Khoảng 42 triệu, cần laptop gaming mạnh, chơi AAA
34. Cần laptop doanh nhân, hay đi công tác, budget 23–24 triệu
35. Gợi ý laptop Asus Vivobook tầm 17–18 triệu
36. Gợi ý máy Acer Aspire tầm 18–19 triệu cho sinh viên
37. Có laptop Lenovo IdeaPad Slim nào phù hợp sinh viên không?
38. Dell nào đáng mua nhất trong tầm 20–22 triệu?
39. Gợi ý laptop giúp em

---

## Use case 3 — So sánh sản phẩm (Compare Agent)

40. So sánh Dell Pro 14 Essential PV14250 (Core 5) và Acer Aspire Lite 14 AL14 71P 55P9
41. So sánh Asus Vivobook 14 X1404VA-EB609W và Dell Pro 14 Essential PV14250 71092661
42. So sánh Asus Vivobook Go 15 E1504FA-BQ340W và HP 250R G9 B93H3AT — máy nào rẻ hơn?
43. So sánh LOQ Gaming 15ARP10E và Legion Gaming 5 15IRX10
44. So sánh Lenovo IdeaPad Slim 3 14ARP10 và IdeaPad Slim 3 16ARP10
45. So sánh Asus Vivobook 14 M1405NAQ-LY011W (R7) và M1405NAQ-LY010W (R5)
46. So sánh Acer Aspire Lite 15 AL15-42P-R08M và Dell 15 DC5R5802W1
47. So sánh Macbook Neo A18 Pro Xanh Indigo và Blush — khác gì?
48. So sánh HP 240 G9 CC40M2AT và HP 240 G9 C40LFAT
49. So sánh Asus Vivobook S S14 S3407VA-LY146W và HP 14 ep1176TU C89ZQPA — máy nào phù hợp học IT hơn?

---

## Use case 4 — Ghi nhận yêu cầu khách (Lead Agent)

50. Gọi lại giúp em. Tên Hùng, SĐT 0987654321, muốn mua LOQ Gaming 15ARP10E
51. Em muốn đặt mua Dell Pro 14 Essential PV14250 (Core 5)
52. Tư vấn viên liên hệ giúp em qua 0909123456, em quan tâm Macbook Neo A18 Pro
53. Cho em xin báo giá Asus Vivobook S S14, SĐT em là 0918765432, tên Lan
54. Em muốn đặt mua laptop Acer Aspire GO 14 AI AG14 72P 563L

### Nhiều lượt — xác nhận (cần `use_shared_thread: True`)

55. *(sau khi bot tóm tắt + hỏi "có đúng không")* → **đúng**
56. *(sau xác nhận)* → **rồi sao**
57. *(sau khi bot tóm tắt + hỏi "có đúng không")* → **không, số điện thoại sai**
58. *(sau "không")* → **0877999888, số mới này nhé**
