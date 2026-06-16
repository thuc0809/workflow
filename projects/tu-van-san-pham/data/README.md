# Data — Knowledge Base

Nguồn chung: **`kb/`** (5 file). Upload **theo nhánh KR** — xem **`kb-by-node/`**.

## Cấu trúc

```
data/
├── kb/                          ← nguồn canonical (sửa file tại đây)
│   ├── products.md              ← 40 SP, dùng bởi cả 3 KR
│   ├── brands.md                ← chỉ KR Info
│   ├── categories.md            ← chỉ KR Info
│   ├── recommended-configurations.md  ← chỉ KR Consult
│   └── selection-criteria.md    ← chỉ KR Consult
│
└── kb-by-node/                  ← hướng dẫn upload theo node KR
    ├── info/README.md           → Studio KB: phuc-anh-kb-info
    ├── consult/README.md        → Studio KB: phuc-anh-kb-consult
    └── compare/README.md        → Studio KB: phuc-anh-kb-compare
```

## Map KR → Knowledge Base

| Node KR | KB id (Studio) | File upload | Cấu hình query |
|---------|----------------|-------------|----------------|
| **KR Info** | `phuc-anh-kb-info` | products, brands, categories | `query_variable` ← [kr-info-query.txt](../prompts/kr-info-query.txt) |
| **KR Consult** | `phuc-anh-kb-consult` | products, recommended-configurations, selection-criteria | `query_variable` ← [kr-consult-query.txt](../prompts/kr-consult-query.txt) |
| **KR Compare** | `phuc-anh-kb-compare` | products | `query_variable` ← [kr-compare-query.txt](../prompts/kr-compare-query.txt) |
| **Lead Agent** | *(không KR)* | — | — |

> Node **Knowledge Retrieval** trên Studio **không có Instruction Prompt** — chỉ paste nội dung `kr-*-query.txt` vào trường **Query** (`query_variable`).

Sau khi sửa `kb/`, **re-index cả 3 KB** trên Studio (products.md nằm trong cả 3 gói).

## Chunking

`products.md` — mỗi laptop là section `##`; KB chunk theo heading.
