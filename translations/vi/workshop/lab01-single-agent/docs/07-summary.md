# Mô-đun 7 - Tóm tắt & Các bước tiếp theo

⏱️ ~5 phút

**Chúc mừng!** Bạn đã xây dựng, kiểm thử và (nếu đang theo Lộ trình A) triển khai một tác tử AI được lưu trữ bằng Microsoft Foundry và Foundry Toolkit cho VS Code.

---

## Bạn đã xây dựng gì

Một **"Giải thích như thể tôi là lãnh đạo cấp cao"** tác tử có thể:
- Nhận báo cáo sự cố kỹ thuật hoặc thông tin cập nhật hoạt động qua HTTP (`POST /responses`)
- Chuyển chúng thành bản tóm tắt dễ hiểu dành cho lãnh đạo
- Tuân theo định dạng đầu ra có cấu trúc (Điều gì đã xảy ra / Tác động đến doanh nghiệp / Bước tiếp theo)
- Từ chối các yêu cầu ngoài chủ đề và những nỗ lực chèn lời nhắc
- Chạy dưới dạng tác tử được lưu trữ trong vùng chứa trên Microsoft Foundry Agent Service

---

## Các khái niệm chính đã học

| Khái niệm | Bạn đã thực hành gì |
|---------|-------------------|
| **Kiến trúc Agent Framework** | `FoundryChatClient` → `Agent` → `ResponsesHostServer` pipeline |
| **Vòng đời Hosted Agent** | Khởi tạo khung → Cấu hình → Kiểm thử cục bộ → Triển khai → Xác minh |
| **Kỹ thuật xây dựng lời nhắc hệ thống** | Vai trò, đối tượng, định dạng đầu ra, quy tắc, ràng buộc an toàn và ví dụ |
| **Khác biệt giữa cục bộ và được lưu trữ** | Danh tính (thông tin xác thực cá nhân so với danh tính được quản lý), điểm cuối, đường dẫn mạng |
| **Ranh giới an toàn** | Phòng vệ trước hành vi chèn lời nhắc, tuân thủ vai trò, xử lý linh hoạt các trường hợp ngoại lệ |
| **Quy trình làm việc với Foundry Toolkit** | Tạo dự án, triển khai mô hình, khởi tạo khung tác tử, Agent Inspector, triển khai chỉ với một cú nhấp |

---

## Bạn đã hoàn thành

### Lộ trình A (Gói đăng ký Foundry)

- [x] Thiết lập Foundry Toolkit và tạo dự án Foundry có mô hình đã triển khai
- [x] Khởi tạo khung cho tác tử được lưu trữ với cấu trúc dự án tự động tạo
- [x] Soạn hướng dẫn có cấu trúc cho tác tử, kèm quy tắc an toàn
- [x] Kiểm thử cục bộ với 3 tình huống chức năng (Agent Inspector)
- [x] Triển khai lên Foundry Agent Service (được đóng gói trong vùng chứa)
- [x] Xác minh trên môi trường thử nghiệm đám mây với 4 trường hợp ngoại lệ/kiểm thử an toàn

### Lộ trình B (Foundry Local)

- [x] Thiết lập Foundry Toolkit với điểm cuối mô hình cục bộ
- [x] Khởi tạo khung cho dự án tác tử được lưu trữ
- [x] Soạn hướng dẫn có cấu trúc cho tác tử, kèm quy tắc an toàn
- [x] Kiểm thử cục bộ với 3 tình huống chức năng
- [x] Xác thực hành vi của tác tử mà không cần tài nguyên đám mây

---

## Các bước tiếp theo

### Tiếp tục học

| Tài nguyên | Mô tả |
|----------|-------------|
| **[Bài thực hành 02 - Điều phối nhiều tác tử](../../lab02-multi-agent/docs/README.md)** | Xây dựng quy trình gồm 4 tác tử (Sơ yếu lý lịch → Đánh giá mức độ phù hợp với công việc) bằng các mẫu điều phối |
| **[Thêm công cụ vào tác tử](https://learn.microsoft.com/azure/foundry/agents/concepts/tool-catalog)** | Kết nối API, cơ sở dữ liệu hoặc hàm tùy chỉnh qua Tool Catalog |
| **[Thêm kiến thức (RAG)](https://learn.microsoft.com/azure/foundry/agents/concepts/what-is-foundry-iq)** | Bổ sung thông tin nền cho tác tử bằng tài liệu, kho vectơ hoặc tìm kiếm Bing |
| **[Tài liệu Microsoft Foundry](https://learn.microsoft.com/azure/foundry/)** | Tài liệu tham khảo đầy đủ về nền tảng |
| **[Tài liệu tham khảo Agent Framework SDK](https://learn.microsoft.com/agent-framework/)** | Tài liệu API cho `agent-framework` gói |
| **[Foundry Toolkit - Có gì mới](https://marketplace.visualstudio.com/items?itemName=ms-windows-ai-studio.windows-ai-studio&ssr=false#version-history)** | Ghi chú phát hành và nhật ký thay đổi của phần mở rộng |

### Ý tưởng mở rộng tác tử của bạn

- **Thêm công cụ ngày tháng** - Cho phép tác tử bổ sung ngữ cảnh “tính đến hôm nay” vào bản tóm tắt
- **Kết nối với cơ sở dữ liệu sự cố** - Lấy thông tin sự cố thực tế thông qua một hàm công cụ
- **Thêm công cụ cung cấp thông tin nền từ Bing** - Cho phép tác tử tra cứu tin tức mới nhất để bổ sung ngữ cảnh
- **Thử các mô hình khác nhau** - So sánh `gpt-4.1` với `gpt-4.1-mini` chất lượng đầu ra
- **Đánh giá bằng Foundry** - Dùng tính năng Evaluations để đo lường chất lượng tác tử ở quy mô lớn

### Dành cho người dùng Lộ trình B: Nâng cấp lên triển khai đám mây

Khi sẵn sàng triển khai lên đám mây:
1. Tạo gói đăng ký Azure ([azure.microsoft.com/miễn phí](https://azure.microsoft.com/free/))
2. Hoàn thành [Mô-đun 01, Thiết lập](01-setup.md#step-2-set-up-based-on-your-access) (tạo dự án, triển khai mô hình, gán RBAC)
3. Cập nhật `.env` bằng điểm cuối dự án Foundry và tên triển khai mô hình
4. Tiếp tục từ [Mô-đun 05 - Triển khai lên Foundry](05-deploy-to-foundry.md)

---

## Dọn dẹp tài nguyên (không bắt buộc)

Nếu muốn xóa các tài nguyên Azure đã tạo trong buổi thực hành này:

### Tùy chọn 1: Xóa nhóm tài nguyên (xóa mọi thứ)

```bash
az group delete --name rg-hosted-agents-workshop --yes --no-wait
```

### Tùy chọn 2: Chỉ xóa tác tử được lưu trữ

1. Mở [ai.azure.com](https://ai.azure.com) → dự án của bạn → **Xây dựng** → **Tác tử**.
2. Nhấp vào tác tử của bạn → nhấp **Xóa**.

### Tùy chọn 3: Xóa triển khai mô hình

1. Trong thanh bên của Foundry, mở rộng dự án của bạn → **Mô hình**.
2. Nhấp chuột phải vào triển khai mô hình → **Xóa**.

> **Lưu ý về chi phí:** Tác tử được lưu trữ chỉ phát sinh chi phí khi đang chạy. Nếu bạn dừng hoặc xóa tác tử, sẽ không có phí định kỳ. Triển khai mô hình có thể phát sinh một khoản phí nhỏ cho dung lượng được đặt trước — hãy xóa triển khai nếu bạn không còn cần dùng.

---

**Trước:** [06 - Xác minh trong Playground](06-verify-in-playground.md) · **Tiếp:** [08 - Khắc phục sự cố (Tài liệu tham khảo) →](08-troubleshooting.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Tuyên bố miễn trừ trách nhiệm**:
Tài liệu này đã được dịch bằng dịch vụ dịch thuật AI [Co-op Translator](https://github.com/Azure/co-op-translator). Mặc dù chúng tôi cố gắng đảm bảo độ chính xác, xin lưu ý rằng bản dịch tự động có thể chứa lỗi hoặc sai sót. Tài liệu gốc bằng ngôn ngữ gốc nên được coi là nguồn tin chính thức. Đối với thông tin quan trọng, nên sử dụng dịch vụ dịch thuật chuyên nghiệp bởi con người. Chúng tôi không chịu trách nhiệm về bất kỳ hiểu lầm hoặc giải thích sai nào phát sinh từ việc sử dụng bản dịch này.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->