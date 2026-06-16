# KB — KR Consult

Knowledge Base cho node **KR Consult** (upstream Consult Agent).

## Upload lên Studio

| Trường Studio | Giá trị |
|---------------|---------|
| **KB id** | `phuc-anh-kb-consult` |
| **Tên hiển thị** | Phúc Anh KB — Consult |

## File cần upload (từ `data/kb/`)

| File | Vai trò |
|------|---------|
| [products.md](../../kb/products.md) | Giá KM, spec — lọc theo ngân sách |
| [recommended-configurations.md](../../kb/recommended-configurations.md) | Cấu hình gợi ý theo mục đích |
| [selection-criteria.md](../../kb/selection-criteria.md) | Thứ tự ưu tiên khi chọn máy |

**Không** upload `brands.md`, `categories.md` — thuộc nhánh Info (tránh nhiễu khi gợi ý SP).

## Query (trường `query_variable` trên Studio)

Node KR **không có Instruction Prompt** — paste vào **Query** / `query_variable`:

[prompts/kr-consult-query.txt](../../../prompts/kr-consult-query.txt)

## Gợi ý RAG

- `top_k`: **10**
- `threshold`: **0.45**
- `search_mode`: **Hybrid Search**
