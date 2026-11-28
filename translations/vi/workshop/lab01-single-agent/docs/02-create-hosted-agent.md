# Mô-đun 2 - Tạo một Hosted Agent mới

⏱️ ~5 phút

Trong mô-đun này, bạn sử dụng Foundry Toolkit để **tạo khung dự án hosted agent**. Khung này tạo ra cấu trúc dự án đầy đủ - `agent.yaml`, `main.py`, `Dockerfile`, `requirements.txt`, và cấu hình gỡ lỗi VS Code - để bạn có thể tập trung tùy chỉnh hành vi của agent.

> **Khái niệm chính:** Thư mục `agent/` trong bài lab này là một ví dụ về những gì Foundry Toolkit tạo ra. Bạn không cần viết các tệp này từ đầu.

### Luồng trình tạo khung

```mermaid
flowchart LR
    A["Command Palette:
    Create new Hosted Agent"] --> B["Language:
    Python"]
    B --> C["Framework:
    Agent Framework"]
    C --> D["API type:
    Response API"]
    D --> E["Template:
    Basic"]
    E --> F["Workspace folder
    & agent name"]
    F --> G["Generated project"]

    style A fill:#4A90D9,color:#fff
    style B fill:#7B68EE,color:#fff
    style C fill:#7B68EE,color:#fff
    style D fill:#7B68EE,color:#fff
    style E fill:#7B68EE,color:#fff
    style F fill:#7B68EE,color:#fff
    style G fill:#27AE60,color:#fff
```

---

## Bước 1: Mở trình tạo Hosted Agent

1. Nhấn `Ctrl+Shift+P` để mở **Bảng Lệnh**.
2. Gõ: **Foundry Toolkit: Create new Hosted Agent** và chọn nó.

> **Phương án khác: Tạo qua Foundry Portal**
> Nếu bạn thích dùng trình duyệt, bạn có thể tạo dự án tại [https://ai.azure.com](https://ai.azure.com). Khi dự án được cung cấp, quay lại VS Code và sử dụng sidebar **Foundry Toolkit** để kết nối tới nó.

> **Phương án khác:** Trong sidebar Foundry Toolkit, di chuột tới **Agents** dưới dự án của bạn, nhấn biểu tượng **+**, rồi chọn **Create in Code With Template**.

## Bước 2: Chọn cài đặt

![Tạo Hosted Agent từ Mẫu - Tab Chi tiết Agent hiển thị bộ lọc Ngôn ngữ, Framework, Giao thức và Mẫu](../../../../../translated_images/vi/02-hosted-agents-sample.0aabd1638936c591.webp)

1. Ở phần điều hướng/tùy chọn bên trái, chọn các mục sau:

| Menu | Lựa chọn | Ghi chú |
|--------|-----------|-------|
| **Ngôn ngữ** | Python | C# cũng được hỗ trợ |
| **Framework** | Agent Framework | Điểm khởi đầu đơn giản sử dụng Agent Framework SDK |
| **Loại API** | Response API | `POST /responses` - giao tiếp, có lịch sử do nền tảng quản lý |
| **Mẫu** | Basic | Điểm khởi đầu đơn giản sử dụng Agent Framework SDK |

2. Khi chọn xong, nhấn **Next**

![Tạo Hosted Agent - Tab Tạo hiển thị các tùy chọn Workspace Folder, Folder Name và Environment Setup](../../../../../translated_images/vi/02-create-hosted-agents.9f10b6a566df3053.webp)

3. Ở cửa sổ tiếp theo, chọn các mục sau:

| Menu | Lựa chọn | Ghi chú |
|--------|-----------|-------|
| **Thư mục workspace** | Chọn thư mục đích | ví dụ như `/workspace/Foundry_Toolkit_for_VSCode_Lab/` hoặc một thư mục con trong repo này |
| **Tên agent** | Nhập tên | ví dụ như `executive-summary-agent` |
| **Cài đặt môi trường** | bỏ qua cài đặt hiện tại |  |

Nhấn **create** để tạo agent. Một thư mục mới sẽ được tạo với tên hosted agent.

## Bước 3: Kiểm tra dự án được tạo

Sau khi tạo khung xong, kiểm tra bạn thấy các tệp này trong phần Explorer (`Ctrl+Shift+E`):

```
📂 executive-summary-agent/
├── .env                ← Environment variables (placeholders)
├── .vscode/
│   ├── launch.json     ← Debug config (F5 → run + Agent Inspector)
│   └── tasks.json      ← VS Code task definitions
├── agent.yaml          ← Agent definition (kind: hosted)
├── Dockerfile          ← Container config for deployment
├── main.py             ← Agent entry point (your main code)
└── requirements.txt    ← Python dependencies
```

### Giải thích các tệp chính

| Tệp | Mục đích |
|------|---------|
| `agent.yaml` | Khai báo agent là `kind: hosted`, ánh xạ biến môi trường, định nghĩa giao thức `/responses` |
| `main.py` | Tạo một `FoundryChatClient` → bao bọc nó trong một `Agent` với chỉ dẫn → phục vụ qua `ResponsesHostServer` trên cổng 8088 |
| `Dockerfile` | Sử dụng `python:3.12-slim`, cài đặt phụ thuộc, mở cổng 8088, chạy `main.py` |
| `requirements.txt` | `agent-framework-foundry`, `agent-framework-foundry-hosting`, `mcp`, `debugpy` |

> **Quan trọng:** Mở trực tiếp thư mục agent được tạo trong VS Code (chính thư mục `agent/`) để `.vscode/launch.json` và `tasks.json` hoạt động đúng khi gỡ lỗi F5.

---

### ✅ Điểm kiểm tra

- [ ] Dự án tạo khung được tạo với tất cả các tệp mong đợi
- [ ] `agent.yaml` hiển thị `kind: hosted` và `protocol: responses`
- [ ] `main.py` nhập `Agent`, `FoundryChatClient`, `ResponsesHostServer`
- [ ] Thư mục agent được mở trong VS Code như workspace root

---

**Trước:** [01 - Cài đặt](01-setup.md) · **Tiếp:** [03 - Cấu hình & Lập trình →](03-configure-and-code.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Tuyên bố miễn trừ trách nhiệm**:
Tài liệu này đã được dịch bằng dịch vụ dịch thuật AI [Co-op Translator](https://github.com/Azure/co-op-translator). Mặc dù chúng tôi cố gắng đảm bảo độ chính xác, xin lưu ý rằng bản dịch tự động có thể chứa lỗi hoặc sai sót. Tài liệu gốc bằng ngôn ngữ gốc nên được coi là nguồn tin chính thức. Đối với thông tin quan trọng, nên sử dụng dịch vụ dịch thuật chuyên nghiệp bởi con người. Chúng tôi không chịu trách nhiệm về bất kỳ hiểu lầm hoặc giải thích sai nào phát sinh từ việc sử dụng bản dịch này.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->