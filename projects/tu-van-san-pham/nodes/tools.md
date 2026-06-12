# Tools — Tư vấn sản phẩm

> Tool gắn vào Agent node trên LangGraph Studio. Catalog Tool node chưa có — mô tả tạm tại đây.

---

## create_bravo_ticket (mock)

**Gắn vào:** Lead Agent  
**Trạng thái:** Placeholder — tích hợp Bravo thật sau

### Mô tả

Tạo ticket trên phần mềm Bravo khi khách hàng để lại thông tin liên hệ.

### Input

| Param | Kiểu | Bắt buộc | Mô tả |
|-------|------|----------|-------|
| `customer_name` | string | ✓ | Họ tên |
| `phone` | string | ✓ | Số điện thoại |
| `email` | string | | Email |
| `request_summary` | string | ✓ | Nội dung yêu cầu / vấn đề |
| `products_interested` | string | | Sản phẩm quan tâm (nếu có) |

### Output (mock)

```json
{
  "success": true,
  "ticket_id": "BRAVO-MOCK-001",
  "message": "Đã ghi nhận yêu cầu. Nhân viên sẽ liên hệ trong 24h."
}
```

### Khi có API Bravo thật

Thay mock bằng HTTP tool:
- Endpoint: *(user cung cấp)*
- Auth: *(user cung cấp)*
- Map field → schema Bravo
