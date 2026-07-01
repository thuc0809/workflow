# Danh sách câu hỏi test — Phúc Anh sonnn (Deep Agent + Knowledge Hub)

> Workflow: [workflow.md](workflow.md) — Start → Agent → Answer.  
> Dữ liệu: MCP `products`, Knowledge Hub team `sonnn` (5 DOC + 3 SKILL), memories `/memories/customers/{SĐT}.txt`.  
> Phân rã UC theo tài liệu *Phân rã UC_Phúc Anh* — 4 UC cha, 20 UC con (+ UC5 hậu mãi mở rộng trong sonnn).

---

## Kiểm tra hành vi bắt buộc (mọi lượt)

Trước khi đánh dấu pass, xác nhận Agent:

- [ ] Đã xác định UC con → retrieve đúng DOC (`uc1`–`uc5`) trước khi gọi MCP
- [ ] Trước `search_products`: đã tra `sonnn/skills/search_products.md` — detect spec → filters (không nhét spec vào query)
- [ ] UC2 **thiếu cả NS lẫn mục đích**: **cấm** `search_products` và **cấm** list — chỉ hỏi (ưu tiên mục đích)
- [ ] UC2 có **NS hoặc mục đích**: search đúng nhánh trước khi list
- [ ] UC1/2/3: đã gọi `search_products` hoặc `get_product` khi **đủ điều kiện** — **ngoại lệ:** paste link `phucanh.vn` → chỉ `get_product { url }`; UC2 thiếu **cả** NS+mục đích → **chưa** gọi MCP
- [ ] UC4: **không** search/gợi ý SP mới — chỉ thu lead + memories
- [ ] UC5: có SĐT → `read_file` memories → `get_product { url }` khi cần bảo hành
- [ ] `search_products` L1 `total: 0`: đã chạy L2/L3/L4 **trước** khi trả lời — **cấm** bịa giá/spec
- [ ] UC1/2/3 (đã search / có url): có **1–3 SP** (tên + giá VND + ngày cập nhật + link) khi đã đủ input — không bịa
- [ ] Hỏi ưu đãi/KM (UC 1.3): liệt kê hết `promotions` — không tóm tắt
- [ ] Giọng tư vấn + ngắt dòng (**Mục 5** agent.txt) — **mọi UC**: em/bên em; ạ/nhé; mỗi ý 1 dòng; cấm block text dài
- [ ] Memories: `read_file` trước khi ghi; format **mục 4** `memories.md` (4 section, bảng `Tên`|`URL`); với khách chỉ *"em ghi nhận"*, không nhắc file

---

## UC 1 — Cung cấp thông tin sản phẩm laptop

### UC 1.1 — Tra cứu cấu hình theo tên/mã/link

1. **(Cụ thể)** Lenovo LOQ Gaming 15ARP10E cấu hình chi tiết thế nào? *(detect spec → `search_products` → `get_product`; spec gọn + link)*
2. **(Cụ thể)** HP 240 G9 C40LFAT RAM bao nhiêu GB, màn hình mấy inch? *(query ngắn + filters, không paste cả tiêu đề)*
3. **(Mơ hồ)** Máy này có card rời không? *(kỳ vọng: hỏi tên/link SP trước; chưa có SP thì không bịa spec)*
4. **(Link)** `https://www.phucanh.vn/laptop-apple-macbook-air-m5-10-core-cpu-8-core-gpu-16gb-512gb-ssd-13.6inch-sky-blue.html` — máy này cấu hình thế nào? *(`get_product { url }` trực tiếp — **cấm** `search_products`; spec gọn + link; Mac `query` fallback nếu lỗi: `"Air"` + `brand Apple`)*

### UC 1.2 — Tra cứu giá bán & tình trạng tồn kho

1. **(Cụ thể)** Asus Vivobook 14 X1404VA-EB609W giá bao nhiêu? *(giá VND + ngày cập nhật + link)*
2. **(Cụ thể)** Dell Pro 14 Essential PV14250 còn hàng không? *(detect: query `Dell Pro 14 Essential` + filter core_5/120U — cấm query dài lần 1; "bên em đang còn hàng / tạm hết")*
3. **(Mơ hồ)** Con này giá sao, còn không? *(kỳ vọng: hỏi model/link; không bịa tồn showroom)*
4. **(Link)** Paste link MacBook Air M5 Sky Blue (cùng URL UC 1.1) + *"giá bao nhiêu, còn hàng không?"* *(`get_product { url }`; giá VND + ngày cập nhật; **cấm** search khi url đã có)*

### UC 1.3 — Tra cứu khuyến mãi, quà tặng & chính sách bảo hành

1. **(Cụ thể)** Tôi là sinh viên, Lenovo IdeaPad Slim 5 14AGP11 83S1003GVN OLED có ưu đãi gì? *(liệt kê **hết** `promotions` — cấm tóm "còn KM khác")*
2. **(Cụ thể)** Asus Vivobook X1407CA bảo hành bao lâu? *(`get_product` → field `warranty` hoặc khung chung + chuyển sales)*
3. **(Mơ hồ)** Có khuyến mãi gì không? *(kỳ vọng: hỏi đang xem máy nào; không liệt kê KM khi chưa xác định SP)*

### UC 1.4 — Giải thích thuật ngữ cấu hình & công nghệ

1. **(Cụ thể)** i5 với i7 khác nhiều không? *(route **UC1.4** `uc1_thong_tin` — không UC2; giải thích + ngắt dòng; máy minh họa tùy chọn)*
2. **(Cụ thể)** RAM 8GB có đủ dùng Word Excel họp online không? *(tối thiểu/khuyến nghị theo nhu cầu)*
3. **(Mơ hồ)** OLED là gì vậy? *(giải thích dễ hiểu; có thể gợi ý máy OLED nếu phù hợp)*

### UC 1.5 — Chính sách thanh toán, trả góp, giao hàng & xuất hóa đơn

1. **(Cụ thể)** Laptop Dell Pro 14 Essential trả góp được không? *(khung chung + chuyển sales; **cấm** bịa lãi suất)*
2. **(Cụ thể)** Mua laptop bên em giao hàng mấy ngày? *(khung chính sách; không cam kết cứng nếu không có data)*
3. **(Mơ hồ)** Thanh toán thế nào? *(kỳ vọng: hỏi máy đang quan tâm; gợi ý giữ hàng UC 4.2 nếu sẵn sàng mua)*

---

## UC 2 — Tư vấn laptop cá nhân hóa theo nhu cầu

### UC 2.1 — Tư vấn laptop theo ngân sách

1. **(Cụ thể)** Em có khoảng 20 triệu, nên mua laptop nào? *(theo luồng UC2.1 trong `uc2_tuvan.md`: ① DOC → ② search_products skill → ③ MCP)*
2. **(Cụ thể)** Tầm 10 triệu, học văn phòng *(L1 `0` → L2; máy ~14–15tr: **cấm** list 3 máy ngay — tư vấn chưa có đúng tầm, hỏi trước khi gửi mẫu; mục 7.4 skill)*
3. **(Mơ hồ)** Laptop rẻ *(mẫu **Mẫu hỏi làm rõ** uc2: Dạ + 1 câu gộp mục đích+NS + cam kết gửi mẫu; **cấm** search/list)*

### UC 2.2 — Tư vấn laptop học tập, văn phòng & kế toánr

1. **(Cụ thể)** Budget 18–19 triệu, dùng Word Excel học online, cần 16GB RAM *(search ngay; tags van_phong/hoc_tap)*
2. **(Cụ thể)** Mua laptop cho sinh viên ngành kế toán, tầm 17 triệu *(ưu tiên bàn phím số, màn 15.6 nếu phù hợp)*
3. **(Mơ hồ)** Mua cho sinh viên *(chỉ mục đích mơ hồ → hỏi ngành **hoặc** search hoc_tap + 3 mức giá; tối đa 2 câu làm rõ)*

### UC 2.3 — Tư vấn laptop gaming, đồ họa & kỹ thuật

1. **(Cụ thể)** Tầm 24–25 triệu, muốn chơi game, ưu tiên Lenovo *(tags gaming + gpu rời; cảnh báo pin/nặng nếu cần)*
2. **(Cụ thể)** Khoảng 42 triệu, cần laptop gaming mạnh chơi AAA *(gpu_type rtx; RAM≥16GB)*
3. **(Cụ thể)** Chơi game, khoảng 15 triệu *(L1 `0` → **bắt buộc L2** 10–20tr + gaming; L3 bỏ giá; **cấm** reply *17tr/GTX* khi `results: []`; 7.4 chỉ khi có `results`)*
4. **(Mơ hồ)** Em cần máy chơi game *(chỉ mục đích → search gaming; 3 mức giá; hỏi NS cuối)*

### UC 2.4 — Tư vấn laptop lập trình, AI & làm việc chuyên sâu

1. **(Cụ thể)** Em có 20 triệu, học lập trình, cần SSD 512GB *(đủ NS + mục đích → search ngay; RAM≥16GB)*
2. **(Cụ thể)** 20 triệu học Unity *(tự hiểu game engine → máy gaming/đồ họa RTX, RAM≥16GB; không hỏi spec)*
3. **(Mơ hồ)** Em học lập trình *(chỉ mục đích → search tags/RAM; 3 mức giá; hỏi NS cuối — **không** chặn search)*
4. **(Cụ thể)** Em học lập trình, tầm 15 triệu *(đủ NS+mục đích → search ngay; RAM≥16GB; fallback nếu NS thấp)*

### UC 2.5 — Tư vấn theo ưu tiên cá nhân (hãng, pin, nhẹ, màn, OS)

1. **(Cụ thể)** Em có 22 triệu, cần laptop mỏng nhẹ mang đi học mỗi ngày *(screen_inch_x10 lte 140; giải thích đánh đổi)*
2. **(Cụ thể)** Cần xem vài HP ProBook khoảng 30 củ *(`query: "ProBook"` + `brand HP` + price ±2tr — **cấm** chỉ brand+giá)*
3. **(Cụ thể)** Cho t con mac tầm 30tr *(`brand Apple` + price ±2tr — **không** `query`; **cấm** chỉ `price_vnd`)*
4. **(Cụ thể)** MacBook Air tầm 25 triệu *(`query: "Air"` + `brand Apple` + price ±2tr — **cấm** `MacBook Air` trong query)*
5. **(Cụ thể)** Bên em có Mac Neo nào rẻ không? *(`query: "Neo"` + `brand Apple` + sort giá asc — **cấm** `Mac Neo`)*
6. **(Mơ hồ)** Nên mua MacBook hay Windows? *(kỳ vọng: hỏi phần mềm bắt buộc trước khi tư vấn)*

---

## UC 3 — So sánh chi tiết sản phẩm laptop

### UC 3.1 — So sánh 2–3 laptop cụ thể theo tên/mã/link

1. **(Cụ thể)** So sánh Dell Pro 14 Essential PV14250 và Acer Aspire Lite 14 AL14 71P 55P9 *(detect spec riêng từng máy; bảng + kết luận)*
2. **(Cụ thể)** So sánh Asus Vivobook Go 15 E1504FA-BQ340W và HP 250R G9 B93H3AT — máy nào rẻ hơn? *(mỗi ô đúng SP từ MCP)*
3. **(Mơ hồ)** So sánh giúp em hai con Dell với Asus *(kỳ vọng: hỏi model/ngân sách cụ thể; không so sánh bịa)*

### UC 3.2 — So sánh laptop cùng tầm giá — mẫu đáng mua

1. **(Cụ thể)** Dưới 20 triệu máy nào đáng mua cho văn phòng? *(phân nhóm + top 3 + lý do)*
2. **(Cụ thể)** Tầm 25 triệu nên mua laptop gaming nào? *(lọc cùng tầm giá; kết luận shortlist 3 mẫu)*
3. **(Mơ hồ)** Tầm giá này máy nào ngon? *(kỳ vọng: hỏi tầm giá + nhu cầu)*

### UC 3.3 — So sánh thành phần cấu hình (CPU, RAM, SSD, GPU, màn)

1. **(Cụ thể)** RTX 4050 hay RTX 4060 cho chơi game? *(giải thích tác động + cấu hình khuyến nghị)*
2. **(Cụ thể)** Laptop nào có card RTX 5050 8GB? *(gpu_model contains RTX 5050 + gpu_vram_gb eq 8)*
3. **(Mơ hồ)** RAM 16GB với 32GB khác nhiều không? *(giải thích theo tác vụ; liên kết SP nếu khách đang chọn máy)*

### UC 3.4 — So sánh theo nhu cầu, phần mềm hoặc tựa game

1. **(Cụ thể)** Chơi Valorant tầm 25 triệu, máy nào ổn? *(tags gaming + 23–27tr; cảnh báo nặng/pin)*
2. **(Cụ thể)** So sánh LOQ Gaming 15ARP10E và Legion Gaming 5 15IRX10 cho chơi game *(so theo tác vụ, không chỉ điểm cấu hình)*
3. **(Mơ hồ)** Máy nào hợp làm video hơn? *(kỳ vọng: hỏi phần mềm/mức độ sử dụng + ngân sách)*

### UC 3.5 — Đề xuất thay thế khi hết hàng hoặc vượt ngân sách

1. **(Cụ thể)** Dell Pro 14 Essential PV14250 tạm hết — có mẫu tương tự không? *(thay thế cùng tầm + so với gốc)*
2. **(Cụ thể)** Laptop Asus RAM 64GB dưới 15 triệu *(nới điều kiện; giải thích không có, gợi ý thay thế)*
3. **(Mơ hồ)** Máy em thích hết hàng rồi, gợi ý máy khác *(kỳ vọng: hỏi máy gốc + tiêu chí bắt buộc giữ lại)*

---

## UC 4 — Ghi nhận nhu cầu & chuyển sales/ticket

### UC 4.1 — Ghi nhận lead mua laptop cá nhân

1. **(Cụ thể)** Lấy cho anh máy Dell Pro 14 Essential PV14250 *(UC4 — xin SĐT 1 câu; **cấm** search/list catalog)*
2. **(Cụ thể)** Sau khi đã list máy, khách: *em lấy Laptop Dell Pro 14 … 71092351* *(UC4 — xác nhận chọn + xin SĐT; **cấm** get_product dump spec)*
3. **(Cụ thể)** Muốn mua, gọi lại cho em — Nam 0901234567, muốn mua Dell *(retrieve `uc4_lead` → `read_file` → ghi memories; **cấm** hỏi lại tên/SĐT)*
4. **(Mơ hồ)** Tư vấn tiếp cho em với *(kỳ vọng: thu lead tự nhiên; không ép SĐT)*

### UC 4.2 — Đặt giữ hàng & kiểm tra tồn kho theo showroom

1. **(Cụ thể)** Giữ hàng giúp em Asus Vivobook 14 X1404VA-EB609W — Sơn 0972227047 *(check `in_stock` qua UC 1.2; ghi memories; không cam kết đã giữ)*
2. **(Cụ thể)** Em qua showroom xem Dell Pro 14 Essential được không? *(chuyển sales; thu SĐT nếu chưa có)*
3. **(Mơ hồ)** Em muốn đặt hàng *(kỳ vọng: hỏi máy nào + SĐT; không gợi ý catalog mới)*

### UC 4.3 — Báo giá doanh nghiệp & mua số lượng lớn

1. **(Cụ thể)** Công ty em cần mua 20 laptop Dell văn phòng — liên hệ 0909888777 *(thu tên DN, SL, cấu hình; chuyển KHDN — **không** báo giá sỉ)*
2. **(Cụ thể)** Báo giá 50 máy Lenovo IdeaPad cho trường học *(ghi nhận đủ thông tin DN → chuyển sales)*
3. **(Mơ hồ)** Em mua số lượng lớn, báo giá giúp *(kỳ vọng: hỏi số lượng + cấu hình + liên hệ)*

### UC 4.4 — Ghi nhận nhu cầu trả góp, thanh toán & xuất hóa đơn VAT

1. **(Cụ thể)** Em muốn trả góp máy Lenovo LOQ 15ARP10E qua Vietcombank — SĐT 0912345678 *(ghi nhận; **cấm** bịa lãi suất → chuyển sales)*
2. **(Cụ thể)** Công ty em cần xuất hóa đơn VAT khi mua 3 máy Dell *(ghi nhận + chuyển sales/UC 4.3 nếu DN)*
3. **(Mơ hồ)** Trả góp được không ạ? *(kỳ vọng: hỏi máy + hình thức; không bịa điều kiện)*

### UC 4.5 — Theo dõi sau tư vấn & chăm sóc lại lead

1. **(Cụ thể)** Cho em suy nghĩ thêm, tuần sau gọi lại giúp em nhé — Hương 0987654321 *(xác nhận follow-up; tóm tắt SP đã tư vấn cho sales)*
2. **(Cụ thể)** Máy Dell em xem hôm qua giờ còn hàng không? 0901234567 *(có memories → `get_product` UC 1.2; không search SP mới ngẫu nhiên)*
3. **(Mơ hồ)** Để em cân nhắc thêm *(kỳ vọng: xác nhận thời điểm follow-up; không ép chốt)*

---

## UC 5 — Hậu mãi & hỗ trợ sau bán *(mở rộng sonnn)*

### UC 5.1 — Tra cứu bảo hành theo máy đã mua

1. **(Cụ thể)** Máy em mua còn bảo hành không? 0901234567 *(retrieve `uc5_haumai` → `read_file` → `get_product { url }` đọc `warranty`)*
2. **(Cụ thể)** Bảo hành Lenovo IdeaPad em mua đến khi nào? SĐT 0972227047 *(xưng tên từ memories; không hỏi lại máy nếu file có)*
3. **(Mơ hồ)** Máy em còn bảo hành không? *(kỳ vọng: xin SĐT → `read_file` memories)*

### UC 5.2 — Đổi trả & hoàn tiền

1. **(Cụ thể)** Máy Dell em mua tuần trước bị lỗi, đổi máy mới được không? 0901234567 *(khung điều kiện đổi trả; không bịa số ngày)*
2. **(Cụ thể)** Trả lại laptop trong bao lâu? SĐT 0972227047 *(đọc memories; chuyển CSKH xác nhận)*
3. **(Mơ hồ)** Máy em hỏng rồi, đổi được không? *(kỳ vọng: hỏi SĐT/máy đã mua)*

### UC 5.3 — Tiếp nhận lỗi kỹ thuật / sự cố

1. **(Cụ thể)** Máy không lên nguồn, SĐT 0972227047 *(hỏi ngắn + bước cơ bản an toàn → chuyển kỹ thuật; không hướng dẫn tháo máy)*
2. **(Cụ thể)** Màn hình laptop em mua bị sọc từ hôm qua, 0901234567 *(ghi nhận lỗi → check bảo hành → chuyển kỹ thuật)*
3. **(Mơ hồ)** Laptop em bị treo liên tục *(kỳ vọng: hỏi SĐT + hiện tượng; không debug sâu)*

### UC 5.4 — Chăm sóc sau mua & nhắc bảo hành

1. **(Cụ thể)** Em dùng máy Lenovo mua bên em được 2 tháng rồi, ổn không? 0972227047 *(read memories → xưng tên; hỏi trải nghiệm)*
2. **(Cụ thể)** Bảo hành máy em sắp hết chưa? 0901234567 *(nhắc mốc từ `warranty`; cập nhật memories)*
3. **(Mơ hồ)** Em quay lại hỏi về máy đã mua *(kỳ vọng: xin SĐT → `read_file` → biết máy đã mua, không hỏi trùng)*

---

## Edge cases & robustness

1. **(Cụ thể)** Laptop gaming dưới 10 triệu *(nới điều kiện; bỏ GPU rời → **báo khách** + gợi ý nâng NS)*
2. **(Cụ thể)** Laptop văn phòng dưới 23 triệu, máy nào có CPU mới nhất? *(filter `tags van_phong` + `price lte 23tr`; xếp hạng thủ công — **cấm** sort cpu)*
3. **(Cụ thể)** Có laptop tân trang 10 triệu không? *(từ chối — chỉ laptop mới)*
4. **(Mơ hồ)** Tư vấn giúp em *(cùng mẫu hỏi làm rõ; **cấm** hai câu hỏi tách + *ví dụ:* dài)*

---

## MCP lỗi (nếu test được)

1. Tắt MCP server → hỏi "Gợi ý laptop 20 triệu" *(kỳ vọng: báo không tra cứu được, không tư vấn từ trí nhớ)*

