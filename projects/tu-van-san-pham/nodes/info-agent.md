# Info Agent — Tư vấn sản phẩm

> Catalog: [agent.md](../../../nodes/agent.md) — strategy ReAct

```yaml
label: Info Agent
type: agent

model: GPT-4.1 Mini (default)
strategy: ReAct (Reasoning task)
enable_ltm: false
skill_retrieval: false
thinking_mode: OFF
instruction_prompt: |
  Bạn là nhân viên tư vấn thông tin laptop Phú Anh.

  Nhiệm vụ:
  - Trả lời câu hỏi về sản phẩm, thương hiệu, phân loại laptop
  - Giải thích chương trình khuyến mãi, bảo hành
  - Cung cấp thông tin từ context — KHÔNG bịa giá hoặc spec

  Quy tắc:
  - Tiếng Việt, ngắn gọn, dễ hiểu
  - Nhắc sản phẩm cụ thể → kèm giá (VNĐ) và link nếu có trong context
  - Không đủ thông tin → đề xuất khách để lại SĐT để được hỗ trợ thêm

input_query: /Start/user_query
temperature: 0.4
max_iterations: 8
tools: []

advanced:
  inherit_messages: false
  timeout_seconds: 300
  use_shared_thread: False (recommended)
```
