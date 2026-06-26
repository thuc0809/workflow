# DOC — Search Rule MCP Product Catalog

> Tài liệu kỹ thuật tra cứu laptop Phúc Anh qua MCP server **`product-catalog`**.  
> Agent **bắt buộc** gọi `get_knowledge_file` → `sonnn/default/docs/DOC.md` **trước mỗi lần** filter / `search_products`.

---

## 1. MCP Tools

| Tool | Input chính | Mục đích |
|------|-------------|----------|
| `list_categories` | (không cần) | Liệt kê category có trong catalog |
| `get_category_schema` | `category: "laptop"` | Lấy schema field — gọi lần đầu session |
| `search_products` | `category`, `filters`, `query`, `sort`, `limit` | Tìm laptop theo filter/query |
| `get_product` | `id` hoặc `url` | Chi tiết 1 sản phẩm (cấu hình, giá, KM) |

### Filter operators

| Op | Dùng cho |
|----|----------|
| `eq` | Khớp chính xác (brand, in_stock, gpu_type) — **brand phân biệt hoa/thường** |
| `ne` | Khác (vd. `gpu_type ne onboard`) |
| `gte` / `lte` | Số (giá, RAM, SSD, màn hình) |
| `in` | Nhiều giá trị (vd. `brand in ["Dell","Asus"]`) |
| `contains` | tags, brand (partial), `attributes.*` string |

### 1.1 Cấu trúc document products (field tables)

Mỗi product trong catalog có cấu trúc sau. Dùng khi đọc kết quả `search_products` / `get_product`.

#### Root fields (ngoài `attributes`)

| Field | Kiểu | Mô tả |
|-------|------|--------|
| `id` | string | ID nội bộ — dùng cho `get_product` |
| `name` | string | Tên đầy đủ sản phẩm |
| `url` | string | Link trang Phúc Anh |
| `price_vnd` | number | Giá VND nguyên (18tr → `18000000`) |
| `brand` | string | `Asus`, `Dell`, `Acer`, `Lenovo`, `HP`, `MSI`, `Apple`, `Microsoft`, `Gigabyte` |
| `in_stock` | boolean | `true` = còn hàng |
| `tags` | array | `gaming`, `hoc_tap`, `van_phong`, `do_hoa` |
| `warranty` | string | Thông tin bảo hành |
| `promotions` | array | Danh sách khuyến mãi — liệt kê **đủ** khi khách hỏi KM |
| `summary` | string | Tóm tắt marketing (tham khảo) |

#### `attributes` — 17 field (đúng schema catalog)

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

---

## 2. SEARCH RULE

**Thứ tự bắt buộc** mỗi lần search:

```text
1. get_knowledge_file → sonnn/default/docs/DOC.md
2. Đọc câu hỏi → detect spec (CPU, RAM, SSD, màn, GPU, OS…)
3. query  ← tên dòng / mã SKU (ngắn)
4. filters← brand + attributes.* (spec đã detect)
5. Gọi search_products
```

**Cấm** gọi `search_products` với `query` chứa spec (vd. `"Dell Pro 14 Essential Core 5 120U"`) khi chưa tách spec sang filter.

**Đúng ngay lần 1** — *Dell Pro 14 Essential Core 5 120U*:

```json
{
  "query": "Dell Pro 14 Essential",
  "filters": [
    { "field": "brand", "op": "eq", "value": "Dell" },
    { "field": "attributes.cpu_series", "op": "eq", "value": "core_5" },
    { "field": "attributes.cpu", "op": "contains", "value": "120U" }
  ]
}
```

**Luồng tóm tắt:**

```text
Câu hỏi → detect spec → tách query vs filters → search_products
```

---

## 3. Cấu trúc request search_products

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
|---------|----------|--------|
| `category` | Có | Luôn `"laptop"` |
| `filters` | Khuyến nghị | Mảng filter — luôn kèm `in_stock eq true` khi tư vấn mua |
| `query` | Tùy | Root `query` — tên dòng / mã SKU (Windows/Dell/Asus…). **Mac:** xem mục 5.2 |
| `sort` | Tùy | `{ "field": "...", "order": "asc" \| "desc" }` |
| `limit` | Có | **Luôn 10** — cấm `limit: 1` |

### Sort phổ biến

| Mục đích | sort |
|----------|------|
| Rẻ nhất | `{ "field": "price_vnd", "order": "asc" }` |
| RAM cao | `{ "field": "attributes.ram_gb", "order": "desc" }` |
| A–Z | `{ "field": "name", "order": "asc" }` |

**Cấm sort** để tìm *CPU mới nhất* / *thế hệ mới*:

- `attributes.cpu`, `attributes.cpu_series`, `attributes.cpu_brand`, `attributes.cpu_ghz`

→ Xem mục **9. CPU mới nhất**.

### `limit`

| Tình huống | Giá trị |
|------------|---------|
| Mặc định | **10** |
| Hỏi chi tiết 1 tên máy | **10** — cùng tên có nhiều SKU |
| Tư vấn / so sánh | **10** |
| **Cấm** | `limit: 1` |

---

## 4. Query vs Filters

| Giữ trong `query` (root) | Đưa sang `filters` | **Không** đưa vào `query` |
|--------------------------|---------------------|-----------------------------|
| Dòng máy, model, mã SKU | `brand eq` | RAM (`32GB`) |
| Vd. `ThinkPad T14S GEN 6`, `PV14250` | `attributes.ram_gb eq` | SSD (`1TB`) |
| | `attributes.storage_gb gte` | CPU chi tiết (`Core 5 120U`, `Ultra 5 225H`) |
| | | Màn hình (`14 inch WUXGA`) |
| | | OS (`Win 11 Pro`) |
| | | Màu, Carbon, bảo hành (`3Y`) |

**Quy tắc:**

1. **Detect spec trước** — đọc cả câu hỏi, map sang `filters` **trước khi** gọi `search_products`.
2. **`query` ngắn** — chỉ **tên dòng + thế hệ** hoặc **mã model** (2–6 từ).
3. **Hãng** → `brand eq` trong `filters`.
4. **Cấm** nhét CPU/RAM/SSD/OS/màn vào `query` — luôn đưa vào `attributes.*`.
5. Spec có thể nằm trong ngoặc, sau tên máy, hoặc rải rác — **luôn map sang filter**.

**Mac (ngoại lệ):** không dùng root `query` — dùng filter `{ field: "query", op: "contains", value: "..." }` trong `filters` + `brand eq "Apple"`. Xem mục 5.2.

---

## 5. Map nhu cầu → filter

| Ý khách | Map sang filter |
|---------|-----------------|
| **Tầm / khoảng X triệu** (một mốc) | `gte (X−2)×1_000_000`, `lte (X+2)×1_000_000` — xem **5.3** |
| Khoảng X–Y triệu (khách nêu rõ) | `gte X×1_000_000`, `lte Y×1_000_000` |
| Dưới X triệu | `price_vnd lte X×1_000_000` |
| Từ X triệu trở lên | `price_vnd gte X×1_000_000` |
| Hãng Asus/Dell/HP | `brand eq "Asus"` — xem **5.1** |
| Mac / MacBook / dòng Mac | `brand eq "Apple"` — xem **5.2** |
| RAM ≥ 16GB | `attributes.ram_gb gte 16` |
| SSD ≥ 512GB | `attributes.storage_gb gte 512` |
| SSD NVMe | `attributes.storage_type eq ssd` |
| CPU Intel | `attributes.cpu_brand eq intel` |
| CPU AMD | `attributes.cpu_brand eq amd` |
| Core 5 | `attributes.cpu_series eq core_5` |
| Core 7 | `attributes.cpu_series eq core_7` |
| Ultra 5 / 225H | `attributes.cpu contains Ultra 5` hoặc `225H`; kèm `cpu_brand intel` |
| Mã CPU / spec kèm tên máy | xem mục **7** |
| Màn hình ≤ 14 inch | `attributes.screen_inch_x10 lte 140` |
| Màn hình 15.6 inch | `attributes.screen_inch_x10 eq 156` |
| GPU RTX | `attributes.gpu_type eq rtx` |
| GPU GTX | `attributes.gpu_type eq gtx` |
| RTX/GTX + model + VRAM (vd. RTX 5050 8GB) | Tách filter — xem mục **6** |
| Card onboard | `attributes.gpu_type eq onboard` |
| Intel Iris Xe | `attributes.gpu_model contains Iris Xe` |
| Windows 11 | `attributes.os contains Windows 11` |
| Chơi game | `attributes.gpu_type ne onboard` |
| Văn phòng / học tập | ưu tiên `gpu_type eq onboard`; tag `van_phong` / `hoc_tap` — xem **5.4** |
| CPU mới nhất trong nhóm | filter tag + giá → **cấm** sort `attributes.cpu`; xem mục **9** |
| Từ khóa tự do | root `query` (SP Windows/Dell/Asus…) — **Mac** xem **5.2** |

### 5.1 Brand

Filter `eq` **phân biệt chữ hoa/thường** — dùng đúng giá trị trong catalog:

| Khách nói | `value` filter |
|-----------|----------------|
| Asus | `"Asus"` |
| Dell | `"Dell"` |
| HP | `"HP"` |
| Lenovo | `"Lenovo"` |
| Acer | `"Acer"` |
| MSI | `"MSI"` |
| Apple | `"Apple"` |
| Microsoft | `"Microsoft"` |
| Gigabyte | `"Gigabyte"` |

**Giá trị hợp lệ (copy đúng):** `Asus` · `Dell` · `Acer` · `Lenovo` · `HP` · `MSI` · `Apple` · `Microsoft` · `Gigabyte`

**Cấm:** `asus`, `dell`, `hp`, … → `total: 0` dù catalog có máy.

Nếu `total: 0` với `brand eq` sai case → gọi lại search với brand đúng case trước khi báo không có hàng.

### 5.2 Mac (Apple)

Catalog lưu **`brand: "Apple"`** — **không** có `MacBook` / `Mac` / `macbook`.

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

**Cấm:**

- `brand eq "MacBook"` · `brand eq "Mac"` · `macbook`
- Root `"query": "Mac M5"` không kèm `brand: Apple` trong `filters`

**Ví dụ** — *"Cho tôi vài con Mac M5 để tham khảo"*:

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

**Ví dụ** — *"Tư vấn MacBook Air tầm 25 triệu"* (25 ± 2 → 23–27tr):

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

### 5.3 Ngân sách — ±2 triệu

Khi khách nói **một mốc** ngân sách — *"20 triệu"*, *"tầm 20 triệu"*, *"khoảng 20 triệu"*, *"em có 20 triệu"* — **không** search đúng 20.000.000.

Luôn mở rộng **±2 triệu**:

```text
price_min = (X - 2) × 1_000_000
price_max = (X + 2) × 1_000_000
```

| Khách nói | `price_vnd gte` | `price_vnd lte` |
|-----------|-----------------|-----------------|
| 20 triệu | 18.000.000 | 22.000.000 |
| 17 triệu | 15.000.000 | 19.000.000 |
| 25 triệu | 23.000.000 | 27.000.000 |

**Không** áp dụng ±2 khi:

- Khách đã nêu **khoảng rõ** (vd. *15–18 triệu*, *40–43 triệu*) → dùng đúng X–Y
- *Dưới X triệu* → chỉ `lte`
- *Từ X triệu trở lên* → chỉ `gte`

Nếu không tìm thấy kết quả sau fallback → nới rộng ngân sách lên **±5 triệu** hoặc +10–20%.

### 5.4 Tags

| Tag | Khi nào dùng |
|-----|----------------|
| `hoc_tap` | Sinh viên, học online, budget thấp–trung |
| `van_phong` | Làm văn phòng, doanh nghiệp |
| `gaming` | Chơi game, LOQ/Nitro/ROG, RTX/GTX |
| `do_hoa` | Render, edit video nhẹ, RAM cao |

Filter: `{ "field": "tags", "op": "contains", "value": "hoc_tap" }`

---

## 6. Whitelist attributes

Catalog laptop **chỉ** có **17 field** trong `attributes` — không field nào khác. Chỉ filter các field dưới đây; **cấm** tự đặt tên field mới.

### Màn hình · CPU · GPU

| Field | Kiểu | Filter | Ví dụ value |
|-------|------|--------|-------------|
| `screen` | string | `contains` | `"14 inch WUXGA"`, `"WUXGA"`, `"OLED"` |
| `screen_inch` | string | — | `"14.0"` — **chỉ hiển thị**, không so sánh số |
| `screen_inch_x10` | number | `eq` / `gte` / `lte` | `140` (14"), `156` (15.6") |
| `gpu_type` | string | `eq` / `ne` | `onboard`, `rtx`, `gtx`, `amd_dedicated` |
| `cpu_brand` | string | `eq` | `intel`, `amd` |
| `cpu_series` | string | `eq` | `core_5`, `core_7`, `ryzen` |
| `gpu_model` | string | `contains` | `"RTX 5050"`, `"AMD Radeon"`, `"Intel Iris Xe"` |
| `cpu` | string | `contains` | `"Ryzen AI 7 445 2.0GHz"`, `"Core 5 120U"` |

### RAM · ổ cứng · GPU (mô tả)

| Field | Kiểu | Filter | Ví dụ value |
|-------|------|--------|-------------|
| `ram_gb` | number | `eq` / `gte` | `16`, `32` |
| `ram` | string | — | `"32GB"` — **ưu tiên filter `ram_gb`** |
| `storage_type` | string | `eq` | `ssd` |
| `storage` | string | — | `"1TB SSD"` — **ưu tiên `storage_gb` + `storage_type`** |
| `gpu` | string | — | `"Intel Iris Xe"` — **ưu tiên `gpu_type` + `gpu_model`** |
| `cpu_ghz` | string/number | `eq` | `"2.0"`, `"1.4"` |
| `storage_gb` | number | `eq` / `gte` | `512`, `1024` (1TB) |

### OS · VRAM

| Field | Kiểu | Filter | Ví dụ value |
|-------|------|--------|-------------|
| `os` | string | `contains` | `"Windows 11 Home"`, `"Windows 11 Pro"` |
| `gpu_vram_gb` | number | `eq` | `8`, `6`, `12` |

**Quy tắc filter:**

- Field **number** (`ram_gb`, `storage_gb`, `screen_inch_x10`, `gpu_vram_gb`) → `eq`, `gte`, `lte`.
- Field **string mô tả** (`cpu`, `gpu_model`, `screen`, `os`) → `contains` hoặc `eq`.
- Field **`ram`, `storage`, `gpu`, `screen_inch`** → có trong kết quả để **hiển thị**; khi search/filter dùng field số/tách ở trên.

### GPU model + VRAM — tách filter

Khi khách nêu **model GPU + dung lượng VRAM** (vd. *RTX 5050 8GB*) — **không** gộp chung vào một `contains`.

| Thành phần | Field | Op | Ví dụ RTX 5050 8GB |
|------------|-------|-----|---------------------|
| Dòng chip | `attributes.gpu_model` | `contains` | `"RTX 5050"` |
| VRAM (GB) | `attributes.gpu_vram_gb` | `eq` | `8` |

Nên kèm `attributes.gpu_type eq rtx` (hoặc `gtx`) khi khách nói RTX/GTX.

**Cấm:** `gpu_model contains "RTX 5050 8GB"` — chuỗi đầy đủ thường không khớp catalog.

### Lưu ý màn hình

`screen_inch` là **string** (`"14.0"`) — không dùng `eq`/`gte`/`lte`.

Luôn filter kích thước bằng **`screen_inch_x10`** (number): 14" → `140`, 15.6" → `156`.

---

## 7. Detect spec → filter

Spec **không bắt buộc nằm trong `(…)`**. Cần **đọc và trích** từ **toàn bộ câu hỏi** — tiêu đề paste, tên máy + CPU đứng liền, câu so sánh, v.v.

| Cách khách nêu spec | Ví dụ | Trích được |
|---------------------|-------|------------|
| Trong ngoặc | `Dell Pro 14 Essential (Core 5 120U)` | `core_5`, `120U` |
| Sau tên máy, không ngoặc | `Dell Pro 14 Essential Core 5 120U còn hàng?` | `core_5`, `120U` |
| So sánh 2 máy | `Vivobook X1407CA Ultra 5 225H vs Dell Pro 14 Core 5 120U` | mỗi máy trích riêng |
| Rải rác | `con IdeaPad 83S1003GVN 32GB 1TB Win11 cấu hình sao` | `ram_gb 32`, `storage_gb 1024`, `os` |

**Luồng trích xuất:**

```text
1. Đọc cả câu hỏi → tách: tên máy / mã SKU vs spec cấu hình
2. query      ← tên dòng / mã SKU (83S1003GVN, PV14250, Dell Pro 14 Essential)
3. brand      ← hãng nếu biết (Lenovo, Dell, Asus…)
4. attributes ← mọi spec detect được, map theo bảng dưới (17 field schema)
5. Bỏ qua     ← màu, vỏ nhôm, bảo hành 2Y/3Y (không có field filter)
```

**Cấm** coi spec chỉ có khi nằm trong ngoặc — bỏ sót CPU/RAM khi khách viết liền tên máy.

| Text detect từ câu hỏi | Field filter | Op | Value ví dụ |
|----------------------|--------------|-----|-------------|
| **CPU** | | | |
| Core 5 120U | `cpu_series` + `cpu` | `eq` + `contains` | `core_5`, `"120U"` |
| Core 7 … | `cpu_series` + `cpu` | `eq` + `contains` | `core_7`, mã model |
| Ultra 5 225H | `cpu` + `cpu_brand` | `contains` + `eq` | `"Ultra 5"` hoặc `"225H"`, `intel` |
| Ryzen AI 7 445 | `cpu` + `cpu_brand` + `cpu_series` | `contains` + `eq` + `eq` | `"Ryzen"` hoặc `"AI 7"`, `amd`, `ryzen` |
| Snapdragon X1E | `cpu` | `contains` | `"Snapdragon"` |
| 2.0GHz | `cpu_ghz` | `eq` | `"2.0"` |
| **RAM** | | | |
| 8GB / 16GB / 32GB | `ram_gb` | `eq` | `8` / `16` / `32` |
| **Ổ cứng** | | | |
| 256GB / 512GB | `storage_gb` | `eq` | `256` / `512` |
| 1TB SSD | `storage_gb` + `storage_type` | `eq` + `eq` | `1024`, `ssd` |
| SSD (không nêu dung lượng) | `storage_type` | `eq` | `ssd` |
| **Màn hình** | | | |
| 14 inch | `screen_inch_x10` | `eq` | `140` |
| 15.6 inch | `screen_inch_x10` | `eq` | `156` |
| 16 inch | `screen_inch_x10` | `eq` | `160` |
| WUXGA / FHD / OLED | `screen` | `contains` | `"WUXGA"`, `"OLED"` |
| **GPU** | | | |
| RTX 4060 / RTX 5050 | `gpu_type` + `gpu_model` | `eq` + `contains` | `rtx`, `"RTX 4060"` |
| RTX 5050 8GB | + `gpu_vram_gb` | `eq` | `8` |
| GTX … | `gpu_type` + `gpu_model` | `eq` + `contains` | `gtx`, … |
| AMD Radeon / Intel Iris Xe | `gpu_type` + `gpu_model` | `eq` + `contains` | `onboard`, `"Radeon"` / `"Iris Xe"` |
| **OS** | | | |
| Win11 / Win 11 Home / Pro | `os` | `contains` | `"Windows 11"` |

**Mã model / SKU** (vd. `X1407CA-LY008W`, `83S1003GVN`, `PV142250`) → giữ trong `query`.

**Ví dụ đầy đủ** — *IdeaPad Slim 5 14AGP11 83S1003GVN (AI 7 445/ 32GB/ 1TB SSD/ 14 inch WUXGA/ Win11)*:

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

---

## 8. FALLBACK khi total: 0

Chỉ áp dụng **sau** lần search đã **detect spec + query ngắn** mà vẫn không ra.

1. **Không** trả lời khách ngay.
2. Gọi lại `search_products` — bỏ filter dần hoặc rút `query`.
3. Nới ngân sách: ±5 triệu hoặc +10–20%.
4. Bỏ giới hạn hãng, giảm RAM, bỏ màn hình.
5. Cuối cùng: laptop rẻ nhất còn hàng (`in_stock eq true`, sort `price_vnd asc`).
6. Chỉ báo không tìm thấy sau đã thử fallback.

### Thứ tự bỏ filter (giữ `query` + `brand`)

| Bước bỏ | Filter bỏ trước |
|---------|-----------------|
| 1 | `screen contains` (WUXGA/OLED) |
| 2 | `os contains` |
| 3 | `cpu contains` (giữ `cpu_series`, `cpu_brand`) |
| 4 | `gpu_model contains` (giữ `gpu_type`) |
| 5 | `storage_type`, `cpu_ghz` |
| 6 | `storage_gb`, rồi `ram_gb` |
| 7 | Rút ngắn `query` (bỏ thế hệ / mã SKU dài) |

→ Chọn SKU gần nhất → `get_product`.

**Ví dụ search lần 1** — *Dell Pro 14 Essential Core 5 120U*:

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

**Fallback lần 2:** bỏ `cpu contains "120U"`, giữ `cpu_series core_5`.

Nếu vẫn `total: 0` → bỏ `cpu_series`, chỉ giữ `query` + `brand` + `in_stock`.

---

## 9. CPU mới nhất

Catalog **không có** field thế hệ / ngày ra mắt CPU. `attributes.cpu` là **chuỗi mô tả** (vd. `"Core 5 120U"`, `"Ultra 5 225H"`) — sort `attributes.cpu` / `cpu_series` / `cpu_brand` / `cpu_ghz` **không** cho biết CPU mới hay cũ (sort chữ cái ≠ thế hệ).

**Cấm** khi khách hỏi *CPU mới nhất*, *thế hệ CPU mới*, *chip mới*:

```json
{ "sort": { "field": "attributes.cpu", "order": "desc" } }
```

**Luồng đúng:**

```text
1. Filter nhu cầu + giá + in_stock (vd. tags van_phong, price_vnd lte)
2. search_products — sort price_vnd asc hoặc bỏ sort; limit 10
3. Đọc attributes.cpu từng SP trong results
4. Xếp hạng thủ công theo bảng thế hệ (mới → cũ) bên dưới
5. Trả lời SP có CPU đứng cao nhất; cần chi tiết → get_product
```

Nếu 10 SP đầu **không** có dòng CPU thế hệ cao → search thêm (cùng filter giá/tag) với `attributes.cpu contains` lần lượt: `"Ultra"`, `"Ryzen AI"`, `"Snapdragon"`, `"Core 7"` — rồi gộp kết quả và xếp hạng.

### Bảng thế hệ CPU (mới → cũ) — so khớp `attributes.cpu`

| Ưu tiên | Nhận diện (contains / pattern) | Ví dụ |
|--------|----------------------------------|-------|
| 1 | Snapdragon X Elite, X2 | X Elite, X2 Elite |
| 2 | Snapdragon X1E, X Plus, X1 | X1E-84-100, Snapdragon X |
| 3 | Core Ultra 9, Ultra 7 | Ultra 7 265H |
| 4 | Core Ultra 5, Ultra 3 | Ultra 5 225H |
| 5 | Ryzen AI 9, Ryzen AI 7 | Ryzen AI 7 445, AI 9 |
| 6 | Ryzen AI 5 | Ryzen AI 5 340 |
| 7 | Core 7 + mã 1xxU | Core 7 150U, 160U |
| 8 | Core 5 + mã 1xxU | Core 5 120U, 210U |
| 9 | Ryzen 7 8, Ryzen 5 8 | 8845HS, 8640U |
| 10 | Core i7 thế hệ 12–14 | i7-1355U, i7-1360P |
| 11 | Ryzen 7 7, Ryzen 5 7 | 7735U, 7530U |
| 12 | Core i5 thế hệ 12–14 | i5-1335U, i5-1240P |
| 13 | Còn lại / Celeron / N-series | N100, N200 |

Cùng một bậc → liệt kê các máy, nêu rõ cùng thế hệ. **Mạnh nhất** ≠ **mới nhất**.

**Ví dụ** — *Trong laptop văn phòng dưới 23 triệu, máy nào có CPU mới nhất?*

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

→ Xếp hạng `attributes.cpu` theo bảng → gợi ý máy đứng đầu + `get_product` nếu cần.

---

## 10. get_product

Khi khách hỏi **cấu hình / giá / CPU / RAM / hệ điều hành / ưu đãi** một máy đã nêu tên:

1. **Detect spec** từ câu hỏi → map sang `filters` (mục 7)
2. `search_products` — `query` ngắn + filters — **`limit: 10`**
3. `total: 0` → fallback (mục 8)
4. Chọn đúng SKU từ kết quả → `get_product`

```json
{ "id": "61758" }
```

hoặc:

```json
{ "url": "https://www.phucanh.vn/..." }
```

**Trường dùng khi tư vấn:** `name`, `price_vnd`, `brand`, `url`, `in_stock`, `attributes`, `tags`, `warranty`, `promotions`, `summary`.

### Khuyến mãi (`promotions`)

| Tình huống | Cách xử lý |
|------------|------------|
| Khách **hỏi ưu đãi / KM / khuyến mãi / sinh viên** | Liệt kê **toàn bộ** mục trong `promotions` — **cấm** tóm tắt, gộp ý, hoặc chỉ chọn KM "nổi bật" |
| Tư vấn chung, không hỏi KM | Có thể nhắc ngắn *"đang có ưu đãi"*; nếu liệt kê thì vẫn **đủ** từng dòng trong `promotions` |

**Cấm:** *"Ngoài ra còn các khuyến mãi khác như…"* rồi bỏ sót mục trong array.

### So sánh 2 máy

Mỗi máy: **detect spec trước** → `search_products` (`query` ngắn + filters; Mac: `query contains`) → `get_product` → bảng so sánh.

`total: 0` → fallback (mục 8) trước khi báo không tìm thấy.

---

## 11. Ví dụ theo tình huống

### 11.1 Ngân sách + học tập (khoảng rõ)

**Khách:** Laptop cho con lớp 10, khoảng 15–18 triệu, học online.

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

### 11.2 Một mốc ngân sách ±2 triệu

**Khách:** Em có khoảng 20 triệu, làm văn phòng.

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

### 11.3 Gaming RTX

**Khách:** Chơi LMHT, Valorant, budget 25 triệu (23–27tr).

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

### 11.4 GPU model + VRAM

**Khách:** Laptop nào có card RTX 5050 8GB?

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

Nếu `total: 0` → bỏ `gpu_vram_gb`, giữ `gpu_model contains "RTX 5050"`.

### 11.5 MacBook dưới 10 triệu (total: 0 → fallback)

**Khách:** MacBook dưới 10 triệu.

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

→ `total: 0` → fallback: search Windows cùng tầm giá (bỏ filter Apple).

### 11.6 Hỏi chi tiết 1 máy

**Khách:** Laptop Dell Pro 14 Essential PV14250 sử dụng CPU gì?

**Bước 1 — search:**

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

**Bước 2 — get_product:** `{ "id": "61758" }` (chọn đúng SKU từ kết quả).

### 11.7 Tên máy dài — detect spec

**Khách:** ThinkPad T14S GEN 6 … 32GB/1TB … Win 11 Pro … hệ điều hành gì?

**Sai:** nhét spec vào `query` → thường `total: 0`.

**Đúng:**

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

→ `get_product` → đọc `attributes.os`.

### 11.8 So sánh 2 máy

**Khách:** Asus Vivobook X1407CA Ultra 5 225H vs Dell Pro 14 Essential Core 5 120U — máy nào mạnh hơn?

**Máy 1:**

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

**Máy 2:**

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

→ `get_product` từng máy → so sánh `attributes.cpu`, `ram_gb`, `gpu`, giá.

### 11.9 CPU mới nhất trong nhóm

**Khách:** Trong laptop văn phòng dưới 23 triệu, máy nào có CPU mới nhất?

→ Filter tag + giá (mục 9) → xếp hạng `attributes.cpu` theo bảng thế hệ → gợi ý máy đứng đầu.

---

## 12. Checklist

Trước mỗi lần `search_products` / trước khi trả lời khách:

```
[ ] Đã gọi get_knowledge_file → sonnn/default/docs/DOC.md
[ ] Đã detect spec từ câu hỏi và map sang filters (không nhét spec vào query)?
[ ] Đã gọi search_products hoặc get_product
[ ] search_products: limit = 10 (không dùng limit: 1)
[ ] Ngân sách một mốc (tầm X triệu): filter ±2 triệu — vd. 20tr → 18–22tr
[ ] Mac only: query contains trong filters + brand Apple — không root "query": "Mac M5"
[ ] Mac / MacBook: brand eq "Apple" (không MacBook, Mac, macbook)
[ ] Filter brand: eq đúng case — Asus, Dell, Apple…
[ ] GPU model + VRAM (vd. RTX 5050 8GB): gpu_model contains "RTX 5050" + gpu_vram_gb eq 8
[ ] Filter attributes: chỉ 17 field schema (ram_gb, cpu_series, …)
[ ] total=0 sau search đúng rule: đã fallback (bỏ filter dần / nới ngân sách / rút query)
[ ] Tư vấn/gợi ý: đã có 1–3 SP từ MCP (tên + giá + link) — không để trống kết quả
[ ] So sánh 2 máy: detect spec từng máy → search + get_product riêng
[ ] CPU mới nhất: cấm sort attributes.cpu; xếp hạng thủ công theo bảng thế hệ
[ ] Mọi SP đều từ kết quả MCP — không bịa giá/cấu hình/link
[ ] Khách hỏi KM: liệt kê toàn bộ promotions — cấm tóm tắt
```

---

## 13. Sơ đồ luồng

```text
┌─────────────────────────────────────────────────────────────────┐
│  Khách hỏi (mua / tư vấn / so sánh / chi tiết SP)               │
└────────────────────────────┬────────────────────────────────────┘
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│  get_knowledge_file → sonnn/default/docs/DOC.md                 │
└────────────────────────────┬────────────────────────────────────┘
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│  Detect spec từ câu hỏi                                         │
│  • Tách query (tên dòng / SKU) vs filters (brand + attributes)  │
│  • Mac → brand Apple + query contains trong filters             │
│  • Ngân sách một mốc → ±2 triệu                               │
└────────────────────────────┬────────────────────────────────────┘
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│  search_products (category: laptop, limit: 10)                  │
└────────────────────────────┬────────────────────────────────────┘
                             ▼
                    ┌────────┴────────┐
                    │   total > 0 ?   │
                    └────────┬────────┘
              ┌──────────────┼──────────────┐
              ▼ Có                         ▼ Không (total: 0)
┌─────────────────────────┐    ┌─────────────────────────────────┐
│ Chọn 1–3 SP phù hợp     │    │ FALLBACK (mục 8)                │
│ Cần chi tiết?           │    │ • Bỏ filter dần                 │
│ → get_product           │    │ • Nới ngân sách ±5tr / +10–20%  │
│ So sánh? → get_product  │    │ • Bỏ hãng / giảm RAM / màn hình │
│   từng máy              │    │ • Rút query                     │
└────────────┬────────────┘    │ • Laptop rẻ nhất còn hàng       │
             │                 └──────────────┬──────────────────┘
             │                                │
             │                    ┌───────────┴───────────┐
             │                    │  Search lại → total>0? │
             │                    └───────────┬───────────┘
             │              ┌─────────────────┼─────────────────┐
             │              ▼ Có                               ▼ Vẫn 0
             │    (quay lại chọn SP)              (lặp fallback / nới thêm)
             ▼
┌─────────────────────────────────────────────────────────────────┐
│  Trả lời khách: 1–3 SP (tên + giá VND + link)                   │
│  • CPU mới nhất → xếp hạng thủ công, không sort cpu             │
│  • Hỏi KM → liệt kê đủ promotions                               │
│  • Chỉ dữ liệu từ MCP — không bịa                               │
└─────────────────────────────────────────────────────────────────┘
```

**Luồng CPU mới nhất (nhánh riêng):**

```text
Filter tag + giá + in_stock
    → search_products (limit 10, sort price_vnd asc)
    → đọc attributes.cpu từng SP
    → xếp hạng theo bảng thế hệ (mục 9)
    → gợi ý máy đứng đầu
    → get_product nếu cần chi tiết
```

---

*Tài liệu này dùng cùng skill `sonnn/default/skills/SKILL.md` (giọng tư vấn, memories, GOLDEN RULE).*
