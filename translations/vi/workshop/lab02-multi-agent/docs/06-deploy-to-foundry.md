# Mô-đun 6 - Triển khai lên Foundry Agent Service

⏱️ ~10 phút

Trong mô-đun này, bạn triển khai quy trình làm việc đa tác tử đã kiểm thử cục bộ lên [Microsoft Foundry](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) dưới dạng một **tác tử được lưu trữ**. Quy trình triển khai tạo một image Docker, đẩy image đó lên [Azure Container Registry (ACR)](https://learn.microsoft.com/azure/container-registry/container-registry-intro)và tạo một phiên bản tác tử được lưu trữ trong [Foundry Agent Service](https://learn.microsoft.com/azure/foundry/agents/how-to/publish-agent).

> **Điểm khác biệt chính so với Lab 01:** Quy trình triển khai giống hệt nhau. Foundry xem quy trình làm việc đa tác tử của bạn như một tác tử được lưu trữ duy nhất - độ phức tạp nằm bên trong container, nhưng quy trình triển khai vẫn như nhau `/responses` endpoint.

### Quy trình triển khai

```mermaid
flowchart LR
    A[VS Code: Deploy Hosted Agent] --> B[Docker build & push to ACR]
    B --> C[Foundry Agent Service: Create hosted agent version]
    C --> D[Hosted agent container starts in Foundry]
    D --> E[WorkflowBuilder runs 4 agents sequentially inside container]
    E --> F[Agent responds to /responses requests]
```

---

## Kiểm tra điều kiện tiên quyết

Trước khi triển khai, hãy xác minh từng mục dưới đây:

1. **Tác tử vượt qua các bài kiểm thử nhanh cục bộ:**
   - Bạn đã hoàn thành cả hai bài kiểm thử nhanh trong [Mô-đun 5](05-test-locally.md) và quy trình làm việc đã tạo ra đầu ra đầy đủ, có các thẻ khoảng trống và URL Microsoft Learn.

2. **Bạn có vai trò [Foundry User](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) để triển khai** (tối thiểu, bạn cần vai trò **Foundry Project Manager** ở phạm vi dự án):

   > **Lưu ý:** Các vai trò RBAC của Foundry gần đây đã được đổi tên - **Foundry User**, **Foundry Owner**, và **Foundry Project Manager** trước đây có tên lần lượt là Azure AI User, Azure AI Owner và Azure AI Project Manager. ID vai trò và quyền không thay đổi.

   - Xác minh trong [Azure Portal](https://portal.azure.com) → tài nguyên **dự án** Foundry của bạn → **Access control (IAM)** → **Role assignments** → xác nhận rằng **Foundry User** (hoặc vai trò cao hơn) được liệt kê cho tài khoản của bạn.

3. **Bạn đã đăng nhập Azure trong VS Code:**
   - Kiểm tra biểu tượng Tài khoản ở góc dưới bên trái của VS Code. Tên tài khoản của bạn sẽ hiển thị.

4. **`agent.yaml` có các giá trị chính xác:**
   - Mở `PersonalCareerCopilot/agent.yaml` và xác minh:
     ```yaml
     environment_variables:
       - name: AZURE_AI_MODEL_DEPLOYMENT_NAME
         value: ${AZURE_AI_MODEL_DEPLOYMENT_NAME}
     ```
   - `FOUNDRY_PROJECT_ENDPOINT` là **không** được liệt kê ở đây - Foundry chèn giá trị này trong thời gian chạy. Chỉ `AZURE_AI_MODEL_DEPLOYMENT_NAME` cần được khai báo.

5. **`requirements.txt` có các phiên bản chính xác:**
   ```
   agent-framework-foundry
   agent-framework-foundry-hosting
   mcp<2,>=1.24.0
   debugpy
   ```

---

## Bước 1: Bắt đầu triển khai

### Tùy chọn A: Triển khai từ Agent Inspector (được khuyến nghị)

Nếu tác tử đang chạy bằng F5 và Agent Inspector đang mở:

1. Nhìn vào **góc trên bên phải** của bảng Agent Inspector.
2. Nhấp vào nút **Deploy** (biểu tượng đám mây có mũi tên hướng lên ↑) (biểu tượng đám mây có mũi tên hướng lên).
3. Trình hướng dẫn triển khai sẽ mở ra.

![Góc trên bên phải của Agent Inspector hiển thị nút Deploy (biểu tượng đám mây)](../../../../../translated_images/vi/06-agent-inspector-deploy-button.cc0ac20f5b1a31b8.webp)

### Tùy chọn B: Triển khai từ Command Palette

1. Nhấn `Ctrl+Shift+P` để mở **Command Palette**.
2. Nhập: **Foundry Toolkit: Deploy Hosted Agent** rồi chọn mục đó.
3. Trình hướng dẫn triển khai sẽ mở ra.

---

## Bước 2: Cấu hình triển khai

### 2.1 Chọn dự án đích

1. Danh sách thả xuống hiển thị các dự án Foundry của bạn.
2. Chọn dự án bạn đã sử dụng trong suốt buổi thực hành (ví dụ: `workshop-agents`).

### 2.2 Chọn tệp tác tử container

1. Bạn sẽ được yêu cầu chọn điểm vào của tác tử.
2. Điều hướng đến `workshop/lab02-multi-agent/PersonalCareerCopilot/` và chọn **`main.py`**.

### 2.3 Cấu hình tài nguyên

| Cài đặt | Giá trị khuyến nghị | Ghi chú |
|---------|------------------|-------|
| **Phương thức triển khai** | **Container** (được khuyến nghị) hoặc **Code** | Container tạo image Docker; Code tải mã nguồn lên dưới dạng tệp ZIP (bản xem trước) |
| **Container Registry** | **ACR mặc định** | Foundry sẽ tạo và quản lý một registry thay bạn |
| **CPU** | `0.5` | Mặc định. Quy trình làm việc đa tác tử không cần thêm CPU vì các lệnh gọi mô hình bị giới hạn bởi I/O |
| **Bộ nhớ** | `1.0Gi` | Mặc định. Tăng lên nếu bạn thêm các công cụ xử lý dữ liệu lớn |

---

## Bước 3: Xác nhận và triển khai

1. Trình hướng dẫn hiển thị bản tóm tắt triển khai.
2. Xem lại rồi nhấp vào **Confirm and Deploy**.
3. Theo dõi tiến trình trong VS Code.

### Điều gì xảy ra trong quá trình triển khai

Theo dõi bảng **Output** của VS Code (chọn danh sách thả xuống "Microsoft Foundry"):

1. **Tạo bản dựng Docker** - Tạo container từ `Dockerfile`
   ```
   Step 1/6 : FROM python:3.12-slim
   Step 2/6 : WORKDIR /app
   ...
   Successfully built abc123def456
   ```

2. **Đẩy Docker lên** - Đẩy image lên ACR (Lần triển khai đầu tiên mất 1-3 phút).

3. **Đăng ký tác tử** - Foundry tạo một tác tử được lưu trữ bằng cách sử dụng `agent.yaml` metadata. Tên tác tử là `PersonalCareerCopilot`.

4. **Khởi động container** - Container khởi động trong cơ sở hạ tầng do Foundry quản lý bằng danh tính do hệ thống quản lý.

> **Lần triển khai đầu tiên mất nhiều thời gian hơn** (Docker đẩy tất cả các lớp). Các lần triển khai sau dùng lại các lớp đã lưu trong bộ nhớ đệm nên nhanh hơn.

### Ghi chú dành riêng cho đa tác tử

- **Cả bốn tác tử đều nằm trong một container.** Foundry chỉ thấy một tác tử được lưu trữ. Đồ thị WorkflowBuilder chạy bên trong.
- **Các lệnh gọi MCP đi ra ngoài.** Container cần truy cập internet để kết nối với `https://learn.microsoft.com/api/mcp`. Cơ sở hạ tầng do Foundry quản lý cung cấp khả năng này theo mặc định.
- **[Managed Identity](https://learn.microsoft.com/azure/foundry/agents/concepts/agent-identity).** Foundry tự động tạo một **danh tính Entra riêng cho từng tác tử** cho mỗi tác tử được lưu trữ tại thời điểm triển khai. Trong môi trường được lưu trữ, `DefaultAzureCredential` được tự động ánh xạ thành danh tính của tác tử này - không cần cấu hình managed identity thủ công.

---

## Bước 4: Xác minh trạng thái triển khai

1. Mở thanh bên **Foundry Toolkit** (nhấp vào biểu tượng Foundry Toolkit trên Activity Bar) (nhấp vào biểu tượng Foundry Toolkit trên Activity Bar).
2. Trong phần dự án của bạn ở **My Resources**, nhấp vào **Agents**, sau đó chọn thẻ **Hosted Agent** .
3. Nhấp vào **PersonalCareerCopilot** (hoặc tên tác tử của bạn).
4. Môi trường chạy thử tác tử **được lưu trữ** mở ở thẻ **Details** . Kiểm tra **Deployment Details** → **Status**:

![Môi trường chạy thử tác tử được lưu trữ mở ở thẻ Details, với Deployment Details cho biết trạng thái tác tử là Running](../../../../../translated_images/vi/06-foundry-sidebar-agent-status.a45994bfb5c21284.webp)

| Trạng thái | Ý nghĩa |
|--------|---------|
| **active** | Tác tử đang chạy và sẵn sàng nhận yêu cầu |
| **creating** | Container đang khởi động (chờ 30–60 giây) |
| **failed** | Container không khởi động được (kiểm tra nhật ký - xem bên dưới) |

> **Lưu ý:** Thẻ **Details** có thể hiển thị các nhãn như "Running" hoặc "Started" trong khi trạng thái API bên dưới sử dụng `active`/`creating`. Cả hai cách hiển thị đều biểu thị cùng một trạng thái.

> **Quá trình khởi động đa tác tử mất nhiều thời gian hơn** so với tác tử đơn vì container tạo 4 phiên bản tác tử khi khởi động. `creating` chờ tối đa 2 phút là bình thường.

---

## Các lỗi triển khai thường gặp và cách khắc phục

### Lỗi 1: Không có quyền - `agents/write`

```
Error: lacks the required data action 
Microsoft.CognitiveServices/accounts/AIServices/agents/write
```

**Cách khắc phục:** Gán vai trò **[Foundry User](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry)** (vai trò (trước đây là **Azure AI User**) ) ở cấp **dự án** . Xem [Mô-đun 8 - Khắc phục sự cố](08-troubleshooting.md) để biết hướng dẫn từng bước.

### Lỗi 2: Docker không chạy

```
Error: Docker build failed / Cannot connect to Docker daemon
```

**Cách khắc phục:**
1. Khởi động Docker Desktop.
2. Chờ đến khi xuất hiện thông báo "Docker Desktop is running".
3. Xác minh: `docker info`
4. **Windows:** Đảm bảo backend WSL 2 được bật trong cài đặt Docker Desktop.
5. Thử lại.

### Lỗi 3: pip install thất bại trong quá trình tạo Docker

```
Error: Could not find a version that satisfies the requirement agent-framework-foundry
```

**Cách khắc phục:** Xác minh rằng `requirements.txt` khớp:
```
agent-framework-foundry
agent-framework-foundry-hosting
mcp<2,>=1.24.0
debugpy
```

Nếu quá trình tạo bản dựng vẫn thất bại, mạng Docker của bạn có thể đang chặn PyPI. Kiểm tra `docker info` cài đặt proxy.

### Lỗi 4: Công cụ MCP không hoạt động trong tác tử được lưu trữ

Nếu Gap Analyzer ngừng tạo URL Microsoft Learn sau khi triển khai:

**Nguyên nhân gốc:** Chính sách mạng có thể chặn HTTPS đi ra từ container.

**Cách khắc phục:**
1. Thông thường, vấn đề này không xảy ra với cấu hình mặc định của Foundry.
2. Nếu gặp phải, hãy kiểm tra xem mạng ảo của dự án Foundry có NSG chặn HTTPS đi ra hay không.
3. Công cụ MCP có các URL dự phòng tích hợp sẵn, vì vậy tác tử vẫn sẽ tạo đầu ra (mà không cần URL trực tiếp).

---

### Điểm kiểm tra

- [ ] Lệnh triển khai hoàn tất mà không có lỗi trong VS Code
- [ ] Tác tử xuất hiện trên thẻ **Hosted Agent** khi bạn nhấp vào **Agents** trong dự án của bạn ở thanh bên Foundry Toolkit
- [ ] Tên tác tử là `PersonalCareerCopilot` (hoặc tên bạn đã chọn)
- [ ] Trạng thái container hiển thị **Started** hoặc **Running**
- [ ] (Nếu có lỗi) Bạn đã xác định lỗi, áp dụng cách khắc phục và triển khai lại thành công

---

**Trước:** [05 - Kiểm thử cục bộ](05-test-locally.md) · **Tiếp theo:** [07 - Xác minh trong Playground →](07-verify-in-playground.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Tuyên bố miễn trừ trách nhiệm**:
Tài liệu này đã được dịch bằng dịch vụ dịch thuật AI [Co-op Translator](https://github.com/Azure/co-op-translator). Mặc dù chúng tôi cố gắng đảm bảo độ chính xác, xin lưu ý rằng bản dịch tự động có thể chứa lỗi hoặc sai sót. Tài liệu gốc bằng ngôn ngữ gốc nên được coi là nguồn tin chính thức. Đối với thông tin quan trọng, nên sử dụng dịch vụ dịch thuật chuyên nghiệp bởi con người. Chúng tôi không chịu trách nhiệm về bất kỳ hiểu lầm hoặc giải thích sai nào phát sinh từ việc sử dụng bản dịch này.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->