---
name: search_products
description: >-
  Hướng dẫn kỹ thuật gọi MCP server `products` để tìm laptop Phúc Anh: tách query
  vs filters, detect spec sang filter, attributes từ get_category_schema (lần đầu
  session), ngân sách ±2 triệu, filter brand đúng case, Mac root query + brand Apple,
  và fallback khi total:0 (thang 7.3, reply 7.4 sau nới lệch NS). Đọc trước mỗi lần search_products.
metadata:
  revision: 17
  updated-on: "2026-07-01"
  source: tech
  tags: "mcp, search_products, filter, query, detect spec, ngan sach, fallback, brand, mac, attributes, laptop, search rule"
---

# SKILL — Tìm laptop qua MCP `products`

> **Retrieve bắt buộc:** Sau DOC UC1/2/3, **luôn** gọi `get_knowledge_file` với `doc_id: sonnn/skills/search_products.md` **trước** `search_products` (MCP). Ví dụ UC2: `uc2_tuvan.md` (①) → **file này** (②) → MCP (③). Đọc DOC UC **không** thay bước ②.
>
> **Schema session:** **Lần đầu session** (trước `search_products` lần đầu), gọi `get_category_schema { "category": "laptop" }` — dùng response làm nguồn field `attributes.*` được phép filter (mục **4**). **Cấm** hardcode whitelist attribute trong đầu; chỉ filter field có trong schema.
>
> **Cấm** gọi MCP khi chưa đọc skill này trong lượt hiện tại (trừ đã tool_call đúng `doc_id` ở trên).

## 0. Bản đồ nhanh — đọc trước khi build request

### Thứ tự MCP

```text
(Lần đầu session)  get_category_schema("laptop")     → mục 4
(Mỗi lượt)         search_products / get_product      → theo bản đồ dưới
```

### Tham số bắt buộc

| MUST | NEVER |
|------|-------|
| `category: "laptop"` | `price`, `operator` |
| `price_vnd` + `op` (`eq`/`gte`/`lte`…) | `limit: 3` hoặc `< 10` |
| `limit: 10` | Spec (RAM, CPU…) trong root `query` |
| `sort: { field, order }` khi cần xếp giá | `brand` sai case (`asus` → `Asus`) |

### Loại câu hỏi → cách search + fallback (`total: 0`)

| Khách hỏi | Search lần 1 | `total: 0` → thang fallback |
|-----------|--------------|----------------------------|
| **UC2 mơ hồ** — thiếu **cả** NS **và** mục đích | **Cấm** `search_products` — hỏi (`uc2_tuvan` **Câu mơ hồ**) | — |
| **Chỉ NS** (UC2.1 — *20 triệu nên mua gì?*) | Q0: `price_vnd` ±2tr + `in_stock` (mục **7.2**) | Nới ±5tr → bước cuối (`in_stock` + sort) — **không** 7.3 |
| **Chỉ mục đích** (UC2.2–2.4 — *học lập trình*, *chơi game*…) | `tags` / `attributes.*` theo map UC2; **không** `price_vnd` lần 1; `sort price_vnd asc` | Fallback 7.1 / 7.3 khi sau này khách cho NS |
| **1 máy cụ thể** (UC1) — tên/mã SKU | `query` ngắn + `brand eq` + spec → filters (mục **2**, **4**) | **7.0** F1→F4 → **7.1** / **7.2** |
| **NS + tags** (vd *10tr học văn phòng*, *20tr gaming*) | Không root `query`; `price_vnd` ±2tr + `tags` + PHỤ (mục **5**, **6.2**) | **7.3** L1→L2 (nới giá, giữ tag) → **L3** (bỏ giá, giữ tag, sort) → **L4** (bỏ tag) |
| **NS + `attributes.*`** không tag (vd *15tr lập trình* + `ram_gb`) | Filters theo mục **5** | **7.1** cắt PHỤ → nới NS — **không** 7.3 |
| **Hãng + NS** — không dòng (vd *HP 30tr*, *con mac 30tr*) | `brand` + `price_vnd` ±2tr; **không** root `query` (Mac → `brand Apple` mục **6.3**) | **7.2** nới ±5tr (giữ `brand`) |
| **Hãng + dòng + NS** (vd *HP ProBook 30tr*, *Acer Aspire 25tr*) | root `query` = **tên dòng** + `brand` + `price_vnd` ±2tr (mục **6.4**) — **cấm** chỉ `brand`+giá | **7.2** / rút `query` (6.4) |
| **Mac có dòng/chip** (vd *Mac Neo rẻ*, *Air 25tr*, *Mac M5*) | Root `query` **rút** (`Neo`, `Air`, `Pro`, `M3`…) + `brand Apple` (mục **6.3**) | **6.3** fallback Mac → **7.1** / **7.2** |
| **CPU mới nhất** | Filter tag/giá → search (mục **9**) | Xếp hạng thủ công — **cấm** sort `attributes.cpu` |

### `total: 0` — quy tắc vàng (đọc trước mục 7)

```text
total: 0 sau L1 (hoặc search đầu)
  → CẤM trả lời khách ngay
  → BẮT BUỘC gọi search_products LẠI trong CÙNG lượt (L2 → L3 → L4 theo thang)
  → CHỈ reply sau khi: (a) có total > 0, hoặc (b) đã chạy HẾT thang L1–L4
```

| Nhầm lẫn | Sự thật |
|----------|---------|
| *"7.4 cấm list"* = không search nữa | **Sai** — 7.4 chỉ cấm **list link** lượt đầu; **vẫn phải** nới query L2/L3 trước |
| L1 `0` → tư vấn *"chưa có / ~17tr"* | **Cấm bịa** — chưa có `results` thì **không** nói mức giá Y hay spec GPU |
| Một lần `search_products` rồi reply | **Sai** với UC2 tags+NS — tối thiểu **2–4** lần MCP nếu L1/L2/L3 lần lượt `0` |

### `total: 0` — 3 quy tắc nhớ nhanh

1. **Có `tags`:** nới giá xong vẫn 0 → **bỏ `price_vnd`, giữ `tags`** (7.3 L3) — **cấm** bỏ tag trước khi bỏ giá.
2. **Không có `tags`:** nới ±5tr → bước cuối (`in_stock` + sort giá).
3. Luôn search lại đến có kết quả — **đã nới + lệch NS** → tư vấn trước, **cấm** list máy ngay (mục **7.4**); L1 đúng tầm → list 1–3 SP bình thường.

## 1. MCP tools

| Tool | Input chính | Mục đích |
|------|-------------|----------|
| `list_categories` | — | Liệt kê category |
| `get_category_schema` | `category: "laptop"` | Lấy schema field — gọi lần đầu session hoặc khi filter bị reject |
| `search_products` | `category`, `filters`, `query`, `sort`, `limit` | Tìm laptop theo filter/query |
| `get_product` | `id` hoặc `url` | Chi tiết 1 SP |

### Thứ tự MCP trong session

```text
(Lần đầu session)  get_category_schema { "category": "laptop" }     ← mục 4
(Mỗi lượt search)   get_knowledge_file → sonnn/skills/search_products.md
                    search_products / get_product
```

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
0. (Lần đầu session, chưa gọi schema) → get_category_schema { "category": "laptop" } — mục 4
1. Đọc câu hỏi → detect spec (CPU, RAM, SSD, màn, GPU, OS…)
2. query   ← tên dòng / mã SKU / chip Mac (`M3`, `M5`…) — ngắn, 1–4 từ; **Mac:** mục 6.3
3. filters ← brand + attributes.* (chỉ field có trong schema) + in_stock eq true
4. Gọi search_products (limit: 10)
```

**UC2 / UC3 — chỉ ngân sách hoặc nhu cầu (không kèm tên/mã/dòng máy):** **không** dùng root `query` — chỉ `filters`. Ví dụ *"20 triệu nên mua laptop nào?"* → mục **7.2 Q0**.

**Ngoại lệ — khách nêu dòng máy (Windows):** *HP ProBook 30tr*, *Acer Aspire* → mục **6.4** — **sau khi** loại trừ Mac (6.3).

**Ngoại lệ Mac:** *Mac / MacBook / chip M*** → mục **6.3** **ưu tiên trước** 6.4.

**Cấm** gọi `search_products` với `query` chứa spec (vd `"Dell Pro 14 Essential Core 5 120U"`) khi chưa tách spec sang filter → thường `total: 0`.

### Query vs Filters

| Giữ trong `query` | Đưa sang `filters` | **Không** vào `query` |
|-------------------|---------------------|------------------------|
| Dòng máy, model, mã SKU (`PV14250`, `X1407CA`, `MacBook Air`, `MacBook Pro`) | `brand eq` | RAM (`32GB`) |
| | `attributes.ram_gb`, `storage_gb`… | SSD (`1TB`), CPU chi tiết (`Core 5 120U`), màn (`14" WUXGA`), OS |
| | | **Tên hãng** (`Asus`, `Dell`, `Apple`…) — luôn filter, **cấm** nhét vào `query` |
| | | **`field: "query"` trong `filters`** — API **không** hỗ trợ; dùng root `query` |

### UC1 — tra 1 máy cụ thể (cấu hình / giá / tồn kho / KM)

Khi khách nêu **một model** (vd *Asus Vivobook X1407CA*, *Dell Pro 14 Essential PV14250*):

```text
1. Detect brand từ tên → filter brand eq (đúng case)
2. query ← chỉ mã model / dòng ngắn nhất (X1407CA, PV14250, X1404VA-EB609W) — KHÔNG gồm hãng, KHÔNG gồm "Vivobook"/"IdeaPad" nếu đã có mã
3. Spec trong câu (CPU, RAM…) → filters `attributes.*` (chỉ field có trong schema — mục 4)
4. search_products — limit: 10 (cấm limit: 3 hoặc < 10)
5. total > 0 → chọn SKU đúng → get_product { id | url }
```

**Cấm lần 1:**

```json
{ "query": "Asus Vivobook X1407CA", "limit": 3 }
```

**Đúng lần 1:**

```json
{
  "category": "laptop",
  "query": "X1407CA",
  "filters": [
    { "field": "brand", "op": "eq", "value": "Asus" },
    { "field": "in_stock", "op": "eq", "value": true }
  ],
  "limit": 10
}
```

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
| `limit` | Có | **Luôn 10** — cấm `limit: 1`, cấm `limit: 3` hoặc bất kỳ giá trị < 10 |

## 4. Schema session — attributes từ `get_category_schema`

Danh sách field `attributes.*` **không** hardcode trong skill — lấy từ MCP **một lần đầu session** (hoặc gọi lại khi filter bị reject).

### Khi nào gọi

| Tình huống | Hành động |
|------------|-----------|
| **Lần đầu session** — chưa từng gọi `get_category_schema` | Gọi **trước** `search_products` lần đầu |
| MCP **reject** filter (`field` / `op` không hợp lệ) | Gọi lại schema → map lại filter theo field/op được phép |
| Đã gọi schema trong session | **Không** gọi lại — dùng kết quả đã có |

### Request

```json
{ "category": "laptop" }
```

### Đọc response — nguồn field `attributes.*` được phép filter

Schema trả về cấu trúc field của category `laptop`. Mỗi field trong nhóm `attributes` (hoặc tương đương trong response) gồm tối thiểu:

| Thông tin schema | Cách dùng khi build filter |
|------------------|----------------------------|
| **Tên field** (vd `ram_gb`, `cpu_series`) | Filter: `{ "field": "attributes.<tên>", ... }` |
| **Kiểu** (`number`, `string`, …) | `number` → `eq` / `gte` / `lte`; string mô tả → `contains` hoặc `eq` |
| **Ops được phép** / `filterable` | Chỉ dùng op schema liệt kê — **cấm** đoán op |
| Field **không filterable** | Có thể có trong kết quả SP để **hiển thị** — **cấm** đưa vào `filters` |

**Quy tắc cứng:**

- **Cấm** filter `attributes.<field>` không có trong schema response.
- **Cấm** tự đặt tên field mới (màu, trọng lượng, bảo hành… nếu schema không có).
- Map spec khách nói → tra **tên field tương ứng trong schema** trước khi thêm filter.

### Display-only ↔ field filterable (áp dụng sau khi đọc schema)

Khi schema có **cặp** field mô tả + field số/tách — luôn filter field **filterable**, không filter field chỉ hiển thị:

| Nhu cầu | Filter (tra tên trong schema) | Chỉ hiển thị (không filter) |
|---------|------------------------------|-------------------------------|
| RAM | `ram_gb` | `ram` |
| SSD / ổ cứng | `storage_gb`, `storage_type` | `storage` |
| GPU | `gpu_type`, `gpu_model`, `gpu_vram_gb` | `gpu` |
| Kích thước màn | `screen_inch_x10` | `screen_inch` |
| Panel / độ phân giải | `screen` | — |

### GPU model + VRAM — tách filter

Khi khách nêu **model GPU + VRAM** (vd *RTX 5050 8GB*) — **không** gộp chung một `contains`:

| Thành phần | Field (trong schema) | Op | Ví dụ |
|------------|----------------------|-----|-------|
| Dòng chip | `attributes.gpu_model` | `contains` | `"RTX 5050"` |
| VRAM (GB) | `attributes.gpu_vram_gb` | `eq` | `8` |

Nên kèm `attributes.gpu_type eq rtx` (hoặc `gtx`) khi khách nói RTX/GTX.

**Cấm:** `gpu_model contains "RTX 5050 8GB"` — chuỗi đầy đủ thường không khớp catalog.

### Lưu ý màn hình

`screen_inch` thường là **string** (`"14.0"`) — **không** dùng `eq` / `gte` / `lte`.

Luôn filter kích thước bằng **`screen_inch_x10`** (number): 14" → `140`, 15.6" → `156` — nếu field có trong schema.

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

**Không** áp dụng ±2 khi: khoảng rõ (15–18tr → đúng X–Y); *dưới X* (chỉ lte); *từ X trở lên* (chỉ gte).

**Fallback sau ±2:**

| Có `tags` / nhu cầu tag (vd văn phòng, gaming) | **Chỉ** ngân sách (không tag, vd *"20 triệu nên mua gì?"*) |
|-----------------------------------------------|-------------------------------------------------------------|
| Thang **7.3**: L2 nới ±5tr → L3 bỏ `price_vnd`, **giữ `tags`** + sort → L4 bỏ tags nếu cần | Nới ±5tr (7.1 bước 9) → vẫn 0 → **bước cuối** (chỉ `in_stock` + sort giá) — **không** dùng 7.3 L3 |

**Cấm** (khi có tags): bỏ `tags` trước khi chạy 7.3 L3 (tags + sort, không giá).

### 6.3 Mac (Apple) — dòng MacBook & chip M1–M6

Catalog lưu `brand: "Apple"` — không có brand `MacBook`/`Mac`. MCP **không** hỗ trợ `{ "field": "query", ... }` trong `filters` — luôn dùng **root `query`** (cùng cấp `filters`) + `brand eq "Apple"`.

**Rút gọn `query` — bắt buộc:** bỏ tiền tố `Mac` / `MacBook` — chỉ giữ **từ khóa catalog** khớp tên SP.

| Khách nói | Root `query` | **Cấm** trong `query` |
|-----------|--------------|------------------------|
| MacBook Air / Mac Air / Air | `"Air"` | `"MacBook Air"`, `"Mac Air"` |
| MacBook Pro / Mac Pro / Pro | `"Pro"` | `"MacBook Pro"`, `"Mac Pro"` |
| Mac Neo / Mac neo / Neo | `"Neo"` | `"Mac Neo"`, `"Mac neo"` |
| Mac M3 / chip M5 / MacBook M4 | `"M3"` / `"M5"` / `"M4"` … | `"Mac M5"`, `"MacBook M3"` |

#### Detect root `query` từ câu khách

| Ưu tiên | Khách nói | Root `query` | Ghi chú |
|---------|-----------|--------------|---------|
| 1 | **Chỉ chip** — *mac m3*, *Mac M5*, *chip M4* | `"M3"` / `"M5"` … | Chỉ mã chip |
| 2 | **Dòng + chip** — *MacBook Air M3*, *Pro M4* | `"Air"` / `"Pro"` | Chip → `attributes.cpu contains "M3"` |
| 3 | **Chỉ dòng** — *MacBook Air tầm 25 triệu*, *Mac Neo rẻ* | `"Air"` / `"Pro"` / `"Neo"` | Kèm `price_vnd` hoặc `sort price_vnd asc` nếu *rẻ* |
| 4 | Mã SKU đầy đủ (vd `MQD42SA/A`) | mã SKU ngắn | Không kèm Mac/MacBook |
| 5 | **Mac + NS** — *con mac 30tr*, *MacBook tầm 25 triệu* (không dòng, không chip) | **Không** root `query` | `brand Apple` + `price_vnd` ±2tr + `sort price_vnd asc`; **cấm** search UC2.1 (chỉ giá, không brand) |
| 6 | Chỉ *"Mac"* / *"MacBook"* — **không** NS | Hỏi 1 câu: tầm bao nhiêu + Air / Pro / Neo / chip M mấy | **Cấm** `query: "MacBook"`; **cấm** MCP khi chưa có NS |

**Chip Apple Silicon (map nhanh):**

| Từ khóa khách | Root `query` |
|---------------|--------------|
| M1, M1 Pro/Max/Ultra | `"M1"` (hoặc `"M1 Pro"` nếu khách nói rõ) |
| M2, M2 Pro/Max/Ultra | `"M2"` / `"M2 Pro"` … |
| M3, M3 Pro/Max | `"M3"` / `"M3 Pro"` … |
| M4, M4 Pro/Max | `"M4"` / `"M4 Pro"` … |
| M5 (và tương lai M6…) | `"M5"` / `"M6"` … |

**Quy tắc chung:**

- **Cấm** `query` gồm `"Apple"`, `"Mac "`, `"MacBook"` — hãng trong filter; dòng rút còn `Air`/`Pro`/`Neo`; chip chỉ `M3`/`M5`…
- **Cấm** `"field": "query"` trong `filters`.
- RAM / SSD / màn → `attributes.*` trong `filters`, **không** nhét vào `query`.
- Luôn kèm `brand eq "Apple"` + `in_stock eq true` khi tư vấn mua.
- Khách nói *rẻ* / *giá thấp* → `sort: { "field": "price_vnd", "order": "asc" }`, chọn SKU rẻ nhất phù hợp.

#### Ví dụ — *Bên em có Mac Neo nào rẻ không?*

```json
{
  "category": "laptop",
  "query": "Neo",
  "filters": [
    { "field": "in_stock", "op": "eq", "value": true },
    { "field": "brand", "op": "eq", "value": "Apple" }
  ],
  "sort": { "field": "price_vnd", "order": "asc" },
  "limit": 10
}
```

**Cấm:** `"query": "Mac Neo"` — thường `total: 0`.

#### Ví dụ — *Cho t con mac tầm 30tr* / *MacBook tầm 30 triệu* (Mac + NS, không dòng)

```json
{
  "category": "laptop",
  "filters": [
    { "field": "in_stock", "op": "eq", "value": true },
    { "field": "brand", "op": "eq", "value": "Apple" },
    { "field": "price_vnd", "op": "gte", "value": 28000000 },
    { "field": "price_vnd", "op": "lte", "value": 32000000 }
  ],
  "sort": { "field": "price_vnd", "order": "asc" },
  "limit": 10
}
```

**MUST:** có từ *Mac* / *MacBook* → **luôn** `brand eq "Apple"` — **cấm** search chỉ `price_vnd` như UC2.1.

**Cấm:**

```json
{
  "category": "laptop",
  "filters": [
    { "field": "in_stock", "op": "eq", "value": true },
    { "field": "price_vnd", "op": "gte", "value": 28000000 },
    { "field": "price_vnd", "op": "lte", "value": 32000000 }
  ],
  "limit": 10
}
```

→ Trả laptop Windows/Dell/HP — **sai** khi khách đã nói Mac.

#### Ví dụ — *MacBook Air tầm 25 triệu*

```json
{
  "category": "laptop",
  "query": "Air",
  "filters": [
    { "field": "in_stock", "op": "eq", "value": true },
    { "field": "brand", "op": "eq", "value": "Apple" },
    { "field": "price_vnd", "op": "gte", "value": 23000000 },
    { "field": "price_vnd", "op": "lte", "value": 27000000 }
  ],
  "sort": { "field": "price_vnd", "order": "asc" },
  "limit": 10
}
```

#### Ví dụ — *Cho em xem vài con Mac M5* / *mac m5 tầm 35 triệu*

```json
{
  "category": "laptop",
  "query": "M5",
  "filters": [
    { "field": "in_stock", "op": "eq", "value": true },
    { "field": "brand", "op": "eq", "value": "Apple" }
  ],
  "sort": { "field": "price_vnd", "order": "asc" },
  "limit": 10
}
```

Có NS *tầm 35 triệu* → thêm `price_vnd` gte 33.000.000, lte 37.000.000.

#### Ví dụ — *MacBook Pro M3* (dòng + chip)

```json
{
  "category": "laptop",
  "query": "Pro",
  "filters": [
    { "field": "in_stock", "op": "eq", "value": true },
    { "field": "brand", "op": "eq", "value": "Apple" },
    { "field": "attributes.cpu", "op": "contains", "value": "M3" }
  ],
  "limit": 10
}
```

`total: 0` → bỏ `attributes.cpu`, giữ `query: "Pro"`; hoặc đổi sang `query: "M3"` + `brand Apple` (fallback **6.3**).

#### Cấm

```json
{ "query": "Mac Neo", "filters": [{ "field": "brand", "op": "eq", "value": "Apple" }] }
```

```json
{ "query": "Mac M5", "filters": [{ "field": "brand", "op": "eq", "value": "Apple" }] }
```

```json
{ "query": "MacBook Air", "filters": [{ "field": "brand", "op": "eq", "value": "Apple" }] }
```

```json
{
  "filters": [
    { "field": "brand", "op": "eq", "value": "Apple" },
    { "field": "query", "op": "contains", "value": "M5" }
  ]
}
```

#### Fallback Mac (`total: 0`) — trước 7.1 chung

| Bước | Hành động |
|------|-----------|
| **M1** | Rút `query` — *"Mac Neo"* → `"Neo"`; *"MacBook Air"* → `"Air"`; *"Mac M5"* → `"M5"` |
| **M2** | Dòng + chip: bỏ `attributes.cpu contains`, giữ `query` dòng rút (`Air`/`Pro`/`Neo`) |
| **M3** | Chỉ chip: thử `query` dòng (`"Air"` / `"Pro"` / `"Neo"`) thay chip |
| **M4** | Nới `price_vnd` ±5tr nếu có NS |
| **M5** | Chuyển **7.1** / **7.2** |

### 6.4 Dòng máy Windows — hãng + dòng + NS (không phải Mac)

> **Ưu tiên:** câu có *Mac / MacBook / chip M1–M6* → **chỉ** mục **6.3** — **không** áp dụng 6.4. *MacBook* không có Air/Pro/Neo/chip → 6.3 ưu tiên 5 (không `query`), **cấm** `query: "MacBook"`.

Khi khách nêu **tên dòng Windows** trong tên SP (ProBook, EliteBook, Victus, Pavilion, Aspire, Predator, Nitro, Swift, Vivobook, Zenbook, Legion, LOQ, IdeaPad, ThinkPad, Latitude, XPS, Inspiron…):

```text
1. brand → filter (HP, Acer, Asus, Lenovo, Dell… — đúng case mục 6.1)
2. root query ← CHỈ tên dòng (1–3 từ) — BẮT BUỘC khi khách đã nói dòng
3. price_vnd ±2tr nếu có NS
4. Cấm gộp hãng vào query ("HP ProBook" → query: "ProBook" + brand HP)
```

| Khách nói | Root `query` | Filters |
|-----------|--------------|---------|
| *HP ProBook khoảng 30 củ* | `"ProBook"` | `brand HP` + price 28–32tr |
| *Acer Aspire tầm 20tr* | `"Aspire"` | `brand Acer` + price ±2tr |
| *Lenovo Legion gaming 25tr* | `"Legion"` | `brand Lenovo` + price + `tags gaming` |
| *Chỉ HP 30tr* (không dòng) | **không** `query` | `brand HP` + price |
| *MacBook Air 25tr* | → **6.3**, không 6.4 | `query: "Air"` + `brand Apple` |
| *MacBook / mac 30tr* (không Air/Pro/Neo) | → **6.3** ưu tiên 5 | `brand Apple` + price — **không** `query` |

**MUST:** có từ dòng trong câu khách → **phải** có `query` — **cấm** search chỉ `brand`+`price_vnd` (trả Victus/OmniBook thay ProBook).

#### Ví dụ — *Cần xem vài HP ProBook khoảng 30 củ*

```json
{
  "category": "laptop",
  "query": "ProBook",
  "filters": [
    { "field": "in_stock", "op": "eq", "value": true },
    { "field": "brand", "op": "eq", "value": "HP" },
    { "field": "price_vnd", "op": "gte", "value": 28000000 },
    { "field": "price_vnd", "op": "lte", "value": 32000000 }
  ],
  "sort": { "field": "price_vnd", "order": "asc" },
  "limit": 10
}
```

**Cấm** (thiếu `query` — lẫn mọi HP 28–32tr):

```json
{
  "category": "laptop",
  "filters": [
    { "field": "brand", "op": "eq", "value": "HP" },
    { "field": "price_vnd", "op": "gte", "value": 28000000 },
    { "field": "price_vnd", "op": "lte", "value": 32000000 }
  ],
  "limit": 10
}
```

`total: 0` → rút `query` (bỏ từ thừa *"Gaming Nitro"* → `"Nitro"`) → nới ±5tr (7.2) — **giữ** `query` dòng + `brand`.

> **Không** cần bảng map hết mọi dòng — chỉ **quy tắc**: khách nói dòng → `query` = dòng; hãng → filter. Thêm alias cụ thể khi test `total: 0`.

## 7. FALLBACK khi total: 0 — nguyên tắc cắt giảm thuộc tính

Áp dụng **sau** lần search đã detect spec + query ngắn mà vẫn `total: 0`.

**CẤM trả khách** khi mới L1 `0` — gọi MCP **L2 ngay** (cùng lượt), rồi L3, L4 nếu cần. Có `total > 0` → reply theo **7.4** nếu **đã nới** và **lệch NS**; ngược lại gợi ý **1–3 SP** từ `results`.

### Chọn thang fallback — đọc đầu tiên

| Loại query | Thang fallback |
|------------|----------------|
| **UC2/UC3 có tags + NS** (vd *10tr học văn phòng*) | **7.3** L1→L4 — **không** qua bảng cắt 7.1 / Q2–Q6 |
| **UC2 chỉ NS** (Q0, không tag) | Q0 → nới ±5tr (7.1 bước 9) → bước cuối |
| **UC1 tra 1 máy** | 7.0 F1–F4 → cắt PHỤ (7.1) → Q2–Q6 |
| **UC2/UC3 filter `attributes.*` không tag** (vd *15tr lập trình* + `ram_gb`) | 7.1 cắt PHỤ → nới NS — **không** 7.3 |

### Tóm tắt 7.3 — NS + `tags` (UC2 phổ biến)

Áp dụng khi có **ngân sách + `tags`** (vd *tầm 10 tr học văn phòng*, *20 triệu chơi game*), **không** kèm tên/mã máy. **Không** root `query`. Mỗi bước `limit: 10`, dừng khi `total > 0`.

| Bước | Điều kiện | Filter | Sort |
|------|-----------|--------|------|
| **L1** | Search ban đầu | `in_stock` + `price_vnd` ±2tr + `tags` + PHỤ (vd `gpu_type onboard`) | `price_vnd asc` |
| **L2** | L1 → `0` | Nới `price_vnd` **±5tr** (vd NS 15tr → 10–20tr); cắt PHỤ — **giữ `tags`** + LÕI (vd `gpu_type` rời nếu gaming) | `price_vnd asc` |
| **L3** | L2 → `0` | **Bỏ hết `price_vnd`**; **giữ `tags`** + `in_stock` | `price_vnd asc` → chọn máy **gần NS** nhất |
| **L4** | L3 → `0` | Bỏ `tags`; chỉ `in_stock` | `price_vnd asc` → **báo khách** nếu lệch nhu cầu |

**Quy tắc cứng L3:** **cấm** bỏ `tags` trước khi bỏ giá; **cấm** L3 vẫn giữ `price_vnd` nhưng đã bỏ `tags`. JSON đầy đủ: mục **7.3** bên dưới. **Reply khi L2+ có máy lệch NS:** mục **7.4** — **cấm** list 3 máy ngay.

---

### 7.0 Fallback UC1 — rút gọn query (BẮT BUỘC trước bảng cắt mục 7.1)

Áp dụng khi khách hỏi **thông tin 1 máy cụ thể** (UC 1.1 / 1.2 / 1.3) và lần search trước `total: 0`.

**Nguyên nhân thường gặp:** `query` còn hãng / tên dòng dài (`"Asus Vivobook X1407CA"`) hoặc thiếu `brand eq` trong filters.

**Thứ tự retry — mỗi bước gọi `search_products` lại (`limit: 10`), dừng khi `total > 0`:**

| Bước | Hành động | Ví dụ *Asus Vivobook X1407CA* |
|------|-----------|-------------------------------|
| **F1** | Rút `query` → **chỉ mã model**; thêm `brand eq` nếu chưa có | `query: "X1407CA"` + `brand eq "Asus"` |
| **F2** | Có suffix SKU đầy đủ trong câu → dùng suffix | `query: "X1407CA-LY008W"` + `brand eq "Asus"` |
| **F3** | Bỏ `in_stock` filter (tra tồn kho vẫn cần máy hết hàng) | giữ query F1/F2, bỏ `in_stock eq true` |
| **F4** | Bỏ từng filter `attributes.*` (cpu, ram, storage…) nếu lần 1 có detect spec | giữ `brand` + `query` |
| **F5** | Chuyển sang bảng cắt mục 7.1 | — |

```text
total: 0 sau query "Asus Vivobook X1407CA" (không brand filter)
  → BẮT BUỘC F1 ngay: query "X1407CA" + brand "Asus" + limit 10
  → vẫn 0 → F2 (suffix đầy đủ nếu khách có) → F3 → F4 → mục 7.1
```

**Cấm:** `total: 0` mà không chạy F1 (rút query + brand filter) khi tra 1 máy UC1.

### 7.1 Nguyên tắc cắt thuộc tính (sau 7.0)

> **UC2/UC3 — ngân sách + tags/nhu cầu** (vd *"tầm 10 tr học văn phòng"*): dùng thang **7.3** thay cho bảng cắt dưới. **Cấm** áp dụng quy tắc "không bỏ ngân sách" của mục này khi đã nới giá mà vẫn `total: 0` — bước tiếp theo là **bỏ `price_vnd`, giữ `tags`** (7.3 L3).

- **LÕI (cắt cuối / không cắt):** `in_stock`; thuộc tính **định nghĩa nhu cầu** của khách:
  - **UC2/UC3 có tags** → `tags` (van_phong, gaming…) — giữ đến L3; **ngân sách** chỉ giữ ở L1–L2 (nới rộng), **bỏ ở L3** để sort lấy máy gần giá nhất (mục **7.3**)
  - Gaming / game engine → `gpu_type` (RTX/rời)
  - Lập trình / Docker → `ram_gb`
  - Đồ họa → `gpu_type` rời + `ram_gb`
  - Mỏng nhẹ → `screen_inch_x10`
  - **UC1 tra 1 máy cụ thể** → giữ `query` + `brand` (mục tiêu là đúng máy đó)
  - **UC2 chỉ ngân sách** (không tags/nhu cầu) → ngân sách nới rộng, không bỏ sớm
- **PHỤ (cắt trước):** thẩm mỹ / "nice-to-have" không đổi bản chất nhu cầu — màn (panel/kích thước), OS, mã CPU/GPU cụ thể, `gpu_type onboard` (khi đã có `tags van_phong`), dung lượng SSD chính xác, hãng (nếu khách không cố định).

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
| 9 | **Nới ngân sách** ±5tr / +10–20% | UC2/UC3 có tags → **7.3 L2**; UC1/chỉ NS → nới thay vì bỏ |
| 10 | **Nới / rút `query`** | xem **7.2** — sau khi cắt PHỤ hoặc song song với bước 3–6 |
| 11 | thuộc tính **LÕI** của nhu cầu (vd `gpu_type` rtx) | **CẮT CUỐI CÙNG** — nếu phải cắt → đổi bản chất tư vấn, **phải báo khách** (xem dưới) |

→ Sau mỗi bước cắt: search lại. Có **1–3 SP** phù hợp → dừng, gợi ý ngay. UC2/UC3 có tags + NS → chuyển **7.3** sau L2. Còn lại → cắt tiếp hoặc **7.2** (rút query).

### 7.2 Nới / rút `query` — khi `total: 0` sau search + cắt filter

Áp dụng **sau** lần search đã detect spec + `query` ngắn (hoặc chỉ filters) mà vẫn `total: 0`. Gọi lại `search_products` — **bỏ filter dần** (mục 7.1) **và/hoặc nới `query`**.

**Nguyên tắc:**
- Giữ `brand eq` khi khách cố định hãng hoặc UC1 tra đúng máy.
- **Rút** query trước khi **bỏ hẳn** — query dài/thừa thường là nguyên nhân `total: 0`.
- UC2 gợi ý theo NS: từ đầu **không** có `query` (Q0).

| Bước | Hành động | Ví dụ |
|------|-----------|-------|
| **Q0** | **Không** root `query` — chỉ filters (UC2/UC3 gợi ý NS/nhu cầu) | *"20 triệu nên mua gì?"* → `price_vnd` ±2tr + `in_stock` |
| **Q1** | Rút → **chỉ mã model** + `brand eq` | `"Asus Vivobook X1407CA"` → `query: "X1407CA"` + `brand: Asus` (= F1 mục 7.0) |
| **Q2** | Rút tên dòng — bỏ thế hệ / từ thừa | `"ThinkPad T14S GEN 6"` → `"T14S"` hoặc `"ThinkPad T14S"` |
| **Q3** | Rút dòng ngắn hơn, giữ `brand` | `"Dell Pro 14 Essential Core 5 120U"` → `query: "Dell Pro 14 Essential"` + cpu → filters |
| **Q4** | Bỏ `cpu contains` cụ thể, giữ `cpu_series` | `"120U"` bỏ, giữ `core_5` |
| **Q5** | Bỏ `cpu_series`, giữ `query` + `brand` + `in_stock` | chỉ còn dòng + hãng |
| **Q6** | Bỏ hẳn root `query` — chỉ `brand` + filters còn lại | khi khách không cố định tên máy cụ thể |

→ Thang fallback theo loại query: xem **Chọn thang** đầu mục 7.

### 7.3 Fallback UC2/UC3 — ngân sách + **tags** (chi tiết + ví dụ JSON)

> Tóm tắt L1–L4 và quy tắc L3: **đầu mục 7** (bảng *Tóm tắt 7.3*).

Áp dụng khi khách nêu **ngân sách + nhu cầu map sang `tags`**, **không** kèm tên/mã máy cụ thể.

**Không** áp dụng khi nhu cầu chỉ map `attributes.*` (vd *15tr lập trình* → `ram_gb`) — dùng **7.1** thay thế.

Sau L3/L4 có kết quả → gợi ý **1–3 máy** gần ngân sách nhất; reply **không** nêu ±triệu / filter.

**Ví dụ đầy đủ — *"Tầm 10 tr học văn phòng có laptop nào k?"* (UC 2.1 + 2.2, NS X = 10tr):**

L1 — ±2tr + tag văn phòng + onboard:
```json
{
  "category": "laptop",
  "filters": [
    { "field": "in_stock", "op": "eq", "value": true },
    { "field": "price_vnd", "op": "gte", "value": 8000000 },
    { "field": "price_vnd", "op": "lte", "value": 12000000 },
    { "field": "tags", "op": "contains", "value": "van_phong" },
    { "field": "attributes.gpu_type", "op": "eq", "value": "onboard" }
  ],
  "sort": { "field": "price_vnd", "order": "asc" },
  "limit": 10
}
```

L2 — nới ±5tr (5–15tr), bỏ `gpu_type`, **giữ `tags`**:
```json
{
  "category": "laptop",
  "filters": [
    { "field": "in_stock", "op": "eq", "value": true },
    { "field": "price_vnd", "op": "gte", "value": 5000000 },
    { "field": "price_vnd", "op": "lte", "value": 15000000 },
    { "field": "tags", "op": "contains", "value": "van_phong" }
  ],
  "sort": { "field": "price_vnd", "order": "asc" },
  "limit": 10
}
```

L3 — **bỏ hết giá**, **giữ `tags`**, sort lấy máy gần 10tr nhất:
```json
{
  "category": "laptop",
  "filters": [
    { "field": "in_stock", "op": "eq", "value": true },
    { "field": "tags", "op": "contains", "value": "van_phong" }
  ],
  "sort": { "field": "price_vnd", "order": "asc" },
  "limit": 10
}
```
→ Trong 10 kết quả: ưu tiên máy có `price_vnd` gần **10.000.000** nhất (có thể trên hoặc dưới 10tr).

**Cấm L3 (sai thứ tự — đã bỏ tags, vẫn giữ giá):**
```json
{
  "category": "laptop",
  "filters": [
    { "field": "in_stock", "op": "eq", "value": true },
    { "field": "price_vnd", "op": "lte", "value": 13000000 }
  ],
  "sort": { "field": "price_vnd", "order": "asc" },
  "limit": 10
}
```

L4 — chỉ còn `in_stock`, sort giá (khi L3 vẫn `total: 0`):
```json
{
  "category": "laptop",
  "filters": [
    { "field": "in_stock", "op": "eq", "value": true }
  ],
  "sort": { "field": "price_vnd", "order": "asc" },
  "limit": 10
}
```
→ Chọn máy gần 10tr; giải thích phù hợp văn phòng/học tập dù có thể lệch ngân sách.

**Ví dụ đầy đủ — *"Chơi game, khoảng 15 triệu"* (UC 2.3, NS X = 15tr):**

L1 — ±2tr (13–17tr) + tag gaming:
```json
{
  "category": "laptop",
  "filters": [
    { "field": "in_stock", "op": "eq", "value": true },
    { "field": "price_vnd", "op": "gte", "value": 13000000 },
    { "field": "price_vnd", "op": "lte", "value": 17000000 },
    { "field": "tags", "op": "contains", "value": "gaming" }
  ],
  "sort": { "field": "price_vnd", "order": "asc" },
  "limit": 10
}
```

L2 — **bắt buộc** khi L1 `0` — nới ±5tr (10–20tr), **giữ `tags`**:
```json
{
  "category": "laptop",
  "filters": [
    { "field": "in_stock", "op": "eq", "value": true },
    { "field": "price_vnd", "op": "gte", "value": 10000000 },
    { "field": "price_vnd", "op": "lte", "value": 20000000 },
    { "field": "tags", "op": "contains", "value": "gaming" }
  ],
  "sort": { "field": "price_vnd", "order": "asc" },
  "limit": 10
}
```

L3 — L2 `0` — **bỏ hết `price_vnd`**, giữ `tags` gaming, sort → chọn máy có `price_vnd` **gần 15tr** nhất trong `results`.

→ **Cấm** reply *"17 triệu trở lên"* / GTX / RTX khi L1 `0` mà **chưa** chạy L2/L3 — mức giá **Y** và spec lấy từ **SKU trong `results`**, không đoán.

### 7.4 Reply sau khi **đã nới query** — lệch ngân sách (UC2/UC3)

**Điều kiện tiên quyết (cả hai):**
1. Đã chạy **ít nhất L2** (hoặc L3/L4) sau L1 `0` — **cấm** 7.4 khi mới một lần search.
2. Có `total > 0` trong `results` **hoặc** đã chạy hết L1–L4.

Chỉ áp dụng khi **đã nới** (L1 `0` rồi L2+; hoặc L3/L4) **và** máy gần NS khách nói **ngoài ±2 triệu**.

**Ngưỡng lệch NS:** NS khách = **X** triệu → khoảng đúng tầm = `(X−2)tr` đến `(X+2)tr` (mục 6.2). Máy gần nhất trong results có `price_vnd` **> (X+2)tr** hoặc **< (X−2)tr** → **lệch NS** → luồng dưới.

**L1 thành công** (máy nằm trong ±2tr) → **không** áp dụng 7.4 — list 1–3 máy bình thường (DOC UC2).

#### Reply lượt đầu — **cấm** list 1–3 máy (tên + giá + link)

| Cấm | Phải làm |
|-----|----------|
| List 2–3 máy kèm link như đúng tầm X triệu | Nói thật: tầm **X** triệu **chưa có** / rất ít máy [nhu cầu] trong kho |
| *"Bên em có laptop tầm 10 triệu…"* khi giá thực ~14–15tr | Máy **gần nhất** khoảng **Y** triệu — **Y + tên + spec** từ `price_vnd` / `attributes` / `name` trong **`results` MCP** |
| Nói *"~17tr"*, *"GTX/RTX"* khi L1 `0` chưa L2/L3 | **Cấm bịa** — chỉ số liệu có trong `results` |
| Lộ fallback / ±triệu / filter MCP | 1–2 câu cấu hình từ **đúng SKU** trong `results` — không essay |
| Kết thúc không hỏi gì | Hỏi mở: khách muốn **xem mẫu cụ thể** / **nâng ngân sách** / check KM |

**Khi khách đồng ý xem** (*"cho em xem"*, *"gửi mẫu"*, *"ok list đi"*, *"14 triệu được"*) → **lúc đó** mới list tối đa **3 máy** (tên + giá + link) từ kết quả search đã có — **không** search lại trừ khi khách đổi NS/nhu cầu.

#### Ví dụ ĐÚNG — *"Tầm 10 tr học văn phòng"* (L1 `0`, **L2** có máy ~14,5–15tr trong `results`)

```text
Dạ, tầm 10 triệu bên em hiện chưa có laptop văn phòng mới trong khoảng đó ạ.
Máy học văn phòng gần nhất khoảng 14–15 triệu — [tên + 1 dòng spec từ SKU rẻ nhất gần 10tr trong results].
Anh/chị muốn em gửi vài mẫu cụ thể khoảng 14–15 triệu, hay anh/chị giữ mức 10 triệu để em tìm hướng khác ạ?
```

#### Ví dụ SAI — **cấm** (L1 `0`, chưa L2, bịa giá/spec)

```text
Dạ, tầm 15 triệu chưa có laptop gaming… Máy gần nhất từ 17 triệu, thường GTX/RTX…
```
→ Chưa gọi L2/L3; **không** có `results` — **cấm** nói 17tr hay GPU.

#### Ví dụ SAI — **cấm** (list ngay dù giá lệch NS)

```text
Dạ, bên em có một số laptop tầm 10 triệu phù hợp học văn phòng như sau ạ:
1. Lenovo V14 … — 14.490.000₫
2. Asus Vivobook … — 14.590.000₫
…
```

→ Khách nói 10tr mà máy ~14,5tr — **không** được gọi là *"tầm 10 triệu"* hay list 3 máy ngay lượt đầu.

### (tiếp 7.2) Ví dụ fallback query — *Dell Pro 14 Essential Core 5 120U*:

Lần 1 (đúng — spec trong filters, không trong query):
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

Fallback lần 2 (Q4): bỏ `cpu contains "120U"`, giữ `cpu_series core_5`.

Fallback lần 3 (Q5): bỏ `cpu_series`, chỉ `query` + `brand` + `in_stock`.

**Ví dụ Q0 — *Em có khoảng 20 triệu, nên mua laptop nào?* (UC2.1):**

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

→ `total: 0` → nới ±5tr (23–27tr, mục 7.1 bước 9) rồi search lại — vẫn 0 → **bước cuối** (`in_stock` + sort giá). **Không** dùng 7.3 (không có `tags`). **Cấm** thêm `query` tên máy.

### Cắt thuộc tính LÕI = phải báo khách (không im lặng đưa máy sai nhu cầu)

Nếu chỉ còn cách cắt thuộc tính **định nghĩa nhu cầu** (vd khách cần gaming nhưng sau L3/L4 chỉ còn máy onboard) → **cấm** lặng lẽ đưa máy sai nhu cầu. Báo tự nhiên — **[Y] triệu** lấy từ `price_vnd` máy gần NS trong `results`, không đoán:

```text
Tầm [X] triệu bên em chưa có máy chơi game (card rời) ạ — máy gaming gần nhất em thấy khoảng [Y] triệu
([tên ngắn từ results]). Anh/chị muốn em gửi mẫu cụ thể, hay nâng tầm [Y] triệu ạ?
```

### Bước cuối cùng

- **UC2/UC3 có tags:** L4 mục **7.3** (`in_stock` + sort giá, không tags) — chắc chắn có SP.
- **Các trường hợp khác:** sau mọi bước vẫn `total: 0` → chỉ `in_stock eq true`, sort `price_vnd asc`.

Luôn đưa **1–3 SP** gần ngân sách / nhu cầu nhất. Chỉ báo "không tìm thấy" SAU khi đã chạy hết thang (7.0 / 7.1 / 7.2 / **7.3**) — nói tự nhiên, không lộ filter.

## 8. Ví dụ đúng

**UC 1.1 / 1.2 — Asus Vivobook X1407CA** (giá / cấu hình / còn hàng):

**Sai — thường `total: 0`:**

```json
{
  "category": "laptop",
  "query": "Asus Vivobook X1407CA",
  "limit": 3
}
```

**Đúng lần 1 (hoặc fallback F1 ngay khi lần trước `total: 0`):**

```json
{
  "category": "laptop",
  "query": "X1407CA",
  "filters": [
    { "field": "brand", "op": "eq", "value": "Asus" },
    { "field": "in_stock", "op": "eq", "value": true }
  ],
  "limit": 10
}
```

→ Nhiều SKU cùng `X1407CA` → chọn đúng variant (CPU/RAM khách hỏi hoặc SKU đầy đủ `X1407CA-LY008W`) → `get_product`.

**UC 1.2 — Dell Pro 14 Essential PV14250 còn hàng không?**

Detect: brand `Dell`, mã SKU `PV14250` → query ngắn, **không** dùng cả tên máy làm `product_id`.

```json
{
  "category": "laptop",
  "query": "PV14250",
  "filters": [
    { "field": "brand", "op": "eq", "value": "Dell" },
    { "field": "in_stock", "op": "eq", "value": true }
  ],
  "limit": 10
}
```

→ Chọn SKU đúng từ results → `get_product { "id": "61758" }` hoặc `{ "url": "https://www.phucanh.vn/..." }`.

**Cấm:** `get_product { "product_id": "Dell Pro 14 Essential PV14250" }` — MCP không tra theo tên đầy đủ.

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

**UC 2.1 — 20 triệu nên mua laptop nào? (Q0 — không query):**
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
→ `total: 0` → nới ±5tr (mục 7.1 bước 9) → vẫn 0 → bước cuối — **không** 7.3. **Cấm** thêm `query` tên máy.

**UC 2.2 — *Tầm 10 triệu học văn phòng* (có tags — thang 7.3):** L1 → L2 (nới giá, giữ `van_phong`) → L3 (**bỏ giá**, giữ `van_phong`, sort) → L4 (bỏ tags) nếu cần. JSON từng bước: mục **7.3**.

**UC 2.x — Dòng máy (6.4):** khách nói dòng → `query` tên dòng + `brand` + giá; chỉ hãng+NS → không `query`. **Mac (6.3):** riêng — `brand Apple`, rút Air/Neo/M…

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
[ ] UC1 tra 1 máy: brand → filter (cấm hãng trong query); query = mã model ngắn (X1407CA, PV14250)
[ ] Đã detect spec → map filters (không nhét spec vào query)
[ ] search_products: limit = 10 (cấm limit: 1, cấm limit: 3)
[ ] in_stock eq true khi tư vấn mua
[ ] Ngân sách một mốc → ±2 triệu
[ ] Brand eq đúng case (Asus, Dell, Apple…)
[ ] Mac: **mọi** câu có Mac/MacBook → `brand eq Apple` (cấm search chỉ price_vnd)
[ ] Detect Mac/MacBook/chip M* → **6.3 trước** 6.4 (cấm `query: "MacBook"`)
[ ] Khách nói **dòng Windows** (ProBook, Aspire…): `query` = tên dòng + `brand` — cấm chỉ brand+giá
[ ] Mac+NS không dòng (*con mac 30tr*): `brand Apple` + price ±2tr; **không** root `query`
[ ] Mac có dòng/chip: root `query` rút — `Air`/`Pro`/`Neo` hoặc `M1`–`M6`; cấm `Mac Neo`, `MacBook Air`, `Mac M5`, `MacBook`; cấm `field: query` trong filters
[ ] GPU model + VRAM tách 2 filter
[ ] Lần đầu session: đã gọi get_category_schema("laptop") trước search_products lần đầu
[ ] Chỉ filter attributes.* có trong schema response (cấm field tự đặt)
[ ] UC2/UC3 chỉ NS/nhu cầu (không Mac): không root query (Q0 — mục 7.2)
[ ] total=0 UC1 → F1 rút query + brand filter TRƯỚC (vd X1407CA + Asus); rồi F2–F4; sau đó 7.1 + 7.2
[ ] total=0 sau L1: **cấm** reply — gọi L2/L3/L4 **cùng lượt** trước khi trả khách
[ ] total=0 UC2/UC3 có tags+NS → thang 7.3: L1 ±2tr → L2 nới ±5tr (giữ tags) → L3 bỏ price_vnd (giữ tags, sort) → L4 bỏ tags; cấm L3 bỏ tags trước khi bỏ giá
[ ] 7.4 / nói "gần nhất ~Y tr": **chỉ** sau L2+ có `results`; **cấm** bịa Y/spec khi `results: []`
[ ] Đã nới query + máy lệch NS (ngoài ±2tr): reply 7.4 — tư vấn trước, cấm list 3 máy+link; list khi khách đồng ý xem
[ ] total=0 khác → fallback 7.1: cắt PHỤ trước, giữ LÕI + nới NS; rút query Q2–Q6 nếu cần; search lại đến khi có kết quả
[ ] Phải cắt thuộc tính LÕI (vd gaming→onboard) → báo khách, không im lặng đưa máy sai nhu cầu
[ ] CPU mới nhất: cấm sort cpu; xếp hạng thủ công theo bảng thế hệ (mục 9)
```
