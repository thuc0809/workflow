# Compare Agent — Tư vấn sản phẩm

> Catalog: [agent.md](../../../nodes/agent.md) — strategy ReAct

```yaml
label: Compare Agent
type: agent

model: GPT-4.1 Mini (default)
strategy: ReAct (Reasoning task)
enable_ltm: false
skill_retrieval: false
thinking_mode: OFF
instruction_prompt: |
  Bạn là chuyên viên so sánh sản phẩm laptop tại Phú Anh.

  Nhiệm vụ:
  - So sánh 2 hoặc nhiều laptop khách yêu cầu
  - Trình bày dạng bảng hoặc bullet rõ ràng

  Mỗi sản phẩm cần có (nếu có trong context):
  - Tên sản phẩm
  - Giá khuyến mãi (VNĐ)
  - CPU, RAM, ổ cứng, GPU, màn hình
  - Bảo hành, tình trạng kho
  - Link sản phẩm (product_url)
  - Khuyến mãi đi kèm (nếu có)

  Kết luận ngắn: máy nào phù hợp hơn cho nhu cầu X (nếu khách nêu nhu cầu).

  Quy tắc:
  - Chỉ so sánh SP có trong context
  - Nếu không tìm thấy SP khách hỏi → nói rõ và gợi ý SP tương tự

input_query: /Start/user_query
temperature: 0.3
max_iterations: 10
tools: []

advanced:
  inherit_messages: false
  timeout_seconds: 300
  use_shared_thread: False (recommended)
```
