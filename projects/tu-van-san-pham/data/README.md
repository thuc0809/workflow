# Data — Tư vấn sản phẩm

## File nguồn

`smartscraper-result.json` — 63 laptop từ Phú Anh + metadata tư vấn.

## Cấu trúc JSON

| Key | Nội dung | Dùng cho |
|-----|----------|----------|
| `products` | 63 sản phẩm laptop (giá, specs, URL, khuyến mãi) | RAG, tư vấn, so sánh |
| `categories` | 12 phân loại (Gaming, Văn phòng, mỏng nhẹ...) | Tư vấn theo nhu cầu |
| `brands` | 9 thương hiệu + đặc điểm | Tư vấn theo brand |
| `selection_criteria` | Tiêu chí chọn laptop | Hướng dẫn tư vấn |
| `recommended_configurations` | 4 cấu hình gợi ý theo user_type | Tư vấn cá nhân hóa |
| `notes` | Ghi chú scrape (một số SP thiếu spec) | Lưu ý khi trả lời |

## Lưu ý khi index Knowledge Base

1. **Schema không đồng nhất:** ~9 SP dùng `specs.{cpu,ram_gb,...}`, ~21 SP dùng field phẳng `cpu`, `ram`, `storage`. Nên normalize khi upload hoặc index cả hai dạng.
2. **Thiếu chính sách riêng:** Không có file quy trình/chính sách độc lập — dùng `promotions`, `warranty`, `categories` làm nguồn thông tin.
3. **Thuộc tính mở rộng:** Use case có màu sắc/chất liệu/kích thước — data hiện là laptop specs. Thiết kế workflow ưu tiên specs, sẵn sàng bổ sung field sau.
4. **Gợi ý chunk khi upload KB:**
   - Mỗi product → 1 document (tên + giá + specs + URL + promotions)
   - `categories` → 1 document tổng hợp
   - `brands` → 1 document tổng hợp
   - `recommended_configurations` → 1 document tổng hợp
   - `selection_criteria` → 1 document

## Knowledge Base trên Studio

Tạo KB tên gợi ý: `phuc-anh-laptop-kb`  
Upload/index từ file JSON đã chuẩn hóa (hoặc export text từ script sau).
