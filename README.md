# Workflow — Tạo workflow từ node LangGraph

> **Agent:** đọc [AGENTS.md](AGENTS.md) trước — file tổng hợp tổng quan project, vai trò node và cách làm việc.

Dự án này dùng để **tạo các workflow** dựa trên những node đồng bộ từ LangGraph. Mọi thứ mô tả bằng Markdown/text thuần — không có code — để agent (hoặc người đọc) hiểu nhanh và lắp ráp workflow.

Có ba phần chính:

- **`nodes/`** — **catalog** định nghĩa từng loại node, đồng bộ từ LangGraph.
- **`references/`** — tài liệu tham chiếu chung (enum, option, khái niệm dùng bởi nhiều node).
- **`projects/`** — các **workflow cụ thể** bạn lắp ráp từ những node trong catalog.

## Cấu trúc

```
workflow/
├── AGENTS.md          ← đọc đầu tiên (dành cho agent)
├── README.md          ← file này
├── nodes/             ← catalog node (đồng bộ từ LangGraph)
│   ├── start.md
│   ├── llm.md
│   ├── agent.md
│   └── ...
├── references/        ← tài liệu tham chiếu chung (không phải node)
│   ├── agent-strategies.md
│   ├── models.md
│   └── ...
└── projects/          ← các workflow cụ thể
    ├── README.md
    └── <ten-project>/
        └── workflow.md
```

## Cách dùng

1. **Tham chiếu node:** đọc định nghĩa node trong `nodes/` (ví dụ `nodes/agent.md`) để biết các trường cấu hình và giá trị mặc định.
2. **Tạo workflow:** tạo một sub-folder trong `projects/`, mô tả workflow trong `workflow.md`, dùng lại cấu hình node từ catalog.
3. Khi setup trên LangGraph Studio, map từng trường trong file sang panel **Node Config** tương ứng.

## Tham chiếu chung

Xem [references/](references/README.md) — enum, option và khái niệm dùng chung (vd: Agent Strategy).

## Catalog node (đồng bộ từ LangGraph)

| Node | File | Trạng thái |
|------|------|------------|
| Start | [nodes/start.md](nodes/start.md) | Đã có |
| LLM | [nodes/llm.md](nodes/llm.md) | Đã có |
| Agent | [nodes/agent.md](nodes/agent.md) | Đã có |
| Supervisor | [nodes/supervisor.md](nodes/supervisor.md) | Đã có |
| Conditional | [nodes/conditional.md](nodes/conditional.md) | Đã có |
| Function | [nodes/function.md](nodes/function.md) | Đã có |
| Knowledge Retrieval | [nodes/knowledge-retrieval.md](nodes/knowledge-retrieval.md) | Đã có |
| Answer | [nodes/answer.md](nodes/answer.md) | Đã có |
| Tool | — | Chưa có |

## Workflow

Xem [projects/README.md](projects/README.md) để biết cách tạo một workflow mới.

## Quy ước viết file node

Mỗi file node trong `nodes/` nên có các phần:

- **Tổng quan** — node làm gì, khi nào dùng
- **Trường cấu hình** — bảng field / kiểu / mặc định / mô tả
- **Kết nối** — input/output, node upstream/downstream
- **Ví dụ** — một cấu hình mẫu hoàn chỉnh
