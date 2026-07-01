---
name: memories
description: >-
  Hướng dẫn kỹ thuật ghi nhớ khách hàng Phúc Anh theo SĐT qua file
  /memories/customers/{SĐT}.txt — dùng tool read_file / write_file / edit. Bảng
  markdown tiếng Việt; sản phẩm kèm URL; trạng thái SP quan tâm → đang đặt → đã
  mua. Dùng cho UC4 (lead/đặt hàng) và UC5 (hậu mãi, khách quay lại).
metadata:
  revision: 2
  updated-on: "2026-07-01"
  source: tech
  tags: "memories, ghi nho khach, SDT, read_file, write_file, edit, LTM, khach quay lai, lead, hau mai, file txt"
---

# SKILL — Ghi nhớ khách hàng (`/memories/customers`)

> **Retrieve:** DOC UC4/UC5 chỉ định **`get_knowledge_file` → `sonnn/skills/memories.md`** trước `read_file` / `write_file` / `edit`. **Luôn** `read_file` trước khi ghi.
>
> Tra giá/tồn/bảo hành SP trong file → `get_product { url }` (đọc `sonnn/skills/get_product.md` trước MCP).

Lưu thông tin khách **bền vững** theo SĐT. Dùng khi: chốt đơn (UC4), khách quay lại, chăm sóc lại (UC4.5), tra bảo hành/đơn đã mua (UC5).

## 1. Điều kiện & đường dẫn

- **Chỉ ghi/đọc file khi có SĐT** (tin hiện tại hoặc trước đó). Chưa có SĐT mà cần xác định khách → xin SĐT 1 câu; khách từ chối → tư vấn tiếp, **không** tạo file.
- Đường dẫn: `/memories/customers/{SĐT}.txt` — `{SĐT}` **chỉ chữ số** (bỏ khoảng trắng/gạch). Vd `0912 345 678` → `/memories/customers/0912345678.txt`.
- Một khách = một file; khóa chính là **SĐT**.

## 2. Luồng tool — read TRƯỚC, merge khi đã có

```text
1. Chuẩn hóa SĐT → /memories/customers/{SĐT}.txt
2. read_file — LUÔN gọi trước (biết file đã tồn tại chưa)
3. Cần chi tiết SP trong file → get_product { url } (cấm đoán từ tên)
4. Cập nhật:
      • File CHƯA có → write_file (Template mục 4)
      • File ĐÃ có  → edit merge (CẤM write_file — lỗi "already exists")
5. SP ghi dạng bảng | Tên | URL | — URL bắt buộc từ MCP
6. Cập nhật mục "Cập nhật lần cuối"
7. Với khách: chỉ nói "em ghi nhận" — CẤM nhắc memories/file txt
```

| Tool | Khi dùng | Cấm |
|------|----------|-----|
| `read_file` | **Luôn** bước 1 trước ghi/đọc | Bỏ qua khi file có thể đã tồn tại |
| `write_file` | Chỉ sau read xác nhận file **chưa** có | Ghi đè file đã tồn tại |
| `edit` | File **đã** có — thêm SP, sửa địa chỉ, chuyển đang đặt → đã đặt | `write_file` thay cả file |

## 3. Cập nhật theo sự kiện

| Sự kiện | Cập nhật | Tool |
|---------|----------|------|
| Tư vấn, khách xem/so sánh máy | **Sản phẩm quan tâm** (+ `Tên` \| `URL`) | read → edit/write |
| Có SĐT + tên (kể cả tên gọi: *Sơn*, *chị Lan*) | **Thông tin khách** | read → edit/write |
| Khách cho địa chỉ / showroom | **Địa chỉ** | read → edit |
| Chốt *lấy/đặt* + có SĐT | **Sản phẩm đang đặt hàng** | read → edit |
| Đủ địa chỉ + xác nhận đơn | *đang đặt* → **đã đặt**; **Số lượng đã mua** +1 | read → edit |
| Lead ấm: nhu cầu/ngân sách | **Nhu cầu**, **Ngân sách**, **Ghi chú** | read → edit |

**Luồng trạng thái SP:** `quan tâm → (chốt+SĐT) đang đặt → (xác nhận đơn) đã đặt (+1 Số lượng đã mua)`.

**Cấm:** `write_file` khi file đã có; ghi SP không URL; bịa tên/địa chỉ/URL; ghi đè mất SP quan tâm cũ (phải **merge**).

## 4. Template file (cho `write_file` — khách mới)

```markdown
# Ghi nhớ khách — {SĐT}

## Thông tin khách

| Mục | Giá trị |
|-----|---------|
| Tên khách | |
| Số điện thoại | {SĐT} |
| Địa chỉ | |
| Số lượng đã mua | 0 |
| Nhu cầu | |
| Ngân sách | |
| Cập nhật lần cuối | |
| Ghi chú | |

## Sản phẩm quan tâm

| Tên | URL |
|-----|-----|

## Sản phẩm đang đặt hàng

| Tên | URL |
|-----|-----|

## Sản phẩm đã đặt hàng

| Tên | URL |
|-----|-----|
```

> Toàn bộ nội dung **tiếng Việt**. Ngoại lệ giữ nguyên: `URL` SP, tên model từ MCP. Cấm field tiếng Anh/snake_case (`ten_khach`…).

## 5. Khi nào ĐỌC file

| Tình huống | Hành động |
|------------|-----------|
| Khách yêu cầu kiểm tra thông tin / đơn / máy đã tư vấn | Có SĐT → `read_file` — cấm trả lời khi chưa đọc |
| UC4 lead / giao hàng / chăm sóc lại | `read_file` theo SĐT trước khi hỏi tên/địa chỉ |
| UC5 hậu mãi (khách đã mua hỏi bảo hành) | `read_file` → đọc **Sản phẩm đã đặt hàng** → `get_product { url }` lấy `warranty` |
| Khách quay lại *"lần trước mình hỏi"* | Xin SĐT nếu chưa có → `read_file` |
| Khách nhắc SĐT / *"em là A, SĐT 09xx"* | `read_file` **trước** khi hỏi lại tên/địa chỉ |
| File không tồn tại | Khách mới — thu thập; `write_file` khi đủ SĐT |

**Cấm hỏi trùng:** đã có tên/SĐT/địa chỉ trong cùng tin nhắn hoặc file → chỉ **xác nhận** ngắn (*"Em ghi nhận giao về [địa chỉ] đúng không ạ?"*), không hỏi lại.

## 6. Tra SP từ memories — luôn qua MCP

- Đọc cột `URL` trong section SP → `get_product { url }` lấy giá/tồn/`warranty`/`promotions` hiện tại.
- **Cấm** đoán giá/tồn/cấu hình từ **tên** trong file — tên chỉ để xưng hô.
- `get_product` lỗi → fallback `search_products` theo tên gọn; vẫn cấm bịa.

## 7. Quyền riêng tư

- Không đọc/ghi memories của SĐT khác SĐT khách đang chat.
- Không nhắc đường dẫn file / *"em lưu vào memories"* với khách — chỉ *"em ghi nhận"* / *"lần trước anh/chị…"*.
