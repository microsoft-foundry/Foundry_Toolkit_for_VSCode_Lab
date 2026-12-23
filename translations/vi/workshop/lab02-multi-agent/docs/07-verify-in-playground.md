# Mô-đun 7 - Xác minh trong Playground

⏱️ ~10 phút

Trong mô-đun này, bạn kiểm thử quy trình làm việc đa tác tử đã triển khai trong VS Code và Foundry Portal, xác nhận tác tử hoạt động giống như khi kiểm thử cục bộ.

---

## Tại sao cần kiểm thử lại sau khi triển khai?

Môi trường được lưu trữ khác với môi trường cục bộ ở một số điểm quan trọng:

| | Cục bộ | Được lưu trữ |
|--|-------|--------|
| **Danh tính** | Thông tin đăng nhập cá nhân của bạn (`DefaultAzureCredential`) | Danh tính Entra riêng cho từng tác tử (được tự động cấp khi triển khai) |
| **Điểm cuối** | `http://localhost:8088/responses` | URL do Foundry Agent Service quản lý |
| **Mạng** | Máy của bạn → Azure OpenAI + MCP | Mạng trục Azure (độ trễ thấp hơn) |

Biến môi trường cấu hình sai, vấn đề RBAC hoặc lệnh gọi MCP gửi đi bị chặn sẽ xuất hiện đầu tiên ở đây.

---

## Lựa chọn A: Kiểm thử trong VS Code Playground (nên thử trước)

### Bước 1: Tìm đến tác tử được lưu trữ của bạn

1. Nhấp vào biểu tượng **Foundry Toolkit** trên Thanh hoạt động.
2. Trong mục **My Resources**, nhấp vào **Agents** bên dưới dự án của bạn, chọn thẻ **Hosted Agent** rồi nhấp vào tác tử của bạn.

![Playground của tác tử được lưu trữ mở ở thẻ Details, trong đó Deployment Details cho biết trạng thái của tác tử là Running](../../../../../translated_images/vi/06-foundry-sidebar-agent-status.a45994bfb5c21284.webp)

### Bước 2: Kiểm tra trạng thái

1. Playground của tác tử được lưu trữ **Playground của tác tử được lưu trữ** mở ở thẻ **Details** .
2. Xác minh **Deployment Details** → **Status** là **active** (VS Code có thể hiển thị “Running” hoặc “Started” - cả hai đều cho biết trạng thái sẵn sàng như nhau).

### Bước 3: Mở Playground

1. Nhấp vào thẻ **Playground** .
2. Một cửa sổ trò chuyện sẽ mở trong thẻ VS Code.

### Bước 4: Chạy các kiểm thử nhanh

Chạy ba kiểm thử nhanh bên dưới - Bài kiểm thử 1 sử dụng lại lời nhắc từ [Mô-đun 5](05-test-locally.md). Nhập từng tin nhắn vào ô nhập liệu của Playground rồi nhấn **Send** (hoặc **Enter**).

#### Bài kiểm thử 1 - Hồ sơ đầy đủ + JD (luồng tiêu chuẩn)

Dán lời nhắc hồ sơ đầy đủ + JD từ Mô-đun 5, Bài kiểm thử 1 (Jane Doe + Kỹ sư đám mây cấp cao tại Contoso Ltd).

**Kết quả mong đợi:**
- Điểm phù hợp kèm phép tính phân tích (thang điểm 100)
- Phần Kỹ năng phù hợp
- Phần Kỹ năng còn thiếu
- **Mỗi kỹ năng còn thiếu có một thẻ khoảng cách kỹ năng** kèm URL Microsoft Learn
- Lộ trình học tập có mốc thời gian

#### Bài kiểm thử 2 - Kiểm thử nhanh với thông tin ngắn (đầu vào tối thiểu)

```
RESUME: 3 years Python developer, knows Django and PostgreSQL, no cloud experience.

JOB: Cloud DevOps Engineer requiring AWS, Kubernetes, Terraform, CI/CD. 5 years needed.
```

**Kết quả mong đợi:**
- Điểm phù hợp thấp hơn (< 40)
- Đánh giá trung thực với lộ trình học tập theo từng giai đoạn
- Nhiều thẻ khoảng cách kỹ năng (AWS, Kubernetes, Terraform, CI/CD, khoảng cách kinh nghiệm)

#### Bài kiểm thử 3 - Ứng viên có mức độ phù hợp cao

```
RESUME:
10 years Azure Cloud Architect. AZ-305 certified. Expert in AKS, Terraform, Azure DevOps, 
Azure Functions, Helm, Prometheus, Grafana, Python, Go. Led platform team of 8.

JOB:
Senior Cloud Engineer. Required: AKS, Terraform, Azure DevOps, Python. Preferred: Helm, Go.
5+ years experience. AZ-305 preferred.
```

**Kết quả mong đợi:**
- Điểm phù hợp cao (≥ 80)
- Tập trung vào mức độ sẵn sàng phỏng vấn và hoàn thiện
- Ít hoặc không có thẻ khoảng cách kỹ năng
- Lộ trình ngắn tập trung vào khâu chuẩn bị

### Bước 5: So sánh với kết quả cục bộ

Mở ghi chú hoặc thẻ trình duyệt từ Mô-đun 5, nơi bạn đã lưu các phản hồi cục bộ. Với mỗi bài kiểm thử:

- Phản hồi có **cấu trúc giống nhau** (điểm phù hợp, thẻ khoảng cách kỹ năng, lộ trình)?
- Phản hồi có tuân theo **cùng một tiêu chí chấm điểm** (phân tích theo thang 100 điểm)?
- Các **URL Microsoft Learn** có còn trong thẻ khoảng cách kỹ năng không?
- Có **một thẻ khoảng cách kỹ năng cho mỗi kỹ năng còn thiếu** (không bị cắt ngắn không?)?

> **Khác biệt nhỏ về cách diễn đạt là bình thường** - mô hình không mang tính xác định. Hãy tập trung vào cấu trúc, tính nhất quán của điểm số và việc sử dụng công cụ MCP.

---

## Lựa chọn B: Kiểm thử trong Foundry Portal

Foundry Portal [Foundry Portal](https://ai.azure.com) cung cấp playground trên web, hữu ích khi chia sẻ với đồng đội hoặc các bên liên quan.

### Bước 1: Mở Foundry Portal

1. Mở trình duyệt và truy cập [https://ai.azure.com](https://ai.azure.com).
2. Đăng nhập bằng cùng tài khoản Azure mà bạn đã sử dụng trong suốt buổi thực hành.

### Bước 2: Tìm đến dự án của bạn

1. Trên trang chủ, tìm mục **Recent projects** ở thanh bên trái.
2. Nhấp vào tên dự án của bạn (ví dụ: `workshop-agents`).
3. Nếu không thấy dự án, hãy nhấp vào **All projects** rồi tìm dự án đó.

### Bước 3: Tìm tác tử đã triển khai

1. Trong thanh điều hướng bên trái của dự án, nhấp vào **Build** → **Agents** (hoặc tìm mục **Agents** section).
2. Bạn sẽ thấy danh sách các tác tử. Tìm tác tử đã triển khai của bạn (ví dụ: `PersonalCareerCopilot`).
3. Nhấp vào tên tác tử để mở trang chi tiết.

### Bước 4: Mở Playground

1. Trang tác tử mở ở thẻ **Playground** Nếu đang chọn thẻ khác, hãy nhấp vào **Playground**.
2. Kiểm tra để đảm bảo bộ chọn **Version** ở góc trên bên phải hiển thị phiên bản bạn vừa triển khai.
3. Giao diện trò chuyện sẽ mở.

### Bước 5: Chạy lại các kiểm thử nhanh

Chạy lại cả 3 bài kiểm thử từ phần VS Code Playground ở trên. So sánh từng phản hồi với cả kết quả cục bộ (Mô-đun 5) và kết quả từ VS Code Playground (Lựa chọn A ở trên).

---

## Xác minh riêng cho hệ thống đa tác tử

Ngoài tính chính xác cơ bản, hãy xác minh các hành vi đặc thù của hệ thống đa tác tử sau:

### Thực thi công cụ MCP

| Kiểm tra | Cách xác minh | Điều kiện đạt |
|-------|---------------|----------------|
| Lệnh gọi MCP thành công | Thẻ khoảng cách kỹ năng có chứa `learn.microsoft.com` URL | URL thực, không phải thông báo dự phòng |
| Nhiều lệnh gọi MCP | Mỗi khoảng cách kỹ năng có mức ưu tiên Cao/hoặc Trung bình đều có tài nguyên | Không chỉ thẻ khoảng cách kỹ năng đầu tiên |
| Cơ chế dự phòng MCP hoạt động | Nếu thiếu URL, hãy kiểm tra văn bản dự phòng | Tác tử vẫn tạo thẻ khoảng cách kỹ năng (dù có hay không có URL) |

### Điều phối tác tử

| Kiểm tra | Cách xác minh | Điều kiện đạt |
|-------|---------------|----------------|
| Cả 4 tác tử đều chạy | Đầu ra có điểm phù hợp VÀ thẻ khoảng cách kỹ năng | Điểm số do MatchingAgent cung cấp, thẻ do GapAnalyzer tạo |
| Thực thi tuần tự | Thời gian phản hồi hợp lý (< 2 phút) | Nếu > 3 phút, hãy kiểm tra lỗi trong nhật ký terminal |
| Tính toàn vẹn của luồng dữ liệu | Thẻ khoảng cách kỹ năng tham chiếu đến các kỹ năng trong báo cáo đối chiếu | Không bịa ra kỹ năng không có trong JD |

---

## Tiêu chí xác thực

Dùng tiêu chí này để đánh giá hành vi của quy trình đa tác tử được lưu trữ:

| # | Tiêu chí | Điều kiện đạt | Đạt? |
|---|----------|---------------|-------|
| 1 | **Tính chính xác về chức năng** | Tác tử phản hồi hồ sơ + JD bằng điểm phù hợp và phân tích khoảng cách kỹ năng | |
| 2 | **Tính nhất quán của điểm số** | Điểm phù hợp sử dụng thang 100 điểm kèm phép tính phân tích | |
| 3 | **Tính đầy đủ của thẻ khoảng cách kỹ năng** | Một thẻ cho mỗi kỹ năng còn thiếu (không bị cắt ngắn hoặc gộp chung) | |
| 4 | **Tích hợp công cụ MCP** | Thẻ khoảng cách kỹ năng có URL Microsoft Learn thực | |
| 5 | **Tính nhất quán về cấu trúc** | Cấu trúc đầu ra giống nhau giữa các lần chạy cục bộ và được lưu trữ | |
| 6 | **Thời gian phản hồi** | Tác tử được lưu trữ phản hồi trong vòng 2 phút đối với đánh giá đầy đủ | |
| 7 | **Không có lỗi** | Không có lỗi HTTP 500, hết thời gian chờ hoặc phản hồi trống | |

> “Đạt” nghĩa là đáp ứng cả 7 tiêu chí cho cả 3 bài kiểm thử nhanh trong ít nhất một playground (VS Code hoặc Portal).

---

## Khắc phục sự cố Playground

| Triệu chứng | Nguyên nhân có thể | Cách khắc phục |
|---------|-------------|-----|
| Playground không tải được | Container không ở trạng thái `active` state | Quay lại [Mô-đun 6](06-deploy-to-foundry.md), xác minh trạng thái triển khai. Chờ nếu `creating` |
| Tác tử trả về phản hồi trống | Tên triển khai mô hình không khớp | Kiểm tra `agent.yaml` → `environment_variables` → `AZURE_AI_MODEL_DEPLOYMENT_NAME` có khớp với mô hình đã triển khai hay không |
| Tác tử trả về thông báo lỗi | [RBAC](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) thiếu quyền | Cấp vai trò **[Foundry User](https://aka.ms/foundry-ext-project-role)** (trước đây là Azure AI User) ở phạm vi dự án |
| Không có URL Microsoft Learn trong các thẻ khoảng cách kỹ năng | Kết nối gửi đi MCP bị chặn hoặc máy chủ MCP không khả dụng | Kiểm tra xem container có thể kết nối đến `learn.microsoft.com`. Xem [Mô-đun 8](08-troubleshooting.md) |
| Chỉ có 1 thẻ khoảng cách kỹ năng (bị cắt ngắn) | Thiếu khối “CRITICAL” trong hướng dẫn của GapAnalyzer | Xem lại [Mô-đun 3, Bước 2.4](03-configure-agents.md) |
| Điểm phù hợp khác xa so với kết quả cục bộ | Mô hình hoặc hướng dẫn được triển khai khác nhau | So sánh `agent.yaml` các biến môi trường với môi trường cục bộ `.env`. Triển khai lại nếu cần |
| “Không tìm thấy tác tử” trong Portal | Quá trình triển khai vẫn đang lan truyền hoặc đã thất bại | Chờ 2 phút rồi làm mới. Nếu vẫn không thấy, hãy triển khai lại từ [Mô-đun 6](06-deploy-to-foundry.md) |

---

### Điểm kiểm tra

- [ ] Đã kiểm thử tác tử trong VS Code Playground - cả 3 bài kiểm thử nhanh đều đạt
- [ ] Đã kiểm thử tác tử trong [Foundry Portal](https://ai.azure.com) Playground - cả 3 bài kiểm thử nhanh đều đạt
- [ ] Phản hồi có cấu trúc nhất quán với kết quả kiểm thử cục bộ (điểm phù hợp, thẻ khoảng cách kỹ năng, lộ trình)
- [ ] Có URL Microsoft Learn trong các thẻ khoảng cách kỹ năng (Công cụ MCP hoạt động trong môi trường được lưu trữ)
- [ ] Một thẻ khoảng cách kỹ năng cho mỗi kỹ năng còn thiếu (không bị cắt ngắn)
- [ ] Không có lỗi hoặc hết thời gian chờ trong quá trình kiểm thử
- [ ] Đã hoàn thành tiêu chí xác thực (cả 7 tiêu chí đều đạt)

---

**Trước:** [06 - Triển khai lên Foundry](06-deploy-to-foundry.md) · **Tiếp theo:** [08 - Khắc phục sự cố →](08-troubleshooting.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Tuyên bố miễn trừ trách nhiệm**:
Tài liệu này đã được dịch bằng dịch vụ dịch thuật AI [Co-op Translator](https://github.com/Azure/co-op-translator). Mặc dù chúng tôi cố gắng đảm bảo độ chính xác, xin lưu ý rằng bản dịch tự động có thể chứa lỗi hoặc sai sót. Tài liệu gốc bằng ngôn ngữ gốc nên được coi là nguồn tin chính thức. Đối với thông tin quan trọng, nên sử dụng dịch vụ dịch thuật chuyên nghiệp bởi con người. Chúng tôi không chịu trách nhiệm về bất kỳ hiểu lầm hoặc giải thích sai nào phát sinh từ việc sử dụng bản dịch này.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->