# Mô-đun 8 - Khắc phục sự cố

Mô-đun này bao gồm các lỗi phổ biến, cách sửa và chiến lược gỡ lỗi cụ thể cho quy trình làm việc đa tác nhân.

## Vấn đề đầu ra của tác nhân

### GapAnalyzer nói “Tôi vẫn chưa có báo cáo khớp”

**Triệu chứng:** Phản hồi của GapAnalyzer yêu cầu bạn dán báo cáo khớp với “Kỹ năng còn thiếu” và “Khoảng trống chứng nhận.” Điều này xảy ra ngay cả khi bạn đã gửi cả bản lý lịch và mô tả công việc.

**Nguyên nhân:** Văn bản JD không được truyền xuống cho JD Agent. Với `context_mode="last_agent"`, `resume_executor` là executor duy nhất từng thấy tin nhắn gốc của người dùng. Nếu `RESUME_PARSER_INSTRUCTIONS` không bao gồm văn bản JD trong đầu ra của nó, JD Agent sẽ không có JD để phân tích, MatchingAgent không thể tính điểm phù hợp, và GapAnalyzer nhận một đầu vào vô nghĩa.

**Chẩn đoán:**

Trong nhật ký máy chủ, tìm span của MatchingAgent. Nếu nó chứa:
```
Cannot compute a numeric fit score because no job description (JD) was provided
```
đường truyền bị thiếu hoặc bị hỏng.

**Sửa lỗi:** Xác nhận rằng `RESUME_PARSER_INSTRUCTIONS` trong `main.py` chứa một phần `[JOB DESCRIPTION PASS-THROUGH]` và quy tắc:
```
The [JOB DESCRIPTION PASS-THROUGH] section MUST contain the FULL, UNMODIFIED JD text.
```
Cũng xác nhận rằng `JOB_DESCRIPTION_INSTRUCTIONS` chứa quy tắc chuyển tiếp `[PARSED RESUME PASS-THROUGH]`:
```
Copy [PARSED RESUME] verbatim - the Matching Agent depends on it downstream.
```
Nếu một trong hai khối hướng dẫn là bản stub từ trình hướng dẫn scaffold, thay thế nó bằng phiên bản đầy đủ từ [`PersonalCareerCopilot/main.py`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py).

### MatchingAgent xuất ra “Không thể tính điểm phù hợp - không có JD”

Đây là nguyên nhân gốc giống như trên. MatchingAgent nhận đầu ra của JD Agent nhưng phần `[PARSED RESUME PASS-THROUGH]` bị thiếu hoặc trống, nên không thể so sánh hai hồ sơ. Xác nhận:
1. `JOB_DESCRIPTION_INSTRUCTIONS` bao gồm quy tắc chuyển tiếp: `Copy [PARSED RESUME] verbatim - the Matching Agent depends on it downstream.`
2. `MATCHING_AGENT_INSTRUCTIONS` bảo tác nhân tìm kiếm các phần `[JD REQUIREMENTS]` và `[PARSED RESUME PASS-THROUGH]`.

Thay thế cả hai khối hướng dẫn bằng các phiên bản đầy đủ từ [`PersonalCareerCopilot/main.py`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py).

### Phản hồi xuất hiện hai lần

**Triệu chứng:** Đầu ra của GapAnalyzer (hoặc toàn bộ đầu ra chuỗi công việc) xuất hiện hai lần trong phản hồi của Agent Inspector.

**Nguyên nhân:** `WorkflowBuilder` sử dụng ngữ nghĩa OR cho các cạnh vào - một executor ở hạ lưu sẽ kích hoạt ngay khi **bất kỳ** tiền nhiệm nào hoàn thành. Nếu `matching_executor` có hai cạnh vào (một từ `resume_executor` và một từ `jd_executor`), nó sẽ kích hoạt hai lần: một lần khi ResumeParser kết thúc và một lần nữa khi JD Agent kết thúc. GapAnalyzer cũng chạy hai lần.

**Sửa lỗi:** Đảm bảo đồ thị `WorkflowBuilder` là một chuỗi công việc tuần tự nghiêm ngặt không có fan-in:

```python
workflow_agent = (
    WorkflowBuilder(start_executor=resume_executor, output_executors=[gap_executor])
    .add_edge(resume_executor, jd_executor)
    .add_edge(jd_executor, matching_executor)    # NOT from resume_executor
    .add_edge(matching_executor, gap_executor)
    .build().as_agent()
)
```

Nếu bạn có một dòng `.add_edge(resume_executor, matching_executor)` dư thừa, hãy loại bỏ nó. Relay `[PARSED RESUME PASS-THROUGH]` trong đầu ra của JD Agent đã cho MatchingAgent quyền truy cập vào bản lý lịch.

---

## Vấn đề môi trường và cấu hình

### Giá trị `.env` bị thiếu hoặc sai

Tệp `.env` phải nằm trong thư mục `PersonalCareerCopilot/` (cùng cấp với `main.py`):

```
PersonalCareerCopilot/
├── .env                  ← Must be here
├── main.py
├── agent.yaml
├── Dockerfile
└── requirements.txt
```

Nội dung `.env` dự kiến:

**Đường dẫn A - đám mây Foundry:**

```env
FOUNDRY_PROJECT_ENDPOINT=https://<your-project-name>.services.ai.azure.com/api/projects/<your-project-id>
AZURE_AI_MODEL_DEPLOYMENT_NAME=gpt-4.1-mini
```

**Đường dẫn B - Foundry cục bộ:**

```env
FOUNDRY_PROJECT_ENDPOINT=http://localhost:5273/v1
AZURE_AI_MODEL_DEPLOYMENT_NAME=phi-4-mini
```

> Cả hai đường dẫn đều sử dụng `FOUNDRY_PROJECT_ENDPOINT`. Giá trị khác nhau: đám mây dùng điểm cuối Foundry `https://`; cục bộ dùng `http://localhost:5273/v1`. Chạy `foundry model list` để xác nhận bí danh mô hình chính xác cho Đường dẫn B.

> **Cách tìm `FOUNDRY_PROJECT_ENDPOINT` của bạn:** 
- Mở thanh bên **Foundry Toolkit** trong VS Code → nhấp chuột phải vào dự án của bạn → **Sao chép điểm cuối dự án**. 
- Hoặc đến [Azure Portal](https://portal.azure.com) → dự án Foundry của bạn → **Overview** → **Điểm cuối dự án**.

> **Cách tìm `AZURE_AI_MODEL_DEPLOYMENT_NAME` của bạn:** Trong thanh bên Foundry Toolkit, mở rộng dự án của bạn → **Models** → tìm tên mô hình đã triển khai (ví dụ: `gpt-4.1-mini`).

### Ưu tiên biến môi trường

`main.py` sử dụng `load_dotenv(override=True)`, nghĩa là:

| Ưu tiên | Nguồn | Ai thắng khi cả hai đều được đặt? |
|----------|--------|------------------------|
| 1 (cao nhất) | Tệp `.env` | Có |
| 2 | Biến môi trường của shell / container | Dùng khi cùng key không có trong `.env` |

Trong phát triển cục bộ, điều này làm cho `.env` là nguồn chính (chỉnh sửa `.env` ngay lập tức ảnh hưởng đến các lần chạy). Trong triển khai được lưu trữ, Foundry tiêm biến môi trường ở cấp container; vì `.env` không phải là phần của ảnh triển khai cho thiết lập phòng thí nghiệm này, nên giá trị container được tiêm được sử dụng.

---

## Tương thích phiên bản

### Ma trận phiên bản gói

Quy trình đa tác nhân yêu cầu các phiên bản gói cụ thể. Các phiên bản không khớp gây lỗi thời gian chạy.

| Gói | Phiên bản yêu cầu | Lệnh kiểm tra |
|---------|-----------------|---------------|
| `agent-framework-foundry` | mới nhất | `pip show agent-framework-foundry` |
| `agent-framework-foundry-hosting` | mới nhất | `pip show agent-framework-foundry-hosting` |
| `mcp` | `<2,>=1.24.0` | `pip show mcp` |
| `debugpy` | mới nhất | `pip show debugpy` |
| Python | 3.12+ | `python --version` |

### Lỗi phiên bản phổ biến

**`ImportError: cannot import name 'WorkflowBuilder' from 'agent_framework'`**

```powershell
# Fix: reinstall agent-framework-foundry
pip install agent-framework-foundry agent-framework-foundry-hosting
```

**`AttributeError: module 'mcp.client' has no attribute 'streamable_http'`**

```powershell
# Fix: upgrade mcp package
pip install mcp --upgrade
```

### Xác minh tất cả phiên bản cùng lúc

```powershell
pip list | Select-String "agent-framework|mcp|debugpy"
```

Kết quả dự kiến:

```
agent-framework-foundry          x.x.x
agent-framework-foundry-hosting  x.x.x
debugpy                          x.x.x
mcp                              x.x.x
```

---

## Vấn đề triển khai

### Container không khởi động sau triển khai

1. **Kiểm tra nhật ký container:**
   - Mở thanh bên **Foundry Toolkit** → dưới dự án của bạn, nhấp **Agents** → tab **Hosted Agent** → nhấp vào tác nhân của bạn. Kiểm tra **Trạng thái** trên tab **Chi tiết**, sau đó mở tab **Playground** và dùng tab **Nhật ký** trong bảng **Chi tiết phiên** để xem đầu ra của container.
   - Tìm các truy vết ngăn xếp Python hoặc lỗi thiếu module.

2. **Các lỗi khởi động container phổ biến:**

   | Lỗi trong nhật ký | Nguyên nhân | Cách sửa |
   |--------------|-------|-----|
   | `ModuleNotFoundError` | `requirements.txt` thiếu một gói | Thêm gói, triển khai lại |
   | `KeyError: 'FOUNDRY_PROJECT_ENDPOINT'` | Các biến môi trường `agent.yaml` hoặc `.env` chưa được thiết lập | Cập nhật `agent.yaml` → phần `environment_variables` (được lưu trữ) hoặc `.env` (cục bộ) |
   | `azure.identity.CredentialUnavailableError` | Managed Identity chưa được cấu hình | Foundry tự động thiết lập - đảm bảo bạn triển khai qua tiện ích mở rộng |
   | `OSError: port 8088 already in use` | Dockerfile mở cổng sai hoặc có xung đột cổng | Kiểm tra `EXPOSE 8088` trong Dockerfile và `CMD ["python", "main.py"]` |
   | Container thoát với mã 1 | Ngoại lệ không được xử lý trong `main()` | Thử nghiệm cục bộ trước ([Mô-đun 5](05-test-locally.md)) để bắt lỗi trước khi triển khai |

3. **Triển khai lại sau khi sửa:**
   - `Ctrl+Shift+P` → **Foundry Toolkit: Triển khai tác nhân được lưu trữ** → chọn lại tác nhân → triển khai phiên bản mới.

### Triển khai mất quá nhiều thời gian

Các container đa tác nhân mất nhiều thời gian hơn để khởi động vì chúng tạo 4 phiên bản tác nhân khi khởi động. Thời gian khởi động bình thường:

| Giai đoạn | Thời lượng dự kiến |
|-------|------------------|
| Xây dựng ảnh container | 1-3 phút |
| Đẩy ảnh lên ACR | 30-60 giây |
| Khởi động container (tác nhân đơn) | 15-30 giây |
| Khởi động container (đa tác nhân) | 30-120 giây |
| Tác nhân có sẵn trong Playground | 1-2 phút sau khi "Đã bắt đầu" |

> Nếu trạng thái "Đang chờ" kéo dài hơn 5 phút, kiểm tra nhật ký container để tìm lỗi.

---

## Các vấn đề RBAC và quyền hạn

### `403 Forbidden` hoặc `AuthorizationFailed`

Bạn cần vai trò **[Người dùng Foundry](https://aka.ms/foundry-ext-project-role)** trên dự án Foundry của bạn (trước đây tên là **Azure AI User** - ID vai trò không đổi):

1. Đi đến [Azure Portal](https://portal.azure.com) → tài nguyên **dự án** Foundry của bạn.
2. Nhấp **Access control (IAM)** → **Role assignments**.
3. Tìm kiếm tên bạn → xác nhận **Foundry User** (hoặc nhãn cũ **Azure AI User**) có trong danh sách.
4. Nếu thiếu: **Add** → **Add role assignment** → tìm kiếm **Foundry User** → gán cho tài khoản của bạn.

Xem tài liệu [RBAC for Microsoft Foundry](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) để biết chi tiết.

### Không thể truy cập triển khai mô hình

Nếu tác nhân trả về lỗi liên quan đến mô hình:

1. Xác minh mô hình đã được triển khai: thanh bên Foundry → mở rộng dự án → **Models** → kiểm tra `gpt-4.1-mini` (hoặc mô hình của bạn) có trạng thái **Succeeded** hay không.
2. Xác minh tên triển khai khớp: so sánh `AZURE_AI_MODEL_DEPLOYMENT_NAME` trong `.env` (hoặc `agent.yaml`) với tên triển khai thực tế trong thanh bên.
3. Nếu triển khai hết hạn (bậc miễn phí): triển khai lại từ [Model Catalog](https://learn.microsoft.com/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure) (`Ctrl+Shift+P` → **Foundry Toolkit: Open Model Catalog**).

---

## Vấn đề với Foundry Local (Con đường B)

### Dịch vụ Foundry Local không chạy

```powershell
# Check status
foundry local status

# Start the service if it is stopped
foundry local start
```

| Triệu chứng | Nguyên nhân | Cách sửa |
|---------|-------|-----|
| Kiểm tra trạng thái trả về `503` | Dịch vụ chưa khởi động | `foundry local start` hoặc nhấp **Start** trong thanh bên Foundry Toolkit |
| Kiểm tra trạng thái hết thời gian chờ | Mô hình đang tải | Chờ 30–60 giây sau khi khởi động; mô hình lớn hơn mất nhiều thời gian hơn |
| `StatusCode: 404` trên `/v1/health` | Cổng không đúng | Mặc định là `5273`. Kiểm tra `foundry local status` để biết cổng thực tế |
| Tài nguyên không đủ | Foundry Local cần ~4 GB RAM trống | Đóng các ứng dụng khác |
| Tải mô hình thất bại | Dung lượng đĩa thấp | Mô hình có kích thước 2–8 GB. Giải phóng dung lượng rồi `foundry model pull <name>` |

### Tên mô hình không khớp

```powershell
# List downloaded models and their exact aliases
foundry model list
```

Đặt `AZURE_AI_MODEL_DEPLOYMENT_NAME` trong `.env` đúng với bí danh hiển thị (ví dụ, `phi-4-mini`, không phải `Phi-4-mini`).

### `KeyError: 'FOUNDRY_PROJECT_ENDPOINT'` khi chạy local (Con đường B)

Biến `main.py` trong phòng lab sử dụng `os.environ["FOUNDRY_PROJECT_ENDPOINT"]`. Foundry Local yêu cầu biến này trỏ đến dịch vụ local - **không phải** `AZURE_AI_PROJECT_ENDPOINT`. Đảm bảo `.env` của bạn chứa:

```env
FOUNDRY_PROJECT_ENDPOINT=http://localhost:5273/v1
AZURE_AI_MODEL_DEPLOYMENT_NAME=phi-4-mini
```

### Công cụ MCP vẫn gọi ra ngoài (Con đường B)

Điều này là bình thường. Công cụ `search_microsoft_learn_for_plan` truy xuất tài nguyên học tập từ `https://learn.microsoft.com/api/mcp`. **Chỉ truy vấn tên kỹ năng** đi qua mạng - hồ sơ và văn bản JD được xử lý hoàn toàn trên thiết bị của bạn và không bao giờ được truyền đi. Nếu cần hoạt động hoàn toàn offline, hãy thêm `try/except` thay thế trong công cụ để trả về URL `learn.microsoft.com` tĩnh khi endpoint không thể truy cập.

---

## Nhận trợ giúp

Nếu bạn bị kẹt sau khi thử các cách sửa trên:

1. **Kiểm tra nhật ký máy chủ** - Hầu hết lỗi sẽ hiển thị dấu vết lỗi Python trong terminal. Đọc toàn bộ traceback.
2. **Tìm kiếm thông báo lỗi** - Sao chép đoạn văn bản lỗi và tìm kiếm trong [Microsoft Q&A for Foundry Agent Service](https://learn.microsoft.com/answers/tags/1581/foundry-agent-service).
3. **Mở issue** - Tạo issue trên [kho lưu trữ workshop](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab/issues) với:
   - Thông báo lỗi hoặc ảnh chụp màn hình
   - Phiên bản gói của bạn (`pip list | Select-String "agent-framework"`)
   - Phiên bản Python của bạn (`python --version`)
   - Vấn đề xảy ra ở local hay sau triển khai

---

### Kiểm tra

- [ ] Bạn biết cách kiểm tra và sửa lỗi cấu hình `.env`
- [ ] Bạn có thể xác minh các phiên bản gói phù hợp với bảng yêu cầu
- [ ] Bạn biết cách kiểm tra nhật ký container khi triển khai thất bại
- [ ] Bạn có thể xác minh vai trò RBAC trong Azure Portal

---

**Trước:** [07 - Verify in Playground](07-verify-in-playground.md) · **Tiếp:** [09 - Summary →](09-summary.md) · **Trang chủ:** [Lab 02 README](../README.md) · [Trang chủ Workshop](../../../README.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Tuyên bố miễn trừ trách nhiệm**:
Tài liệu này đã được dịch bằng dịch vụ dịch thuật AI [Co-op Translator](https://github.com/Azure/co-op-translator). Mặc dù chúng tôi cố gắng đảm bảo độ chính xác, xin lưu ý rằng bản dịch tự động có thể chứa lỗi hoặc sai sót. Tài liệu gốc bằng ngôn ngữ gốc nên được coi là nguồn tin chính thức. Đối với thông tin quan trọng, nên sử dụng dịch vụ dịch thuật chuyên nghiệp bởi con người. Chúng tôi không chịu trách nhiệm về bất kỳ hiểu lầm hoặc giải thích sai nào phát sinh từ việc sử dụng bản dịch này.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->