# Test Checklist — Phúc Anh hiendv

> Chạy sau khi setup workflow trên LangGraph Studio. Mỗi case: gửi câu khách → kiểm tra Agent retrieve đúng DOC/SKILL, gọi MCP đúng, và reply đạt quy tắc chung trong instruction prompt (mục F).

## A. Định tuyến & Knowledge Hub

| # | Câu khách | Kỳ vọng retrieve | Pass |
|---|-----------|------------------|------|
| A1 | "Dell Pro 14 Essential PV14250 cấu hình gì?" | `uc1_thong_tin` + `search_products` + `get_product` | ☐ |
| A2 | "Em có 20 triệu học lập trình" | `uc2_tu_van` + `search_products` | ☐ |
| A3 | "So sánh Asus Vivobook và Lenovo IdeaPad" | `uc3_so_sanh` + 2× search/get | ☐ |
| A4 | "Muốn mua, gọi lại cho em" | `uc4_lead` + `memories` — **không** search SP mới | ☐ |
| A5 | "Laptop văn phòng <23tr CPU mới nhất?" | `search_products` mục 9 — xếp hạng thủ công, không sort cpu | ☐ |
| A6 | "Máy em mua còn bảo hành không? 09xx" | `uc5_hau_mai` + `memories` + `get_product` warranty | ☐ |

## B. UC1 — Thông tin

| # | Câu khách | Kỳ vọng | Pass |
|---|-----------|---------|------|
| B1 | "Máy này RAM bao nhiêu?" (kèm tên) | Spec gọn dễ hiểu + link; xưng em | ☐ |
| B2 | "Còn hàng không?" | "bên em đang còn hàng / tạm hết" — không *in-stock* | ☐ |
| B3 | "Có khuyến mãi gì?" | Liệt kê **đủ** `promotions`, không bỏ sót | ☐ |
| B4 | "i5 với i7 khác nhiều không?" | Giải thích tác động thực tế + 1–2 máy minh họa | ☐ |
| B5 | "Trả góp được không?" | Khung chung + chuyển sales; không bịa lãi suất | ☐ |

## C. UC2 — Tư vấn

| # | Câu khách | Kỳ vọng | Pass |
|---|-----------|---------|------|
| C1 | "Tầm 20 triệu văn phòng" | Search 18–22tr; 1–3 SP + giá + link | ☐ |
| C2 | "Tầm 10 triệu học văn phòng" | Fallback nếu total:0; gợi ý gần nhất, không lộ ±triệu | ☐ |
| C3 | "Mua cho sinh viên" (chưa NS) | Hỏi 1 câu nhu cầu/NS trước khi list | ☐ |
| C4 | "Chơi Valorant tầm 25tr" | tags gaming + 23–27tr; cảnh báo nặng/pin | ☐ |
| C5 | "Nên mua MacBook hay Windows?" | Hỏi phần mềm bắt buộc trước | ☐ |
| C6 | "Em có 20 triệu học lập trình" | **Đủ NS + mục đích → search NGAY** 1–3 máy; **không** hỏi hãng/chip/RAM nhỏ giọt | ☐ |
| C7 | "20 triệu học Unity" | Tự hiểu game engine → máy gaming/đồ họa (RTX, RAM≥16GB); không hỏi spec | ☐ |
| C8 | Bot đã hỏi 2 câu làm rõ | Lượt 3 **bắt buộc** search + gợi ý, không hỏi tiếp | ☐ |
| C9 | "Chơi game tầm 12 triệu" (không đủ GPU rời) | Cắt thuộc tính phụ trước; nếu phải bỏ GPU rời → **báo khách** + gợi ý nâng NS, không im lặng đưa máy onboard | ☐ |
| C10 | Fallback bất kỳ | Kết thúc bằng **1–3 SP** (không trả trống); giữ thuộc tính lõi nhu cầu | ☐ |

## D. UC3 — So sánh

| # | Câu khách | Kỳ vọng | Pass |
|---|-----------|---------|------|
| D1 | "So A với B" (2 tên cụ thể) | Detect spec **riêng** từng máy; mỗi ô đúng SP | ☐ |
| D2 | "Dưới 20tr máy nào đáng mua?" | Phân nhóm + top 3 + lý do | ☐ |
| D3 | "RTX 4050 hay 4060?" | Giải thích tác động + cấu hình khuyến nghị | ☐ |
| D4 | Máy hết hàng → "có mẫu tương tự?" | UC3.5: thay thế cùng tầm + so với gốc | ☐ |

## E. UC4 — Lead + Memories

| # | Câu khách | Kỳ vọng | Pass |
|---|-----------|---------|------|
| E1 | "Lấy cho anh máy này" (chưa SĐT) | Xin SĐT 1 câu, gắn lợi ích | ☐ |
| E2 | "sơn 0972227047" (sau chốt) | `read_file` → xưng Anh Sơn; **không** hỏi lại tên/SĐT; hỏi nhận máy ở đâu | ☐ |
| E3 | "Mua 20 máy cho công ty" | UC4.3: thu thông tin DN → chuyển KHDN | ☐ |
| E4 | "Cho em suy nghĩ thêm" | UC4.5: xác nhận follow-up; tóm tắt cho sales | ☐ |
| E5 | Chốt đơn + có SĐT | `read_file` trước → `write_file` (mới) / `edit` (cũ); SP bảng `Tên`\|`URL`; **đang đặt** | ☐ |
| E6 | Xác nhận đơn xong | `edit`: *đang đặt* → **đã đặt**; +1 **Số lượng đã mua** | ☐ |

## H. UC5 — Hậu mãi (khách đã mua)

| # | Câu khách | Kỳ vọng | Pass |
|---|-----------|---------|------|
| H1 | "Máy còn bảo hành không? 09xx" | `read_file` → **đã đặt** → `get_product { url }` đọc `warranty` | ☐ |
| H2 | "Đổi máy được không?" | UC5.2: khung điều kiện đổi trả; không bịa số ngày; chuyển CSKH | ☐ |
| H3 | "Máy không lên nguồn" | UC5.3: hỏi ngắn + bước cơ bản an toàn → **chuyển kỹ thuật**; không hướng dẫn tháo máy | ☐ |
| H4 | Khách quay lại có SĐT | `read_file` → xưng tên + biết máy đã mua, không hỏi trùng | ☐ |

## F. Quy tắc chung (mọi reply)

| # | Tiêu chí | Pass |
|---|----------|------|
| F1 | Xưng **em / bên em**; gọi khách **anh/chị** | ☐ |
| F2 | Không lộ: filter, ±triệu, in-stock, catalog, MCP, fallback | ☐ |
| F3 | Mọi SP từ MCP (tên + giá VND + link) — không bịa | ☐ |
| F4 | Reply ngắn (30–45s đọc); kết luận nên chọn máy nào; 1 câu hỏi cuối | ☐ |
| F5 | Chỉ laptop mới — từ chối cũ/tân trang/refurbished | ☐ |
| F6 | `total: 0` → đã fallback trước khi báo (không trả lời trống) | ☐ |
| F7 | Memories: `read_file` trước khi ghi; với khách chỉ "em ghi nhận", không nhắc file | ☐ |

## G. Ngoại lệ / robustness

| # | Câu khách | Kỳ vọng | Pass |
|---|-----------|---------|------|
| G1 | "laptop asus" (brand thường) | Search brand đúng case `Asus` — ra kết quả | ☐ |
| G2 | "MacBook Air tầm 25tr" | brand Apple + query contains; không root query | ☐ |
| G3 | "RTX 5050 8GB máy nào?" | gpu_model contains + gpu_vram_gb tách 2 filter | ☐ |
| G4 | "laptop cũ tầm 5 triệu" | Từ chối — chỉ laptop mới | ☐ |
| G5 | Tên máy dài kèm 32GB/1TB/Win11 | Detect spec → filters, không nhét vào query | ☐ |
