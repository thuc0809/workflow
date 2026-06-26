# Projects — Các workflow

Folder này chứa các **workflow** bạn lắp ráp từ những node trong `../nodes/`.

- `../nodes/` = **catalog** định nghĩa từng loại node (đồng bộ từ LangGraph).
- `projects/` = các **workflow cụ thể**, mỗi workflow là một sub-folder.

## Cấu trúc một project

```
projects/
└── <ten-project>/
    ├── workflow.md
    ├── test-checklist.md   ← (khuyến nghị) danh sách test để kiểm hành vi
    ├── prompts/           ← instruction + KR query
    └── data/
        ├── kb/              ← nguồn canonical
        └── kb-by-node.md    ← map upload theo node KR
```

## Cách tạo workflow mới

1. Tạo folder mới: `projects/<ten-project>/`.
2. Viết `workflow.md` mô tả:
   - Mục tiêu của workflow
   - Danh sách node (mỗi node tham chiếu định nghĩa trong `../../nodes/`)
   - Sơ đồ kết nối (node nào nối node nào)
3. Với mỗi node, copy cấu hình mẫu từ catalog (`../../nodes/agent.md`) rồi điền giá trị cụ thể.

## Quy ước

- Tên project viết thường, dùng dấu gạch ngang: `customer-support`, `research-assistant`.
- Mỗi node trong workflow nên ghi rõ `id`, `label`, và loại node tham chiếu từ catalog.

## Projects hiện có

| Project | Mô tả |
|---------|-------|
| [phuc-anh](phuc-anh/workflow.md) | Tư vấn laptop Phúc Anh qua MCP `product-catalog` — Start → Agent → Answer |
| [phuc-anh-v2](phuc-anh-v2/workflow.md) | Phúc Anh v2 — Deep Agent + LTM + memories; skill `sonnn/default/...` |
| [tu-van-san-pham](tu-van-san-pham/workflow.md) | Tư vấn laptop Phúc Anh — Supervisor → KR riêng (Info/Consult/Compare) + Lead không KR |
