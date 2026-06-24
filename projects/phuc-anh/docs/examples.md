# Ví dụ tư vấn laptop

---

## GPU model + VRAM

**Khách:** Laptop nào có card đồ họa RTX 5050 8GB?

**MCP call** — tách model và VRAM:

```json
{
  "category": "laptop",
  "filters": [
    { "field": "in_stock", "op": "eq", "value": true },
    { "field": "attributes.gpu_type", "op": "eq", "value": "rtx" },
    { "field": "attributes.gpu_model", "op": "contains", "value": "RTX 5050" },
    { "field": "attributes.gpu_vram_gb", "op": "eq", "value": 8 }
  ],
  "sort": { "field": "price_vnd", "order": "asc" },
  "limit": 10
}
```

**Cấm:** `gpu_model contains "RTX 5050 8GB"`.

Nếu `total: 0` → bỏ `gpu_vram_gb`, giữ `gpu_model contains "RTX 5050"`.

---

## Ví dụ 1 — Ngân sách + học tập

**Khách:** Laptop cho con lớp 10, khoảng 15–18 triệu, học online.

**MCP call:**

```json
{
  "category": "laptop",
  "filters": [
    { "field": "in_stock", "op": "eq", "value": true },
    { "field": "price_vnd", "op": "gte", "value": 15000000 },
    { "field": "price_vnd", "op": "lte", "value": 18000000 },
    { "field": "tags", "op": "contains", "value": "hoc_tap" }
  ],
  "sort": { "field": "price_vnd", "order": "asc" },
  "limit": 10
}
```

**Trả lời mẫu:**

> Trong tầm **15–18 triệu** cho học online, em gợi ý:
>
> **1. Acer Aspire Lite 14** — 18.390.000₫  
> RAM 16GB, SSD 512GB, màn 14 inch — nhẹ, dễ mang đi học.  
> [Link sản phẩm]
>
> **Gợi ý:** Nếu ưu tiên tiết kiệm, chọn máy đầu danh sách; cần màn lớn hơn có thể tăng budget lên ~20 triệu.

---

## Ví dụ 1b — Một mốc ngân sách ±2 triệu

**Khách:** Em có khoảng 20 triệu, làm văn phòng.

**MCP call** (20 ± 2 → 18–22 triệu):

```json
{
  "category": "laptop",
  "filters": [
    { "field": "in_stock", "op": "eq", "value": true },
    { "field": "price_vnd", "op": "gte", "value": 18000000 },
    { "field": "price_vnd", "op": "lte", "value": 22000000 }
  ],
  "sort": { "field": "price_vnd", "order": "asc" },
  "limit": 10
}
```

**Trả lời mẫu:** Gợi ý SP trong khoảng **18–22 triệu** quanh mức 20 triệu khách nêu.

---

## Ví dụ 2 — Gaming

**Khách:** Chơi LMHT, Valorant, budget 25 triệu.

**MCP call** (25 ± 2 → 23–27 triệu):

```json
{
  "category": "laptop",
  "filters": [
    { "field": "in_stock", "op": "eq", "value": true },
    { "field": "price_vnd", "op": "gte", "value": 23000000 },
    { "field": "price_vnd", "op": "lte", "value": 27000000 },
    { "field": "tags", "op": "contains", "value": "gaming" }
  ],
  "sort": { "field": "price_vnd", "order": "desc" },
  "limit": 10
}
```

**Trả lời mẫu:** So sánh GPU (RTX 3050 vs onboard), nhắc LMHT/Valorant chạy tốt với GPU rời.

---

## Ví dụ 3 — MacBook (brand Apple)

**Khách:** MacBook dưới 10 triệu.

**MCP call** — dùng `brand: Apple`, không filter `MacBook`:

```json
{
  "category": "laptop",
  "filters": [
    { "field": "in_stock", "op": "eq", "value": true },
    { "field": "brand", "op": "eq", "value": "Apple" },
    { "field": "price_vnd", "op": "lte", "value": 10000000 }
  ],
  "sort": { "field": "price_vnd", "order": "asc" },
  "limit": 10
}
```

Sau `search_products` → `total: 0`.

**Trả lời mẫu:**

> Hiện shop không có MacBook dưới 10 triệu còn hàng. Anh/chị có thể:
> - Tăng ngân sách lên ~25 triệu trở lên, hoặc
> - Xem laptop Windows cùng tầm giá (Asus, Acer…)
>
> Em tìm giúp phương án Windows trong 10 triệu nhé?

→ Gọi lại search **không** filter Apple, `price_vnd lte 10000000`.

---

## Ví dụ 3b — MacBook Air theo ngân sách

**Khách:** Tư vấn MacBook Air tầm 25 triệu.

**MCP call** (25 ± 2, brand Apple):

```json
{
  "category": "laptop",
  "filters": [
    { "field": "in_stock", "op": "eq", "value": true },
    { "field": "brand", "op": "eq", "value": "Apple" },
    { "field": "query", "op": "contains", "value": "MacBook Air" },
    { "field": "price_vnd", "op": "gte", "value": 23000000 },
    { "field": "price_vnd", "op": "lte", "value": 27000000 }
  ],
  "sort": { "field": "price_vnd", "order": "asc" },
  "limit": 10
}
```

---

## Ví dụ 3c — Mac M5 tham khảo

**Khách:** Cho tôi vài con Mac M5 để tham khảo.

```json
{
  "category": "laptop",
  "filters": [
    { "field": "in_stock", "op": "eq", "value": true },
    { "field": "brand", "op": "eq", "value": "Apple" },
    { "field": "query", "op": "contains", "value": "M5" }
  ],
  "limit": 10
}
```

---

## Ví dụ 4 — Hỏi chi tiết 1 máy

**Khách:** Cho xem kỹ con Dell PV14250. / Laptop Dell Pro 14 Essential PV14250 sử dụng CPU gì?

**Bước 1 — search** (`limit: 10`, không dùng 1):

```json
{
  "category": "laptop",
  "query": "Dell Pro 14 Essential PV14250",
  "filters": [
    { "field": "in_stock", "op": "eq", "value": true }
  ],
  "limit": 10
}
```

**Bước 2 — get_product** (chọn đúng SKU từ kết quả search):

```json
{ "id": "61758" }
```

hoặc dùng `url` từ kết quả search trước đó.

**Trả lời mẫu** *(giọng tư vấn viên — số liệu từ `get_product`)*:

```text
Con Dell Pro 14 Essential PV14250 bên em đang có:

- CPU: Intel Core 5 120U
- RAM: 16GB · SSD: 512GB · Màn: 14 inch
- Giá: … ₫ (cập nhật ngày: …)

[Link mua]

Máy gọn, ổn cho văn phòng. Anh/chị cần em check ưu đãi hoặc so mẫu khác không ạ?
```

**Cấm:** *"Em sẽ tra cứu catalog…"* / *"Dưới đây là cấu hình chi tiết của…"*

---

## Ví dụ 5 — Tên máy dài, hỏi hệ điều hành

**Khách:** Laptop Lenovo ThinkPad T14S GEN 6 (Snapdragon X1E/ 32GB/ 1TB SSD/ 14 inch WUXGA/ Win 11 Pro/ Black/ Carbon/ 3Y) sử dụng hệ điều hành gì?

**Sai** — nhét spec vào `query` → thường `total: 0`:

```json
{
  "category": "laptop",
  "query": "Lenovo ThinkPad T14S GEN 6 Snapdragon X1E 32GB 1TB SSD"
}
```

**Bước 1 — search** (`query` rút gọn + filter):

```json
{
  "category": "laptop",
  "query": "ThinkPad T14S GEN 6",
  "filters": [
    { "field": "brand", "op": "eq", "value": "Lenovo" },
    { "field": "in_stock", "op": "eq", "value": true },
    { "field": "attributes.ram_gb", "op": "eq", "value": 32 },
    { "field": "attributes.storage_gb", "op": "gte", "value": 1000 }
  ],
  "limit": 10
}
```

**Bước 2 — get_product** (SKU khớp 32GB/1TB):

```json
{ "id": "..." }
```

**Trả lời:** Hệ điều hành từ `attributes.os` trong `get_product` (vd. Windows 11 Pro) — không suy từ tiêu đề nếu chưa gọi MCP.

---

## Ví dụ 6 — So sánh 2 máy (detect spec từ câu hỏi)

**Khách:** Giữa Asus Vivobook 14 X1407CA-LY008W Ultra 5 225H và Dell Pro 14 Essential Core 5 120U, máy nào mạnh hơn?

*(Spec không nằm trong ngoặc — vẫn detect `Ultra 5 225H` và `Core 5 120U` từ câu.)*

**Máy 1 — Asus** (`query` = mã SKU, CPU trong filter):

```json
{
  "category": "laptop",
  "query": "X1407CA-LY008W",
  "filters": [
    { "field": "brand", "op": "eq", "value": "Asus" },
    { "field": "in_stock", "op": "eq", "value": true },
    { "field": "attributes.cpu", "op": "contains", "value": "Ultra 5" }
  ],
  "limit": 10
}
```

**Máy 2 — Dell** — **Sai** nếu nhét CPU vào `query`:

```json
{
  "category": "laptop",
  "query": "Dell Pro 14 Essential Core 5 120U"
}
```

**Đúng** — `query` tên dòng + filter CPU (dùng ngay hoặc fallback khi lần trước `total: 0`):

```json
{
  "category": "laptop",
  "query": "Dell Pro 14 Essential",
  "filters": [
    { "field": "brand", "op": "eq", "value": "Dell" },
    { "field": "in_stock", "op": "eq", "value": true },
    { "field": "attributes.cpu_series", "op": "eq", "value": "core_5" },
    { "field": "attributes.cpu", "op": "contains", "value": "120U" }
  ],
  "limit": 10
}
```

**Bước tiếp:** `get_product` từng máy → so sánh `attributes.cpu`, `ram_gb`, `gpu`, giá.

---

## Ví dụ 6b — Detect spec trước (lần 1 đúng)

**Khách:** Dell Pro 14 Essential Core 5 120U còn hàng không?

**Bước 1 — detect (trước tool):** query `Dell Pro 14 Essential`, filter `brand Dell`, `cpu_series core_5`, `cpu contains 120U`.

**Bước 2 — search lần 1 (đúng ngay):**

```json
{
  "category": "laptop",
  "query": "Dell Pro 14 Essential",
  "filters": [
    { "field": "brand", "op": "eq", "value": "Dell" },
    { "field": "in_stock", "op": "eq", "value": true },
    { "field": "attributes.cpu_series", "op": "eq", "value": "core_5" },
    { "field": "attributes.cpu", "op": "contains", "value": "120U" }
  ],
  "limit": 10
}
```

**Cấm lần 1:** `"query": "Dell Pro 14 Essential Core 5 120U"`.

Nếu vẫn `total: 0` → fallback (bỏ `cpu contains`, giữ `cpu_series`) → `get_product` → trả lời.

---

## Ví dụ 7 — Trích đủ attributes từ tiêu đề

**Khách:** IdeaPad Slim 5 14AGP11 83S1003GVN (AI 7 445/ 32GB/ 1TB SSD/ 14 inch WUXGA/ Win11) cấu hình như nào?

**Search** — mã SKU trong `query`, mọi spec trong filter:

```json
{
  "category": "laptop",
  "query": "83S1003GVN",
  "filters": [
    { "field": "brand", "op": "eq", "value": "Lenovo" },
    { "field": "in_stock", "op": "eq", "value": true },
    { "field": "attributes.cpu", "op": "contains", "value": "Ryzen" },
    { "field": "attributes.cpu_brand", "op": "eq", "value": "amd" },
    { "field": "attributes.ram_gb", "op": "eq", "value": 32 },
    { "field": "attributes.storage_gb", "op": "eq", "value": 1024 },
    { "field": "attributes.storage_type", "op": "eq", "value": "ssd" },
    { "field": "attributes.screen_inch_x10", "op": "eq", "value": 140 },
    { "field": "attributes.os", "op": "contains", "value": "Windows 11" }
  ],
  "limit": 10
}
```

`total: 0` → thử lại với `query: "IdeaPad Slim 5 14AGP11"`, hoặc bỏ filter `os` / `screen` trước khi bỏ `ram_gb`.

**Trả lời:** Cấu hình từ `get_product.attributes` — không đọc từ tiêu đề.

---

## Ví dụ 8 — CPU mới nhất trong nhóm (vd. văn phòng dưới 23 triệu)

**Khách:** Trong các laptop văn phòng dưới 23 triệu, máy nào có CPU mới nhất?

**Sai** — sort `attributes.cpu` (chuỗi mô tả, không phản ánh thế hệ):

```json
{
  "sort": { "field": "attributes.cpu", "order": "desc" }
}
```

**Đúng** — filter tag + giá, không sort CPU:

```json
{
  "category": "laptop",
  "filters": [
    { "field": "in_stock", "op": "eq", "value": true },
    { "field": "tags", "op": "contains", "value": "van_phong" },
    { "field": "price_vnd", "op": "lte", "value": 23000000 }
  ],
  "sort": { "field": "price_vnd", "order": "asc" },
  "limit": 10
}
```

**Bước tiếp:** Đọc `attributes.cpu` từng SP → xếp hạng theo bảng thế hệ (Ultra / Ryzen AI / Snapdragon / Core 7 1xxU …) trong SKILL → trả lời máy đứng đầu → `get_product` nếu cần chi tiết.

Nếu 10 SP đầu không có CPU thế hệ cao → search thêm với `attributes.cpu contains "Ultra"` (hoặc `Ryzen AI`, `Snapdragon`) + cùng filter giá/tag.

---

## Ví dụ 9 — Hỏi ưu đãi / sinh viên (liệt kê hết `promotions`)

**Khách:** Tôi là sinh viên, Laptop Lenovo IdeaPad Slim 5 14AGP11 83S1003GVN OLED có ưu đãi gì?

**Bước 1 — search** (`query` mã SKU):

```json
{
  "category": "laptop",
  "query": "83S1003GVN",
  "filters": [
    { "field": "brand", "op": "eq", "value": "Lenovo" },
    { "field": "in_stock", "op": "eq", "value": true }
  ],
  "limit": 10
}
```

**Bước 2 — get_product** → đọc field `promotions`.

**Sai** — chỉ tóm ý chính, bỏ sót KM:

```text
Giảm 1.000.000 ₫ cho học sinh, sinh viên. Ngoài ra còn quà tặng và dịch vụ bảo trì.
```

**Đúng** — liệt kê **từng mục** trong `promotions` (số lượng và nội dung theo MCP thực tế):

```text
Con IdeaPad Slim 5 83S1003GVN OLED bên em đang có các ưu đãi sau ạ:

**Ưu đãi đang áp dụng:**
- Giảm tới 1.000.000 ₫ dành cho học sinh, sinh viên và giáo viên khi mua tại Phúc Anh
- Tặng màn hình Lenovo L24-4c
- Tặng chuột laptop
- Tặng balo thời trang
- Dịch vụ bảo trì bảo dưỡng miễn phí trọn đời

Giá máy: … ₫ (cập nhật ngày: …)
[Link mua]

Anh/chị cần em tư vấn thêm điều kiện nhận ưu đãi không ạ?
```

*(Các dòng bullet phải khớp `promotions` từ `get_product` — ví dụ minh họa format, không bịa nếu MCP khác.)*
