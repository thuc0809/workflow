# Knowledge Hub — Tổng quan cho người dùng

Knowledge Hub là **kho tri thức** của Agent. Đây là nơi bạn "dạy" Agent cách làm việc: nó cần biết *làm gì* (quy trình, chính sách) và *làm như thế nào* (cách thao tác, gọi công cụ).

Thay vì viết tất cả vào ô System Prompt, bạn tách tri thức ra thành các tài liệu Markdown gọn gàng. Khi trò chuyện với khách, Agent sẽ tự tra cứu đúng tài liệu cần thiết để trả lời.

> Muốn biết cách **viết** nội dung chi tiết? Xem [CONTENT_GUIDE.md](CONTENT_GUIDE.md).

---

## 1. Vì sao nên dùng Knowledge Hub?

- **Sửa nghiệp vụ dễ dàng**: Đổi chính sách hoàn tiền? Chỉ cần sửa tài liệu — không cần lập trình lại Agent.
- **Agent trả lời nhất quán**: Mọi cuộc hội thoại đều dựa trên cùng một nguồn tri thức chuẩn.
- **Agent không bị "ngợp"**: Agent chỉ đọc đúng tài liệu liên quan đến câu hỏi hiện tại, nên trả lời nhanh và đúng trọng tâm.
- **Agent học hỏi theo thời gian**: Có thể ghi chú thêm kinh nghiệm vào tài liệu mà không phải viết lại từ đầu.

---

## 2. Ba loại tài liệu

Khi tạo tài liệu, bạn chọn một trong ba loại:

| Loại | Là gì | Trả lời câu hỏi | Ví dụ |
|------|-------|-----------------|-------|
| **DOC** | Tri thức **nghiệp vụ**: quy trình, chính sách, kịch bản hội thoại, quy tắc ứng xử | *"Cái gì?"* và *"Tại sao?"* | Quy trình hoàn tiền gồm 3 bước |
| **SKILL** | Hướng dẫn **kỹ thuật**: cách Agent gọi một công cụ / API để làm một việc cụ thể | *"Làm như thế nào?"* | Cách gọi API tra cứu đơn hàng |
| **REF** | Tài liệu **tham chiếu phụ**: ví dụ nâng cao, tình huống hiếm, xử lý lỗi đặc biệt | Đào sâu khi cần | Danh sách mã lỗi, cách xử lý khách VIP |

> Chi tiết: [DOC dùng để làm gì](KNOWLEDGE_HUB_DOC.md) · [SKILL dùng để làm gì](KNOWLEDGE_HUB_SKILL.md).

---

## 3. Tài liệu được tổ chức như thế nào?

Mỗi tài liệu có một đường dẫn định danh theo cấu trúc:

```
{tên-team}/{loại}/{tên-tài-liệu}
```

Ví dụ:

```
support_team/docs/hoan_tien        # một DOC của team support
tech_team/skills/check_order       # một SKILL của team kỹ thuật
support_team/refs/danh_sach_loi    # một REF
```

- **Tên team**: phòng ban / nhóm / dự án sở hữu nội dung (mặc định là `default`).
- **Loại**: `docs`, `skills` hoặc `refs`.
- **Tên tài liệu**: định danh ngắn gọn, không dấu.

Hãy ghi nhớ đường dẫn này — bạn sẽ dùng nó khi tham chiếu giữa các tài liệu và khi cấu hình Agent.

---

## 4. Mỗi tài liệu gồm những gì?

1. **Phần thông tin đầu file (Frontmatter)** — khối `--- ... ---` ở đầu, khai báo tên, mô tả, từ khóa, phiên bản. Phần này giúp hệ thống **tìm kiếm** đúng tài liệu, và sẽ được ẩn đi khi Agent đọc nội dung.
2. **Phần nội dung** — viết bằng Markdown, là phần Agent thực sự đọc.

Ví dụ phần đầu file:

```yaml
---
name: hoan_tien
description: "Quy trình xử lý yêu cầu hoàn tiền cho các đơn hàng."
metadata:
  versions: "1.0.0"
  revision: 1
  updated-on: "2026-03-24"
  source: official
  tags: "refund, hoàn tiền, trả hàng"
---
```

---

## 5. Agent dùng tri thức như thế nào?

1. Khách hàng đặt câu hỏi.
2. Agent **tìm kiếm** trong Knowledge Hub (theo tên, mô tả, từ khóa, nội dung) để lấy ra tài liệu liên quan nhất.
3. Agent **đọc DOC** để hiểu đang ở bước nào của quy trình.
4. Khi cần thao tác (gọi API, tra cứu…), Agent **đọc SKILL** tương ứng để biết cách làm.
5. Agent thực hiện và **trả lời** khách hàng theo đúng hướng dẫn.

Để tránh quá tải, các thông tin hiếm gặp được tách sang file **REF** riêng; Agent chỉ đọc khi thực sự cần (cơ chế "hé lộ dần dần").

---

## 6. Ghi chú & học hỏi (Knowledge Loop)

Mỗi tài liệu có thể được gắn thêm **ghi chú (annotation)**. Đây là cách Agent (hoặc bạn) tích lũy kinh nghiệm rút ra trong quá trình vận hành mà không cần sửa tài liệu gốc. Khi Agent đọc tài liệu, các ghi chú này sẽ hiển thị kèm theo ở cuối.

---

## 7. Quản lý tài liệu ở đâu?

Bạn nạp và quản lý tài liệu qua **giao diện Quản lý Tri thức (Knowledge Hub)** trên ứng dụng:

1. Tạo tài liệu mới, chọn loại (DOC / SKILL / REF), dán hoặc upload nội dung Markdown.
2. Hệ thống tự đọc phần Frontmatter để đánh chỉ mục tìm kiếm.
3. Ghi nhớ đường dẫn tài liệu để dùng khi cấu hình Agent.

Bạn có thể tìm kiếm, đọc, chỉnh sửa, xóa tài liệu và thêm ghi chú ngay trên giao diện này.

---

## 8. Ý tưởng cốt lõi: DOC + SKILL

```
DOC ("Cái gì / Tại sao")  ──trỏ tới──▶  SKILL ("Làm như thế nào")
```

- **DOC** cho Agent biết quy trình và quy tắc.
- Khi đến bước cần thao tác, DOC chỉ Agent sang **SKILL** để biết cách thực hiện.
- Tình huống hiếm tách ra **REF**, đọc khi cần.

Tách bạch như vậy giúp tài liệu gọn, dễ bảo trì, và Agent hoạt động chính xác hơn.
