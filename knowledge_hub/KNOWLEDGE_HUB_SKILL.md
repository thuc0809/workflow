# SKILL — Tài liệu Kỹ thuật

> Một phần của [Knowledge Hub](KNOWLEDGE_HUB.md). Đi cùng với [DOC](KNOWLEDGE_HUB_DOC.md).

## SKILL dùng để làm gì?

**SKILL** là "**cánh tay**" của Agent — hướng dẫn Agent cách **thực hiện một thao tác cụ thể** để hoàn thành một bước trong [DOC](KNOWLEDGE_HUB_DOC.md):

- Cách gọi một **công cụ (Tool)** có sẵn trong hệ thống.
- Cách gọi một **API bên ngoài** (địa chỉ, phương thức, dữ liệu gửi đi).
- Cách **đọc kết quả trả về** và **xử lý khi gặp lỗi**.

SKILL trả lời câu hỏi **"Làm như thế nào?"** — *để kiểm tra đơn hàng thì gọi API nào, truyền tham số gì, lấy thông tin nào trong kết quả*.

## Khi nào tạo một SKILL?

Tạo SKILL khi trong DOC có bước cần Agent **làm một việc kỹ thuật**, ví dụ:

- Tra cứu thông tin đơn hàng.
- Kích hoạt lệnh hoàn tiền.
- Gửi mã OTP.
- Truy vấn dữ liệu khách hàng.

Mỗi SKILL nên gói gọn **một việc**.

## Phần thông tin đầu file (Frontmatter)

```yaml
---
name: check_order_status
description: "Hướng dẫn gọi công cụ để lấy thông tin đơn hàng."
metadata:
  revision: 1
  updated-on: "2026-03-24"
  source: tech
  tags: "api, check order, don hang"
---
```

> Với SKILL, trường `versions` thường **không bắt buộc**, vì kỹ năng tập trung vào cách thao tác hơn là phiên bản nghiệp vụ.

## Nội dung nên có những gì?

Dựa theo `TEMPLATE_SKILL.md`:

1. **Công cụ cần dùng** — tên công cụ và các tham số (tên, kiểu dữ liệu, ràng buộc).
2. **Cách gọi API bên ngoài** (nếu có) — địa chỉ, phương thức (GET/POST…), dữ liệu gửi đi.
3. **Cách xử lý kết quả** — khi thành công lấy thông tin gì, làm gì tiếp theo; khi gặp lỗi hoặc không có dữ liệu thì phản hồi ra sao.
4. **Lưu ý** — bảo mật (không ghi lại OTP/mật khẩu), giới hạn số lần thử lại.

## SKILL liên kết với DOC

```
DOC  ──"bước này cần gọi API"──▶  SKILL  (bạn đang đọc)
SKILL ──"hiểu bối cảnh nghiệp vụ"──▶  DOC
```

Agent đọc SKILL **khi cần**, tại bước mà DOC chỉ tới. SKILL cũng có thể trỏ ngược về DOC để Agent hiểu bối cảnh.

## Một điểm khác biệt quan trọng so với DOC

SKILL được hệ thống **đánh chỉ mục tìm kiếm thông minh** kỹ hơn DOC, nên Agent có thể "bắt" được đúng kỹ năng cần dùng dựa trên ngữ cảnh câu hỏi — kể cả khi không có link trực tiếp từ DOC. Vì vậy hãy viết `description` và `tags` thật rõ ràng để Agent tìm đúng SKILL.

## Mẹo viết SKILL tốt

- **Chỉ nói "cách làm"**: để phần "tại sao / khi nào" cho DOC.
- **Bảo mật tuyệt đối**: không bao giờ viết mật khẩu hay token thật vào SKILL — dùng placeholder như `{{token}}`.
- **Mô tả công cụ rõ ràng**: ghi rõ tên, tham số, kiểu dữ liệu, ràng buộc để Agent gọi đúng.
- **Hướng dẫn xử lý lỗi cụ thể**: mỗi loại lỗi (sai tham số, hệ thống bận, không có dữ liệu) nên có chỉ dẫn phản hồi riêng.
- **Kiểm tra thử**: dùng chức năng Chat thử trên Workflow Builder để xem Agent có gọi đúng SKILL và đúng công cụ không.
