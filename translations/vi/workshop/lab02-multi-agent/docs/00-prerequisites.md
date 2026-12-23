# Mô-đun 0 - Giới thiệu

⏱️ ~10 phút

> [!WARNING]
> **Xem trước & Hạn chế:** [Hosted Agents](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) hiện đang ở **bản xem trước công khai** - không được khuyến nghị cho các khối lượng công việc sản xuất. Một số tính năng được trình bày trong hội thảo này có thể thay đổi khi dịch vụ tiến tới bản phát hành GA.

## Những gì bạn sẽ xây dựng

Trong bài lab này, bạn mở rộng kỹ năng của đại lý đơn từ Lab 01 để xây dựng một **quy trình đa đại lý** - Bộ đánh giá Phù hợp Công việc với Hồ sơ cá nhân.

Bạn dán một **hồ sơ cá nhân** và một **mô tả công việc**. Bốn đại lý chuyên biệt xử lý lần lượt đầu vào, rồi trả về:
- Một điểm phù hợp (0–100 với phân tích điểm số)
- Một danh sách các kỹ năng và chứng chỉ còn thiếu
- Một lộ trình học tập cá nhân hóa với các liên kết Microsoft Learn thực tế cho từng thiếu sót

**Quy trình sử dụng:**
- **Microsoft Agent Framework** - `WorkflowBuilder` để điều phối quy trình tuần tự
- **Foundry Toolkit cho VS Code** - tạo khung, kiểm thử cục bộ, triển khai
- **Một mô hình AI** (ví dụ, `gpt-4.1-mini`) - được sử dụng bởi cả bốn đại lý
- **Máy chủ Microsoft Learn MCP** - cung cấp liên kết tài nguyên học tập thực tế cho mỗi thiếu sót kỹ năng

---

## Chọn con đường của bạn

> ⚠️ **Tiếp tục với con đường bạn đã sử dụng trong Lab 01.**

<details open>
<summary><strong>🅰️ Con đường A - Đám mây Azure (yêu cầu có đăng ký Azure)</strong></summary>

| | Chi tiết |
|---|---|
| **Dành cho ai?** | Bạn đã hoàn thành Lab 01 sử dụng đăng ký Azure |
| **Mô hình** | Azure OpenAI qua Foundry (ví dụ, `gpt-4.1-mini`) |
| **Các mô-đun bao phủ** | Tất cả các mô-đun (00–09) |
| **Triển khai lên đám mây?** | ✅ Có - triển khai đầy đủ đầu-cuối |

</details>

<details open>
<summary><strong>🅱️ Con đường B - Foundry Local (không cần đăng ký Azure)</strong></summary>

| | Chi tiết |
|---|---|
| **Dành cho ai?** | Bạn đã hoàn thành Lab 01 sử dụng Foundry Local |
| **Mô hình** | Foundry Local (miễn phí, chạy trên máy của bạn) |
| **Các mô-đun bao phủ** | Các mô-đun 00–05 (bỏ qua 06–07 - triển khai & xác minh đám mây) |
| **Triển khai lên đám mây?** | ❌ Không - chỉ kiểm thử cục bộ qua Agent Inspector |

</details>

---

## Kiểm tra Lab 01

Lab 02 xây dựng trực tiếp trên Lab 01. Hãy hoàn thành Lab 01 trước khi bắt đầu tại đây.

Chưa làm Lab 01? Bắt đầu tại đây: [Lab 01 - Giới thiệu](../../lab01-single-agent/docs/00-prerequisites.md)

<details open>
<summary><strong>🅰️ Con đường A - Đám mây Azure</strong></summary>

```powershell
az account show --query "{name:name, id:id}" --output table
```

Nếu không thành công, chạy `az login`. Sau đó kiểm tra trong VS Code:

1. `Ctrl+Shift+P` → gõ **Foundry Toolkit** → xác nhận các lệnh xuất hiện.
2. Nhấn biểu tượng **Foundry Toolkit** → dự án và mô hình đã triển khai hiển thị **Succeeded**.

![Thanh bên Foundry Toolkit hiển thị dự án trong My Resources, với bộ chọn Chuyển đổi dự án / Tạo dự án đang mở](../../../../../translated_images/vi/00-foundry-sidebar-project-model.51036e8b9386e1f4.webp)

> **RBAC:** Bạn đã gán vai trò **Foundry User** trong Lab 01. Nếu cần gán lại, xem [Lab 01, Mô-đun 1](../../lab01-single-agent/docs/01-setup.md#deploy-a-model--assign-rbac). Vai trò trước đây có tên **Azure AI User** - với cùng quyền hạn.

</details>

<details open>
<summary><strong>🅱️ Con đường B - Foundry Local</strong></summary>

```powershell
Invoke-WebRequest -Uri "http://localhost:5273/v1/health" -UseBasicParsing | Select-Object StatusCode
```

Dự kiến: `StatusCode: 200`. Nếu không phải, khởi động lại Foundry Local từ thanh bên Foundry Toolkit.

> Tất cả suy luận chạy trên máy của bạn. Cuộc gọi ra ngoài duy nhất là công cụ MCP tới `https://learn.microsoft.com/api/mcp`.

</details>

---

## Những điểm mới trong Lab 02

| | Lab 01 | Lab 02 |
|--|--------|--------|
| Đại lý | 1 | 4 (kết nối với WorkflowBuilder) |
| Mẫu khung | Cơ bản - Agent Framework | Quy trình - Agent Framework |
| Gói mới | - | `mcp` |
| Điều phối | Đại lý đối thoại đơn | Quy trình tuần tự (WorkflowBuilder) |
| Công cụ mới | - | `search_microsoft_learn_for_plan` (MCP) |

---

**Tiếp theo:** [01 - Hiểu kiến trúc →](01-understand-multi-agent.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Tuyên bố miễn trừ trách nhiệm**:
Tài liệu này đã được dịch bằng dịch vụ dịch thuật AI [Co-op Translator](https://github.com/Azure/co-op-translator). Mặc dù chúng tôi cố gắng đảm bảo độ chính xác, xin lưu ý rằng bản dịch tự động có thể chứa lỗi hoặc sai sót. Tài liệu gốc bằng ngôn ngữ gốc nên được coi là nguồn tin chính thức. Đối với thông tin quan trọng, nên sử dụng dịch vụ dịch thuật chuyên nghiệp bởi con người. Chúng tôi không chịu trách nhiệm về bất kỳ hiểu lầm hoặc giải thích sai nào phát sinh từ việc sử dụng bản dịch này.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->