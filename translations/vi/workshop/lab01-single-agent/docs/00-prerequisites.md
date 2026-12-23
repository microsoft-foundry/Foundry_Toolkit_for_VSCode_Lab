# Module 0 - Giới thiệu

⏱️ ~10 phút

> [!WARNING]
> **Xem trước & Hạn chế:** [Hosted Agents](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) hiện đang trong **giai đoạn xem trước công khai** - không khuyến nghị sử dụng cho khối lượng công việc sản xuất. Hãy lưu ý các điều sau:
> - **Các khu vực hỗ trợ còn hạn chế** - kiểm tra [tính khả dụng vùng](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability) trước khi tạo tài nguyên. Nếu chọn một vùng không được hỗ trợ, triển khai sẽ thất bại.
> - Gói `agent-framework-foundry-hosting` đang ở phiên bản tiền phát hành - API có thể thay đổi giữa các phiên bản.
> - Giới hạn mở rộng: các hosted agents hỗ trợ từ 0–5 bản sao (bao gồm cả mở rộng về 0).
> - Một số tính năng trong workshop này có thể thay đổi khi dịch vụ tiến tới GA.

## Bạn sẽ xây dựng gì

Trong workshop này, bạn sẽ xây dựng một agent **"Giải thích như tôi là Giám đốc"** - một agent AI được lưu trữ chuyên chuyển các cập nhật kỹ thuật phức tạp thành các tóm tắt dạng tiếng Anh đơn giản dành cho giám đốc điều hành.

```mermaid
flowchart LR
    A["🧑‍💻 You send a\ntechnical update"] --> B["🤖 Executive Summary\nAgent"]
    B --> C["📝 Plain-English\nexecutive summary"]
```

**Agent sử dụng:**
- **Microsoft Agent Framework** - cho logic và cấu trúc agent
- **Foundry Toolkit for VS Code** - để tạo khung, test cục bộ và triển khai
- **Mô hình AI** (ví dụ, `gpt-4.1-mini/gpt-5-mini`) - để tạo các bản tóm tắt

Cuối bài lab, bạn sẽ có một agent hoạt động mà bạn có thể kiểm tra cục bộ qua Agent Inspector, và tùy chọn triển khai lên đám mây.

---

## Hosted agents là gì?

Một **hosted agent** là một agent AI chạy dưới dạng dịch vụ quản lý trong Microsoft Foundry. Thay vì tự quản lý hạ tầng, bạn đóng gói mã agent của mình trong container và Foundry sẽ xử lý việc mở rộng, lưu trữ và cung cấp qua endpoint HTTP tiêu chuẩn.

| Khái niệm | Ý nghĩa |
|---------|--------------|
| **Agent** | Mã Python của bạn nhận tin nhắn người dùng, gọi mô hình AI và trả về phản hồi có cấu trúc |
| **Hosted** | Foundry chạy container của bạn - không cần VM, Kubernetes hay hạ tầng quản lý |
| **Giao thức phản hồi** | API HTTP tiêu chuẩn (`POST /responses`) mà bất kỳ client nào cũng có thể gọi để tương tác với agent |
| **Agent Inspector** | Giao diện kiểm thử cục bộ (tích hợp trong Foundry Toolkit) cho phép bạn trò chuyện với agent trước khi triển khai |

Trong workshop này, bạn sẽ tiến từ con số 0 đến một agent hoàn chỉnh được lưu trữ - hoặc dừng lại ở việc kiểm thử cục bộ nếu bạn muốn.

---

## Chọn con đường của bạn

> ⚠️ **Chọn một con đường trước khi tiếp tục.** Lựa chọn của bạn quyết định công cụ cần cài đặt và các module áp dụng. Bạn có thể chuyển từ Con đường B sang Con đường A sau nếu có đăng ký.

<details open>
<summary><strong>🅰️ Con đường A - Đám mây Azure (cần đăng ký Azure)</strong></summary>

| | Chi tiết |
|---|---|
| **Dành cho ai?** | Bạn có đăng ký Azure đang hoạt động và có thể tạo tài nguyên Foundry |
| **Mô hình** | Azure OpenAI qua Foundry (ví dụ, `gpt-4.1-mini/gpt-5-mini`) |
| **Các module áp dụng** | Tất cả các module (00–07) |
| **Triển khai lên đám mây?** | ✅ Có - triển khai toàn diện từ đầu đến cuối |

</details>

<details open>
<summary><strong>🅱️ Con đường B - Cục bộ / miễn phí (không cần đăng ký Azure)</strong></summary>

| | Chi tiết |
|---|---|
| **Dành cho ai?** | MVPs, sinh viên hoặc bất cứ ai không có quyền truy cập Azure |
| **Mô hình** | **Foundry Local** (miễn phí, chạy trên máy của bạn) |
| **Các module áp dụng** | Modules 00–04 (bỏ qua triển khai & xác minh đám mây) |
| **Triển khai lên đám mây?** | ❌ Không - chỉ kiểm thử cục bộ qua Agent Inspector |

</details>

---

## Tất cả các con đường: Công cụ cần thiết

Cài đặt từng công cụ bên dưới. Sau khi cài, kiểm tra hoạt động bằng lệnh xác minh.

| # | Công cụ | Phiên bản | Cài đặt | Xác minh (Kết quả mong đợi) |
|---|------|---------|---------|---------------------------|
| 1 | **Visual Studio Code** | Mới nhất | [code.visualstudio.com](https://code.visualstudio.com/) | Mở lên không lỗi |
| 2 | **Python** | 3.12 trở lên | [python.org/downloads](https://www.python.org/downloads/) | `python --version` $\rightarrow$ `Python 3.12.x` |
| 3 | **Foundry Toolkit for VS Code** | Mới nhất | Extension ID: `ms-windows-ai-studio.windows-ai-studio` | Biểu tượng Foundry trên Thanh Hoạt động |
| 4 | **Phần mở rộng Python cho VS Code** | Mới nhất | Extension ID: `ms-python.python` | Đã cài trong bảng Extensions |

> [!TIP]
> **Mẹo chuyên nghiệp cho cài đặt:**
> - **PATH Python (Windows):** Luôn chọn **"Add Python to PATH"** ở màn hình đầu tiên của trình cài Python. Nếu không, `python` sẽ không được nhận diện trong terminal của bạn.
> - **Nhiều phiên bản Python:** Nếu bạn đã cài Python 3.10 và 3.12, dùng `python3.12 -m venv .venv` để chắc chắn dùng đúng phiên bản cho môi trường ảo.
> - **Docker WSL 2 (Windows):** Khi cài Docker Desktop, đảm bảo chọn **WSL 2 backend**. Docker với Hyper-V chậm hơn và có thể gây sự cố khi build container Foundry.
> - **Docker không khởi động?** Đợi 30–60 giây sau khi mở Docker Desktop. Chạy `docker info` - nếu thấy "Cannot connect to the Docker daemon," Docker vẫn đang khởi tạo.
> - **Extensions VS Code không tải?** Sau khi cài, tải lại cửa sổ: `Ctrl+Shift+P` → `Developer: Reload Window`.

> **Người dùng Windows:** Chọn **"Add Python to PATH"** khi cài Python.



**Tiếp theo:** [01 - Thiết lập →](01-setup.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Tuyên bố miễn trừ trách nhiệm**:
Tài liệu này đã được dịch bằng dịch vụ dịch thuật AI [Co-op Translator](https://github.com/Azure/co-op-translator). Mặc dù chúng tôi cố gắng đảm bảo độ chính xác, xin lưu ý rằng bản dịch tự động có thể chứa lỗi hoặc sai sót. Tài liệu gốc bằng ngôn ngữ gốc nên được coi là nguồn tin chính thức. Đối với thông tin quan trọng, nên sử dụng dịch vụ dịch thuật chuyên nghiệp bởi con người. Chúng tôi không chịu trách nhiệm về bất kỳ hiểu lầm hoặc giải thích sai nào phát sinh từ việc sử dụng bản dịch này.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->