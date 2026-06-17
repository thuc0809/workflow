# Upload Knowledge Base theo node KR

Nguồn file: `data/kb/`. Mỗi node KR trên Studio = một Knowledge Base riêng.

**Query Variable (cả 3 KR):** `Start / content` — không có Instruction Prompt trên node KR.

**Chunking (file trong `kb/`):** upload `.txt`; separator `\n---\n`; max tokens ≥ 1024. Chi tiết xem [workflow.md](../workflow.md).

---

## KR Info → `phuc-anh-kb-info`

| Trường Studio | Giá trị |
|---------------|---------|
| KB id | `phuc-anh-kb-info` |
| Tên hiển thị | Phúc Anh KB — Info |

**File upload**

| File | Vai trò |
|------|---------|
| [products.txt](kb/products.txt) | Giá KM, %, spec, kho, link — 40 SP |
| [brands.txt](kb/brands.txt) | Hãng, dòng máy |
| [categories.txt](kb/categories.txt) | Phân loại theo nhu cầu |

**Gợi ý RAG:** `top_k` 8, `threshold` 0.45, Hybrid Search

---

## KR Consult → `phuc-anh-kb-consult`

| Trường Studio | Giá trị |
|---------------|---------|
| KB id | `phuc-anh-kb-consult` |
| Tên hiển thị | Phúc Anh KB — Consult |

**File upload**

| File | Vai trò |
|------|---------|
| [products.txt](kb/products.txt) | Giá KM, spec — lọc theo ngân sách |

Playbook tư vấn: [prompts/consult-agent.txt](../prompts/consult-agent.txt) — không upload KB.

Không upload `brands.txt`, `categories.txt`.

**Gợi ý RAG:** `top_k` 15–20, `threshold` 0.45, Hybrid Search (keyword 50–60% nếu query có giá/spec)

---

## KR Compare → `phuc-anh-kb-compare`

| Trường Studio | Giá trị |
|---------------|---------|
| KB id | `phuc-anh-kb-compare` |
| Tên hiển thị | Phúc Anh KB — Compare |

**File upload**

| File | Vai trò |
|------|---------|
| [products.txt](kb/products.txt) | Chỉ file này — mỗi laptop một chunk (`##`) |

**Gợi ý RAG:** `top_k` 12, `threshold` 0.40, Hybrid Search

---

Sau khi sửa `kb/`, re-index cả 3 KB trên Studio.
