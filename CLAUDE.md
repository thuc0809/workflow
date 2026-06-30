# CLAUDE.md — Workflow Project (LangGraph Studio)

> **Đọc [AGENTS.md](AGENTS.md) trước** mỗi khi bắt đầu task trong project này.

## Dự án là gì

Knowledge base Markdown (không có code) để thiết kế workflow trên LangGraph Studio. Agent đọc catalog, giúp user lắp ráp workflow, sau đó map sang panel Node Config của Studio.

## Cấu trúc

| Folder | Vai trò |
|--------|---------|
| `nodes/` | Catalog định nghĩa từng loại node — trường cấu hình, mặc định, ví dụ YAML |
| `references/` | Enum/option dùng chung (model, strategy) — **không** để trong `nodes/` |
| `knowledge_hub/` | Tri thức **độc lập** — kho tri thức Agent truy vấn (taxonomy DOC / SKILL / REF, frontmatter, cách viết nội dung). Bất kỳ node nào cũng có thể dùng, không gắn riêng node nào |
| `projects/` | Workflow cụ thể user đang xây dựng |

## Các node hiện có

| Node | `type` | Vai trò | File |
|------|--------|---------|------|
| Start | `input` | Entry — thu input user | [nodes/start.md](nodes/start.md) |
| Knowledge Retrieval | `knowledge_retrieval` | RAG — truy vấn knowledge base | [nodes/knowledge-retrieval.md](nodes/knowledge-retrieval.md) |
| LLM | `llm` | Gọi LLM một lần (system + instruction prompt) | [nodes/llm.md](nodes/llm.md) |
| Agent | `agent` | Sub-agent suy luận nhiều bước + tool | [nodes/agent.md](nodes/agent.md) |
| Supervisor | `agent` (strategy Supervisor) | Điều phối multi-agent | [nodes/supervisor.md](nodes/supervisor.md) |
| Conditional | `conditional` | Phân nhánh IF/ELIF/ELSE | [nodes/conditional.md](nodes/conditional.md) |
| Function | `function` | Python tùy chỉnh, transform dữ liệu | [nodes/function.md](nodes/function.md) |
| Answer | `answer` | Exit — trả response cuối | [nodes/answer.md](nodes/answer.md) |

Luồng cơ bản: `Start → [KR] → LLM/Agent/Supervisor/Function → [Conditional] → Answer`

## Khi làm việc

1. Tham chiếu `nodes/<tên>.md` để biết trường cấu hình và mặc định của node.
2. Tham chiếu `references/` khi cần chọn model hay strategy.
3. Workflow cụ thể viết trong `projects/<tên>/workflow.md`.
4. **Không sửa catalog `nodes/`** khi chỉ cấu hình workflow — override trong `projects/`.
5. Cần thiết kế nội dung tri thức cho Agent (DOC / SKILL / REF) → tham chiếu `knowledge_hub/`.
6. Viết tiếng Việt; giữ nguyên label UI Studio (tiếng Anh) như `GPT-4.1 Mini (default)`.
7. Enum/dropdown mới → thêm vào `references/`, link từ node liên quan.

## Tham chiếu nhanh

- [AGENTS.md](AGENTS.md) — hướng dẫn đầy đủ cho agent
- [references/models.md](references/models.md) — MODEL, TRANSCRIPTION MODEL
- [references/agent-strategies.md](references/agent-strategies.md) — Agent Strategy
- [knowledge_hub/KNOWLEDGE_HUB.md](knowledge_hub/KNOWLEDGE_HUB.md) — tổng quan Knowledge Hub (DOC / SKILL / REF)
- [knowledge_hub/KNOWLEDGE_HUB_DOC.md](knowledge_hub/KNOWLEDGE_HUB_DOC.md) — viết tài liệu nghiệp vụ (DOC)
- [knowledge_hub/KNOWLEDGE_HUB_SKILL.md](knowledge_hub/KNOWLEDGE_HUB_SKILL.md) — viết tài liệu kỹ thuật (SKILL)
