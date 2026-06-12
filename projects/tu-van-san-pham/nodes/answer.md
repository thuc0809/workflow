# Answer — Tư vấn sản phẩm

```yaml
label: Answer
type: answer

output_key: answer
response: |
  /Supervisor/output

  ---
  💡 Bạn có thể hỏi thêm: thông tin sản phẩm, gợi ý theo nhu cầu, so sánh máy, hoặc để lại SĐT để được tư vấn.
return_messages_history: False
```

> Trên Studio: thay `/Supervisor/output` bằng output của sub-agent thực tế được route (tùy cách Studio truyền output).
