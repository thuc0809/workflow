# Reference — Laptop filters & tags

## MCP tools

| Tool | Input chính |
|------|-------------|
| `list_categories` | (không cần) |
| `get_category_schema` | `category: "laptop"` |
| `search_products` | `category`, `filters`, `query`, `sort`, `limit` |
| `get_product` | `id` hoặc `url` |

## Filter operators

| Op | Dùng cho |
|----|----------|
| `eq` | Khớp chính xác (brand, in_stock, gpu_type) — **brand phân biệt hoa/thường** |
| `ne` | Khác (vd. gpu_type ne onboard) |
| `gte` / `lte` | Số (giá, RAM, SSD, màn hình) |
| `in` | Nhiều giá trị (brand in ["Dell","Asus"]) |
| `contains` | tags, brand (partial) |

## Fields laptop (whitelist)

### Root (ngoài `attributes`)

| Field | Kiểu | Gợi ý |
|-------|------|--------|
| `price_vnd` | number | Giá VND nguyên (18tr → 18000000) |
| `brand` | string | **eq:** `Asus`, `Dell`, `Acer`, `Lenovo`, `HP`, `MSI`, `Apple`, `Microsoft`, `Gigabyte` |
| `in_stock` | boolean | `true` khi tư vấn mua |
| `tags` | array | `gaming`, `hoc_tap`, `van_phong`, `do_hoa` |

### `attributes` — 17 field (đúng schema catalog)

**Màn hình · CPU · GPU**

| Field | Kiểu | Filter |
|-------|------|--------|
| `attributes.screen` | string | `contains` |
| `attributes.screen_inch` | string | hiển thị — dùng `screen_inch_x10` để filter |
| `attributes.screen_inch_x10` | number | `eq` / `gte` / `lte` |
| `attributes.gpu_type` | string | `eq` — `onboard`, `rtx`, `gtx`, `amd_dedicated` |
| `attributes.cpu_brand` | string | `eq` — `intel`, `amd` |
| `attributes.cpu_series` | string | `eq` — `core_5`, `core_7`, `ryzen` |
| `attributes.gpu_model` | string | `contains` |
| `attributes.cpu` | string | `contains` |

**RAM · ổ cứng**

| Field | Kiểu | Filter |
|-------|------|--------|
| `attributes.ram_gb` | number | `eq` / `gte` |
| `attributes.ram` | string | hiển thị — filter bằng `ram_gb` |
| `attributes.storage_type` | string | `eq` — `ssd` |
| `attributes.storage` | string | hiển thị — filter bằng `storage_gb` |
| `attributes.gpu` | string | hiển thị — filter bằng `gpu_type` + `gpu_model` |
| `attributes.cpu_ghz` | string/number | `eq` |
| `attributes.storage_gb` | number | `eq` / `gte` |

**OS · VRAM**

| Field | Kiểu | Filter |
|-------|------|--------|
| `attributes.os` | string | `contains` |
| `attributes.gpu_vram_gb` | number | `eq` |

**Cấm** filter field `attributes.*` không có trong bảng trên.

## Ngân sách — ±2 triệu

Một mốc (*tầm 20 triệu*, *có 20 triệu*) → luôn filter:

- `price_vnd gte (X − 2) × 1_000_000`
- `price_vnd lte (X + 2) × 1_000_000`

Ví dụ 20 triệu → **18.000.000 – 22.000.000**.

Không áp dụng ±2 khi khách nêu khoảng rõ (15–18 triệu) hoặc *dưới* / *từ X trở lên*.

## Tag → nhu cầu khách

| Tag | Khi nào dùng |
|-----|----------------|
| `hoc_tap` | Sinh viên, học online, budget thấp–trung |
| `van_phong` | Làm văn phòng, doanh nghiệp |
| `gaming` | Chơi game, LOQ/Nitro/ROG, RTX/GTX |
| `do_hoa` | Render, edit video nhẹ, RAM cao |

## Sort phổ biến

| Mục đích | sort |
|----------|------|
| Rẻ nhất | `{ "field": "price_vnd", "order": "asc" }` |
| RAM cao | `{ "field": "attributes.ram_gb", "order": "desc" }` |
| A–Z | `{ "field": "name", "order": "asc" }` |

**Cấm sort** để tìm *CPU mới nhất* / *thế hệ mới*:

- `attributes.cpu`, `attributes.cpu_series`, `attributes.cpu_brand`, `attributes.cpu_ghz`

`attributes.cpu` là chuỗi mô tả — sort chữ cái ≠ thế hệ. Luồng: filter đúng → `limit: 10` → đọc `attributes.cpu` → xếp hạng theo bảng thế hệ trong `SKILL.md` (**CPU mới nhất**).

## CPU mới nhất (tóm tắt)

1. Filter: `in_stock`, `tags` (vd. `van_phong`), `price_vnd` — *dưới X triệu* → `lte` (không ±2).
2. `search_products` — **không** sort theo CPU.
3. Xếp hạng `attributes.cpu` theo bảng thế hệ (Ultra / Ryzen AI / Snapdragon / Core 7 1xxU …).
4. Cần chi tiết → `get_product`.

## `limit` (search_products)

| Tình huống | Giá trị |
|------------|---------|
| Mặc định | **10** |
| Hỏi chi tiết 1 tên máy | **10** — cùng tên có nhiều SKU |
| Tư vấn / so sánh | **10** |
| **Cấm** | `limit: 1` |

Sau search chi tiết → luôn `get_product` theo `id`/`url` đã chọn.

## Rút gọn `query` — detect spec trước khi search

**Thứ tự:** đọc câu hỏi → detect spec → `query` (tên dòng / mã SKU) + `filters` (attributes) → gọi tool.

Spec có thể nằm trong ngoặc, sau tên máy, hoặc rải rác — **luôn map sang filter**, không vào `query`.

| `query` (ngắn) | `filters` — detect từ câu hỏi |
|----------------|-------------------------------|
| Dòng + thế hệ hoặc mã model | `brand eq` |
| | CPU → `cpu`, `cpu_series`, `cpu_brand`, `cpu_ghz` |
| | RAM → `ram_gb` |
| | SSD → `storage_gb`, `storage_type` |
| | Màn → `screen_inch_x10`, `screen contains` |
| | GPU → `gpu_type`, `gpu_model`, `gpu_vram_gb` |
| | OS → `os contains` |

**Không filter:** màu, vỏ, bảo hành (2Y/3Y).

Chi tiết map từng field → `SKILL.md` **Trích spec từ câu hỏi**.

`total: 0` (sau search đúng rule) → fallback: bỏ filter dần / rút `query` — cấm trả lời ngay.

## Brand — giá trị `eq` (copy đúng)

`Asus` · `Dell` · `Acer` · `Lenovo` · `HP` · `MSI` · `Apple` · `Microsoft` · `Gigabyte`

Không dùng: `asus`, `dell`, `hp`, …

## Map Mac → Apple

Catalog lưu **`brand: "Apple"`** — không có `MacBook` / `Mac`.

**Chỉ riêng Mac:** dùng filter `query contains` trong `filters` (không root `"query"`).

| Khách nói | `brand` | `query contains` |
|-----------|---------|------------------|
| MacBook, Mac, Apple | `Apple` | — hoặc `MacBook` |
| Mac M5, MacBook M5 | `Apple` | `M5` |
| Mac M1–M4 | `Apple` | `M1` … `M4` |
| MacBook Air | `Apple` | `MacBook Air` |
| MacBook Pro | `Apple` | `MacBook Pro` |
| MacBook Neo / Mac Neo | `Apple` | `Mac Neo` / `Macbook Neo` |
| iMac | `Apple` | `iMac` |

Cấm: `brand eq "MacBook"` · `brand eq "Mac"` · `macbook`

## GPU — model + VRAM

Khách nói *RTX 5050 8GB* → **tách**, không `contains "RTX 5050 8GB"`:

| Filter | Ví dụ |
|--------|-------|
| `attributes.gpu_type eq rtx` | RTX |
| `attributes.gpu_model contains RTX 5050` | model |
| `attributes.gpu_vram_gb eq 8` | VRAM |

## Trường trong kết quả product

Dùng khi tư vấn: `name`, `price_vnd`, `brand`, `url`, `in_stock`, `attributes`, `tags`, `warranty`, `promotions`, `summary`.

## Khuyến mãi (`promotions`)

| Tình huống | Cách trả lời |
|------------|--------------|
| Khách **hỏi ưu đãi / KM / khuyến mãi / sinh viên** | Liệt kê **toàn bộ** mục trong `promotions` từ MCP — **cấm** tóm tắt, gộp ý, hoặc chỉ chọn KM “nổi bật” |
| Tư vấn chung, không hỏi KM | Có thể nhắc ngắn *“đang có ưu đãi”*; nếu liệt kê thì vẫn **đủ** từng dòng trong `promotions` |

**Cấm:** *“Ngoài ra còn các khuyến mãi khác như…”* rồi bỏ sót mục trong array.

Chi tiết format → `SKILL.md` **Khuyến mãi**.
