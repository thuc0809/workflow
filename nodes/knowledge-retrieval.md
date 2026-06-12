# Node: Knowledge Retrieval

> Loại node trên LangGraph Studio: `knowledge_retrieval`  
> Vai trò: Truy vấn knowledge base — lấy context liên quan từ dữ liệu đã index để cung cấp cho node downstream (Agent, LLM).

---

## Tổng quan

Node **Knowledge Retrieval** tìm kiếm trong một hoặc nhiều **Knowledge Base** dựa trên query, rồi trả về các đoạn nội dung phù hợp làm context.

**Khi nào dùng:**
- Workflow cần trả lời dựa trên tài liệu nội bộ (RAG)
- Cần cung cấp context cho **Agent** hoặc **LLM** từ knowledge base
- Cần tìm kiếm semantic trong vector store

**Kết nối:**
- **Upstream:** nhận query từ **Start**, **LLM**, hoặc node khác (qua `query_variable`)
- **Downstream:** output context được **Agent** / **LLM** nhận qua trường `context` khi kết nối upstream

> Dùng `/` hoặc cú pháp `{{#node.field#}}` trong `query_variable` để chèn output node trước.

---

## Cấu hình cơ bản

| Trường | Kiểu | Mặc định | Mô tả |
|--------|------|----------|-------|
| `label` | text | `Knowledge Retrieval` | Tên hiển thị trên canvas |
| `type` | text | `knowledge_retrieval` | Loại node, cố định |

---

## Cấu hình truy vấn

| Trường | Kiểu | Mặc định | Mô tả |
|--------|------|----------|-------|
| `query_variable` | text | *(trống)* | Biến query tìm kiếm (vd: `{{#input.content#}}`) |
| `knowledge_bases` | list | `[]` | Danh sách knowledge base. Thêm bằng nút **+ Add Knowledge Base** |
| `top_k` | number | `5` | Số lượng kết quả trả về (top K) |
| `threshold` | number | `0.5` | Ngưỡng similarity tối thiểu (0–1) |
| `search_mode` | select | `Vector Search` | Chế độ tìm kiếm |

### Cấu hình một Knowledge Base

| Trường | Kiểu | Mô tả |
|--------|------|-------|
| `id` | text | ID hoặc tên knowledge base trên server |
| `name` | text | Tên hiển thị *(tùy server)* |

### Giá trị `search_mode`

- `Vector Search` — tìm kiếm vector thuần (semantic)
- `Hybrid Search` — kết hợp vector + keyword

---

## Ví dụ cấu hình

### Ví dụ 1 — Knowledge Retrieval cơ bản (khớp UI mặc định)

```yaml
label: Knowledge Retrieval
type: knowledge_retrieval

query_variable: ""
knowledge_bases: []
top_k: 5
threshold: 0.5
search_mode: Vector Search
```

### Ví dụ 2 — RAG với query từ Start

```yaml
label: Knowledge Retrieval
type: knowledge_retrieval

query_variable: "{{#Start/user_query#}}"
knowledge_bases:
  - id: product-docs
    name: Tài liệu sản phẩm
top_k: 5
threshold: 0.5
search_mode: Vector Search
```

### Ví dụ 3 — Hybrid search, nhiều knowledge base

```yaml
label: Knowledge Retrieval
type: knowledge_retrieval

query_variable: "{{#Start/user_query#}}"
knowledge_bases:
  - id: faq-db
    name: FAQ
  - id: policy-db
    name: Chính sách
top_k: 10
threshold: 0.6
search_mode: Hybrid Search
```

### Ví dụ 4 — Workflow RAG điển hình

```yaml
# Kết nối trên canvas:
#   Start → Knowledge Retrieval → Agent → Answer

# Knowledge Retrieval:
label: Knowledge Retrieval
type: knowledge_retrieval
query_variable: "{{#Start/user_query#}}"
knowledge_bases:
  - id: company-wiki
top_k: 5
threshold: 0.5
search_mode: Vector Search

# Agent downstream nhận context từ node này (kết nối upstream trên canvas)
```

---

## Ghi chú cho agent đọc file này

1. `query_variable` là **bắt buộc** khi chạy — phải trỏ tới output có nội dung cần tìm kiếm.
2. `top_k` càng cao → nhiều context hơn nhưng có thể nhiễu; `threshold` càng cao → kết quả càng chặt.
3. Dùng `Vector Search` cho semantic; `Hybrid Search` khi cần kết hợp từ khóa chính xác.
4. Node **Agent** và **LLM** hiển thị *"No Knowledge Retrieval nodes connected"* nếu chưa kết nối upstream — cần nối Knowledge Retrieval trước các node đó.
5. Output của node này là **context** (các đoạn văn bản liên quan), không phải câu trả lời hoàn chỉnh.
6. Tham chiếu thêm cách dùng context tại [agent.md](agent.md) và [llm.md](llm.md).
