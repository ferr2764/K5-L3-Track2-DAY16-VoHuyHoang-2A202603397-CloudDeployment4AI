# Báo cáo Day 16 · Triển khai chatbot trên cloud

## Lượt chạy

| Trường | Giá trị |
| --- | --- |
| Cloud và cách triển khai | AWS · CLI (`./aws/lab.sh deploy v1`) |
| Tên lab và Region | `day16-cli-hoangvh` · `ap-southeast-2` |
| Release, provider và model | `v1` · `openrouter` · `openai/gpt-4.1-mini` |
| Image digest | `sha256:e36e71f43c86eca1f7d98677d8ab5fac46bcd9e7ddd34c0c299c310a80225f80` |

## Deploy và kiểm chứng API

```text
Deployed v1 (sha256:e36e71f43c86eca1f7d98677d8ab5fac46bcd9e7ddd34c0c299c310a80225f80). Run aws/lab.sh endpoint to get the task URL.
```

![Deploy](deploy.png)

```text
DAY16_SMOKE {"status": "ok", "version": "v1", "model": "openai/gpt-4.1-mini", "provider": "openrouter", "request_id": "d418fc99343c4acf951184591cbe5a4d", "reply": "Theo ghi chú Day 16 về triển khai chatbot trên cloud:\n\n- Trên AWS: \n  1. Đưa image lên ECR (Elastic Container Registry).\n  2. Dùng ECS (Elastic Container Service) để lập lịch dịch vụ.\n  3. Sử dụng Fargate cung cấp compute cho container.\n  4. Gửi log tới CloudWatch.\n\n- Trên Google Cloud:\n  1. Lưu image trong Artifact Registry.\n  2. Dùng Cloud Run để phục vụ container.\n  3. Gửi log tới Cloud Logging.\n\nVề quản lý secrets: \n- Cung cấp credentials khi container bắt đầu chạy.\n- Không giữ giá trị secrets trong image hay log của ứng dụng để đảm bảo an toàn."}
```

![Verify](verify.png)

## Đối chiếu log

```text
2026-11-30T10:08:00.077000+00:00 ecs/chatbot/6e5f95935ede4eb98c230a8278218b34 INFO:     chat_ok request_id=d418fc99343c4acf951184591cbe5a4d version=v1 latency_ms=5483 tool_calls=3
```

![Logs](logs.png)

- `request_id`: `d418fc99343c4acf951184591cbe5a4d`
- `version` (release): `v1`
- `latency_ms`: `5483`
- `tool_calls`: `3`

## Danh tính, đường request và secret

- **Danh tính deploy:** IAM user `day16-cli-hoangvh` thực thi `./aws/lab.sh` và CloudFormation để tạo/cập nhật hạ tầng (VPC, IAM, ECR, ECS, CloudWatch, SSM Parameter Store).
- **Danh tính runtime:** ECS Task Execution Role chỉ có quyền kéo image từ ECR repo của stack, ghi log vào CloudWatch Logs của stack, và đọc đúng secret `LLM_API_KEY` từ SSM Parameter Store. Container ứng dụng không cần gắn ECS task role.
- **Đường request:** Máy gọi (`STUDENT_CIDR/32`) gửi HTTP request tới public IPv4 của Fargate task qua Internet Gateway; Security Group chỉ mở cổng TCP `8080` cho IP `/32` của học viên; container xử lý và gọi HTTPS outbound tới provider LLM (`openrouter`).
- **Quản lý secret:** `LLM_API_KEY` được nạp từ `.env` vào AWS Systems Manager Parameter Store dạng `SecureString`, sau đó ECS inject vào biến môi trường của container lúc khởi động qua trường `Secrets` trong task definition (không lưu key trong image hay log).

## Dọn tài nguyên

- Lệnh đã dùng: `./aws/lab.sh destroy`
- Tên lab: `day16-cli-hoangvh`
- Bằng chứng hoàn tất:
```text
cleanup_ok lab=day16-cli-hoangvh
```

## Phần tự chọn hoặc lỗi còn gặp

Không thực hiện phần tự chọn L4 (`v1 → v2 → v1`). Trong quá trình chạy trên Windows (Git Bash) có xử lý chuyển đổi đường dẫn POSIX/Windows cho `aws` và `python3`, chuyển Region sang `ap-southeast-2` theo SCP của sandbox, và chuyển sang mạng không chặn cổng `8080` để `verify` thành công.
