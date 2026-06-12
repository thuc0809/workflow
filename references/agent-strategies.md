# Agent Strategy (Execution)

> Các chiến lược thực thi cho node **Agent** (`type: agent`) trên LangGraph Studio.  
> Trường cấu hình: `strategy` (dropdown **Agent Strategy (Execution)**).

---

## Danh sách strategy được hỗ trợ

| Strategy | Mức độ | Mô tả | Khi nào dùng |
|----------|--------|-------|--------------|
| `Function Calling (Simple task)` | Đơn giản | Gọi tool/API trực tiếp, ít vòng lặp | Task đơn giản, 1–2 bước, chủ yếu gọi function |
| `ReAct (Reasoning task)` | Trung bình | Suy luận + hành động theo vòng lặp (Reason + Act) | Cần suy luận nhiều bước, gọi tool linh hoạt |
| `Deep Agent (Most complex task)` | Phức tạp | Agent sâu, xử lý task phức tạp nhất | Bài toán nhiều tầng, cần khả năng xử lý cao |
| `Supervisor (Router)` | Điều phối | Phân tích input và route tới sub-agent | Multi-agent, cần điều phối thay vì tự xử lý |

---

## Chi tiết từng strategy

### Function Calling (Simple task)

- Agent gọi tool/function **trực tiếp** khi cần.
- Ít hoặc không có vòng suy luận phức tạp.
- Phù hợp: tra cứu nhanh, gọi API đơn giản, format dữ liệu.

```yaml
strategy: Function Calling (Simple task)
```

### ReAct (Reasoning task)

- Agent **suy luận** (Reason) rồi **hành động** (Act) theo vòng lặp.
- Có thể gọi nhiều tool trong nhiều bước.
- **Mặc định** cho node Agent thông thường.
- Phù hợp: research, phân tích, task cần nhiều bước suy luận.

```yaml
strategy: ReAct (Reasoning task)
```

### Deep Agent (Most complex task)

- Strategy mạnh nhất cho task **phức tạp nhất**.
- Xử lý sâu hơn ReAct, phù hợp bài toán nhiều tầng.
- Phù hợp: planning dài hạn, task đa bước phức tạp, cần khả năng xử lý cao.

```yaml
strategy: Deep Agent (Most complex task)
```

### Supervisor (Router)

- Agent đóng vai **router** — không tự xử lý end-to-end.
- Phân tích input và **chuyển** cho sub-agent phù hợp.
- **Mặc định** cho node [Supervisor](../nodes/supervisor.md).
- Phù hợp: multi-agent workflow, phân luồng theo intent.

```yaml
strategy: Supervisor (Router)
```

---

## So sánh nhanh

```
Đơn giản ────────────────────────────────────── Phức tạp

Function Calling → ReAct → Deep Agent
                              ↓
                    Supervisor (Router)  ← điều phối sub-agent, không nằm trên trục độ phức tạp
```

| | Function Calling | ReAct | Deep Agent | Supervisor |
|---|:---:|:---:|:---:|:---:|
| Gọi tool | ✓ | ✓ | ✓ | ✓ *(tùy config)* |
| Suy luận nhiều vòng | ✗ | ✓ | ✓✓ | ✗ |
| Route sub-agent | ✗ | ✗ | ✗ | ✓ |
| Độ phức tạp task | Thấp | Trung bình | Cao | Điều phối |

---

## Ghi chú

1. Strategy chỉ áp dụng cho node `type: agent` — node **LLM** không có trường này.
2. Chọn strategy theo **độ phức tạp task**, không phải model — model chọn riêng ở trường `model`.
3. Dùng **Supervisor** khi cần multi-agent; xem thêm [supervisor.md](../nodes/supervisor.md).
4. Cấu hình Agent đầy đủ: [agent.md](../nodes/agent.md).
