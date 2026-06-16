# KB — KR Compare

Knowledge Base cho node **KR Compare** (upstream Compare Agent).

## Upload lên Studio

| Trường Studio | Giá trị |
|---------------|---------|
| **KB id** | `phuc-anh-kb-compare` |
| **Tên hiển thị** | Phúc Anh KB — Compare |

## File cần upload (từ `data/kb/`)

| File | Vai trò |
|------|---------|
| [products.md](../../kb/products.md) | **Chỉ file này** — chunk theo `##` mỗi laptop |

Không upload brands/categories/recommended-config — Compare chỉ cần spec + giá từng SP.

## Query (trường `query_variable` trên Studio)

Node KR **không có Instruction Prompt** — paste vào **Query** / `query_variable`:

[prompts/kr-compare-query.txt](../../../prompts/kr-compare-query.txt)

## Gợi ý RAG

- `top_k`: **12** (cần 2+ chunk đầy đủ khi so sánh)
- `threshold`: **0.40**
- `search_mode`: **Hybrid Search**
