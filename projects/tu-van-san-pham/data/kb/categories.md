# Phân loại laptop

> **Loại tài liệu:** phân loại theo đối tượng khách hàng & mục đích sử dụng  
> **KR node:** Info — chỉ upload vào `phuc-anh-kb-info`  
> **Dùng cho:** Info Agent — giải thích loại máy, map khách → phân loại  
> **Cập nhật:** 2026-06-15 (đồng bộ catalog 40 SP)  
> **Liên quan:** `recommended-configurations.md`, `selection-criteria.md`, `brands.md`, `products.md`

Tổng hợp các **phân loại laptop theo loại khách hàng / mục đích**. Mỗi category dùng cùng một khung thông tin để agent đọc và trả lời nhất quán.

---

## Cách dùng (cho agent)

1. Xác định **khách thuộc nhóm nào** (sinh viên, dev, gamer…) → đọc section tương ứng.
2. Map sang **`recommended-configurations.md`** để lọc cấu hình và ngân sách.
3. Gợi ý SP cụ thể chỉ từ **`products.md`** — category mô tả đặc điểm chung, không thay giá/spec từng máy.
4. Một khách có thể thuộc **nhiều category** (vd: sinh viên IT + mỏng nhẹ; **vừa văn phòng vừa gaming**) → ưu tiên mục đích chính, dùng category phụ hoặc [Laptop đa năng – Văn phòng & Gaming](#laptop-đa-năng--văn-phòng--gaming).

---

## Bảng map nhanh

| Loại khách / mục đích | Category | `recommended-configurations.md` |
|------------------------|----------|-----------------------------------|
| Sinh viên, nhân viên văn phòng, học online | Laptop học tập – Văn phòng | Học tập – Văn phòng |
| Lập trình viên, sinh viên CNTT, dev | Laptop lập trình – IT – CNTT | Lập trình – IT – CNTT |
| Doanh nhân, sales, họp di chuyển | Laptop doanh nhân | Di động – Doanh nhân |
| Công ty, IT doanh nghiệp, bảo mật | Laptop doanh nghiệp | Di động – Doanh nhân *(+ bảo mật)* |
| Mang theo nhiều, du lịch, sinh viên đi học | Laptop mỏng nhẹ | Mỏng nhẹ – Di động cao |
| Designer, editor, kỹ thuật viên đồ họa | Laptop đồ họa – Thiết kế | Đồ họa – Kỹ thuật – Thiết kế |
| Game thủ, esports | Laptop gaming | Gaming |
| Vừa làm việc vừa chơi game | Laptop đa năng – Văn phòng & Gaming | Văn phòng – Làm việc & Gaming |
| Render 3D, CAD, video chuyên nghiệp | Laptop workstation | Đồ họa *(mức nâng cao)* |
| Ngân sách thấp, nhu cầu cơ bản | Laptop giá rẻ – Phổ thông | Học tập – Văn phòng *(tối thiểu)* |
| Người dùng Apple, thiết kế trên Mac | Laptop macOS | macOS (Apple MacBook) |
| Học sinh, tác vụ web nhẹ | Laptop Chrome OS | Học tập – Văn phòng *(thay thế)* |
| Dev Linux, kỹ sư hệ thống | Laptop Linux | Lập trình – IT – CNTT |
| Cần cảm ứng, xoay 360°, vẽ tay | Laptop 2 in 1 | Tùy mục đích chính |

---

## Nhóm 1 — Theo mục đích & đối tượng khách hàng

### Laptop học tập – Văn phòng

**Đối tượng khách hàng:** Sinh viên, học sinh lớn, nhân viên văn phòng, giáo viên, người làm Word/Excel/PowerPoint, học online.

**Từ khóa:** học tập, sinh viên, văn phòng, học online, Zoom, soạn thảo, tra cứu

**Đặc điểm điển hình:**

| Tiêu chí | Mức phổ biến |
|----------|--------------|
| **CPU** | Intel Core 3 / Core 5 / Core i5 U-series; AMD Ryzen 5 |
| **RAM** | 8 GB (tối thiểu); **16 GB khuyến nghị** |
| **GPU** | Tích hợp (Intel UHD, Iris Xe, AMD Radeon) |
| **Ổ cứng** | SSD 256–512 GB+ |
| **Màn hình** | 14–15,6" Full HD / WUXGA |
| **Pin** | ~5–8 giờ thực tế |
| **Trọng lượng** | 1,4–1,8 kg |
| **Ngân sách tham khảo** | 15–22 triệu VNĐ *(catalog hiện từ ~15,4 triệu)* |

**Thương hiệu phổ biến:** Dell, HP, Asus, Acer, Lenovo

**Lưu ý tư vấn:** Phân khúc phổ biến nhất trong catalog Phúc Anh. Ưu tiên RAM 16 GB nếu khách dùng nhiều tab hoặc phần mềm nhẹ.

---

### Laptop lập trình – IT – CNTT

**Đối tượng khách hàng:** Lập trình viên, sinh viên ngành CNTT, kỹ sư phần mềm, người chạy IDE, Docker, máy ảo.

**Từ khóa:** lập trình, code, IT, CNTT, IDE, Android Studio, Visual Studio, Docker, máy ảo

**Đặc điểm điển hình:**

| Tiêu chí | Mức phổ biến |
|----------|--------------|
| **CPU** | Core 5 / Core i5 13th gen+ / Ultra 5 / Ryzen 5 |
| **RAM** | **16 GB khuyến nghị** (8 GB chỉ đủ web dev nhẹ) |
| **GPU** | Tích hợp đủ cho hầu hết dev; GPU rời nếu ML/game dev |
| **Ổ cứng** | SSD 512 GB+ |
| **Màn hình** | 14–16" Full HD — màn lớn hơn nếu ngồi code lâu |
| **Ngân sách tham khảo** | 18–24 triệu VNĐ |

**Thương hiệu phổ biến:** Dell, Lenovo ThinkBook/ThinkPad, HP, Asus

**Lưu ý tư vấn:** Khách cần **Linux** → xem thêm [Laptop Linux](#laptop-linux). Ưu tiên RAM hơn CPU khi ngân sách hạn chế.

---

### Laptop doanh nhân

**Đối tượng khách hàng:** Doanh nhân, quản lý, sales di chuyển nhiều, người họp online và trình chiếu thường xuyên.

**Từ khóa:** doanh nhân, họp online, di chuyển, bền bỉ, sang trọng, trình chiếu

**Đặc điểm điển hình:**

| Tiêu chí | Mức phổ biến |
|----------|--------------|
| **CPU** | Core 5 / Ultra 5 / Core i5–i7 U-series; Ryzen 5 |
| **RAM** | 16 GB |
| **Ổ cứng** | SSD 512 GB–1 TB |
| **Màn hình** | 14" WUXGA hoặc 15,6" FHD |
| **Pin** | Pin lớn (50 Wh+), thời lượng dài |
| **Trọng lượng** | ~1,4–1,7 kg |
| **Cổng kết nối** | USB-C, HDMI, jack tai nghe — quan trọng khi họp |
| **Ngân sách tham khảo** | 20–24 triệu VNĐ |

**Thương hiệu phổ biến:** Dell, HP, Lenovo ThinkPad/ThinkBook

**Lưu ý tư vấn:** Khác [Laptop doanh nghiệp](#laptop-doanh-nghiệp): doanh nhân nhấn di động & thiết kế; doanh nghiệp nhấn bảo mật & triển khai đồng loạt.

---

### Laptop doanh nghiệp

**Đối tượng khách hàng:** Công ty mua số lượng lớn, phòng IT, nhân viên cần máy bền + bảo mật (TPM, vân tay).

**Từ khóa:** doanh nghiệp, công ty, bảo mật, TPM, triển khai hàng loạt, IT công ty

**Đặc điểm điển hình:**

| Tiêu chí | Mức phổ biến |
|----------|--------------|
| **CPU** | Core i5 / Core 5 / Ultra 5 trở lên |
| **RAM** | 16 GB |
| **Độ bền** | Tiêu chuẩn doanh nghiệp (một số dòng ThinkPad, Dell Pro, HP Pro) |
| **Bảo mật** | TPM, vân tay, khóa Kensington |
| **Bảo hành** | Ưu tiên on-site / tại nơi sử dụng |
| **Ngân sách tham khảo** | 18–24 triệu VNĐ / máy *(tùy số lượng & dòng Pro)* |

**Thương hiệu phổ biến:** Dell Pro, Lenovo ThinkPad, HP Pro/EliteBook

**Lưu ý tư vấn:** Khách mua lẻ cá nhân nhưng cần bảo mật → gợi ý dòng Pro tương tự. Đơn số lượng lớn → chuyển Lead Agent.

---

### Laptop mỏng nhẹ

**Đối tượng khách hàng:** Người di chuyển nhiều, du lịch, sinh viên mang máy đi học hàng ngày, người ưu tiên máy gọn.

**Từ khóa:** mỏng nhẹ, nhỏ gọn, mang theo, ultrabook, du lịch

**Đặc điểm điển hình:**

| Tiêu chí | Mức phổ biến |
|----------|--------------|
| **CPU** | Core 3 / Core 5 / Core i5 U-series (tiết kiệm điện) |
| **RAM** | 8–16 GB |
| **Trọng lượng** | **~1,4–1,55 kg** |
| **Màn hình** | 13–14" FHD / FHD+ / WUXGA |
| **Ổ cứng** | SSD 512 GB |
| **Ngân sách tham khảo** | 15–24 triệu VNĐ |

**Thương hiệu phổ biến:** Asus Vivobook 14, Dell 14", HP 14"

**Lưu ý tư vấn:** Trade-off: ít cổng hơn, màn nhỏ hơn, khả năng nâng cấp hạn chế. Có thể trùng với [Laptop học tập – Văn phòng](#laptop-học-tập--văn-phòng) hoặc [Laptop doanh nhân](#laptop-doanh-nhân).

---

### Laptop đồ họa – Thiết kế

**Đối tượng khách hàng:** Designer, họa sĩ digital, editor ảnh/video, kỹ thuật viên đồ họa, kiến trúc sư (CAD nhẹ).

**Từ khóa:** đồ họa, thiết kế, Photoshop, Illustrator, Premiere, render, CAD

**Đặc điểm điển hình:**

| Tiêu chí | Mức phổ biến |
|----------|--------------|
| **CPU** | Core i7 / Ultra 7 / Ryzen 7 H-series |
| **RAM** | 16 GB+ (render nặng: 32 GB) |
| **GPU** | **GPU rời** — RTX 3050 / 4050 / 5050 hoặc Intel Arc |
| **Màn hình** | 15–16" WUXGA / 2K; ưu tiên 100% sRGB |
| **Ổ cứng** | SSD 512 GB–1 TB |
| **Ngân sách tham khảo** | 24–42 triệu VNĐ *(catalog hiện ít SP chuyên đồ họa)* |

**Thương hiệu phổ biến:** Dell, Asus, Lenovo; có thể dùng dòng gaming có GPU rời

**Lưu ý tư vấn:** Catalog hiện chủ yếu máy văn phòng — có thể gợi ý [Laptop gaming](#laptop-gaming) có GPU rời cho render/video.

---

### Laptop gaming

**Đối tượng khách hàng:** Game thủ, streamer, sinh viên chơi game, người cần hiệu năng đồ họa từ GPU rời.

**Từ khóa:** gaming, chơi game, LOL, Valorant, FPS cao, esports, RTX

**Đặc điểm điển hình:**

| Tiêu chí | Mức phổ biến |
|----------|--------------|
| **CPU** | Ryzen 5 HS / Ryzen 7 / Core i7 HX-series |
| **RAM** | 16 GB |
| **GPU** | NVIDIA RTX 3050 (6 GB) / RTX 4050 / **RTX 5050** trở lên |
| **Màn hình** | 15–15,6" FHD/WUXGA, **144–165 Hz** |
| **Tản nhiệt** | Hệ thống tản nhiệt gaming |
| **Ổ cứng** | SSD 512 GB+ |
| **Ngân sách tham khảo** | 24–42 triệu VNĐ |

**Thương hiệu phổ biến:** Lenovo LOQ/Legion, MSI, Asus TUF/ROG, Dell G-series

**SP trong catalog:** Lenovo LOQ (RTX 3050, ~24 triệu), Legion (RTX 5050, ~42 triệu)

**Lưu ý tư vấn:** Game nhẹ có thể chạy trên máy không GPU rời — phải nói rõ hạn chế. Ngân sách <24 triệu: catalog hiện không có gaming GPU rời. Khách **vừa làm việc vừa chơi game** → xem [Laptop đa năng – Văn phòng & Gaming](#laptop-đa-năng--văn-phòng--gaming).

---

### Laptop đa năng – Văn phòng & Gaming

**Đối tượng khách hàng:** Sinh viên, nhân viên văn phòng, freelancer vừa làm Word/Excel/họp online vừa chơi game; người chỉ muốn **một máy** cho cả công việc và giải trí.

**Từ khóa:** vừa làm việc vừa chơi game, đa năng, office + gaming, làm việc và game, sinh viên chơi game

**Đặc điểm điển hình:**

| Tiêu chí | Mức phổ biến |
|----------|--------------|
| **CPU** | Ryzen 5 HS / Core i5 H-series trở lên *(đủ đa nhiệm + game)* |
| **RAM** | **16 GB** *(bắt buộc — Chrome + Office + game)* |
| **GPU** | **RTX 3050+** nếu game AAA / FPS cao; tích hợp chỉ đủ game nhẹ |
| **Ổ cứng** | SSD 512 GB+ |
| **Màn hình** | 15,6" FHD; 144 Hz nếu ưu tiên trải nghiệm game |
| **Trọng lượng** | Thường 1,8–2+ kg *(máy gaming đa năng nặng hơn ultrabook)* |
| **Ngân sách tham khảo** | 24–42 triệu VNĐ *(GPU rời)*; 18–24 triệu *(chỉ game nhẹ) |

**Chiến lược tư vấn:**

| Mức game khách chơi | Hướng gợi ý |
|---------------------|-------------|
| **Nhẹ** (LOL, Valorant, FIFA online) | Máy văn phòng 16 GB + GPU tích hợp — **nói rõ** hạn chế khi game nặng hơn |
| **Trung bình – nặng** (GTA V, Elden Ring, AAA) | **Laptop gaming** có RTX 3050+ — vẫn làm việc tốt, đổi lại nặng & pin ngắn hơn |
| **Cân bằng** (làm việc chính, game buổi tối) | RTX 3050 / 4050, 16 GB RAM, 15,6" — vd LOQ trong catalog |

**Thương hiệu / SP trong catalog:** Lenovo LOQ Gaming (RTX 3050, ~24 triệu) — điểm vào tốt cho hybrid; Legion (RTX 5050) nếu ngân sách cao hơn.

**Trade-off cần nói với khách:**

- Máy **gaming đa năng**: mạnh game + đủ office, nhưng **nặng hơn, pin kém hơn, ồn hơn** máy văn phòng mỏng.
- Máy **văn phòng mỏng**: mang đi học/làm tiện, nhưng **game nặng kém** hoặc phải giảm setting.
- **Không có máy hoàn hảo** cả hai đầu nếu ngân sách ~18–22 triệu — phải hỏi khách ưu tiên **di động** hay **hiệu năng game**.

**Lưu ý tư vấn:** Hỏi thêm *game cụ thể* và *công việc chính* (office / code / đồ họa nhẹ) trước khi gợi ý. Map sang section **Văn phòng – Làm việc & Gaming** trong `recommended-configurations.md`.

---

### Laptop workstation

**Đối tượng khách hàng:** Chuyên gia render 3D, CAD/CAE, biên tập video 4K, phân tích dữ liệu nặng, kiến trúc sư.

**Từ khóa:** workstation, render 3D, CAD, CAE, video 4K, hiệu năng cực cao

**Đặc điểm điển hình:**

| Tiêu chí | Mức phổ biến |
|----------|--------------|
| **CPU** | Core i7/i9 HX, Ryzen 9, Xeon / Threadripper (dòng chuyên dụng) |
| **RAM** | 32 GB+ |
| **GPU** | RTX 4050/5050 trở lên hoặc GPU workstation (Quadro/RTX A-series) |
| **Màn hình** | 15–17" 2K/4K, chuẩn màu cao |
| **Ổ cứng** | SSD 1 TB+ |
| **Ngân sách tham khảo** | 35 triệu VNĐ trở lên |

**Lưu ý tư vấn:** **Chưa có workstation chuyên dụng** trong catalog hiện tại — gợi ý gaming cao cấp gần nhất hoặc chuyển Lead Agent cho tư vấn dự án.

---

### Laptop giá rẻ – Phổ thông

**Đối tượng khách hàng:** Người dùng cá nhân ngân sách hạn chế, nhu cầu cơ bản (web, video, office).

**Từ khóa:** giá rẻ, tầm thấp, máy cơ bản, tiết kiệm

**Đặc điểm điển hình:**

| Tiêu chí | Mức phổ biến |
|----------|--------------|
| **CPU** | Core 3 / Ryzen 3 / Ryzen 5 entry |
| **RAM** | 8 GB |
| **Ổ cứng** | SSD 256–512 GB |
| **Màn hình** | 14–15,6" Full HD |
| **Ngân sách tham khảo** | Dưới 15 triệu VNĐ *(catalog hiện **chưa có** SP dưới ~15,4 triệu)* |

**Lưu ý tư vấn:** Gợi ý máy **rẻ nhất trong catalog** hoặc nói rõ cần tăng ngân sách ~1–2 triệu. Không nhầm với máy cũ/second-hand nếu không có trong `products.md`.

---

## Nhóm 2 — Theo hệ điều hành

*Phân loại bổ sung khi khách hỏi về OS hoặc hệ sinh thái — có thể kết hợp với Nhóm 1.*

### Laptop macOS

**Đối tượng khách hàng:** Người dùng Apple, designer trên Mac, người trong hệ sinh thái iPhone/iPad.

**Từ khóa:** MacBook, macOS, Apple, M1, M2, M3, M4

**Đặc điểm điển hình:**

| Tiêu chí | Mức phổ biến |
|----------|--------------|
| **CPU** | Apple Silicon (M-series) |
| **RAM** | 8 GB tối thiểu; **16 GB khuyến nghị** |
| **Ổ cứng** | SSD 256–512 GB+ |
| **Màn hình** | Retina 13–16" |

**Lưu ý tư vấn:** **`products.md` hiện chưa có MacBook.** Không gợi ý SP Apple nếu không có trong context — chuyển Lead Agent hoặc gợi ý Windows tươ đương.

---

### Laptop Chrome OS

**Đối tượng khách hàng:** Học sinh, người dùng web/cloud chính, ngân sách thấp, tác vụ nhẹ.

**Từ khóa:** Chromebook, Chrome OS, Google, học sinh

**Đặc điểm điển hình:**

| Tiêu chí | Mức phổ biến |
|----------|--------------|
| **Hệ điều hành** | Chrome OS |
| **CPU** | Intel Celeron / Core i3 / MediaTek |
| **RAM** | 4–8 GB |
| **Ổ cứng** | eMMC hoặc SSD nhỏ (phụ thuộc cloud) |

**Lưu ý tư vấn:** Catalog Windows hiện tại phủ tốt hơn Chromebook — nếu không có Chromebook trong `products.md`, gợi ý [Laptop học tập – Văn phòng](#laptop-học-tập--văn-phòng) Windows tương đương.

---

### Laptop Linux

**Đối tượng khách hàng:** Lập trình viên, kỹ sư hệ thống, sinh viên CNTT muốn cài Ubuntu/Fedora/Debian.

**Từ khóa:** Linux, Ubuntu, Fedora, dual boot, open source

**Đặc điểm điển hình:**

| Tiêu chí | Mức phổ biến |
|----------|--------------|
| **Hệ điều hành** | Linux (tự cài) hoặc dual boot với Windows |
| **CPU / RAM** | Theo [Laptop lập trình – IT – CNTT](#laptop-lập-trình--it--cntt) |
| **Tương thích** | Một số dòng Dell XPS, ThinkPad, System76 — kiểm tra driver |

**Lưu ý tư vấn:** Hầu hết SP trong catalog chạy **Windows sẵn** — khách có thể tự cài Linux. Nói rõ nếu context không ghi hỗ trợ Linux chính hãng.

---

## Nhóm 3 — Theo thiết kế máy

*Áp dụng chồng lên Nhóm 1 — khách chọn form factor trước, rồi lọc theo mục đích.*

### Laptop 2 in 1

**Đối tượng khách hàng:** Người cần cảm ứng, xoay 360°, vẽ tay (stylus), dùng như tablet.

**Từ khóa:** 2 in 1, convertible, cảm ứng, xoay 360, tablet, stylus

**Đặc điểm điển hình:**

| Tiêu chí | Mức phổ biến |
|----------|--------------|
| **Thiết kế** | Convertible (xoay) hoặc Detachable (tách bàn phím) |
| **Màn hình** | Cảm ứng, thường 13–15" |
| **Giá** | Thường cao hơn laptop truyền thống cùng cấu hình |

**Lưu ý tư vấn:** Map mục đích chính (học tập / doanh nhân / đồ họa) rồi lọc SP 2-in-1 trong `products.md` nếu có.

---

## Phân loại đã gộp / đổi tên (so với bản cũ)

| Bản cũ | Xử lý |
|--------|--------|
| Laptop sinh viên, văn phòng | → **Laptop học tập – Văn phòng** (cập nhật RAM 16 GB, CPU Core 5) |
| Laptop giá rẻ dành cho cá nhân | → **Laptop giá rẻ – Phổ thông** (tách rõ, ghi chú catalog) |
| Laptop sử dụng macOS | → **Laptop macOS** (Nhóm 2) |
| Laptop đồ họa | → **Laptop đồ họa – Thiết kế** (GPU RTX 3050+, RAM 16 GB+) |
| Laptop Gaming | → **Laptop gaming** (RTX 3050/5050, 144 Hz+) |

## Phân loại bổ sung mới

- **Laptop lập trình – IT – CNTT** — trước chỉ lẫn trong Linux / sinh viên  
- **Laptop giá rẻ – Phổ thông** — tách khỏi sinh viên (ngân sách vs mục đích)  
- **Bảng map nhanh** — liên kết category ↔ `recommended-configurations.md`  
- **Khung thống nhất** — đối tượng, từ khóa, bảng spec, thương hiệu, lưu ý tư vấn  

## Gợi ý cho agent

1. Khách hỏi *"laptop gaming là gì?"* → đọc section [Laptop gaming](#laptop-gaming), không cần liệt kê SP trừ khi được yêu cầu.  
2. Khách hỏi *"nên mua loại nào?"* → hỏi mục đích + ngân sách → map bảng trên → `recommended-configurations.md` → `products.md`.  
3. Một SP có thể thuộc nhiều category (vd: Vivobook 14 = học tập + mỏng nhẹ) — nêu đủ lý do khi gợi ý.
