# Models

> Các model được hỗ trợ trên LangGraph Studio.  
> Trường cấu hình: `model` (LLM chính), `transcription_model` (chỉ audio).

Áp dụng cho node: [Agent](../nodes/agent.md), [LLM](../nodes/llm.md), [Supervisor](../nodes/supervisor.md).

---

## MODEL (LLM chính)

Dropdown **MODEL** — model dùng cho suy luận / sinh text.

| Model | Ghi chú |
|-------|---------|
| `GPT-4.1 Mini (default)` | **Mặc định** — cân bằng chi phí / chất lượng |
| `GPT-5.2` | |
| `GPT-5.1` | |
| `GPT-5` | |
| `GPT-5 Mini` | |
| `GPT-5 Nano` | |
| `GPT-4.1` | |
| `GPT-4.1 Nano` | |
| `GPT-4o` | |
| `GPT-4o Mini (Fast)` | Nhanh, rẻ |
| `o4 Mini (Reasoning)` | Reasoning model |
| `o3 (Reasoning)` | Reasoning model |
| `o3 Mini (Reasoning)` | Reasoning model |
| `o1 (Reasoning)` | Reasoning model |
| `o1 Mini (Reasoning)` | Reasoning model |

### Nhóm model (tham khảo)

| Nhóm | Models | Khi nào dùng |
|------|--------|--------------|
| GPT-5.x | GPT-5.2, 5.1, 5, 5 Mini, 5 Nano | Model mới nhất |
| GPT-4.1 | GPT-4.1, 4.1 Mini, 4.1 Nano | Cân bằng, **Mini = default** |
| GPT-4o | GPT-4o, 4o Mini (Fast) | Multimodal, nhanh |
| Reasoning (o-series) | o4 Mini, o3, o3 Mini, o1, o1 Mini | Task cần suy luận sâu |

```yaml
model: GPT-4.1 Mini (default)
```

---

## TRANSCRIPTION MODEL (Only for audio)

Dropdown **TRANSCRIPTION MODEL** — chỉ dùng khi workflow xử lý **audio** (speech-to-text).

| Model | Ghi chú |
|-------|---------|
| `GPT-4o Mini (Fast/Cheap)` | **Mặc định** — nhanh, rẻ |
| `GPT-4o (High Quality)` | Chất lượng cao hơn |
| `GPT-4o Diarization (Speakers)` | Nhận diện người nói (speakers) |

```yaml
transcription_model: GPT-4o Mini (Fast/Cheap)
```

---

## Ghi chú

1. `model` dùng cho mọi node Agent / LLM / Supervisor — chọn theo độ phức tạp task và ngân sách.
2. `transcription_model` **chỉ cần** khi input workflow là audio; bỏ qua nếu chỉ xử lý text.
3. Reasoning models (o-series) phù hợp task cần suy luận sâu — thường chậm và đắt hơn.
4. **Diarization** dùng khi cần phân biệt nhiều người nói trong file audio.
5. Giá trị hiển thị trên UI có thể khác nhẹ so với tên nội bộ — map đúng label trên dropdown khi setup Studio.
