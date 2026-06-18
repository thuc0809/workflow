# AGENTS — Hướng dẫn cho Agent

> **Đọc file này trước** mỗi khi mở project. File tổng hợp mục đích, cấu trúc, vai trò từng node và cách làm việc với dự án.  
> Cursor rule `.cursor/rules/workflow-project.mdc` (`alwaysApply: true`) trỏ agent đọc file này tự động.

---

## Dự án này là gì?

Đây là **knowledge base** để thiết kế workflow trên **LangGraph Studio**. Không có code — chỉ Markdown/text mô tả:

- Các **node** đồng bộ từ LangGraph (catalog)
- Các **giá trị cấu hình** dùng chung (model, strategy, v.v.)
- Các **workflow cụ thể** do user lắp ráp

**Mục tiêu của bạn (agent):** đọc hiểu catalog → giúp user thiết kế / viết workflow → map cấu hình sang LangGraph Studio.

---

## Cấu trúc thư mục

```
workflow/
├── AGENTS.md          ← file này (đọc đầu tiên)
├── README.md          ← tóm tắt cho người đọc
│
├── nodes/             ← catalog: định nghĩa từng loại node
├── references/        ← enum / option dùng chung (không phải node)
└── projects/          ← workflow cụ thể user đang xây dựng
```

| Folder | Vai trò | Khi nào đọc |
|--------|---------|-------------|
| `nodes/` | Định nghĩa **từng loại node** — trường cấu hình, mặc định, ví dụ YAML | Cần biết node X cấu hình thế nào |
| `references/` | **Giá trị dropdown** dùng chung — model, strategy, v.v. | Cần chọn model, strategy, operator... |
| `projects/` | **Workflow thực tế** — node nào, kết nối ra sao | User yêu cầu tạo / sửa workflow cụ thể |

---

## Vai trò các node

### Sơ đồ luồng cơ bản

```
Start → [Knowledge Retrieval] → LLM / Agent / Supervisor / Function → [Conditional] → Answer
         (tùy chọn)              (xử lý chính)                         (tùy chọn)      (kết thúc)
```

### Bảng node

| Node | `type` | Vai trò | Entry/Exit | File |
|------|--------|---------|------------|------|
| **Start** | `input` | Thu thập input từ user trước khi chạy | **Entry** | [nodes/start.md](nodes/start.md) |
| **Knowledge Retrieval** | `knowledge_retrieval` | RAG — truy vấn knowledge base, cung cấp context | Giữa | [nodes/knowledge-retrieval.md](nodes/knowledge-retrieval.md) |
| **LLM** | `llm` | Gọi LLM **một lần** (system + instruction prompt) | Giữa | [nodes/llm.md](nodes/llm.md) |
| **Agent** | `agent` | Sub-agent suy luận nhiều bước, gọi tool (ReAct, v.v.) | Giữa | [nodes/agent.md](nodes/agent.md) |
| **Supervisor** | `agent` | Điều phối multi-agent, route tới sub-agent | Giữa | [nodes/supervisor.md](nodes/supervisor.md) |
| **Conditional** | `conditional` | Phân nhánh IF/ELIF/ELSE theo điều kiện | Giữa | [nodes/conditional.md](nodes/conditional.md) |
| **Function** | `function` | Chạy Python tùy chỉnh — transform/parse dữ liệu | Giữa | [nodes/function.md](nodes/function.md) |
| **Answer** | `answer` | Format và trả response cuối cho user | **Exit** | [nodes/answer.md](nodes/answer.md) |
| Tool | — | *(chưa có trong catalog)* | — | — |

### Chọn node nào?

| Nhu cầu | Node phù hợp |
|---------|--------------|
| Thu input user | **Start** |
| Trả lời từ tài liệu nội bộ (RAG) | **Knowledge Retrieval** → Agent/LLM |
| Xử lý text đơn giản, một lần gọi LLM | **LLM** |
| Suy luận nhiều bước, gọi tool | **Agent** |
| Nhiều agent chuyên biệt, cần điều phối | **Supervisor** |
| Rẽ nhánh theo điều kiện | **Conditional** |
| Transform/parse dữ liệu bằng Python | **Function** |
| Trả kết quả cuối | **Answer** |

### Kết nối giữa các node

- Dùng `/` trên Studio UI để **chèn output node trước** vào textarea.
- Cú pháp tham chiếu: `{{#node.field#}}` (vd: `{{#Start/user_query#}}`).
- **Knowledge Retrieval** phải nối **upstream** trước Agent/LLM để cung cấp `context`.
- **Start** luôn là entry; **Answer** luôn là exit.
- **Conditional** không tạo nội dung — chỉ quyết định nhánh chạy tiếp.

---

## Tham chiếu chung (`references/`)

Các giá trị dropdown / enum — **không lặp lại** trong node, đọc tại đây:

| File | Nội dung |
|------|----------|
| [references/models.md](references/models.md) | MODEL (GPT-4.1 Mini, GPT-5.x, o-series...) + TRANSCRIPTION MODEL (audio) |
| [references/agent-strategies.md](references/agent-strategies.md) | Agent Strategy: Function Calling, ReAct, Deep Agent, Supervisor |

---

## Cách làm việc với user

### Khi user muốn tạo workflow mới

1. Đọc yêu cầu → xác định node cần dùng (bảng trên).
2. Tham chiếu file node trong `nodes/` để lấy trường cấu hình + mặc định.
3. Tham chiếu `references/` khi cần chọn model, strategy.
4. Tạo `projects/<ten-project>/workflow.md` mô tả:
   - Mục tiêu workflow
   - Danh sách node + cấu hình cụ thể
   - Sơ đồ kết nối (node nào → node nào)
5. Map từng trường YAML sang panel **Node Config** trên LangGraph Studio.

### Khi user gửi screenshot cấu hình node mới

1. So sánh với catalog hiện có trong `nodes/`.
2. Nếu chưa có → tạo file `.md` mới trong `nodes/` theo quy ước (Tổng quan, Cấu hình, Kết nối, Ví dụ).
3. Cập nhật bảng catalog trong `README.md` và file này.

### Khi user gửi dropdown / enum mới

1. Tạo hoặc cập nhật file trong `references/` (không để trong `nodes/`).
2. Link từ node liên quan sang file reference.

---

## Quy ước viết file

### File node (`nodes/<tên>.md`)

- **Tổng quan** — node làm gì, khi nào dùng
- **Trường cấu hình** — bảng field / kiểu / mặc định / mô tả
- **Kết nối** — upstream / downstream
- **Ví dụ** — YAML mẫu hoàn chỉnh
- **Ghi chú cho agent** — tips khi đọc / áp dụng
- Enum dài → link sang `references/`, không copy lặp

### File workflow (`projects/<tên>/workflow.md`)

- Mục tiêu workflow
- Sơ đồ node + kết nối
- Cấu hình cụ thể từng node (tham chiếu catalog)
- Giá trị đã override so với mặc định

### Ngôn ngữ

- Viết bằng **tiếng Việt**.
- Giữ nguyên label tiếng Anh trên UI Studio (vd: `GPT-4.1 Mini (default)`, `ReAct (Reasoning task)`).

---

## Workflow mẫu tham khảo

### RAG đơn giản

```
Start → Knowledge Retrieval → Agent → Answer
```

### Multi-agent

```
Start → Supervisor → [Sub-agent A, Sub-agent B, ...] → Answer
```

### Có điều kiện

```
Start → Agent → Conditional ──(true)──→ Handler A → Answer
                          └──(false)─→ Handler B → Answer
```

---

## Checklist nhanh cho agent

- [ ] Đã đọc file này (`AGENTS.md`)
- [ ] Workflow có **Start** (entry) và **Answer** (exit)?
- [ ] Node xử lý chính phù hợp? (LLM vs Agent vs Supervisor)
- [ ] Cần RAG? → thêm **Knowledge Retrieval** upstream
- [ ] Cần rẽ nhánh? → thêm **Conditional**
- [ ] Model / strategy lấy từ `references/`?
- [ ] Cấu hình cụ thể lưu trong `projects/` (không sửa catalog `nodes/`)?

---

## File liên quan

| File | Mục đích |
|------|----------|
| [README.md](README.md) | Tóm tắt project cho người đọc |
| [projects/README.md](projects/README.md) | Hướng dẫn tạo workflow trong `projects/` |
| [references/README.md](references/README.md) | Danh sách tài liệu tham chiếu |
