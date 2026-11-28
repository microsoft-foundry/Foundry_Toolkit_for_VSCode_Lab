# Mô-đun 8 - Xử lý sự cố

Mô-đun này là hướng dẫn tham khảo cho các sự cố phổ biến. Đánh dấu nó và quay lại khi có sự cố xảy ra.

---

## 1. Lỗi quyền truy cập

### 1.1 `agents/write` bị từ chối quyền

```
Error: lacks the required data action 
Microsoft.CognitiveServices/accounts/AIServices/agents/write
```

**Nguyên nhân chính:** Thiếu vai trò `Azure AI User` ở cấp độ **dự án**. Đây là lỗi thường gặp số 1 trong hội thảo.

**Cách khắc phục:**
1. Mở [portal.azure.com](https://portal.azure.com).
2. Tìm kiếm tên **dự án** Foundry của bạn → bấm kết quả có loại **"Microsoft Foundry project"** (KHÔNG phải tài khoản cha).
3. **Kiểm soát truy cập (IAM)** → **+ Thêm** → **Thêm vai trò**.
4. Vai trò: **Người dùng Azure AI** → Tiếp theo.
5. Thành viên: Chọn bạn → Xem lại + gán → Xem lại + gán.
6. **Chờ 1–2 phút** → thử lại.

> **Tại sao Owner/Contributor không đủ:** Những vai trò này chỉ cấp quyền thực hiện *quản lý*. Các thao tác của tác nhân cần quyền `agents/write` *data action*, chỉ có trong `Azure AI User`, `Azure AI Developer`, hoặc `Azure AI Owner`. Xem [tài liệu RBAC Foundry](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry).

### 1.2 `AuthorizationFailed` trong quá trình cấp phép

**Cách khắc phục:** Yêu cầu admin của bạn gán **Contributor** trên nhóm tài nguyên, hoặc để họ tạo dự án cho bạn và cấp quyền **Người dùng Azure AI** cho bạn trên đó.

### 1.3 `SubscriptionNotRegistered`

```bash
az provider register --namespace Microsoft.CognitiveServices
az provider show --namespace Microsoft.CognitiveServices --query "registrationState"
# Wait until: "Registered"
```

---

## 2. Lỗi Docker

> Docker là **tuỳ chọn**. Những lỗi này chỉ áp dụng nếu Docker Desktop được cài và tiện ích mở rộng cố gắng build cục bộ.

### 2.1 Docker daemon không chạy

**Cách khắc phục:** Khởi động Docker Desktop → đợi trạng thái "running" → xác nhận bằng `docker info` → thử lại.

### 2.2 Build thất bại với lỗi phụ thuộc

**Cách khắc phục:** Xác minh chính tả `requirements.txt`, thử trên máy cục bộ trước: `pip install -r requirements.txt`.

### 2.3 Không phù hợp nền tảng (Apple Silicon)

```bash
docker build --platform linux/amd64 -t myagent:v1 .
```

---

## 3. Lỗi xác thực

### 3.1 `DefaultAzureCredential` thất bại

**Cách khắc phục (thử theo thứ tự):**
1. `az login` (xác thực lại)
2. `az account set --subscription "<id>"` (đăng ký chính xác)
3. VS Code → Tài khoản → Đăng xuất → Đăng nhập lại
4. Xác minh: `az account get-access-token --resource https://cognitiveservices.azure.com`

### 3.2 Token hoạt động trên máy cục bộ nhưng không trên máy chủ

**Mong đợi:** Tác nhân được host sử dụng nhận dạng được quản lý hệ thống, không dùng thông tin xác thực cá nhân của bạn. Nếu tác nhân được host gặp lỗi xác thực:
- Xác minh `AZURE_AI_MODEL_DEPLOYMENT_NAME` trong `agent.yaml` trỏ tới tên triển khai mô hình của bạn (`FOUNDRY_PROJECT_ENDPOINT` do Foundry chèn lúc chạy - không khai báo trong `agent.yaml`)
- Kiểm tra nhận dạng được quản lý của dự án có quyền truy cập mô hình

---

## 4. Lỗi mô hình

### 4.1 Không tìm thấy triển khai mô hình

**Cách khắc phục:** Tên là **phân biệt chữ hoa chữ thường**. So sánh `.env` → `AZURE_AI_MODEL_DEPLOYMENT_NAME` với tên chính xác trong thanh bên Foundry → Models.

### 4.2 Kết quả mô hình không mong đợi

**Sửa:** Xem lại `AGENT_INSTRUCTIONS` trong `main.py` (có bị cắt bớt không?). Thử một mô hình khác (`gpt-4.1` so với `gpt-4.1-mini`).

---

## 5. Lỗi triển khai

### 5.1 Kéo ACR không được cấp quyền

**Sửa:** Azure Portal → Container Registry → Access control (IAM) → Thêm vai trò **AcrPull** cho Managed Identity của dự án Foundry.

### 5.2 Agent không khởi động được (vẫn ở trạng thái "Pending" hoặc "Failed")

Kiểm tra nhật ký container ở thanh bên. Các nguyên nhân phổ biến:

| Thông báo nhật ký | Cách sửa |
|-------------|-----|
| `ModuleNotFoundError` | Thêm gói còn thiếu vào `requirements.txt`, triển khai lại |
| `ValueError: Missing required environment variables` | Xác nhận `AZURE_AI_MODEL_DEPLOYMENT_NAME` đã khai báo trong `agent.yaml` dưới `environment_variables` và có giá trị, sau đó triển khai lại. `FOUNDRY_PROJECT_ENDPOINT` được Foundry chèn vào thời gian chạy |
| `Address already in use` | Đảm bảo chỉ có một tiến trình liên kết với cổng 8088 |

### 5.3 Triển khai bị hết thời gian chờ

**Sửa:** Kiểm tra kết nối internet. Lần đầu triển khai sẽ đẩy >100MB. Sử dụng proxy? Cấu hình proxy trong Docker Desktop.

---

## 6. Đường dẫn B - Foundry Local

### 6.1 Foundry Local không khởi động được

| Vấn đề | Cách sửa |
|-------|-----|
| `foundry: command not found` | Cài lại: `winget install Microsoft.FoundryLocal` |
| Tài nguyên không đủ | Foundry Local cần ~4GB RAM trống. Đóng các ứng dụng khác. |
| Tải mô hình thất bại | Kiểm tra dung lượng đĩa (mô hình từ 2–8 GB). Thử lại: `foundry local models pull <name>` |

### 6.2 Lỗi mô hình Foundry Local

| Vấn đề | Cách sửa |
|-------|-----|
| Phản hồi chậm | Điều bình thường - mô hình cục bộ chạy trên CPU trừ khi bạn có GPU. Hãy kiên nhẫn. |
| Kết quả chất lượng kém | Thử dùng mô hình lớn hơn nếu phần cứng cho phép. `phi-4-mini` là sự cân bằng tốt. |
| Từ chối kết nối | Xác nhận Foundry Local đang chạy: `foundry local status`. Khởi động lại nếu cần. |

---

## 7. Tham khảo nhanh: vai trò RBAC

| Vai trò | Phạm vi | Cấp quyền |
|------|-------|--------|
| **Azure AI User** | Dự án | Các hành động dữ liệu: `agents/write`, `agents/read` |
| **Azure AI Developer** | Dự án/Tài khoản | Các hành động dữ liệu + tạo dự án |
| **Azure AI Owner** | Tài khoản | Truy cập đầy đủ + quản lý vai trò |
| **Contributor** | Subscription/RG | Chỉ hành động quản lý (**không** có hành động dữ liệu) |
| **Owner** | Subscription/RG | Hành động quản lý + phân quyền vai trò (**không** có hành động dữ liệu) |

---

## 8. Danh sách kiểm tra hoàn thành workshop

| # | Mục | Module |
|---|------|--------|
| 1 | Cài đặt và xác minh các điều kiện tiên quyết | [00](00-prerequisites.md) |
| 2 | Cài đặt tiện ích Foundry Toolkit, kết nối dự án (hoặc cấu hình Đường dẫn B) | [01](01-setup.md) |
| 3 | Khung agent được lưu trữ | [02](02-create-hosted-agent.md) |
| 4 | `.env` được cấu hình, hướng dẫn đã viết, các phụ thuộc đã được cài đặt | [03](03-configure-and-code.md) |
| 5 | Agent đã được kiểm tra cục bộ - 3 kịch bản chức năng vượt qua | [04](04-test-locally.md) |
| 6 | Triển khai lên Foundry (chỉ Đường dẫn A) | [05](05-deploy-to-foundry.md) |
| 7 | Các bài kiểm tra tình huống biên/an toàn vượt qua trên đám mây (chỉ Đường dẫn A) | [06](06-verify-in-playground.md) |
| 8 | Tóm tắt đã được xem xét, các bước tiếp theo được xác định | [07](07-summary.md) |

---

**Trước:** [07 - Tóm tắt](07-summary.md) · **Trang chủ:** [Workshop README](../../../README.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Tuyên bố miễn trừ trách nhiệm**:
Tài liệu này đã được dịch bằng dịch vụ dịch thuật AI [Co-op Translator](https://github.com/Azure/co-op-translator). Mặc dù chúng tôi cố gắng đảm bảo độ chính xác, xin lưu ý rằng bản dịch tự động có thể chứa lỗi hoặc sai sót. Tài liệu gốc bằng ngôn ngữ gốc nên được coi là nguồn tin chính thức. Đối với thông tin quan trọng, nên sử dụng dịch vụ dịch thuật chuyên nghiệp bởi con người. Chúng tôi không chịu trách nhiệm về bất kỳ hiểu lầm hoặc giải thích sai nào phát sinh từ việc sử dụng bản dịch này.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->