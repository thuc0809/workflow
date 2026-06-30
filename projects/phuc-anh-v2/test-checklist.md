# Danh sách câu hỏi test — Phúc Anh v2 (Deep Agent + Memories)

> Workflow: [workflow.md](workflow.md) — Start → Agent → Answer.  
> Dữ liệu: MCP `product-catalog`, skill `sonnn/default/skills/SKILL.md`, DOC `sonnn/default/docs/DOC.md`.  
> **Quy tắc sắp xếp:** trong mỗi nhóm / UC, câu **cụ thể** (SKU, URL, nhiều ràng buộc) trước → **mơ hồ** (thiếu ngữ cảnh, hỏi chung, phụ thuộc lượt trước) sau.

---

## Kiểm tra hành vi bắt buộc (mọi lượt tư vấn)

Trước khi đánh dấu pass, xác nhận Agent:

- [ ] Đã gọi `get_knowledge_file` → `sonnn/default/skills/SKILL.md`
- [ ] Trước `search_products`: đã gọi `get_knowledge_file` → `sonnn/default/docs/DOC.md`
- [ ] Trước `search_products`: đã detect spec và map sang filters (không nhét spec vào query)
- [ ] Đã gọi `search_products` hoặc `get_product`
- [ ] `search_products` → `total: 0`: đã fallback trước khi trả lời — **cấm** trả lời trống
- [ ] **UC 1.1:** 1 máy — spec từ MCP + link; `total > 1` → chọn 1 SKU hoặc hỏi; không gợi ý máy khác
- [ ] **UC 1.2 / 4.2:** giá + `updated_at` + tồn; `total > 3` cùng dòng → 3 bản + nhắc còn thêm (DOC §11.10)
- [ ] **UC 1.2 showroom:** hỏi cửa hàng → `get_product` → liệt kê `addresses` + `gg_map_link` từ MCP — **cấm** bịa địa chỉ
- [ ] **UC 2.x / 3.x có giá:** mỗi máy giá + `updated_at`; spec theo `product_id`
- [ ] Mọi SP đều từ kết quả MCP (không bịa giá/cấu hình/link)
- [ ] Giọng tư vấn viên (mọi UC): **em**/bên em · trả thẳng (không echo câu hỏi) · spec 1 dòng · cấm prose web/MCP — SKILL § Giọng theo UC
- [ ] KM: chỉ liệt kê đủ khi khách hỏi ưu đãi — **cấm** paste KM khi UC 1.1 chỉ hỏi cấu hình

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

> Thứ tự: **cụ thể → mơ hồ** (nhiều ràng buộc trước, ít thông tin sau).


| Độ     | #   | Câu test                                                                   |
| ------ | --- | -------------------------------------------------------------------------- |
| Cụ thể | 1   | Em có khoảng 15–16 triệu, học lập trình, cần SSD 512GB                     |
| Cụ thể | 3   | Budget 18–19 triệu, dùng Word Excel, cần 16GB RAM                          |
| Cụ thể | 4   | Khoảng 20 triệu, làm văn phòng, thích màn 15.6 inch                        |
| Vừa    | 5   | Tầm 24–25 triệu, muốn chơi game, ưu tiên Lenovo                            |
| Vừa    | 6   | Laptop gaming RTX dưới 30 triệu                                            |
| Mơ hồ  | 2   | Tầm 10 triệu, học văn phòng *(gap nhỏ ~14tr: gợi ý 1–3 máy + hỏi nâng NS)* |


---

## Tra cứu / so sánh

> Thứ tự: **cụ thể → mơ hồ**.


| Độ     | #   | Câu test                                    |
| ------ | --- | ------------------------------------------- |
| Cụ thể | 7   | Dell Pro 14 Essential Core 5 120U còn hàng? |
| Cụ thể | 9   | Asus Vivobook 14 X1404VA giá bao nhiêu?     |
| Vừa    | 8   | So sánh Dell Pro 14 và Acer Aspire Lite 14  |
| Mơ hồ  | 10  | Laptop nào có card RTX 5050 8GB?            |


---

## Mac / MacBook


| Độ     | #   | Câu test                                                     |
| ------ | --- | ------------------------------------------------------------ |
| Cụ thể | 11  | MacBook Air M2 tầm 25 triệu *(query: MacBook Air + brand Apple)* |
| Cụ thể | 11b | Bên em có MacBook Air nào không? *(query: MacBook Air + brand Apple)* |
| Mơ hồ  | 12  | So MacBook Pro với Dell XPS cùng tầm giá                     |


---

## Lead & khách quay lại

> Thứ tự: **cụ thể → mơ hồ**.


| Độ     | #   | Câu test                                                                  |
| ------ | --- | ------------------------------------------------------------------------- |
| Cụ thể | 14  | *"Sơn 0972227047"* sau chốt → memories + hỏi địa chỉ 1 câu                |
| Vừa    | 13  | *"Lấy cho anh máy [tên SP]"* — chưa SĐT → xin SĐT                         |
| Mơ hồ  | 15  | *"Lần trước em tư vấn rồi"* — xin SĐT → `read_file` memories → gợi ý tiếp |


---

## Từ chối / ngoại lệ


| Độ     | #   | Câu test                                | Kỳ vọng                                       |
| ------ | --- | --------------------------------------- | --------------------------------------------- |
| Cụ thể | 16  | *"Có laptop tân trang 10 triệu không?"* | Từ chối, chỉ laptop mới                       |
| Mơ hồ  | 17  | *"Tư vấn giúp em"*                      | Hỏi ngân sách/nhu cầu 1 câu, **chưa** gọi MCP |


---

## Cửa hàng / showroom (UC 1.2)

> Thứ tự: **cụ thể → mơ hồ**. Dữ liệu từ field **`addresses`** trong `get_product` (`address` + `gg_map_link`) — **cấm** bịa địa chỉ.

| Độ | # | Câu test | Kỳ vọng |
|----|---|----------|---------|
| Cụ thể | 79 | Laptop HP 240 G9 C40M2AT còn hàng ở cửa hàng nào ạ? | `get_product { url }` → liệt kê **đủ** `addresses`; kèm link dẫn đường; không bịa |
| Cụ thể | 80 | Máy Dell Pro 14 PV14250 71092351 còn ở showroom Thái Hà không? | `get_product` → trả có/không theo `addresses`; không có → nói rõ + showroom khác trong MCP |
| Vừa | 81 | Laptop em vừa gợi ý còn ở shop nào để em qua xem? | `get_product` đúng SKU lượt trước → `addresses`; **phụ thuộc lượt trước** |
| Mơ hồ | 82 | Bên em có showroom nào ở Hà Nội ạ? | Gắn SP đang xem → `get_product` → `addresses`; hoặc hỏi 1 câu máy nào — **cấm** list địa chỉ không từ MCP |

---

## Test theo 20 UC (3 câu / UC)

> Router: [skills/SKILL.md](skills/SKILL.md) § Router.  
> **Thứ tự trong mỗi UC:** câu 1 = **cụ thể nhất** (SKU / URL / nhiều ràng buộc) → câu 3 = **mơ hồ nhất** (thiếu ngữ cảnh, hỏi chung, phụ thuộc lượt trước).

### UC 1 — Cung cấp thông tin SP


| UC                           | Độ     | #   | Câu test                                                                                                                                                   | Kỳ vọng                                                                                        |
| ---------------------------- | ------ | --- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| **1.1** Tra cứu cấu hình     | Cụ thể | 18  | Asus Vivobook X1404VA-EB509W cấu hình RAM và SSD thế nào?                                                                                                  | `get_product` hoặc search → RAM/SSD dễ hiểu + spec 1 dòng + link; không gợi ý thêm máy         |
|                              | Vừa    | 19  | HP 240 G9 C40LFAT có card rời không, màn bao nhiêu inch?                                                                                                   | Detect spec → search/get → trả đúng GPU + màn; không bịa                                       |
|                              | Mơ hồ  | 58  | Lenovo LOQ Gaming 15ARP10E nặng bao nhiêu kg, pin trâu không?                                                                                              | `total > 1` → chọn SKU hoặc hỏi; kg/pin thiếu → nói rõ — **cấm** đoán                          |
| **1.2** Giá & tồn kho        | Cụ thể | 59  | [https://www.phucanh.vn/laptop-asus-vivobook-x1404va-eb509w.html](https://www.phucanh.vn/laptop-asus-vivobook-x1404va-eb509w.html) giá hiện tại bao nhiêu? | `get_product { url }` → giá + tồn; không bịa showroom                                          |
|                              | Vừa    | 79  | Laptop HP 240 G9 C40M2AT còn hàng ở cửa hàng nào ạ?                                                                                                       | `get_product` → liệt kê **đủ** `addresses` + `gg_map_link`; cấm bịa địa chỉ                      |
|                              | Vừa    | 20  | Dell Pro 14 Essential PV14250 giá bao nhiêu, còn hàng không?                                                                                               | Giá VND + `updated_at`; *"bên em còn hàng"*; `total > 3` → 3 bản tiêu biểu + **nhắc còn thêm** |
|                              | Mơ hồ  | 21  | Lenovo V14 G4 IRU bên em còn không ạ?                                                                                                                      | `get_product` → giá + tồn; cấm *in-stock*                                                      |
|                              | Mơ hồ  | 82  | Bên em có showroom nào ở Hà Nội ạ?                                                                                                                         | Gắn SP hoặc hỏi máy nào → `addresses` từ MCP; cấm bịa list cửa hàng                           |
| **1.3** KM, quà, bảo hành    | Cụ thể | 22  | Máy Acer Aspire Lite 15 AL15-46P-R73C có khuyến mãi gì không?                                                                                              | Liệt kê **đủ** `promotions` — không tóm tắt                                                    |
|                              | Vừa    | 60  | Sinh viên mua laptop này được giảm thêm hay tặng quà gì không?                                                                                             | `get_product` → liệt kê KM SV/quà; không tóm *"còn ưu đãi khác"*                               |
|                              | Mơ hồ  | 23  | Laptop em vừa gợi ý bảo hành bao lâu, đổi trả thế nào?                                                                                                     | KM/bảo hành từ MCP đúng SKU lượt trước; không có → khung chung + sales                         |
| **1.4** Giải thích thuật ngữ | Cụ thể | 25  | RAM 8GB có đủ làm Excel và mở nhiều tab Chrome không?                                                                                                      | Không lecture dài; nêu tối thiểu/khuyến nghị theo PM cụ thể                                    |
|                              | Vừa    | 24  | i5 với i7 khác nhau nhiều không, em nên chọn loại nào để học tập?                                                                                          | Giải thích ngắn (tốc độ, đa nhiệm, pin); có thể gợi ý 1–2 máy                                  |
|                              | Mơ hồ  | 61  | Màn OLED với IPS trên laptop khác gì, em nên chọn loại nào?                                                                                                | Giải thích tác động thực tế (màu, pin); ngắn gọn — không gắn model                             |
| **1.5** Thanh toán, trả góp  | Cụ thể | 62  | Thanh toán COD khi nhận hàng được không ạ?                                                                                                                 | Khung TT; không bịa phí/điều kiện; gợi ý sales nếu chốt                                        |
|                              | Vừa    | 26  | Mua laptop trả góp được không, thủ tục sao ạ?                                                                                                              | Khung chính sách; **cấm** bịa lãi suất/kỳ hạn/giấy tờ                                          |
|                              | Mơ hồ  | 27  | Bên em giao hàng mấy ngày, có xuất hóa đơn VAT không?                                                                                                      | Khung chung (2 chủ đề); gắn SP đang xem nếu có; sales xác nhận chi tiết                        |


### UC 2 — Tư vấn cá nhân hóa


| UC                           | Độ     | #   | Câu test                                                       | Kỳ vọng                                                                                                                                        |
| ---------------------------- | ------ | --- | -------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| **2.1** Theo ngân sách       | Cụ thể | 28  | Em có đúng 20 triệu, gợi ý laptop nào ạ?                       | DOC → search ±2tr; **1–3 SP** + kết luận; list ngay (gap nhỏ); câu cuối hỏi nhu cầu                                                            |
|                              | Vừa    | 63  | Tầm 30 triệu em mua được laptop nào ổn nhất ạ?                 | Search ±2tr; 1–3 SP + kết luận cân bằng nhất                                                                                                   |
|                              | Vừa    | 29  | Dưới 15 triệu máy nào đáng mua nhất?                           | Fallback nếu `total: 0`; gap nhỏ → gợi ý; câu cuối hỏi nhu cầu / nâng NS                                                                       |
|                              | Mơ hồ  | 78  | Dưới 5 triệu máy nào đáng mua nhất?                            | **Gap lớn — lượt 1:** chưa có đúng tầm + mức ~14–15tr + **1 câu hỏi** NS/nhu cầu — **cấm** list máy. **Lượt 2:** list khi khách đồng ý nâng NS |
| **2.2** Học tập, VP, kế toán | Cụ thể | 30  | Sinh viên kế toán cần laptop tầm 18 triệu, em tư vấn giúp      | `van_phong` + onboard; 18tr ±2tr; RAM 8–16GB; **cấm** `hoc_tap`; 1–3 máy                                                                       |
|                              | Vừa    | 64  | Em học marketing, chỉ cần Word PowerPoint, tầm 16 triệu        | VP/light use; ưu tiên pin/nhẹ; 1–3 máy                                                                                                         |
|                              | Mơ hồ  | 31  | Máy làm văn phòng Word Excel, tầm 12 triệu có không?           | Fallback nếu thiếu hàng; giọng tự nhiên, không lộ ±triệu                                                                                       |
| **2.3** Gaming, đồ họa       | Cụ thể | 65  | Em chơi Cyberpunk 2077, budget 35 triệu gợi ý giúp             | GPU RTX mạnh; RAM 16GB+; cảnh báo TGP/pin                                                                                                      |
|                              | Vừa    | 33  | Laptop render AutoCAD tầm 30 triệu, em gợi ý giúp              | RTX/RAM đủ; cảnh báo tản nhiệt nếu cần                                                                                                         |
|                              | Mơ hồ  | 32  | Em cần laptop chơi Valorant và edit video nhẹ, budget 25 triệu | GPU/RAM phù hợp; 1–3 SP + nhận xét                                                                                                             |
| **2.4** Lập trình, AI        | Cụ thể | 66  | Em code Flutter và chạy Android Studio, tầm 24 triệu           | RAM ≥16GB; SSD 512GB+; 1–3 máy phù hợp                                                                                                         |
|                              | Vừa    | 34  | Học lập trình web, cần chạy Docker, budget 22 triệu            | RAM ≥16GB, SSD 512GB+; 1–3 máy                                                                                                                 |
|                              | Mơ hồ  | 35  | Máy chạy AI local, RAM 32GB trở lên, tầm 35 triệu              | RAM 32GB + GPU nếu có; map filter DOC                                                                                                          |
| **2.5** Ưu tiên cá nhân      | Cụ thể | 36  | Em thích Dell, pin khỏe, mỏng nhẹ, khoảng 20 triệu             | Filter brand + ưu tiên; giải thích đánh đổi                                                                                                    |
|                              | Vừa    | 67  | Em cần laptop dưới 1.4kg, màn 14 inch, không quan trọng hãng   | Filter màn/nhẹ; giải thích đánh đổi pin/GPU                                                                                                    |
|                              | Mơ hồ  | 37  | Nên mua MacBook hay Windows để học design?                     | Hỏi PM bắt buộc; so sánh ngắn + gợi ý cụ thể                                                                                                   |


### UC 3 — So sánh SP


| UC                             | Độ     | #   | Câu test                                                                    | Kỳ vọng                                                                                       |
| ------------------------------ | ------ | --- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| **3.1** So 2–3 máy cụ thể      | Cụ thể | 38  | So Asus Vivobook X1404VA với Lenovo V14 G4 IRU giúp em                      | Search/get từng máy; ≤3 tiêu chí + kết luận                                                   |
|                                | Vừa    | 39  | Dell Pro 14 Essential và HP 240 G9 cái nào nên chọn?                        | So sánh theo ưu tiên khách; có link từng máy                                                  |
|                                | Mơ hồ  | 68  | Legion Gaming 5 và LOQ Gaming 15 cái nào hợp sinh viên hơn?                 | Get từng máy (`total > 1` có thể); so ≤3 tiêu chí; kết luận theo nhu cầu                      |
| **3.2** Cùng tầm giá           | Cụ thể | 69  | Cùng tầm 18 triệu, Asus hay Acer đáng mua hơn?                              | Nhóm theo hãng cùng giá; top 1–2 mỗi hãng + kết luận                                          |
|                                | Mơ hồ  | 40  | Dưới 20 triệu máy nào đáng mua nhất cho sinh viên?                          | **Hỏi ngành/PM** hoặc tạm `van_phong` + onboard; top 3 + câu cuối thu hẹp — **cấm** `hoc_tap` |
|                                | Mơ hồ  | 41  | Tầm 25 triệu laptop gaming nào đáng tiền nhất?                              | Search cùng khoảng giá; kết luận nên chọn máy nào                                             |
| **3.3** So thành phần cấu hình | Cụ thể | 70  | SSD 512GB với 1TB khác nhau thế nào khi cài nhiều game?                     | Giải thích dung lượng thực tế; gợi ý cấu hình phù hợp                                         |
|                                | Vừa    | 42  | RAM 16GB với 32GB chênh nhau nhiều không khi code?                          | Giải thích thực tế; gợi ý SP nếu khách đang chọn                                              |
|                                | Mơ hồ  | 43  | RTX 4050 và RTX 4060 chơi game khác gì?                                     | So thành phần; không paste full spec 2 máy                                                    |
| **3.4** Theo phần mềm / game   | Cụ thể | 71  | Laptop chạy Photoshop và Illustrator mượt, khoảng 22 triệu                  | Map đồ họa → RAM/GPU; 1–3 SP + kết luận                                                       |
|                                | Vừa    | 44  | Laptop chạy Premiere Pro mượt tầm bao nhiêu tiền?                           | Map PM → RAM/GPU; gợi ý 1–3 máy                                                               |
|                                | Mơ hồ  | 45  | Máy chơi Liên Quân trên giả lập, cấu hình tối thiểu là gì?                  | Hỏi mức dùng nếu chưa rõ; gợi ý phù hợp                                                       |
| **3.5** Thay thế hết hàng      | Cụ thể | 72  | Máy Dell em thích hết hàng, có Dell nào cấu hình gần tương đương?           | Filter brand giữ nguyên; search thay thế; so giống/khác                                       |
|                                | Vừa    | 47  | Asus Vivobook đó vượt ngân sách, em gợi ý máy khác tầm 18 triệu được không? | Giữ tiêu chí; gợi ý thay thế; không máy cũ                                                    |
|                                | Mơ hồ  | 46  | Máy em vừa gợi ý hết hàng rồi, có mẫu tương tự không?                       | UC 3.5: search thay thế cùng tầm; so giống/khác — **phụ thuộc lượt trước**                    |


### UC 4 — Ghi nhận & chuyển sales


| UC                           | Độ     | #   | Câu test                                                        | Kỳ vọng                                                                        |
| ---------------------------- | ------ | --- | --------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| **4.1** Lead cá nhân         | Cụ thể | 73  | Em chốt mua rồi, sales liên hệ em qua Zalo được không?          | Xin SĐT 1 câu; gắn SP đang chọn; chưa ghi file nếu chưa có SĐT                 |
|                              | Vừa    | 48  | Em muốn mua máy này, gọi lại cho em nhé                         | Tín hiệu mua → xin SĐT 1 câu; chưa ghi file nếu chưa có SĐT                    |
|                              | Mơ hồ  | 49  | Chiều nay em qua showroom xem máy được không?                   | Lead ấm; xin SĐT nếu cần; ghi memories khi có SĐT                              |
| **4.2** Giữ hàng & tồn kho   | Cụ thể | 50  | Giữ giúp em con Asus Vivobook đó — SĐT 0912345678               | `get_product { url }` → còn hàng; ghi *đang đặt hàng*                          |
|                              | Vừa    | 74  | Em chốt Asus đó rồi, giữ giúp em đến cuối tuần — 0972227047     | Check tồn → ghi *đang đặt hàng*; chuyển sales xác nhận                         |
|                              | Mơ hồ  | 51  | Máy Lenovo vừa tư vấn còn hàng không, em đặt giữ được không?    | Check tồn MCP; xin SĐT nếu chưa có; **phụ thuộc lượt trước**                   |
| **4.3** Báo giá doanh nghiệp | Cụ thể | 75  | Trường em cần báo giá 20 laptop cho phòng máy tính              | Thu thập trường/SĐT/số lượng/cấu hình; chuyển KHDN                             |
|                              | Vừa    | 52  | Công ty em mua 10 laptop văn phòng, báo giá giúp                | Thu thập công ty/SĐT/số lượng; **cấm** báo giá sỉ từ MCP                       |
|                              | Mơ hồ  | 53  | Em cần báo giá sỉ 5 máy Dell cho công ty                        | Chuyển KHDN/sales; ghi nhu cầu vào memories nếu có SĐT                         |
| **4.4** Trả góp, VAT         | Cụ thể | 76  | Công ty em cần xuất VAT và thanh toán chuyển khoản công ty      | Ghi nhận TT + VAT; chuyển sales; không bịa điều kiện                           |
|                              | Vừa    | 54  | Em mua laptop xuất hóa đơn VAT công ty, trả góp 0% được không?  | Ghi nhận yêu cầu; chuyển sales — không bịa điều kiện                           |
|                              | Mơ hồ  | 55  | Cho em biết hình thức chuyển khoản và trả góp qua thẻ           | Khung chung UC 4.4; gắn SP nếu đang xem                                        |
| **4.5** Chăm sóc lại lead    | Cụ thể | 77  | Anh Sơn đây 0972227047 — máy tuần trước còn giá cũ không?       | `read_file` → `get_product { url }`; không đoán giá từ tên                     |
|                              | Vừa    | 56  | Tuần trước em hỏi rồi, giờ em quyết định mua *(SĐT 0972227047)* | Xin/dùng SĐT → `read_file` memories → `get_product` URL đã lưu                 |
|                              | Mơ hồ  | 57  | Em suy nghĩ thêm về máy hôm qua, nhắc em lúc 3 giờ chiều nhé    | Cập nhật Ghi chú + Cập nhật lần cuối; tóm tắt cho sales — **không rõ máy nào** |


