# Thiết lập: Tiện ích mở rộng, Dự án & Mô hình

⏱️ ~15 phút

Trong mô-đun này, bạn cài đặt và xác minh tiện ích mở rộng Foundry Toolkit, tạo (hoặc kết nối với) một dự án Foundry, rồi triển khai mô hình mà tác tử của bạn sẽ sử dụng.

## Bước 1: Cài đặt Foundry Toolkit

**Foundry Toolkit for VS Code** là tiện ích mở rộng chính cho hội thảo này. Tiện ích cung cấp tính năng tạo dự án, triển khai mô hình, tạo khung tác tử, kiểm thử cục bộ (Agent Inspector), và triển khai lên đám mây — tất cả đều từ VS Code.

1. Mở VS Code rồi nhấn `Ctrl+Shift+X` để mở **bảng** Extensions.
2. Tìm kiếm **Foundry Toolkit**.
3. Cài đặt **Foundry Toolkit for VS Code** (Nhà phát hành: Microsoft, ID: `ms-windows-ai-studio.windows-ai-studio`).
4. Sau khi cài đặt, biểu tượng **Foundry Toolkit** sẽ xuất hiện trên Thanh hoạt động (thanh bên trái).

> *Lưu ý: Ở các phiên bản tiện ích mở rộng cũ, Thanh hoạt động có thể hiển thị “AI TOOLKIT”. Chức năng vẫn giống hệt nhau.*

![Biểu tượng Foundry Toolkit được chọn trên Thanh hoạt động của VS Code, thanh bên hiển thị My Resources (dự án cùng với Models, Agents, Tools, Knowledge và Evaluations) và Developer Tools](../../../../../translated_images/vi/01-foundry-sidebar-view.38c79ec78b053df4.webp)

## Bước 2: Thiết lập tùy theo quyền truy cập của bạn

> **Chọn lộ trình:** Mở rộng phần bên dưới phù hợp với thiết lập của bạn. Bạn chỉ cần hoàn thành **một** lộ trình.

<details>
<summary><strong>🅰️ Lộ trình A - Azure cloud (yêu cầu đăng ký Azure)</strong></summary>

### Azure CLI

1. Cài đặt từ [learn.microsoft.com/cli/azure/install-azure-cli](https://learn.microsoft.com/cli/azure/install-azure-cli).
2. Xác minh: `az --version` (dự kiến phiên bản 2.80.0 trở lên).
3. Đăng nhập: `az login`

### Tùy chọn xác thực

Microsoft Agent Framework [Microsoft Agent Framework](https://learn.microsoft.com/agent-framework/overview/) sử dụng [`DefaultAzureCredential`](https://learn.microsoft.com/azure/developer/python/sdk/authentication/credential-chains#defaultazurecredential-overview) cơ chế này thử nhiều phương thức xác thực theo thứ tự. Hãy chọn phương thức phù hợp với môi trường của bạn:

#### Tùy chọn 1: Tài khoản VS Code (được khuyến nghị cho hội thảo)
1. Nhấp vào biểu tượng **Accounts** biểu tượng (hình bóng người) ở góc dưới bên trái của VS Code.
2. Chọn **Sign in to use Microsoft Foundry** (hoặc **Sign in with Azure**).
3. Trình duyệt sẽ mở — đăng nhập bằng tài khoản Azure có quyền truy cập vào đăng ký của bạn.
4. Quay lại VS Code. Bạn sẽ thấy tên tài khoản ở góc dưới bên trái.

#### Tùy chọn 2: Azure CLI
```bash
az login
az account set --subscription "<your-subscription-id>"
```

#### Tùy chọn 3: Service Principal (Doanh nghiệp/CI)
Đối với môi trường bị giới hạn hoặc CI/CD, hãy đặt các biến môi trường này trong `.env` tệp:
```env
AZURE_TENANT_ID=<your-tenant-id>
AZURE_CLIENT_ID=<your-client-id>
AZURE_CLIENT_SECRET=<your-client-secret>
```

> **Cách `DefaultAzureCredential` hoạt động:** Cơ chế này thử các biến môi trường trước, rồi đến danh tính được quản lý, đăng nhập VS Code, sau đó Azure CLI — và sử dụng phương thức thành công đầu tiên. Xem [tài liệu về chuỗi thông tin xác thực](https://learn.microsoft.com/azure/developer/python/sdk/authentication/credential-chains#defaultazurecredential-overview).

### Azure Developer CLI (azd)

1. Cài đặt: `winget install microsoft.azd` (Windows) hoặc xem [tài liệu cài đặt](https://learn.microsoft.com/azure/developer/azure-developer-cli/install-azd).
2. Xác minh: `azd version`
3. Đăng nhập: `azd auth login`

### Docker Desktop (không bắt buộc)

Docker chỉ cần thiết nếu bạn muốn tạo vùng chứa cục bộ. Tiện ích mở rộng Foundry sẽ tự động xử lý việc tạo trong quá trình triển khai.

1. Cài đặt từ [docs.docker.com/get-docker](https://docs.docker.com/get-docker/).
2. Xác minh: `docker info`

### Đăng ký Azure & RBAC

1. Đăng nhập tại [portal.azure.com](https://portal.azure.com).
2. Đi đến **Subscriptions** và xác nhận có ít nhất một mục ở trạng thái **Active**.
3. Ghi lại **Subscription ID** — bạn sẽ cần mã này trong Mô-đun 01.

![Ngăn Subscriptions trong Azure Portal hiển thị một đăng ký đang hoạt động cùng Subscription ID](../../../../../translated_images/vi/00-azure-portal-subscriptions.062ae2c370326bac.webp)

#### Bảng tình huống RBAC

[Tác tử được lưu trữ](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) việc triển khai yêu cầu **quyền thao tác dữ liệu** mà các vai trò Azure tiêu chuẩn `Owner` và `Contributor` không **có. Dùng bảng dưới đây để xác định những vai trò bạn cần:** có

| Tình huống | Vai trò bắt buộc | Vị trí gán vai trò |
|----------|---------------|----------------------|
| Tạo dự án Foundry mới | **Azure AI Owner** trên tài nguyên Foundry | Tài nguyên Foundry trong Azure Portal |
| Triển khai vào dự án hiện có (tài nguyên mới) | **Azure AI Owner** + **Contributor** trên đăng ký | Đăng ký + tài nguyên Foundry |
| Triển khai vào dự án đã cấu hình đầy đủ | **Reader** trên tài khoản + **Azure AI User** trên dự án | Tài khoản + Dự án trong Azure Portal |
| Chỉ kiểm thử cục bộ (không triển khai) | **Azure AI User** trên dự án | Dự án trong Azure Portal |

> **Điểm chính:** Các vai trò Azure `Owner` và `Contributor` chỉ bao gồm quyền *quản lý* quản lý (thao tác ARM). Bạn cần [**Azure AI User**](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry#built-in-roles) (hoặc cao hơn) để thực hiện *thao tác dữ liệu* chẳng hạn như `agents/write` đây là quyền cần thiết để tạo và triển khai tác tử.

## Kết nối hoặc tạo dự án Foundry

![Các lệnh Foundry Toolkit trong Bảng lệnh VS Code](../../../../../translated_images/vi/01-command-palette-foundry-commands.a5967a795e0fc9be.webp)

1. Nhấn `Ctrl+Shift+P` → nhập **Foundry Toolkit: Create Project** → chọn mục đó.
2. Chọn **đăng ký Azure** của bạn từ danh sách thả xuống.
3. Chọn hoặc tạo một **nhóm tài nguyên** (ví dụ: `rg-hosted-agents-workshop`).
4. Chọn một **khu vực** có hỗ trợ tác tử được lưu trữ: `East US`, `West US 2`, hoặc `Sweden Central`. Xem [tính khả dụng theo khu vực](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability).
5. Nhập tên dự án (ví dụ: `workshop-agents`).
6. Đợi 2–5 phút để cấp phát. Thông báo tiến trình sẽ xuất hiện trong VS Code.
7. Khi hoàn tất, dự án của bạn sẽ xuất hiện trong thanh bên **Foundry Toolkit** bên dưới **My Resources**.

![Thanh bên Foundry Toolkit hiển thị dự án trong My Resources cùng các nút Models và Agents](../../../../../translated_images/vi/02-foundry-sidebar-new-project.eb1e27c07d876c41.webp)

## Triển khai mô hình & gán RBAC

Tác tử được lưu trữ của bạn cần một mô hình AI để tạo phản hồi.

#### Ma trận lựa chọn mô hình
Tùy theo nhu cầu, bạn có thể chọn trong số các cấp mô hình khác nhau:

| Mô hình | Phù hợp nhất cho | Chi phí | Ghi chú |
|-------|----------|------|-------|
| `gpt-4.1` | Phản hồi chất lượng cao, tinh tế | Cao hơn | Kết quả tốt nhất, được khuyến nghị cho lần kiểm thử cuối |
| `gpt-4.1-mini/gpt-5-mini` | Lặp lại nhanh, chi phí thấp hơn | Thấp hơn | Phù hợp cho phát triển hội thảo và kiểm thử nhanh |
| `gpt-4.1-nano` | Tác vụ nhẹ | Thấp nhất | Tiết kiệm chi phí nhất nhưng phản hồi đơn giản hơn |

1. Nhấn `Ctrl+Shift+P` → **Foundry Toolkit: Open Model Catalog** (hoặc nhấp vào **Model Catalog** trong thanh bên, bên dưới **Developer Tools** → **Khám phá**).
2. Tìm kiếm **gpt-4.1** trong danh mục.
3. Tìm **OpenAI GPT-4.1-mini** (hoặc `gpt-5-mini` để có chất lượng tốt hơn) rồi nhấp vào **Deploy**.

![Model Catalog hiển thị các mô hình gpt-4.1 có thể triển khai lên Microsoft Foundry](../../../../../translated_images/vi/02-model-catalog-gpt41.4a48eddc2c53e3cc.webp)

4. Trong cấu hình triển khai:
   - **Tên triển khai:** Giữ tên mặc định hoặc nhập tên tùy chỉnh. **Hãy ghi nhớ tên này.**
   - **Đích:** Chọn **Deploy to Foundry Toolkit** → chọn dự án của bạn.
5. Nhấp vào **Deploy** và đợi 1–3 phút.

> **Khuyến nghị:** Dùng `gpt-4.1-mini/gpt-5-mini` cho hội thảo — nhanh, giá phải chăng và cho kết quả tốt.

### Ghi lại các giá trị

Sau khi triển khai, hãy ghi lại hai giá trị này (bạn sẽ cần chúng trong Mô-đun 03):

| Giá trị | Tìm ở đâu |
|-------|-----------------|
| **Điểm cuối dự án** | Nhấp vào dự án trong thanh bên → chế độ xem chi tiết hiển thị URL (ví dụ: `https://<account>.services.ai.azure.com/api/projects/<project>`) |
| **Tên triển khai mô hình** | Mở rộng dự án → **Models** → tên bên cạnh mô hình đã triển khai (ví dụ: `gpt-4.1-mini/gpt-5-mini`) |

### Gán vai trò RBAC

> ⚠️ **Đây là bước thường bị bỏ sót nhất.** Nếu thiếu vai trò phù hợp, việc triển khai trong Mô-đun 05 sẽ thất bại.

#### Tôi cần vai trò nào?
Tùy theo tình huống, bạn cần các tổ hợp vai trò sau:

| Tình huống | Vai trò bắt buộc | Vị trí gán vai trò |
|----------|---------------|----------------------|
| Tạo dự án Foundry mới | **Azure AI Owner** trên tài nguyên Foundry | Tài nguyên Foundry trong Azure Portal |
| Triển khai vào dự án hiện có (tài nguyên mới) | **Azure AI Owner** + **Contributor** trên đăng ký | Đăng ký + tài nguyên Foundry |
| Triển khai vào dự án đã cấu hình đầy đủ | **Reader** trên tài khoản + **Azure AI User** trên dự án | Tài khoản + Dự án trong Azure Portal |

**Điểm chính:** Các vai trò Azure `Owner` và `Contributor` chỉ bao gồm quyền *quản lý* . Bạn cần quyền **Azure AI User** (hoặc cao hơn) để thực hiện *thao tác dữ liệu* chẳng hạn như `agents/write` điều cần thiết để tạo và triển khai tác tử.

1. Mở [portal.azure.com](https://portal.azure.com).
2. Tìm kiếm **tên dự án Foundry** → nhấp vào kết quả có loại **"Foundry Toolkit project"** (KHÔNG phải tài khoản mẹ).
3. Nhấp vào **Access control (IAM)** trong thanh điều hướng bên trái.
4. Nhấp vào **+ Add** → **Add role assignment**.
5. **thẻ Role:** Tìm kiếm **Azure AI User**, chọn mục đó, nhấp vào **Next**.
6. **thẻ Members:** Chọn **User, group, or service principal** → nhấp vào **+ Select members** → tìm và chọn chính bạn → nhấp vào **Select**.
7. Nhấp vào **Review + assign** → **Review + assign** một lần nữa.
8. **Đợi 1–2 phút** để thay đổi được áp dụng.

> **Vì sao cần vai trò này?** Các vai trò Azure `Owner`/`Contributor` chỉ cấp quyền quản lý. Vai trò **Azure AI User** cấp quyền `agents/write` thao tác dữ liệu cần để tạo và triển khai tác tử. Xem [tài liệu RBAC của Foundry](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry#built-in-roles).

![Trang Access Control IAM trong Azure Portal hiển thị việc gán vai trò Azure AI User](../../../../../translated_images/vi/02-azure-portal-iam-add-role.70e6e2c2c80f4c3f.webp)

</details>

<details>
<summary><strong>🅱️ Lộ trình B - Cục bộ / gói miễn phí (không cần đăng ký Azure)</strong></summary>

### Foundry Local

Foundry Local cho phép bạn chạy mô hình AI trên máy của mình — không cần tài khoản đám mây. Bạn có thể truy cập các mô hình Foundry Local bằng Foundry Toolkit thông qua danh mục mô hình như sau:

1. Mở tiện ích mở rộng Foundry Toolkit.
2. Trong thanh điều hướng Foundry Toolkit, đi đến **Developer Tools** > và chọn **Model Catalog**
3. Trong cửa sổ mới, chọn **local** trên thanh điều hướng. 
4. Cuộn xuống **Phi 4 Mini,** và nhấp vào **nút thêm** một cửa sổ bật lên sẽ cho biết mô hình đang được tải xuống.
5. Sau khi tải mô hình xuống, bạn có thể tiếp tục bước tiếp theo.

</details>

### ✅ Điểm kiểm tra


- [ ] `Ctrl+Shift+P` → “Foundry Toolkit” hiển thị các lệnh khả dụng
- [ ] Đã cài đặt tiện ích mở rộng Foundry Toolkit và thanh bên tải lên mà không có lỗi
- [ ] VS Code mở và chạy đúng cách
- [ ] `python --version` hiển thị phiên bản 3.12 trở lên
- [ ] Biểu tượng Foundry Toolkit hiển thị trên Thanh hoạt động của VS Code
- [ ] **Lộ trình A:** `az login` thành công, đăng ký ở trạng thái Active
- [ ] **Lộ trình B:** Foundry Local đang chạy (`foundry local status`)
- [ ] **Lộ trình A:** Dự án Foundry hiển thị trong thanh bên, mô hình đã triển khai, đã gán vai trò Azure AI User
- [ ] **Lộ trình B:** Foundry Local đang chạy cùng một mô hình
- [ ] Bạn đã ghi lại **điểm cuối** và **tên triển khai mô hình**



**Trước:** [00 - Điều kiện tiên quyết](00-prerequisites.md) · **Tiếp theo:** [02 - Tạo tác tử được lưu trữ →](02-create-hosted-agent.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Tuyên bố miễn trừ trách nhiệm**:
Tài liệu này đã được dịch bằng dịch vụ dịch thuật AI [Co-op Translator](https://github.com/Azure/co-op-translator). Mặc dù chúng tôi cố gắng đảm bảo độ chính xác, xin lưu ý rằng bản dịch tự động có thể chứa lỗi hoặc sai sót. Tài liệu gốc bằng ngôn ngữ gốc nên được coi là nguồn tin chính thức. Đối với thông tin quan trọng, nên sử dụng dịch vụ dịch thuật chuyên nghiệp bởi con người. Chúng tôi không chịu trách nhiệm về bất kỳ hiểu lầm hoặc giải thích sai nào phát sinh từ việc sử dụng bản dịch này.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->