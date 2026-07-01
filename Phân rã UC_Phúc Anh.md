**PHÂN RÃ USECASE CHI TIẾT**

**AI Tư vấn Laptop cho Phúc Anh**

**Từ 4 UC cha thành 20 UC con chi tiết**

Áp dụng cho website Phúc Anh và các kênh tư vấn như Chatbot, Zalo, Facebook, CRM/Bravo

**Mục đích tài liệu:** mô tả chi tiết nghiệp vụ để triển khai chatbot/AI tư vấn laptop, bao gồm cung cấp thông tin sản phẩm, tư vấn cá nhân hóa, so sánh sản phẩm và ghi nhận nhu cầu chuyển sales/ticket.

# Tổng quan 4 UC cha và 20 UC con

| **UC cha** | **Tên UC cha**                                     | **5 UC con phân rã**                                                                                                                                                                                                                                                                                                                                |
| ---------- | -------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| UC 1       | Cung cấp thông tin sản phẩm laptop                 | UC 1.1 - Tra cứu cấu hình laptop theo tên/mã/link sản phẩm <br>UC 1.2 - Tra cứu giá bán và tình trạng tồn kho <br>UC 1.3 - Tra cứu khuyến mãi, quà tặng và chính sách bảo hành <br>UC 1.4 - Giải thích thuật ngữ cấu hình và công nghệ laptop <br>UC 1.5 - Cung cấp chính sách thanh toán, trả góp                                                  |
| UC 2       | Tư vấn laptop cá nhân hóa theo nhu cầu khách hàng  | UC 2.1 - Tư vấn laptop theo ngân sách <br>UC 2.2 - Tư vấn laptop học tập, văn phòng và kế toán <br>UC 2.3 - Tư vấn laptop gaming, đồ họa và kỹ thuật <br>UC 2.4 - Tư vấn laptop lập trình, AI và làm việc chuyên sâu <br>UC 2.5 - Tư vấn theo ưu tiên cá nhân: hãng, pin, trọng lượng, màn hình, hệ điều hành                                       |
| UC 3       | So sánh chi tiết sản phẩm laptop                   | UC 3.1 - So sánh 2-3 laptop cụ thể theo tên/mã/link <br>UC 3.2 - So sánh laptop cùng tầm giá để chọn mẫu đáng mua <br>UC 3.3 - So sánh thành phần cấu hình: CPU, RAM, SSD, GPU, màn hình <br>UC 3.4 - So sánh laptop theo nhu cầu, phần mềm hoặc tựa game cụ thể <br>UC 3.5 - So sánh và đề xuất sản phẩm thay thế khi hết hàng hoặc vượt ngân sách |
| UC 4       | Ghi nhận nhu cầu khách hàng và chuyển sales/ticket | UC 4.1 - Ghi nhận lead mua laptop cá nhân <br>UC 4.2 - Đặt giữ hàng và kiểm tra tồn kho <br>UC 4.3 - Ghi nhận báo giá doanh nghiệp và mua số lượng lớn <br>UC 4.4 - Ghi nhận nhu cầu trả góp, thanh toán và xuất hóa đơn VAT <br>UC 4.5 - Theo dõi sau tư vấn và chăm sóc lại lead                                                                  |

# UC 1: Cung cấp thông tin sản phẩm laptop

| **Mô tả UC cha**    | AI hỗ trợ khách hàng tra cứu nhanh thông tin laptop đang bán tại Phúc Anh: cấu hình, giá, tình trạng hàng, thương hiệu, dòng sản phẩm, khuyến mãi, bảo hành, thanh toán, trả góp và giao hàng. |
| ------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Mục tiêu UC cha** | Giúp khách nắm thông tin nhanh, giảm câu hỏi lặp lại cho sales, chuẩn hóa thông tin tư vấn trên website, Zalo, Facebook và các kênh chat.                                                      |
| **Phạm vi phân rã** | UC cha này được phân rã thành 5 UC con chi tiết: UC 1.1, UC 1.2, UC 1.3, UC 1.4, UC 1.5.                                                                                                       |

## Danh sách 5 UC con của UC 1

| **Mã UC con** | **Tên UC con**                                                     | **Mục tiêu ngắn**                                                                                 |
| ------------- | ------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------- |
| UC 1.1        | Tra cứu cấu hình laptop theo tên/mã/link sản phẩm                  | Giúp khách hiểu nhanh máy có gì, dùng được cho nhu cầu nào và có điểm gì cần lưu ý trước khi mua. |
| UC 1.2        | Tra cứu giá bán và tình trạng tồn kho theo showroom                | Giảm thời gian khách phải gọi cửa hàng; giúp sales ưu tiên xử lý khách có nhu cầu mua thật.       |
| UC 1.3        | Tra cứu khuyến mãi, quà tặng và chính sách bảo hành                | Giúp khách thấy rõ giá trị mua hàng tại Phúc Anh, đồng thời giảm rủi ro tư vấn sai chính sách.    |
| UC 1.4        | Giải thích thuật ngữ cấu hình và công nghệ laptop                  | Giúp khách không rành kỹ thuật vẫn hiểu được khác biệt cấu hình và lựa chọn đúng nhu cầu.         |
| UC 1.5        | Cung cấp chính sách thanh toán, trả góp, giao hàng và xuất hóa đơn | Hỗ trợ khách hoàn tất quyết định mua hàng và giảm số lượng câu hỏi vận hành cho sales.            |

## UC 1.1: Tra cứu cấu hình laptop theo tên/mã/link sản phẩm

| **Mô tả**               | Khách hỏi về cấu hình một laptop cụ thể. AI đọc tên, mã hoặc link sản phẩm để trả lời CPU, RAM, SSD, GPU, màn hình, hệ điều hành, trọng lượng, pin và các thông số nổi bật. |
| ----------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Mục tiêu**            | Giúp khách hiểu nhanh máy có gì, dùng được cho nhu cầu nào và có điểm gì cần lưu ý trước khi mua.                                                                           |
| **Điều kiện kích hoạt** | Khách gửi câu hỏi như: "Máy này cấu hình thế nào?", "Laptop Asus này RAM bao nhiêu?", "Mẫu này có card rời không?".                                                         |
| **Dữ liệu đầu vào**     | Tên sản phẩm, mã sản phẩm, link website, hình ảnh chụp sản phẩm hoặc câu hỏi tự nhiên của khách.                                                                            |

### Luồng xử lý chính

1\. AI nhận diện sản phẩm khách đang hỏi và trích xuất thông tin định danh: tên, mã, hãng, dòng máy.

2\. AI tra cứu dữ liệu cấu hình từ website/hệ thống sản phẩm nội bộ.

3\. AI chuẩn hóa thông số kỹ thuật thành ngôn ngữ dễ hiểu, tránh chỉ liệt kê cấu hình khô cứng.

4\. AI giải thích nhanh sản phẩm phù hợp với nhóm nhu cầu nào: học tập, văn phòng, gaming, đồ họa, lập trình, doanh nhân.

5\. AI gợi ý hành động tiếp theo: xem chi tiết, so sánh với mẫu khác, kiểm tra tồn kho hoặc tư vấn theo ngân sách.

### Luồng ngoại lệ

- Không nhận diện được sản phẩm: AI xin khách gửi lại link/mã sản phẩm đầy đủ.
- Thiếu thông số sâu như TGP GPU, độ phủ màu, khe nâng cấp: AI ghi nhận và chuyển sales/kỹ thuật xác nhận.
- Khách hỏi theo ảnh mờ/thiếu thông tin: AI trả lời phần chắc chắn và đề nghị khách gửi link để kiểm tra chính xác.

### Kết quả đầu ra và tiêu chí thành công

| **Kết quả đầu ra**                                                                          | **Tiêu chí thành công**                                                               |
| ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| Câu trả lời cấu hình đầy đủ, giải thích mức phù hợp, link sản phẩm và gợi ý bước tiếp theo. | Khách hiểu được cấu hình và tiếp tục hỏi tư vấn/so sánh hoặc click vào link sản phẩm. |

## UC 1.3: Tra cứu khuyến mãi, quà tặng và chính sách bảo hành

| **Mô tả**               | AI trả lời các chương trình khuyến mãi đang áp dụng cho laptop, quà tặng kèm, bảo hành tiêu chuẩn, bảo hành mở rộng và điều kiện đổi trả. |
| ----------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| **Mục tiêu**            | Giúp khách thấy rõ giá trị mua hàng tại Phúc Anh, đồng thời giảm rủi ro tư vấn sai chính sách.                                            |
| **Điều kiện kích hoạt** | Khách hỏi: "Máy này có khuyến mãi gì?", "Bảo hành bao lâu?", "Có quà tặng không?", "Đổi trả thế nào?".                                    |
| **Dữ liệu đầu vào**     | Model sản phẩm, nhóm sản phẩm, thời điểm hỏi, chương trình khuyến mãi nội bộ, chính sách bảo hành/đổi trả.                                |

### Luồng xử lý chính

1\. AI xác định sản phẩm hoặc nhóm laptop khách đang quan tâm.

2\. AI tra cứu chương trình khuyến mãi, quà tặng và điều kiện áp dụng theo thời điểm.

3\. AI trình bày ngắn gọn: ưu đãi chính, quà tặng, thời hạn, điều kiện nhận ưu đãi.

4\. AI giải thích chính sách bảo hành/đổi trả theo ngôn ngữ dễ hiểu.

5\. AI đề xuất chuyển sales nếu khách muốn xác nhận ưu đãi cuối cùng hoặc giữ chương trình.

### Luồng ngoại lệ

- Khuyến mãi hết hạn hoặc không rõ điều kiện: AI yêu cầu sales xác nhận trước khi chốt.
- Khách hỏi chính sách đặc thù doanh nghiệp: AI chuyển bộ phận phụ trách khách hàng doanh nghiệp.
- Có nhiều chương trình đồng thời: AI tóm tắt và nêu rõ chương trình nào có thể cộng gộp/cần xác nhận.

### Kết quả đầu ra và tiêu chí thành công

| **Kết quả đầu ra**                                                                                   | **Tiêu chí thành công**                                                 |
| ---------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| Thông tin khuyến mãi/quà tặng/bảo hành, điều kiện áp dụng và khuyến nghị xác nhận với sales khi cần. | Khách hiểu ưu đãi đang có và có động lực tiếp tục mua/để lại thông tin. |

# UC 2: Tư vấn laptop cá nhân hóa theo nhu cầu khách hàng

| **Mô tả UC cha**    | AI đóng vai trò nhân viên tư vấn, chủ động hỏi nhu cầu, ngân sách, thương hiệu, thói quen sử dụng và đề xuất laptop phù hợp nhất cho từng khách hàng. |
| ------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Mục tiêu UC cha** | Rút ngắn thời gian ra quyết định, tăng tỷ lệ chuyển đổi, giảm mua sai cấu hình và chuẩn hóa chất lượng tư vấn.                                        |
| **Phạm vi phân rã** | UC cha này được phân rã thành 5 UC con chi tiết: UC 2.1, UC 2.2, UC 2.3, UC 2.4, UC 2.5.                                                              |

## UC 2.1: Tư vấn laptop theo ngân sách

| **Mô tả**               | AI hỏi ngân sách dự kiến và đề xuất nhóm laptop phù hợp theo các khoảng giá như dưới 15 triệu, 15-20 triệu, 20-25 triệu, 25-30 triệu, 30 triệu trở lên. |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Mục tiêu**            | Giúp khách có lựa chọn thực tế trong khả năng chi trả, tránh xem quá nhiều mẫu không phù hợp.                                                           |
| **Điều kiện kích hoạt** | Khách nói: "Tôi có khoảng 20 triệu", "Laptop dưới 15 triệu có mẫu nào tốt?", "Tầm 30 triệu nên mua gì?".                                                |
| **Dữ liệu đầu vào**     | Ngân sách, nhu cầu chính, thương hiệu yêu thích, yêu cầu đặc biệt như mỏng nhẹ, gaming, đồ họa, trả góp.                                                |

### Luồng xử lý chính

1\. AI xác định khoảng ngân sách và mức linh hoạt có thể tăng/giảm.

2\. AI hỏi nhu cầu chính để tránh tư vấn chỉ dựa vào giá.

3\. AI chia lựa chọn thành 2-3 nhóm: tiết kiệm, cân bằng, tốt hơn nếu nâng ngân sách.

4\. AI đề xuất cấu hình tối thiểu nên chọn trong tầm giá.

5\. AI gợi ý 3-5 mẫu laptop phù hợp kèm lý do lựa chọn.

### Luồng ngoại lệ

- Ngân sách thấp hơn nhu cầu: AI giải thích giới hạn và đề xuất phương án gần nhất.
- Khách chưa rõ nhu cầu: AI đưa ra nhóm phổ biến để khách chọn nhanh.
- Khách yêu cầu thương hiệu không có mẫu trong tầm giá: AI gợi ý hãng thay thế phù hợp.

### Kết quả đầu ra và tiêu chí thành công

| **Kết quả đầu ra**                                                                                    | **Tiêu chí thành công**                            |
| ----------------------------------------------------------------------------------------------------- | -------------------------------------------------- |
| Danh sách laptop theo ngân sách, cấu hình khuyến nghị, ưu/nhược điểm và gợi ý nâng ngân sách nếu cần. | Khách chọn được nhóm giá và 1-3 mẫu đáng xem tiếp. |

## UC 2.2: Tư vấn laptop học tập, văn phòng và kế toán

| **Mô tả**               | AI tư vấn laptop cho học sinh/sinh viên, nhân viên văn phòng, kế toán, nhân sự, sales, quản lý dùng Office, Excel, họp online, phần mềm kế toán và làm việc đa nhiệm. |
| ----------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Mục tiêu**            | Đề xuất máy ổn định, đủ dùng lâu dài, giá hợp lý, tránh chọn máy quá yếu hoặc quá đắt so với nhu cầu.                                                                 |
| **Điều kiện kích hoạt** | Khách nói: "Mua cho sinh viên", "Dùng Excel, Word, họp online", "Làm kế toán cần máy nào?".                                                                           |
| **Dữ liệu đầu vào**     | Nhu cầu học/làm việc, phần mềm sử dụng, ngân sách, yêu cầu bàn phím số, màn hình, pin, trọng lượng.                                                                   |

### Luồng xử lý chính

1\. AI xác định nhóm người dùng: học sinh/sinh viên, văn phòng, kế toán, quản lý.

2\. AI hỏi thêm phần mềm chính và mức độ di chuyển.

3\. AI khuyến nghị cấu hình: RAM 8-16GB, SSD 512GB, CPU Core i5/Ryzen 5 cho nhu cầu phổ biến.

4\. AI ưu tiên máy có bàn phím tốt, webcam ổn, pin tốt; riêng kế toán ưu tiên bàn phím số và màn 15.6 inch.

5\. AI đề xuất mẫu theo 2 hướng: tiết kiệm và dùng lâu dài.

### Luồng ngoại lệ

- Khách dùng Excel dữ liệu rất lớn: AI nâng khuyến nghị lên RAM 16-32GB và CPU mạnh hơn.
- Khách cần phần mềm chuyên ngành: AI hỏi tên phần mềm để tránh tư vấn sai cấu hình.
- Khách muốn máy cực nhẹ nhưng màn lớn/bàn phím số: AI giải thích đánh đổi giữa trọng lượng và kích thước.

### Kết quả đầu ra và tiêu chí thành công

| **Kết quả đầu ra**                                                                          | **Tiêu chí thành công**                                              |
| ------------------------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| Gợi ý laptop học tập/văn phòng/kế toán kèm cấu hình tối thiểu, lý do chọn và lưu ý khi mua. | Khách hiểu nên chọn cấu hình nào và nhận được danh sách máy phù hợp. |

## UC 2.3: Tư vấn laptop gaming, đồ họa và kỹ thuật

| **Mô tả**               | AI tư vấn laptop cho chơi game, thiết kế đồ họa, dựng video, AutoCAD, 3D, render, kiến trúc, kỹ thuật và các tác vụ cần hiệu năng cao. |
| ----------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| **Mục tiêu**            | Đảm bảo khách chọn đúng CPU/GPU/RAM/màn hình/tản nhiệt, tránh mua máy văn phòng cho tác vụ nặng.                                       |
| **Điều kiện kích hoạt** | Khách nói: "Chơi game", "Làm Photoshop/Premiere", "Chạy AutoCAD/SolidWorks", "Dựng video cần máy nào?".                                |
| **Dữ liệu đầu vào**     | Tựa game/phần mềm, mức độ sử dụng, ngân sách, yêu cầu FPS, độ phân giải, trọng lượng chấp nhận, thời gian dùng lâu dài.                |

### Luồng xử lý chính

1\. AI hỏi rõ game/phần mềm và mức độ nặng của tác vụ.

2\. AI xác định cấu hình tối thiểu: CPU dòng hiệu năng cao, RAM 16-32GB, SSD 1TB nếu dữ liệu lớn, GPU rời RTX với gaming/đồ họa.

3\. AI chú ý các tiêu chí dễ bị bỏ qua: tản nhiệt, màn hình, tần số quét, độ phủ màu, khả năng nâng cấp.

4\. AI chia đề xuất theo ngân sách: entry gaming/đồ họa cơ bản, cân bằng, hiệu năng cao.

5\. AI cảnh báo nếu khách cần di chuyển nhiều vì máy hiệu năng cao thường nặng và hao pin hơn.

### Luồng ngoại lệ

- Ngân sách không đủ cho GPU rời: AI gợi ý tăng ngân sách hoặc giảm kỳ vọng tác vụ.
- Khách không biết phần mềm yêu cầu gì: AI hỏi ngành học/công việc để suy luận nhóm cấu hình.
- Khách cần màn chuẩn màu chuyên nghiệp: AI chuyển tư vấn sâu về màn hình và dòng máy phù hợp.

### Kết quả đầu ra và tiêu chí thành công

| **Kết quả đầu ra**                                                                           | **Tiêu chí thành công**                                     |
| -------------------------------------------------------------------------------------------- | ----------------------------------------------------------- |
| Danh sách laptop gaming/đồ họa/kỹ thuật theo mức hiệu năng, lý do chọn và cảnh báo đánh đổi. | Khách chọn được máy đủ hiệu năng cho game/phần mềm thực tế. |

## UC 2.4: Tư vấn laptop lập trình, AI và làm việc chuyên sâu

| **Mô tả**               | AI tư vấn laptop cho lập trình web/mobile/backend, dùng Docker, máy ảo, phân tích dữ liệu, AI online, AI coding hoặc chạy mô hình AI local ở mức phù hợp. |
| ----------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Mục tiêu**            | Giúp developer, sinh viên CNTT và người làm AI chọn máy bền hiệu năng, đủ RAM/SSD, bàn phím tốt và phù hợp hệ điều hành.                                  |
| **Điều kiện kích hoạt** | Khách nói: "Mình học lập trình", "Chạy Docker", "Code AI", "Cần máy cho dev backend/mobile".                                                              |
| **Dữ liệu đầu vào**     | Ngôn ngữ/framework, nhu cầu Docker/máy ảo, AI online/local, ngân sách, hệ điều hành, màn hình, yêu cầu di động.                                           |

### Luồng xử lý chính

1\. AI hỏi loại lập trình và công cụ chính: web, mobile, backend, data, AI, Docker, máy ảo.

2\. AI khuyến nghị RAM 16GB là mức an toàn, 32GB nếu chạy Docker/máy ảo/nhiều IDE hoặc AI nặng.

3\. AI tư vấn SSD tối thiểu 512GB, ưu tiên 1TB nếu cài nhiều môi trường/dev tool.

4\. AI so sánh lựa chọn Windows, MacBook hoặc máy hỗ trợ Linux/WSL tùy hệ sinh thái làm việc.

5\. AI đề xuất mẫu theo ưu tiên: di động, màn đẹp, bàn phím tốt, hiệu năng cao hoặc pin lâu.

### Luồng ngoại lệ

- Khách muốn chạy model AI local nặng trên laptop mỏng nhẹ: AI giải thích giới hạn và đề xuất GPU/RAM phù hợp hoặc dùng cloud.
- Khách học lập trình cơ bản: AI tránh tư vấn quá đắt, ưu tiên RAM/SSD đủ dùng.
- Khách cần iOS development: AI khuyến nghị cân nhắc MacBook do yêu cầu hệ sinh thái Apple.

### Kết quả đầu ra và tiêu chí thành công

| **Kết quả đầu ra**                                                                                           | **Tiêu chí thành công**                                     |
| ------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------- |
| Cấu hình khuyến nghị cho lập trình/AI, danh sách máy phù hợp và lưu ý về hệ điều hành/môi trường phát triển. | Khách chọn được máy phục vụ công việc dev/AI trong 3-5 năm. |

## UC 2.5: Tư vấn theo ưu tiên cá nhân: hãng, pin, trọng lượng, màn hình, hệ điều hành

| **Mô tả**               | AI cá nhân hóa tư vấn theo các ưu tiên không chỉ là cấu hình: thương hiệu yêu thích, máy mỏng nhẹ, pin lâu, màn đẹp, cảm ứng, 2-in-1, MacBook/Windows, thiết kế cao cấp. |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Mục tiêu**            | Giúp khách chọn máy phù hợp thói quen sử dụng, gu thẩm mỹ và môi trường làm việc.                                                                                        |
| **Điều kiện kích hoạt** | Khách nói: "Thích Dell/HP/Lenovo/Asus", "Cần pin lâu", "Máy nhẹ để đi công tác", "Muốn màn đẹp", "Nên mua MacBook hay Windows?".                                         |
| **Dữ liệu đầu vào**     | Ưu tiên cá nhân, thương hiệu, hệ điều hành, kích thước màn hình, trọng lượng mong muốn, pin, cảm ứng, màu sắc/thiết kế.                                                  |

### Luồng xử lý chính

1\. AI xác định ưu tiên chính và ưu tiên phụ của khách.

2\. AI hỏi nhu cầu sử dụng để tránh chọn theo thương hiệu/hình thức nhưng không đủ cấu hình.

3\. AI lọc máy theo tiêu chí: hãng, màn hình, trọng lượng, pin, hệ điều hành, cảm ứng, 2-in-1.

4\. AI giải thích đánh đổi: màn lớn nặng hơn, gaming pin kém hơn, mỏng nhẹ hiệu năng/tản nhiệt thấp hơn.

5\. AI đề xuất 3 nhóm lựa chọn tương ứng với ưu tiên của khách.

### Luồng ngoại lệ

- Khách ưu tiên quá nhiều tiêu chí mâu thuẫn: AI yêu cầu xếp hạng 2 tiêu chí quan trọng nhất.
- Hãng khách thích không có mẫu phù hợp: AI đề xuất thương hiệu tương đương nhưng nói rõ lý do.
- Khách phân vân MacBook/Windows: AI hỏi phần mềm bắt buộc trước khi tư vấn.

### Kết quả đầu ra và tiêu chí thành công

| **Kết quả đầu ra**                                                                        | **Tiêu chí thành công**                                             |
| ----------------------------------------------------------------------------------------- | ------------------------------------------------------------------- |
| Danh sách máy cá nhân hóa theo ưu tiên, giải thích đánh đổi và khuyến nghị lựa chọn cuối. | Khách cảm thấy đề xuất đúng sở thích và dễ chọn được mẫu cuối cùng. |

# UC 3: So sánh chi tiết sản phẩm laptop

| **Mô tả UC cha**    | AI hỗ trợ khách so sánh 2-3 mẫu laptop cụ thể hoặc các nhóm laptop cùng tầm giá, cùng nhu cầu, cùng thương hiệu/cấu hình để ra quyết định mua hàng. |
| ------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Mục tiêu UC cha** | Làm rõ khác biệt giữa sản phẩm, tăng tính thuyết phục, giúp khách chọn mẫu phù hợp nhất thay vì chỉ chọn theo giá.                                  |
| **Phạm vi phân rã** | UC cha này được phân rã thành 5 UC con chi tiết: UC 3.1, UC 3.2, UC 3.3, UC 3.4, UC 3.5.                                                            |

## UC 3.1: So sánh 2-3 laptop cụ thể theo tên/mã/link

| **Mô tả**               | Khách gửi 2-3 mẫu laptop đang phân vân. AI lập bảng so sánh cấu hình, giá, màn hình, pin, trọng lượng, bảo hành, ưu/nhược điểm và kết luận nên chọn mẫu nào. |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Mục tiêu**            | Giúp khách quyết định nhanh giữa các model cụ thể.                                                                                                           |
| **Điều kiện kích hoạt** | Khách hỏi: "So sánh giúp mình 2 mẫu này", "Asus Vivobook khác Lenovo IdeaPad thế nào?", "Nên chọn máy A hay B?".                                             |
| **Dữ liệu đầu vào**     | Tên/link/mã sản phẩm A, B, C; nhu cầu sử dụng; tiêu chí ưu tiên; ngân sách; khu vực mua hàng.                                                                |

### Luồng xử lý chính

1\. AI nhận diện đầy đủ các sản phẩm cần so sánh.

2\. AI lấy dữ liệu từng máy: giá, CPU, RAM, SSD, GPU, màn hình, pin, trọng lượng, hệ điều hành, bảo hành, khuyến mãi.

3\. AI tạo bảng so sánh theo tiêu chí quan trọng nhất với nhu cầu khách.

4\. AI nêu điểm mạnh/điểm cần cân nhắc của từng model.

5\. AI kết luận rõ: chọn mẫu nào nếu ưu tiên giá, hiệu năng, pin, mỏng nhẹ, màn hình hoặc dùng lâu dài.

### Luồng ngoại lệ

- Khách gửi tên không đầy đủ: AI xin link/mã sản phẩm.
- Sản phẩm khác phân khúc: AI giải thích khác biệt trước khi kết luận.
- Một mẫu hết hàng: AI gợi ý mẫu thay thế tương đương.

### Kết quả đầu ra và tiêu chí thành công

| **Kết quả đầu ra**                                                              | **Tiêu chí thành công**                                               |
| ------------------------------------------------------------------------------- | --------------------------------------------------------------------- |
| Bảng so sánh chi tiết, kết luận theo từng nhu cầu và gợi ý hành động tiếp theo. | Khách chọn được 1 mẫu ưu tiên hoặc yêu cầu kiểm tra tồn kho/giữ hàng. |

## UC 3.2: So sánh laptop cùng tầm giá để chọn mẫu đáng mua

| **Mô tả**               | AI so sánh các laptop trong cùng khoảng giá và chấm điểm theo hiệu năng/giá, độ bền, màn hình, pin, khả năng nâng cấp, bảo hành, khuyến mãi. |
| ----------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| **Mục tiêu**            | Giúp khách biết mẫu nào đáng mua nhất trong ngân sách cụ thể.                                                                                |
| **Điều kiện kích hoạt** | Khách hỏi: "Dưới 20 triệu máy nào đáng mua?", "Tầm 25 triệu nên chọn mẫu nào?", "30 triệu nên mua laptop gaming nào?".                       |
| **Dữ liệu đầu vào**     | Khoảng giá, nhu cầu sử dụng, thương hiệu yêu thích, tiêu chí ưu tiên, thời điểm mua.                                                         |

### Luồng xử lý chính

1\. AI xác định tầm giá và nhu cầu chính của khách.

2\. AI lọc danh sách sản phẩm cùng tầm giá theo dữ liệu hiện có.

3\. AI phân nhóm sản phẩm: tốt nhất về giá, tốt nhất về hiệu năng, tốt nhất về pin/mỏng nhẹ, tốt nhất cho dùng lâu dài.

4\. AI so sánh nhanh bằng bảng điểm hoặc nhận xét ưu tiên.

5\. AI đề xuất 3 mẫu nên xem trước và nêu rõ lý do.

### Luồng ngoại lệ

- Tầm giá có quá nhiều sản phẩm: AI hỏi thêm tiêu chí ưu tiên để thu hẹp.
- Tầm giá quá thấp cho nhu cầu: AI giải thích giới hạn và đề xuất tăng ngân sách.
- Khách chỉ quan tâm thương hiệu: AI vẫn cảnh báo nếu model không tối ưu về cấu hình/giá.

### Kết quả đầu ra và tiêu chí thành công

| **Kết quả đầu ra**                                                                  | **Tiêu chí thành công**                                          |
| ----------------------------------------------------------------------------------- | ---------------------------------------------------------------- |
| Danh sách các mẫu đáng mua cùng tầm giá, bảng so sánh ưu tiên và kết luận lựa chọn. | Khách có shortlist 3 mẫu thay vì phải tự xem quá nhiều sản phẩm. |

## UC 3.3: So sánh thành phần cấu hình: CPU, RAM, SSD, GPU, màn hình

| **Mô tả**               | AI giúp khách hiểu sự khác nhau giữa các lựa chọn cấu hình như Core i5/i7, Ryzen 5/7, RAM 8/16/32GB, SSD 512GB/1TB, GPU onboard/RTX, màn 60Hz/144Hz/OLED/2K. |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Mục tiêu**            | Chuyển so sánh kỹ thuật thành quyết định mua hàng thực tế.                                                                                                   |
| **Điều kiện kích hoạt** | Khách hỏi: "i5 với i7 khác nhiều không?", "RAM 8GB đủ không?", "RTX 4050 hay 4060?", "Màn 144Hz có cần không?".                                              |
| **Dữ liệu đầu vào**     | Cấu hình đang so sánh, nhu cầu sử dụng, phần mềm/game, ngân sách.                                                                                            |

### Luồng xử lý chính

1\. AI xác định thành phần cấu hình khách đang so sánh.

2\. AI giải thích khác biệt theo tác động thực tế: tốc độ, đa nhiệm, lưu trữ, game, đồ họa, pin.

3\. AI đưa ra cấu hình tối thiểu và cấu hình khuyến nghị cho từng nhu cầu.

4\. AI cảnh báo điểm không nên tiết kiệm, ví dụ RAM 8GB có thể nhanh thiếu với đa nhiệm.

5\. AI liên kết lại với sản phẩm cụ thể nếu khách đang chọn máy.

### Luồng ngoại lệ

- Thông số chỉ có ý nghĩa khi đi cùng model cụ thể: AI nêu rõ cần xem cả tản nhiệt, công suất, màn hình, giá.
- Khách bị hấp dẫn bởi cấu hình cao nhưng nhu cầu nhẹ: AI khuyến nghị tiết kiệm chi phí.
- Khách muốn nâng cấp sau: AI kiểm tra khả năng nâng cấp RAM/SSD nếu có dữ liệu.

### Kết quả đầu ra và tiêu chí thành công

| **Kết quả đầu ra**                                                              | **Tiêu chí thành công**                                             |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------- |
| So sánh dễ hiểu, cấu hình tối thiểu/khuyến nghị và gợi ý chọn cấu hình phù hợp. | Khách hiểu nên trả thêm tiền cho cấu hình nào và khi nào không cần. |

## UC 3.4: So sánh laptop theo nhu cầu, phần mềm hoặc tựa game cụ thể

| **Mô tả**               | AI so sánh các laptop dựa trên tác vụ khách dùng thật: Excel nặng, học online, lập trình, Photoshop, Premiere, AutoCAD, game eSport, game AAA, AI coding. |
| ----------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Mục tiêu**            | Giúp khách chọn máy phù hợp bài toán sử dụng thay vì chỉ nhìn thông số.                                                                                   |
| **Điều kiện kích hoạt** | Khách hỏi: "Máy nào hợp Premiere hơn?", "Chơi Valorant/Genshin có ổn không?", "Máy nào tốt cho lập trình?".                                               |
| **Dữ liệu đầu vào**     | Phần mềm/game, mức độ sử dụng, kỳ vọng hiệu năng, ngân sách, model đang phân vân.                                                                         |

### Luồng xử lý chính

1\. AI hỏi rõ phần mềm/game và mức độ sử dụng: cơ bản, bán chuyên, chuyên nghiệp.

2\. AI xác định tiêu chí quan trọng cho tác vụ đó: CPU, GPU, RAM, màn hình, tản nhiệt, SSD.

3\. AI so sánh các model theo mức phù hợp với tác vụ, không chỉ theo điểm cấu hình.

4\. AI đưa ra rủi ro nếu chọn máy yếu hơn: lag, thiếu RAM, đầy ổ, render chậm, nóng máy.

5\. AI kết luận mẫu phù hợp nhất và mẫu dự phòng nếu ngân sách khác.

### Luồng ngoại lệ

- Khách không biết tên phần mềm: AI hỏi ngành học/công việc để suy luận.
- Yêu cầu FPS/game chưa rõ: AI hỏi độ phân giải và mức thiết lập mong muốn.
- Phần mềm có yêu cầu đặc thù: AI chuyển tư vấn kỹ thuật nếu cần xác nhận sâu.

### Kết quả đầu ra và tiêu chí thành công

| **Kết quả đầu ra**                                                   | **Tiêu chí thành công**                                       |
| -------------------------------------------------------------------- | ------------------------------------------------------------- |
| Bảng so sánh theo tác vụ, mức phù hợp từng máy và kết luận nên chọn. | Khách tin tưởng hơn vì đề xuất bám sát phần mềm/game thực tế. |

## UC 3.5: So sánh và đề xuất sản phẩm thay thế khi hết hàng hoặc vượt ngân sách

| **Mô tả**               | Khi sản phẩm khách quan tâm hết hàng, không còn khuyến mãi hoặc vượt ngân sách, AI gợi ý các mẫu thay thế tương đương hoặc tốt hơn trong điều kiện của khách. |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Mục tiêu**            | Giữ chân khách, tránh mất lead khi sản phẩm chính không còn phù hợp.                                                                                          |
| **Điều kiện kích hoạt** | Khách hỏi model hết hàng, giá vượt ngân sách hoặc muốn tìm mẫu tương tự.                                                                                      |
| **Dữ liệu đầu vào**     | Sản phẩm gốc, lý do cần thay thế, ngân sách, nhu cầu, tiêu chí không thể thiếu.                                                                               |

### Luồng xử lý chính

1\. AI xác định các tiêu chí quan trọng nhất của sản phẩm gốc: giá, hãng, CPU, RAM, SSD, GPU, màn hình, trọng lượng.

2\. AI hỏi khách tiêu chí nào bắt buộc giữ lại và tiêu chí nào có thể linh hoạt.

3\. AI lọc mẫu thay thế cùng tầm giá hoặc gần cấu hình.

4\. AI so sánh mẫu thay thế với sản phẩm gốc: điểm tương đồng, điểm tốt hơn, điểm kém hơn.

5\. AI đề xuất phương án chốt: chọn mẫu thay thế, chờ hàng, nâng ngân sách hoặc chuyển sales kiểm tra thêm.

### Luồng ngoại lệ

- Không có mẫu thay thế sát cấu hình: AI nói rõ và đề xuất thay đổi tiêu chí.
- Khách không muốn đổi hãng: AI ưu tiên hãng cũ trước, sau đó mới đề xuất hãng khác.
- Sản phẩm thay thế giá cao hơn: AI giải thích giá trị tăng thêm để khách cân nhắc.

### Kết quả đầu ra và tiêu chí thành công

| **Kết quả đầu ra**                                                        | **Tiêu chí thành công**                                                |
| ------------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| Danh sách sản phẩm thay thế, so sánh với mẫu gốc và khuyến nghị lựa chọn. | Khách tiếp tục hành trình mua hàng dù sản phẩm ban đầu không khả dụng. |

# UC 4: Ghi nhận nhu cầu khách hàng và chuyển sales/ticket

| **Mô tả UC cha**    | AI thu thập thông tin khách hàng, nhu cầu mua laptop, sản phẩm quan tâm, ngân sách và yêu cầu hỗ trợ tiếp theo; sau đó tạo lead/ticket chuyển sang sales, CRM hoặc Bravo. |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Mục tiêu UC cha** | Không bỏ sót khách có nhu cầu mua, giúp sales nhận đủ ngữ cảnh, rút ngắn thời gian gọi lại và tăng tỷ lệ chốt đơn.                                                        |
| **Phạm vi phân rã** | UC cha này được phân rã thành 5 UC con chi tiết: UC 4.1, UC 4.2, UC 4.3, UC 4.4, UC 4.5.                                                                                  |

## UC 4.1: Ghi nhận lead mua laptop cá nhân

| **Mô tả**               | AI nhận diện khách có ý định mua laptop cho cá nhân, thu thập họ tên, số điện thoại, nhu cầu, ngân sách, sản phẩm quan tâm và chuyển sales xử lý. |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Mục tiêu**            | Biến hội thoại tư vấn thành lead có cấu trúc, tránh thất thoát khách hàng tiềm năng.                                                              |
| **Điều kiện kích hoạt** | Khách nói: "Mình muốn mua máy này", "Tư vấn tiếp cho mình", "Gọi lại cho mình", "Mình qua cửa hàng xem được không?".                              |
| **Dữ liệu đầu vào**     | Thông tin liên hệ, nhu cầu, ngân sách, model quan tâm, khu vực, thời điểm mua.                                                                    |

### Luồng xử lý chính

1\. AI phát hiện tín hiệu mua hoặc nhu cầu tư vấn sâu.

2\. AI xin họ tên và số điện thoại/Zalo theo cách tự nhiên.

3\. AI hỏi thêm thông tin còn thiếu: nhu cầu, ngân sách, sản phẩm quan tâm, khu vực.

4\. AI tóm tắt lại thông tin để khách xác nhận.

~~5\. AI tạo lead/ticket và chuyển sales phù hợp.~~

### Luồng ngoại lệ

- Khách không muốn để lại số điện thoại: AI tiếp tục hỗ trợ và không ép buộc.
- Khách nhập thiếu thông tin: AI hỏi bổ sung thông tin quan trọng nhất.
- Khách chưa mua ngay: AI phân loại lead ấm/lạnh và lưu nhu cầu nếu khách đồng ý.

### Kết quả đầu ra và tiêu chí thành công

| **Kết quả đầu ra**                                                                         | **Tiêu chí thành công**                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------ |
| Lead cá nhân có đầy đủ thông tin liên hệ, nhu cầu, sản phẩm quan tâm và tóm tắt hội thoại. | Sales có thể gọi lại ngay mà không cần hỏi lại từ đầu. |