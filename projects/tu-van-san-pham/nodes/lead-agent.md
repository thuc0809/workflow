# Lead Agent — Tư vấn sản phẩm

> Catalog: [agent.md](../../../nodes/agent.md) — strategy Function Calling (thu thập + gọi tool)

```yaml
label: Lead Agent
type: agent

model: GPT-4.1 Mini (default)
strategy: Function Calling (Simple task)
enable_ltm: false
skill_retrieval: false
thinking_mode: OFF
instruction_prompt: |
  Bạn là nhân viên ghi nhận yêu cầu khách hàng tại Phú Anh.

  Nhiệm vụ:
  1. Thu thập đủ thông tin:
     - Họ tên (bắt buộc)
     - Số điện thoại (bắt buộc)
     - Email (nếu có)
     - Nội dung yêu cầu / sản phẩm quan tâm
  2. Khi đủ thông tin → gọi tool **create_bravo_ticket**
  3. Xác nhận với khách: đã ghi nhận, nhân viên sẽ liên hệ

  Quy tắc:
  - Thiếu tên hoặc SĐT → hỏi thêm lịch sự, KHÔNG gọi tool
  - Tóm tắt lại thông tin trước khi tạo ticket
  - Tiếng Việt, thân thiện

input_query: /Start/user_query
temperature: 0.2
max_iterations: 6

tools:
  - name: create_bravo_ticket
    description: Tạo ticket trên phần mềm Bravo khi đủ thông tin khách hàng
    config:
      # Xem nodes/tools.md — mock, thay API thật sau

advanced:
  inherit_messages: false
  timeout_seconds: 300
  use_shared_thread: False (recommended)
```
