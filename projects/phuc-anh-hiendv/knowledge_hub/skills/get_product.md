---
name: get_product
description: >-
  Hướng dẫn kỹ thuật gọi MCP `products` tool get_product để lấy chi tiết một
  laptop Phúc Anh (cấu hình, giá, tồn kho, bảo hành, khuyến mãi) theo id hoặc url.
  Kèm quy tắc đọc kết quả và liệt kê đầy đủ promotions. Dùng khi cần thông tin
  chi tiết một SKU.
metadata:
  revision: 3
  updated-on: "2026-07-01"
  source: tech
  tags: "mcp, get_product, chi tiet san pham, gia, ton kho, bao hanh, khuyen mai, promotions, laptop"
---

# SKILL — Chi tiết 1 laptop qua MCP `get_product`

> **Retrieve:** DOC UC1/3/5 chỉ định **`get_knowledge_file` → `sonnn/skills/get_product.md`** trước `get_product` (MCP). Chỉ gọi sau khi đã có `id`/`url` từ `search_products`, **khách paste link `phucanh.vn`**, hoặc memories — **cấm** truyền tên máy hoặc slug URL làm `id`.
>
> Tìm máy chưa có id/url: đọc `sonnn/skills/search_products.md` trước.

## 1. Cách gọi

### 1.1 Khách paste link `phucanh.vn` — **ưu tiên**

Khi khách gửi URL đầy đủ (UC 1.1 / 1.2 / 1.3) → gọi **trực tiếp**, **không** `search_products` trước.

```json
{
  "url": "https://www.phucanh.vn/laptop-apple-macbook-air-m5-10-core-cpu-8-core-gpu-16gb-512gb-ssd-13.6inch-sky-blue.html"
}
```

| Đúng | Sai |
|------|-----|
| `get_product { "url": "<link nguyên vẹn>" }` | Parse slug → `search_products` khi URL đã hợp lệ |
| Giữ nguyên `https://` + path + `.html` | `get_product { "id": "laptop-apple-macbook-air-m5-..." }` |
| ① DOC UC1 → ② search skill (cổng) → ④ skill này → ⑤ MCP | Bỏ qua ② search skill |

**Fallback** — chỉ khi `get_product` lỗi / không tìm thấy: đọc `search_products` skill → search theo spec suy từ slug, **không** nhét cả URL vào `query`:

```json
{
  "category": "laptop",
  "query": "Air",
  "filters": [
    { "field": "in_stock", "op": "eq", "value": true },
    { "field": "brand", "op": "eq", "value": "Apple" },
    { "field": "attributes.ram_gb", "op": "eq", "value": 16 },
    { "field": "attributes.storage_gb", "op": "eq", "value": 512 },
    { "field": "attributes.cpu", "op": "contains", "value": "M5" }
  ],
  "limit": 10
}
```

→ Chọn SKU **Sky Blue** (hoặc variant khách hỏi) từ `results` → `get_product { "url": "<url từ result>" }`.

### 1.2 Chưa có link — chỉ tên/mã

Khi đã có tên máy nhưng chưa có `id`/`url`:
1. Detect spec → `search_products` (`query` ngắn + filters, `limit: 10`) — xem search skill.
2. `total: 0` → fallback.
3. Chọn đúng SKU từ kết quả → `get_product`.

```json
{ "id": "61758" }
```
hoặc:
```json
{ "url": "https://www.phucanh.vn/laptop-dell-pro-14-essential-pv14250.html" }
```

> `limit: 1` khi search **cấm** — cùng một tên có nhiều SKU, dễ trúng sai máy. Luôn `limit: 10` rồi chọn SKU đúng.

## 2. Trường dùng khi tư vấn

| Field | Dùng để |
|-------|---------|
| `name` | Tên máy (rút gọn khi nói với khách) |
| `price_vnd` | Giá — format VND (`23.990.000 ₫`) + ngày cập nhật |
| `url` | Link gửi khách (bắt buộc) |
| `in_stock` | Còn/hết hàng — nói *"bên em đang còn hàng"* (không *in-stock*) |
| `brand` | Hãng |
| `attributes` | CPU, RAM, SSD, GPU, màn, OS — gộp **1 dòng** khi gợi ý |
| `tags` | Nhóm nhu cầu |
| `warranty` | Bảo hành — chỉ nêu khi khách hỏi (UC 1.3) |
| `promotions` | Khuyến mãi — xem mục 3 |
| `summary` | Tóm tắt marketing (tham khảo) |

## 3. Khuyến mãi (`promotions`)

| Tình huống | Cách xử lý |
|------------|------------|
| Khách **hỏi ưu đãi / KM / sinh viên** (UC 1.3) | Liệt kê **toàn bộ** mục trong `promotions` — **cấm** tóm tắt, gộp ý, bỏ sót |
| Tư vấn chung, không hỏi KM (UC 2.x) | Không list; cuối hỏi *"Anh/chị muốn em check ưu đãi không ạ?"* |
| Chốt mua / so sánh giá trị | Tối đa 2 ưu đãi nổi bật |

**Cấm:** *"Ngoài ra còn các khuyến mãi khác như…"* rồi bỏ sót mục trong array.

## 4. Xử lý lỗi

| Tình huống | Hành động |
|------------|-----------|
| `get_product` không tìm thấy / lỗi | Fallback `search_products` theo tên gọn hoặc spec từ slug (mục 1.1); **cấm** bịa thông tin |
| Thiếu thông số sâu (TGP, độ phủ màu) | Nói phần chắc chắn + đề nghị sales/kỹ thuật xác nhận |
| Hết hàng (`in_stock: false`) | Báo thật + gợi ý thay thế (UC 3.5) |

## 5. So sánh nhiều máy

Mỗi máy: detect spec riêng → `search_products` → `get_product` → so từng ô từ **đúng SP** (không gán giá máy A cho máy B). Chi tiết luồng: `sonnn/docs/uc3_sosanh.md`.
