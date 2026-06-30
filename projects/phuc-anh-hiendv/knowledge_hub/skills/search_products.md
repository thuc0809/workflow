---
name: search_products
description: >-
  Hướng dẫn kỹ thuật gọi MCP server `products` để tìm laptop Phúc Anh: tách query
  vs filters, detect spec sang filter, whitelist 17 attribute, ngân sách ±2 triệu,
  filter brand đúng case, Mac dùng query contains, và fallback khi total:0. Đọc
  trước mỗi lần search_products.
metadata:
  revision: 1
  updated-on: "2026-06-30"
  source: tech
  tags: "mcp, search_products, filter, query, detect spec, ngan sach, fallback, brand, mac, attributes, laptop, search rule"
---

# SKILL — Tìm laptop qua MCP `products`

> Đọc tài liệu này **trước mỗi lần** `search_products`. Chi tiết 1 SP: `hiendv/skills/get_product`. Khách hỏi "CPU mới nhất": xem mục 9.

## 1. MCP tools

| Tool | Input chính | Mục đích |
|------|-------------|----------|
| `list_categories` | — | Liệt kê category |
| `get_category_schema` | `category: "laptop"` | Lấy schema field — gọi lần đầu session hoặc khi filter bị reject |
| `search_products` | `category`, `filters`, `query`, `sort`, `limit` | Tìm laptop theo filter/query |
| `get_product` | `id` hoặc `url` | Chi tiết 1 SP |

> ⚠️ Tên/tham số tool theo pattern catalog chuẩn. Nếu endpoint `products` khác → điều chỉnh tài liệu này.

### Filter operators

| Op | Dùng cho |
|----|----------|
| `eq` | Khớp chính xác (brand, in_stock, gpu_type) — **brand phân biệt hoa/thường** |
| `ne` | Khác (vd `gpu_type ne onboard`) |
| `gte` / `lte` | Số (giá, RAM, SSD, màn) |
| `in` | Nhiều giá trị (`brand in ["Dell","Asus"]`) |
| `contains` | tags, brand (partial), `attributes.*` string |

## 2. SEARCH RULE — detect spec TRƯỚC

```text
1. Đọc câu hỏi → detect spec (CPU, RAM, SSD, màn, GPU, OS…)
2. query   ← tên dòng / mã SKU (ngắn, 2–6 từ)
3. filters ← brand + attributes.* (spec đã detect) + in_stock eq true
4. Gọi search_products (limit: 10)
```

**Cấm** gọi `search_products` với `query` chứa spec (vd `"Dell Pro 14 Essential Core 5 120U"`) khi chưa tách spec sang filter → thường `total: 0`.

### Query vs Filters

| Giữ trong `query` | Đưa sang `filters` | **Không** vào `query` |
|-------------------|---------------------|------------------------|
| Dòng máy, model, mã SKU (`PV14250`, `ThinkPad T14S GEN 6`) | `brand eq` | RAM (`32GB`) |
| | `attributes.ram_gb`, `storage_gb`… | SSD (`1TB`), CPU chi tiết (`Core 5 120U`), màn (`14" WUXGA`), OS |

## 3. Cấu trúc request

```json
{
  "category": "laptop",
  "query": "tên dòng hoặc mã SKU (tùy chọn)",
  "filters": [
    { "field": "in_stock", "op": "eq", "value": true },
    { "field": "brand", "op": "eq", "value": "Asus" },
    { "field": "price_vnd", "op": "gte", "value": 18000000 },
    { "field": "price_vnd", "op": "lte", "value": 22000000 },
    { "field": "attributes.ram_gb", "op": "gte", "value": 16 }
  ],
  "sort": { "field": "price_vnd", "order": "asc" },
  "limit": 10
}
```

| Tham số | Bắt buộc | Mô tả |
|---------|----------|-------|
| `category` | Có | Luôn `"laptop"` |
| `filters` | Khuyến nghị | Luôn kèm `in_stock eq true` khi tư vấn mua |
| `query` | Tùy | Tên dòng / mã SKU. **Mac:** xem mục 6 |
| `sort` | Tùy | `{ "field": "...", "order": "asc"\|"desc" }` |
| `limit` | Có | **Luôn 10** — cấm `limit: 1` |

## 4. Whitelist 17 attribute

Catalog laptop chỉ có **17 field** trong `attributes`. **Cấm** filter field không có trong bảng.

| Field | Kiểu | Filter | Ví dụ value |
|-------|------|--------|-------------|
| `screen` | string | `contains` | `"WUXGA"`, `"OLED"` |
| `screen_inch` | string | — (chỉ hiển thị) | `"14.0"` |
| `screen_inch_x10` | number | `eq`/`gte`/`lte` | `140` (14"), `156` (15.6") |
| `gpu_type` | string | `eq`/`ne` | `onboard`, `rtx`, `gtx`, `amd_dedicated` |
| `cpu_brand` | string | `eq` | `intel`, `amd` |
| `cpu_series` | string | `eq` | `core_5`, `core_7`, `ryzen` |
| `gpu_model` | string | `contains` | `"RTX 5050"`, `"Intel Iris Xe"` |
| `cpu` | string | `contains` | `"Core 5 120U"`, `"Ryzen AI 7 445"` |
| `ram_gb` | number | `eq`/`gte` | `16`, `32` |
| `ram` | string | — (hiển thị) | `"32GB"` |
| `storage_type` | string | `eq` | `ssd` |
| `storage` | string | — (hiển thị) | `"1TB SSD"` |
| `storage_gb` | number | `eq`/`gte` | `512`, `1024` (1TB) |
| `gpu` | string | — (hiển thị) | `"Intel Iris Xe"` |
| `cpu_ghz` | string/number | `eq` | `"2.0"` |
| `os` | string | `contains` | `"Windows 11 Home"` |
| `gpu_vram_gb` | number | `eq` | `8`, `6` |

**Lưu ý:**
- Màn hình: luôn filter bằng `screen_inch_x10` (number), **không** dùng `screen_inch` (string).
- GPU model + VRAM (vd *RTX 5050 8GB*): tách `gpu_model contains "RTX 5050"` + `gpu_vram_gb eq 8` — **cấm** `gpu_model contains "RTX 5050 8GB"`.

## 5. Map nhu cầu → filter

| Ý khách | Filter |
|---------|--------|
| Tầm/khoảng X triệu (một mốc) | `gte (X−2)tr`, `lte (X+2)tr` — xem mục 6 |
| Khoảng X–Y triệu (rõ) | `gte Xtr`, `lte Ytr` |
| Dưới X triệu | `price_vnd lte Xtr` |
| Từ X triệu trở lên | `price_vnd gte Xtr` |
| Hãng | `brand eq "Asus"` (đúng case — mục 6) |
| RAM ≥ 16GB | `attributes.ram_gb gte 16` |
| SSD ≥ 512GB | `attributes.storage_gb gte 512` |
| Core 5 / Core 7 | `attributes.cpu_series eq core_5` / `core_7` |
| CPU Intel/AMD | `attributes.cpu_brand eq intel` / `amd` |
| Màn ≤ 14" / 15.6" | `screen_inch_x10 lte 140` / `eq 156` |
| GPU RTX / onboard | `attributes.gpu_type eq rtx` / `onboard` |
| Chơi game | `attributes.gpu_type ne onboard` |
| Văn phòng / học tập | `tags contains van_phong` / `hoc_tap`; ưu tiên `gpu_type onboard` |
| Gaming / đồ họa | `tags contains gaming` / `do_hoa` |
| CPU mới nhất | **cấm** sort `attributes.cpu`; xếp hạng thủ công — xem mục 9 |

### Tags
`hoc_tap` (sinh viên, học online) · `van_phong` (làm văn phòng) · `gaming` (game, RTX/GTX) · `do_hoa` (render, edit video).

## 6. Hai ngoại lệ quan trọng

### 6.1 Brand đúng case

Filter `eq` **phân biệt hoa/thường**. Giá trị hợp lệ (copy đúng):
`Asus` · `Dell` · `Acer` · `Lenovo` · `HP` · `MSI` · `Apple` · `Microsoft` · `Gigabyte`

**Cấm** `asus`, `dell`, `hp` → `total: 0` dù có máy. `total: 0` do sai case → search lại đúng case trước khi báo hết hàng.

### 6.2 Ngân sách một mốc → ±2 triệu

Khách nói **một mốc** (*"20 triệu"*, *"tầm 20 triệu"*) → **không** search đúng 20.000.000:
```text
price_min = (X − 2) × 1_000_000
price_max = (X + 2) × 1_000_000
```
| Khách nói | gte | lte |
|-----------|-----|-----|
| 20 triệu | 18.000.000 | 22.000.000 |
| 25 triệu | 23.000.000 | 27.000.000 |

**Không** áp dụng ±2 khi: khoảng rõ (15–18tr → đúng X–Y); *dưới X* (chỉ lte); *từ X trở lên* (chỉ gte). Không ra kết quả → nới **±5 triệu** hoặc +10–20%.

### 6.3 Mac (Apple)

Catalog lưu `brand: "Apple"` — không có `MacBook`/`Mac`. Riêng Mac: dùng `query contains` **trong filters** (không root `query`) + `brand eq "Apple"`.

```json
{
  "category": "laptop",
  "filters": [
    { "field": "in_stock", "op": "eq", "value": true },
    { "field": "brand", "op": "eq", "value": "Apple" },
    { "field": "query", "op": "contains", "value": "MacBook Air" }
  ],
  "limit": 10
}
```

## 7. FALLBACK khi total: 0 — nguyên tắc cắt giảm thuộc tính

Áp dụng **sau** lần search đã detect spec + query ngắn mà vẫn `total: 0`. **Không** trả khách ngay — cắt giảm dần rồi search lại, **đến khi có 1–3 SP** để gợi ý.

### Nguyên tắc: giữ thuộc tính LÕI, cắt thuộc tính PHỤ trước

- **LÕI (cắt cuối / không cắt):** `in_stock`; **ngân sách** (NỚI rộng, không bỏ); và thuộc tính **định nghĩa nhu cầu** của khách:
  - Gaming / game engine → `gpu_type` (RTX/rời)
  - Lập trình / Docker → `ram_gb`
  - Đồ họa → `gpu_type` rời + `ram_gb`
  - Mỏng nhẹ → `screen_inch_x10`
  - **UC1 tra 1 máy cụ thể** → giữ `query` + `brand` (mục tiêu là đúng máy đó)
- **PHỤ (cắt trước):** thẩm mỹ / "nice-to-have" không đổi bản chất nhu cầu — màn (panel/kích thước), OS, mã CPU/GPU cụ thể, dung lượng SSD chính xác, hãng (nếu khách không cố định).

### Thứ tự cắt (cắt TRƯỚC → giữ đến CUỐI)

| Bước | Cắt | Ghi chú |
|------|-----|---------|
| 1 | `screen` (OLED/WUXGA), `screen_inch_x10` | thẩm mỹ — trừ khi khách yêu cầu mỏng nhẹ / màn cụ thể |
| 2 | `os` | cài được sau |
| 3 | `cpu` (mã chip cụ thể) | giữ `cpu_series` + `cpu_brand` |
| 4 | `gpu_model` (mã cụ thể) | **giữ** `gpu_type` |
| 5 | `storage_type`, `cpu_ghz` | |
| 6 | `storage_gb` | giảm bậc (1TB → 512GB) trước khi bỏ |
| 7 | `brand` | chỉ khi khách **không** cố định hãng |
| 8 | `ram_gb` | giảm bậc (32 → 16) — ảnh hưởng hiệu năng, cắt muộn |
| 9 | **Nới ngân sách** ±5tr / +10–20% | nới thay vì bỏ — giữ đúng phân khúc |
| 10 | thuộc tính **LÕI** của nhu cầu (vd `gpu_type` rtx) | **CẮT CUỐI CÙNG** — nếu phải cắt → đổi bản chất tư vấn, **phải báo khách** (xem dưới) |

→ Sau mỗi bước cắt: search lại. Có **1–3 SP** phù hợp → dừng, gợi ý ngay. Vẫn 0 → cắt tiếp bước sau.

### Cắt thuộc tính LÕI = phải báo khách (không im lặng đưa máy sai nhu cầu)

Nếu chỉ còn cách cắt thuộc tính **định nghĩa nhu cầu** (vd khách cần gaming nhưng tầm giá chỉ có máy onboard) → **cấm** lặng lẽ đưa máy sai nhu cầu. Báo tự nhiên + gợi ý nâng ngân sách hoặc đổi kỳ vọng:

```text
Tầm [X] triệu bên em chưa có máy chơi game (card rời) ạ — để chiến [game/phần mềm] mượt
thì khoảng [Y] triệu trở lên. Anh/chị nâng tầm này được không, hay em gợi ý máy nhẹ hơn
trong [X] triệu ạ?
```

### Bước cuối cùng

Sau mọi bước vẫn 0 → laptop rẻ nhất còn hàng (`in_stock eq true`, sort `price_vnd asc`) → vẫn đưa **1–3 SP** gần nhất. Chỉ báo "không tìm thấy" SAU khi đã thử hết — nói tự nhiên, không lộ filter (xem quy tắc độ dài trong instruction prompt).

## 8. Ví dụ đúng

**Detect spec — IdeaPad Slim 5 83S1003GVN (AI 7 445/32GB/1TB/14" WUXGA/Win11):**
```json
{
  "category": "laptop",
  "query": "83S1003GVN",
  "filters": [
    { "field": "brand", "op": "eq", "value": "Lenovo" },
    { "field": "in_stock", "op": "eq", "value": true },
    { "field": "attributes.cpu", "op": "contains", "value": "Ryzen" },
    { "field": "attributes.ram_gb", "op": "eq", "value": 32 },
    { "field": "attributes.storage_gb", "op": "eq", "value": 1024 },
    { "field": "attributes.screen_inch_x10", "op": "eq", "value": 140 },
    { "field": "attributes.os", "op": "contains", "value": "Windows 11" }
  ],
  "limit": 10
}
```

**Gaming budget 25 triệu (23–27tr):**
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

## 9. CPU mới nhất — xếp hạng thủ công

Chỉ áp dụng khi khách hỏi *"CPU mới nhất"*, *"chip mới"*, *"thế hệ CPU mới"*.

Catalog **không có** field thế hệ / ngày ra mắt CPU. `attributes.cpu` là **chuỗi mô tả** (`"Core 5 120U"`, `"Ultra 5 225H"`). Sort `attributes.cpu` / `cpu_series` / `cpu_brand` / `cpu_ghz` **không** cho biết mới hay cũ.

**Cấm:** `{ "sort": { "field": "attributes.cpu", "order": "desc" } }`

**Luồng đúng:**
```text
1. Filter nhu cầu + giá + in_stock (vd tags van_phong, price_vnd lte)
2. search_products — sort price_vnd asc hoặc bỏ sort; limit 10
3. Đọc attributes.cpu từng SP trong results
4. Xếp hạng thủ công theo bảng dưới (mới → cũ)
5. Trả lời SP có CPU đứng cao nhất; cần chi tiết → get_product
```

Nếu 10 SP đầu không có dòng CPU thế hệ cao → search thêm (cùng filter giá/tag) với `attributes.cpu contains` lần lượt: `"Ultra"`, `"Ryzen AI"`, `"Snapdragon"`, `"Core 7"` → gộp và xếp hạng.

### Bảng thế hệ CPU (mới → cũ) — so khớp `attributes.cpu`

| Ưu tiên | Nhận diện (contains / pattern) | Ví dụ |
|---------|-------------------------------|-------|
| 1 | Snapdragon X Elite, X2 | X Elite, X2 Elite |
| 2 | Snapdragon X1E, X Plus, X1 | X1E-84-100 |
| 3 | Core Ultra 9, Ultra 7 | Ultra 7 265H |
| 4 | Core Ultra 5, Ultra 3 | Ultra 5 225H |
| 5 | Ryzen AI 9, Ryzen AI 7 | Ryzen AI 7 445 |
| 6 | Ryzen AI 5 | Ryzen AI 5 340 |
| 7 | Core 7 + mã 1xxU | Core 7 150U, 160U |
| 8 | Core 5 + mã 1xxU | Core 5 120U, 210U |
| 9 | Ryzen 7 8, Ryzen 5 8 | 8845HS, 8640U |
| 10 | Core i7 thế hệ 12–14 | i7-1355U, i7-1360P |
| 11 | Ryzen 7 7, Ryzen 5 7 | 7735U, 7530U |
| 12 | Core i5 thế hệ 12–14 | i5-1335U, i5-1240P |
| 13 | Còn lại / Celeron / N-series | N100, N200 |

Cùng một bậc → liệt kê các máy, nêu rõ cùng thế hệ. **Mạnh nhất ≠ mới nhất.**

**Ví dụ** — *"Laptop văn phòng dưới 23 triệu, máy nào CPU mới nhất?"*:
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
→ Đọc `attributes.cpu` từng kết quả → xếp hạng theo bảng → gợi ý máy đứng đầu.

## 10. Checklist

```
[ ] Đã detect spec → map filters (không nhét spec vào query)
[ ] search_products: limit = 10 (không limit: 1)
[ ] in_stock eq true khi tư vấn mua
[ ] Ngân sách một mốc → ±2 triệu
[ ] Brand eq đúng case (Asus, Dell, Apple…)
[ ] Mac: query contains trong filters + brand Apple
[ ] GPU model + VRAM tách 2 filter
[ ] Chỉ filter trong 17 attribute whitelist
[ ] total=0 → fallback: cắt thuộc tính PHỤ trước, giữ LÕI (nhu cầu) + nới NS; search lại đến khi có 1–3 SP
[ ] Phải cắt thuộc tính LÕI (vd gaming→onboard) → báo khách, không im lặng đưa máy sai nhu cầu
[ ] CPU mới nhất: cấm sort cpu; xếp hạng thủ công theo bảng thế hệ (mục 9)
```
