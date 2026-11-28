# Module 9 - Tóm tắt & Các bước tiếp theo

⏱️ ~5 phút

**Chúc mừng!** Bạn đã xây dựng, kiểm tra và (nếu chọn Đường dẫn A) triển khai một quy trình làm việc đa tác nhân sử dụng Microsoft Foundry và Foundry Toolkit cho VS Code.

---

## Những gì bạn đã xây dựng

**Resume → Job Fit Evaluator** - một quy trình làm việc đa tác nhân được lưu trữ mà:
- Nhận một sơ yếu lý lịch + mô tả công việc qua HTTP (`POST /responses`)
- Chạy bốn tác nhân chuyên biệt theo chuỗi tuần tự - mỗi tác nhân chuyển tiếp dữ liệu mà tác nhân kế tiếp cần
- Trả về điểm phù hợp (0–100 kèm phân tích chi tiết), danh sách kỹ năng và chứng chỉ còn thiếu, và lộ trình học cá nhân hóa với các liên kết Microsoft Learn thực tế cho từng thiếu hụt
- Gọi máy chủ Microsoft Learn MCP (`https://learn.microsoft.com/api/mcp`) để lấy tài nguyên học tập chính thức cho mỗi kỹ năng thiếu hụt được xác định
- Chạy như một tác nhân được lưu trữ dạng container đơn trong Dịch vụ Tác nhân Foundry của Microsoft

---

## Các khái niệm chính đã học

| Khái niệm | Những gì bạn đã luyện tập |
|---------|-------------------|
| **Đồng điều đa tác nhân** | `WorkflowBuilder` chuỗi tuần tự với `add_edge()` |
| **Chuyên môn hóa tác nhân** | Bốn tác nhân tập trung vượt trội hơn một tác nhân đa năng |
| **Mẫu Bộ định tuyến nội dung** | ResumeParser đồng thời là bộ định tuyến - nó giữ nguyên văn bản JD trong một phần `[JOB DESCRIPTION PASS-THROUGH]` để các tác nhân theo sau có thể truy cập (bắt buộc vì `context_mode="last_agent"` nghĩa là chỉ `start_executor` mới thấy tin nhắn gốc của người dùng) |
| **Mẫu Chuyển tiếp nội dung** | Tác nhân JD chuyển tiếp `[PARSED RESUME PASS-THROUGH]` để MatchingAgent có cả hai hồ sơ; tránh kích hoạt kép do ngữ nghĩa HOẶC mà các đồ thị quạt vào gây ra |
| **Tích hợp công cụ MCP** | `@tool` + `streamable_http_client` gọi tới máy chủ MCP bên ngoài |
| **Vòng đời tác nhân lưu trữ** | Tạo bộ phác thảo → Cấu hình → Kiểm tra cục bộ → Triển khai → Xác minh trên đám mây |
| **`context_mode="last_agent"`** | Mỗi trình thực thi chỉ thấy đầu ra của người kế nhiệm trực tiếp |
| **Quy trình làm việc Foundry Toolkit** | Trình hướng dẫn tạo bộ phác thảo, Trình kiểm tra tác nhân, Trình trực quan quy trình làm việc, triển khai một lần nhấp |

---

## Những gì bạn đã hoàn thành

<details open>
<summary><strong>🅰️ Đường dẫn A - Đăng ký Foundry</strong></summary>

- [x] Xác minh thiết lập Lab 01: dự án, mô hình và RBAC vẫn hoạt động
- [x] Tạo bộ phác thảo dự án đa tác nhân bằng mẫu Workflows
- [x] Viết bốn bộ hướng dẫn tác nhân (ResumeParser, JD Agent, MatchingAgent, GapAnalyzer)
- [x] Tích hợp công cụ Microsoft Learn MCP với `streamable_http_client`
- [x] Nối kết đồ thị quy trình làm việc với `WorkflowBuilder` (chuỗi tuần tự với chuyển tiếp nội dung)
- [x] Kiểm tra cục bộ với 2 bài kiểm tra sơ bộ (Agent Inspector) - điểm phù hợp, thẻ khoảng cách, và URL MCP
- [x] Triển khai lên Dịch vụ Tác nhân Foundry (dạng container, danh tính quản lý)
- [x] Xác minh trong môi trường đám mây - sự nhất quán cấu trúc với kết quả cục bộ

</details>

<details open>
<summary><strong>🅱️ Đường dẫn B - Foundry Local</strong></summary>

- [x] Xác minh thiết lập Lab 01: Foundry Local chạy với mô hình cục bộ
- [x] Tạo bộ phác thảo dự án đa tác nhân bằng mẫu Workflows
- [x] Viết bốn bộ hướng dẫn tác nhân và nối kết đồ thị quy trình
- [x] Tích hợp công cụ Microsoft Learn MCP
- [x] Kiểm tra cục bộ với 2 bài kiểm tra sơ bộ
- [x] Xác minh hành vi đa tác nhân mà không cần tài nguyên đám mây

</details>

---

## Các bước tiếp theo

### Tiếp tục học

| Tài nguyên | Mô tả |
|----------|-------------|
| **[Tham khảo Agent Framework SDK](https://learn.microsoft.com/agent-framework/)** | Tài liệu API cho `agent-framework-foundry`, `WorkflowBuilder`, `AgentExecutor` |
| **[Danh mục công cụ MCP](https://learn.microsoft.com/azure/foundry/agents/how-to/tools/model-context-protocol)** | Kết nối các tác nhân với các máy chủ MCP khác (Bing, GitHub, tùy chỉnh) |
| **[Thêm kiến thức (RAG)](https://learn.microsoft.com/azure/foundry/agents/concepts/what-is-foundry-iq)** | Nâng cấp tác nhân với tài liệu, kho vector, hoặc tìm kiếm Bing |
| **[Đánh giá Foundry](https://learn.microsoft.com/azure/foundry/concepts/evaluation-overview)** | Đo lường chất lượng tác nhân quy mô lớn với bộ đánh giá tự động |
| **[Tài liệu Microsoft Foundry](https://learn.microsoft.com/azure/foundry/)** | Tham khảo toàn bộ nền tảng |
| **[Foundry Toolkit - Những điểm mới](https://marketplace.visualstudio.com/items?itemName=ms-windows-ai-studio.windows-ai-studio&ssr=false#version-history)** | Ghi chú phát hành và nhật ký thay đổi tiện ích mở rộng |

### Ý tưởng mở rộng quy trình làm việc này

- **Thêm tác nhân thứ 5** - Một huấn luyện viên phỏng vấn tạo các câu hỏi phỏng vấn có khả năng dựa trên báo cáo khoảng cách
- **Thêm công cụ nền tảng Bing** - Cho phép tác nhân JD tìm kiếm các tin tuyển dụng tương tự để làm phong phú yêu cầu
- **Kết nối với cơ sở dữ liệu sơ yếu lý lịch** - Lấy hồ sơ ứng viên từ cơ sở dữ liệu qua `@tool` tùy chỉnh
- **Thử các mô hình khác nhau** - So sánh chất lượng và độ trễ đầu ra giữa `gpt-4.1` và `gpt-4.1-mini`
- **Đánh giá với Foundry** - Sử dụng tính năng Đánh giá để chấm điểm báo cáo phù hợp với bộ dữ liệu chuẩn

### Đối với người dùng Đường dẫn B: Nâng cấp lên triển khai trên đám mây

Khi bạn sẵn sàng triển khai lên đám mây:
1. Lấy đăng ký Azure ([azure.microsoft.com/free](https://azure.microsoft.com/free/))
2. Hoàn thành [Lab 01, Module 01](../../lab01-single-agent/docs/01-setup.md) (tạo dự án, triển khai mô hình, gán RBAC)
3. Cập nhật `.env` với điểm cuối dự án Foundry và tên triển khai mô hình
4. Tiếp tục từ [Module 06 - Triển khai lên Foundry](06-deploy-to-foundry.md)

---

## Dọn dẹp tài nguyên (tùy chọn)

Nếu bạn muốn xóa các tài nguyên Azure đã tạo trong buổi học này:

### Tùy chọn 1: Xóa nhóm tài nguyên (xóa tất cả)

```powershell
az group delete --name rg-hosted-agents-workshop --yes --no-wait
```

### Tùy chọn 2: Xóa chỉ tác nhân được lưu trữ

1. Mở [ai.azure.com](https://ai.azure.com) → dự án của bạn → **Xây dựng** → **Tác nhân**.
2. Tìm **PersonalCareerCopilot** → bấm **Xóa**.

### Tùy chọn 3: Xóa triển khai mô hình

1. Trong thanh bên Foundry, mở rộng dự án của bạn → **Models**.
2. Nhấp phải triển khai mô hình → **Xóa**.

> **Lưu ý chi phí:** Tác nhân lưu trữ chỉ phát sinh chi phí khi đang chạy. Nếu bạn dừng hoặc xóa tác nhân, sẽ không có phí phát sinh. Triển khai mô hình có thể phát sinh phí nhỏ cho dung lượng được đặt trước - hãy xóa nếu bạn không cần nữa.

---

**Trước đây:** [08 - Khắc phục sự cố](08-troubleshooting.md) · **Trang chủ:** [Lab 02 README](../README.md) · [Trang chủ Workshop](../../../README.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Tuyên bố miễn trừ trách nhiệm**:
Tài liệu này đã được dịch bằng dịch vụ dịch thuật AI [Co-op Translator](https://github.com/Azure/co-op-translator). Mặc dù chúng tôi cố gắng đảm bảo độ chính xác, xin lưu ý rằng bản dịch tự động có thể chứa lỗi hoặc sai sót. Tài liệu gốc bằng ngôn ngữ gốc nên được coi là nguồn tin chính thức. Đối với thông tin quan trọng, nên sử dụng dịch vụ dịch thuật chuyên nghiệp bởi con người. Chúng tôi không chịu trách nhiệm về bất kỳ hiểu lầm hoặc giải thích sai nào phát sinh từ việc sử dụng bản dịch này.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->