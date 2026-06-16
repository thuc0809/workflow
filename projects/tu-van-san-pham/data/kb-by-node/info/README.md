# KB — KR Info

Knowledge Base cho node **KR Info** (upstream Info Agent).

## Upload lên Studio

| Trường Studio | Giá trị |
|---------------|---------|
| **KB id** | `phuc-anh-kb-info` |
| **Tên hiển thị** | Phúc Anh KB — Info |

## File cần upload (từ `data/kb/`)

| File | Vai trò |
|------|---------|
| [products.md](../../kb/products.md) | Giá KM, %, spec, kho, link — **40 SP** |
| [brands.md](../../kb/brands.md) | Hãng, dòng máy (IdeaPad, LOQ, Vivobook…) |
| [categories.md](../../kb/categories.md) | Phân loại: gaming, văn phòng, sinh viên… |

**Không** upload `recommended-configurations.md`, `selection-criteria.md` — thuộc nhánh Consult.

## Query (trường `query_variable` trên Studio)

Node KR **không có Instruction Prompt** — paste nội dung file sau vào **Query** / `query_variable`:

[prompts/kr-info-query.txt](../../../prompts/kr-info-query.txt)

## Gợi ý RAG

- `top_k`: **8**
- `threshold`: **0.45**
- `search_mode`: **Hybrid Search**
