# Mô-đun 2 - Tạo khung dự án đa tác nhân

⏱️ ~5 phút

Trong mô-đun này, bạn sử dụng [Foundry Toolkit for VS Code](https://aka.ms/foundrytk) để **tạo khung cho dự án đa tác nhân**. Trình hướng dẫn sẽ tạo ra `agent.yaml`, `main.py`, `Dockerfile`, `requirements.txt`, `.env`, và cấu hình gỡ lỗi cho VS Code - để bạn có thể tập trung nối dòng công việc 4 tác nhân trong Mô-đun 3.

> **Khái niệm chính:** Khung này là một bản mẫu làm việc với một tác nhân. Bạn thay thế logic giữ chỗ bằng đồ thị `WorkflowBuilder` trong Mô-đun 3. Bạn không cần viết mã khởi tạo từ đầu.

> **Triển khai tham khảo:** [`PersonalCareerCopilot/`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot) là một ví dụ hoàn chỉnh. Sử dụng nó để so sánh công việc của bạn khi tiến hành.

### Luồng trình hướng dẫn tạo khung

```mermaid
flowchart LR
    A[Command Palette: Create New Hosted Agent] --> B[Language: Python]
    B --> C[API Type: Response API]
    C --> D[Template: Workflows]
    D --> E[Select Model]
    E --> F[Workspace Folder and Agent Name]
    F --> G[Generated Project]
```

---

## Bước 1: Mở trình hướng dẫn Tạo Tác nhân Hosted

1. Nhấn `Ctrl+Shift+P` để mở **Command Palette**.
2. Gõ: **Foundry Toolkit: Create new Hosted Agent** và chọn lệnh này.
3. Trình hướng dẫn mở ra tab **Agent Details**.

> **Cách khác:** Nhấp biểu tượng **Foundry Toolkit** trên thanh hoạt động → nhấp biểu tượng **+** bên cạnh **Hosted Agents** → **Create New Hosted Agent**.

---

## Bước 2: Chọn cài đặt

![Tạo Tác nhân Hosted từ Mẫu - tab Agent Details với mẫu Workflows được chọn](../../../../../translated_images/vi/02-scaffold-wizard-details.af4798708b4a87f4.webp)

1. Ở phần điều hướng/tùy chọn bên trái, chọn các mục sau:

| Menu | Lựa chọn | Ghi chú |
|--------|-----------|-------|
| **Ngôn ngữ** | Python | C# (.NET) cũng được hỗ trợ |
| **Framework** | Agent Framework | Cung cấp `Agent`, `AgentExecutor`, `WorkflowBuilder` |
| **Loại API** | Response API | `POST /responses` - lịch sử do nền tảng quản lý, hỗ trợ phát trực tiếp |
| **Mẫu** | **Workflows** | Xử lý yêu cầu qua nhiều tác nhân theo thứ tự |

2. Sau khi chọn xong, nhấn **Next**

![Tạo Tác nhân Hosted từ Mẫu - tab Create hiển thị PersonalCareerCopilot làm tên thư mục](../../../../../translated_images/vi/02-scaffold-wizard-create.ae0c285c309698ba.webp)

3. Trong cửa sổ tiếp theo, chọn những mục sau:

| Menu | Lựa chọn | Ghi chú |
|--------|-----------|-------|
| **Thư mục Workspace** | Duyệt đến thư mục mục tiêu | ví dụ, `workshop/lab02-multi-agent/` trong repo này |
| **Tên tác nhân** | `PersonalCareerCopilot` | Tên này trở thành tên thư mục dự án |
| **Triển khai Mô hình** | Chọn mô hình bạn đã triển khai | ví dụ, `gpt-4.1-mini` từ Lab 01 |

4. Nhấn **Create** để tạo khung dự án. VS Code sẽ sinh các file và mở thư mục đó.

> **Mẹo:** [`gpt-4.1-mini`](https://learn.microsoft.com/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure#gpt-41-series) cân bằng tốt giữa tốc độ và chất lượng cho phát triển đa tác nhân.

---

## Bước 3: Kiểm tra dự án đã tạo

Sau khi tạo khung hoàn tất, xác nhận bạn thấy các file sau trong Explorer (`Ctrl+Shift+E`):

```
📂 <your-agent-name>/
├── .azdignore          ← Files excluded from Azure Developer CLI deployments
├── .dockerignore       ← Files excluded from Docker builds
├── .env                ← Environment variables (placeholders - fill in Module 3)
├── .vscode/
│   ├── launch.json     ← Debug config (F5 → run + Agent Inspector)
│   └── tasks.json      ← VS Code task definitions
├── agent.yaml          ← Agent definition (kind: hosted, protocol: responses)
├── Dockerfile          ← Container config for deployment
├── main.py             ← Stub agent entry point (replace with WorkflowBuilder in Module 3)
└── requirements.txt    ← Python dependencies
```

> **Quan trọng:** Mở thư mục đã tạo này trực tiếp trong VS Code để `.vscode/launch.json` và `tasks.json` có thể áp dụng đúng cho việc gỡ lỗi F5.

### Giải thích các file chính

| File | Mục đích |
|------|---------|
| `agent.yaml` | Khai báo `kind: hosted`, ánh xạ biến môi trường, định nghĩa giao thức `/responses` |
| `main.py` | Mẫu: một `FoundryChatClient` → `Agent` → `ResponsesHostServer`. Bạn sẽ thay thế bằng 4 tác nhân + `WorkflowBuilder` trong Mô-đun 3 |
| `Dockerfile` | `python:3.12-slim`, cài `requirements.txt`, mở cổng 8088, chạy `python main.py` |
| `requirements.txt` | `agent-framework-foundry`, `agent-framework-foundry-hosting`, `mcp<2,>=1.24.0`, `debugpy` |

> **Tham khảo:** Xem [`PersonalCareerCopilot/agent.yaml`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/agent.yaml) và [`PersonalCareerCopilot/requirements.txt`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/requirements.txt) để xem nội dung đầy đủ đã sinh.

---

### ✅ Điểm kiểm tra

- [ ] Hoàn thành trình hướng dẫn tạo khung - thư mục dự án mới hiển thị trong Explorer
- [ ] Tất cả file mong đợi có mặt: `agent.yaml`, `main.py`, `Dockerfile`, `requirements.txt`, `.env`
- [ ] `agent.yaml` hiển thị `kind: hosted` và `protocol: responses`
- [ ] `main.py` nhập khẩu `Agent`, `FoundryChatClient`, `ResponsesHostServer`
- [ ] Thư mục đã tạo mở làm gốc workspace trong VS Code
- [ ] Bạn hiểu rằng `main.py` là một bản mẫu - `WorkflowBuilder` sẽ được thêm trong Mô-đun 3

---

**Trước:** [01 - Hiểu kiến trúc đa tác nhân](01-understand-multi-agent.md) · **Tiếp:** [03 - Cấu hình Tác nhân & Môi trường →](03-configure-agents.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Tuyên bố miễn trừ trách nhiệm**:
Tài liệu này đã được dịch bằng dịch vụ dịch thuật AI [Co-op Translator](https://github.com/Azure/co-op-translator). Mặc dù chúng tôi cố gắng đảm bảo độ chính xác, xin lưu ý rằng bản dịch tự động có thể chứa lỗi hoặc sai sót. Tài liệu gốc bằng ngôn ngữ gốc nên được coi là nguồn tin chính thức. Đối với thông tin quan trọng, nên sử dụng dịch vụ dịch thuật chuyên nghiệp bởi con người. Chúng tôi không chịu trách nhiệm về bất kỳ hiểu lầm hoặc giải thích sai nào phát sinh từ việc sử dụng bản dịch này.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->