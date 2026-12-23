# Mô-đun 5 - Triển khai lên Dịch vụ Foundry Agent

⏱️ ~10 phút

> ⚠️ **Người dùng Đường dẫn B:** Mô-đun này yêu cầu đăng ký Foundry. Nếu bạn đang sử dụng Foundry Local, hãy chuyển sang [Mô-đun 07 - Tóm tắt](07-summary.md). Bạn đã hoàn thành quy trình phát triển cục bộ thành công!

Trong mô-đun này, bạn sẽ triển khai agent bạn đã kiểm tra cục bộ lên Microsoft Foundry dưới dạng **Hosted Agent**. Việc triển khai sẽ tạo hình ảnh container, đẩy nó lên Azure Container Registry và khởi chạy agent trong hạ tầng được quản lý của Foundry.

### Quy trình triển khai

```mermaid
flowchart LR
    A["Dockerfile
    main.py"] -->|docker build| B["Container
    Image"]
    B -->|docker push| C["Azure Container
    Registry (ACR)"]
    C -->|register agent| D["Foundry Agent
    Service"]
    D -->|start container| E["/responses
    endpoint ready"]

    style A fill:#9B59B6,color:#fff
    style B fill:#9B59B6,color:#fff
    style C fill:#E67E22,color:#fff
    style D fill:#3498DB,color:#fff
    style E fill:#27AE60,color:#fff
```

---

## Kiểm tra điều kiện tiên quyết

Trước khi triển khai, hãy xác minh:

- [ ] Agent vượt qua tất cả 3 kịch bản cục bộ từ [Mô-đun 04](04-test-locally.md)
- [ ] Bạn có vai trò **Azure AI User** ở cấp dự án ([Mô-đun 01, Phân quyền RBAC](01-setup.md#deploy-a-model--assign-rbac))
- [ ] Bạn đã đăng nhập vào Azure trong VS Code (biểu tượng Tài khoản hiển thị tên của bạn)

---

## Bước 1: Bắt đầu triển khai

### Lựa chọn A: Triển khai từ Agent Inspector (khuyến nghị)

Nếu Agent Inspector đang mở (từ việc kiểm tra):
1. Nhấn nút **Deploy** ở góc trên bên phải (biểu tượng đám mây ↑).

### Lựa chọn B: Triển khai từ Command Palette

1. Nhấn `Ctrl+Shift+P` → **Foundry Toolkit: Deploy Hosted Agent**.

---

## Bước 2: Cấu hình triển khai

Trình hướng dẫn sẽ yêu cầu bạn:

![Cấu hình Dự án](../../../../../translated_images/vi/05-foundry-project-setup.ca6ad16a6484e054.webp)

| Yêu cầu | Lựa chọn |
|--------|-----------|
| **Đăng ký** | Đăng ký Azure của bạn |
| **Dự án mục tiêu** | Dự án Foundry của bạn (ví dụ, `workshop-agents`) |

Nhấn **next** để cấu hình agent của bạn.

![Cấu hình cơ bản](../../../../../translated_images/vi/05-configure-basics.4d5f3d6b0d96f033.webp)

| Yêu cầu | Lựa chọn |
|--------|-----------|
| **Phương pháp triển khai** | Container |
| **Đăng ký container** | **ACR Mặc định** (Microsoft Foundry tạo và quản lý cho bạn) |
| **Triển khai đến** | Agent Mới (tên, `executive-summary-agent`) |

Nhấn **next** để xem lại và triển khai agent của bạn.

![Xem lại và Triển khai](../../../../../translated_images/vi/05-review-deploy.12b449d426bff886.webp)

| Yêu cầu | Lựa chọn |
|--------|-----------|
| **CPU và bộ nhớ** | **0.5 lõi CPU, 1.0 Gi bộ nhớ** (mặc định - đủ dùng cho hội thảo) |

---

## Bước 3: Triển khai và theo dõi

1. Nhấn **Deploy**.
2. Xem bảng **Output** (chọn **Microsoft Foundry** trong menu thả xuống).
3. Quá trình triển khai gồm các giai đoạn sau:
   - **Docker build** - xây dựng container từ Dockerfile của bạn
   - **Docker push** - đẩy hình ảnh lên ACR (1–3 phút khi triển khai lần đầu)
   - **Đăng ký agent** - tạo agent hosted trong Foundry
   - **Khởi động container** - khởi động với danh tính được quản lý hệ thống

4. Khi hoàn tất, một thông báo sẽ hiển thị:
   > **executive-summary-agent đã được triển khai thành công.** `View logs` `Run agent`

5. Nhấn **Run agent** để mở Agent Playground.

![Triển khai thành công hiển thị Agent Playground với trạng thái Đang chạy](../../../../../translated_images/vi/05-deployed-asset.b59e6a5eef31c0b1.webp)

### Các giá trị trạng thái triển khai

| Trạng thái | Ý nghĩa |
|--------|---------|
| **Đang chạy** | Container sẵn sàng, agent phản hồi |
| **Đang chờ** | Container đang khởi động - chờ 30–60 giây |
| **Thất bại** | Kiểm tra nhật ký (xem khắc phục sự cố bên dưới) |

---

## Các lỗi triển khai thường gặp

| Lỗi | Nguyên nhân gốc rễ | Cách sửa |
|-------|-----------|-----|
| `agents/write` bị từ chối quyền | Thiếu vai trò **Azure AI User** ở cấp dự án | [Mô-đun 01, Phân quyền RBAC](01-setup.md#deploy-a-model--assign-rbac) |
| Docker không chạy | Docker Desktop chưa khởi động | Khởi động Docker Desktop → xác minh `docker info` |
| Xác thực ACR | Danh tính được quản lý không thể kéo hình ảnh | Xem [Mô-đun 08 - Khắc phục sự cố](08-troubleshooting.md) |

---

### ✅ Điểm kiểm tra

- [ ] Triển khai hoàn tất không lỗi
- [ ] Agent xuất hiện trên tab **Hosted Agent** khi bạn nhấn **Agents** dưới dự án của bạn trong thanh bên Foundry Toolkit
- [ ] Trạng thái container hiển thị **Đang chạy**
- [ ] Tab Agent Playground được mở hiển thị thông tin agent và URL endpoint

---

**Trước:** [04 - Kiểm tra cục bộ](04-test-locally.md) · **Tiếp:** [06 - Xác minh trong Playground →](06-verify-in-playground.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Tuyên bố miễn trừ trách nhiệm**:
Tài liệu này đã được dịch bằng dịch vụ dịch thuật AI [Co-op Translator](https://github.com/Azure/co-op-translator). Mặc dù chúng tôi cố gắng đảm bảo độ chính xác, xin lưu ý rằng bản dịch tự động có thể chứa lỗi hoặc sai sót. Tài liệu gốc bằng ngôn ngữ gốc nên được coi là nguồn tin chính thức. Đối với thông tin quan trọng, nên sử dụng dịch vụ dịch thuật chuyên nghiệp bởi con người. Chúng tôi không chịu trách nhiệm về bất kỳ hiểu lầm hoặc giải thích sai nào phát sinh từ việc sử dụng bản dịch này.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->