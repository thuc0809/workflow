# DOC — Tài liệu Nghiệp vụ

> Một phần của [Knowledge Hub](KNOWLEDGE_HUB.md). Đi cùng với [SKILL](KNOWLEDGE_HUB_SKILL.md).

## DOC dùng để làm gì?

**DOC** là "**bộ não nghiệp vụ**" của Agent. Đây là nơi bạn ghi lại:

- **Quy trình** xử lý công việc (các bước cần làm).
- **Chính sách và quy tắc** Agent phải tuân thủ.
- **Kịch bản hội thoại** — cách Agent nói chuyện với khách.
- Những **lỗi cần tránh**.

DOC trả lời câu hỏi **"Cái gì?"** và **"Tại sao?"** — *quy trình hoàn tiền gồm những bước nào, nguyên tắc nào không được vi phạm*. DOC **không** đi vào chi tiết kỹ thuật (gọi API ra sao) — việc đó dành cho [SKILL](KNOWLEDGE_HUB_SKILL.md).

## Khi nào tạo một DOC?

Tạo DOC khi bạn muốn dạy Agent một **quy trình** hoặc **bộ quy tắc**, ví dụ:

- Quy trình xử lý yêu cầu hoàn tiền.
- Chính sách đổi trả hàng.
- Cách chăm sóc khách hàng VIP.
- Hướng dẫn trả lời khiếu nại.

## Phần thông tin đầu file (Frontmatter)

Mỗi DOC bắt đầu bằng khối thông tin sau:

```yaml
---
name: hoan_tien
description: "Quy trình xử lý yêu cầu hoàn tiền cho các đơn hàng."
metadata:
  versions: "1.0.0"      # phiên bản của quy trình
  revision: 1            # tăng lên mỗi khi bạn sửa nội dung
  updated-on: "2026-03-24"
  source: official       # official | maintainer | community
  tags: "refund, hoàn tiền, trả hàng"
---
```

- `name`, `description`, `tags`: giúp Agent **tìm đúng** tài liệu khi cần.
- `versions` / `revision` / `updated-on`: cho Agent biết tài liệu có **mới** không.

## Nội dung nên có những gì?

Dựa theo `TEMPLATE_DOC.md`, một DOC tốt thường gồm:

1. **Quy tắc Vàng** — những nguyên tắc không được phá vỡ (ví dụ: luôn xác thực khách trước khi tra cứu).
2. **Phạm vi áp dụng** — quy trình này dùng cho đối tượng / dịch vụ nào.
3. **Các bước nghiệp vụ** — làm tuần tự; tới bước cần thao tác kỹ thuật thì **chỉ Agent sang một SKILL** (ví dụ: *"xem cách gọi API tại `crm/skills/refund_api`"*).
4. **Kịch bản giao tiếp** — câu mẫu để Agent nói với khách.
5. **Xử lý ngoại lệ** — tình huống hiếm thì **tách sang file REF** và để link.
6. **Lỗi thường gặp** — nhắc Agent những sai lầm cần tránh.

## DOC liên kết với SKILL và REF

```
DOC  ──"bước này cần gọi API"──▶  SKILL  (cách thao tác cụ thể)
DOC  ──"trường hợp hiếm xem thêm"──▶  REF  (tài liệu phụ)
```

DOC là điểm khởi đầu. Agent chỉ đọc SKILL hoặc REF **khi cần** thông qua link bạn để trong DOC — nhờ vậy Agent không bị ngợp thông tin.

## Mẹo viết DOC tốt

- **Viết cho Agent đọc, không phải cho người**: bỏ lời chào dài dòng, dùng gạch đầu dòng và câu mệnh lệnh rõ ràng.
- **Cho ví dụ trước**: một câu trả lời mẫu hiệu quả hơn cả đoạn văn giải thích.
- **Tập trung 90% trường hợp phổ biến**: đừng nhồi mọi tình huống hiếm vào DOC chính — tách sang REF.
- **Cập nhật phiên bản**: chỉ sửa lỗi/bổ sung thì tăng `revision` và đổi `updated-on`, **giữ nguyên `versions`**. Chỉ tăng `versions` khi quy trình thay đổi căn bản.
