# Cách trình bày buổi học này

Cảm ơn bạn đã trình bày buổi học này!

Trước khi trình bày hội thảo, vui lòng:

1. Đọc toàn bộ tài liệu này và tất cả các tài nguyên kèm theo.
2. Xem ghi hình trình bày buổi học và hướng dẫn toàn bộ hội thảo.
3. Thực hành cả hai bài lab trên máy của bạn **ít nhất một lần** trước sự kiện.
4. Xác minh dự án Microsoft Foundry, triển khai mô hình và hạn mức của bạn.
5. Liên hệ với người phụ trách nếu có điều gì chưa rõ.

---

## Tóm tắt tệp tin

| Tài nguyên                     | Liên kết                                                                         | Mô tả                                                                                      |
|-------------------------------|----------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------|
| Bộ slide hội thảo             | [Workshop Deck](../../../session-delivery-resources/foundry-toolkit-deck.pptx)                                           | Các trang trình bày cho hội thảo này kèm ghi chú người trình bày và video demo nhúng       |
| Ghi hình trình bày buổi học   | _Sẽ được người phụ trách cung cấp_                                               | Ghi hình giới thiệu hội thảo và trình chiếu slide                                          |
| Ghi hình toàn bộ hội thảo      | _Sẽ được người phụ trách cung cấp_                                               | Ghi hình toàn bộ hai bài lab từ góc nhìn người học                                         |
| Tài liệu hội thảo              | [Repository](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab)                                             | Kho nguồn, README các bài lab, các mô-đun từng bước                                       |
| Lab 01 - tác nhân đơn         | [Lab 01](../workshop/lab01-single-agent/README.md)                               | Thực hành: xây dựng, thử nghiệm, và triển khai tác nhân *Explain Like I'm an Executive* được lưu trữ     |
| Lab 02 - quy trình đa tác nhân | [Lab 02](../workshop/lab02-multi-agent/README.md)                                | Thực hành: xây dựng quy trình *Resume to Job Fit Evaluator* gồm 4 tác nhân                     |
| Demo 1: Tác nhân điều hành             | [Lab01 agent](../../../workshop/lab01-single-agent/agent)                                              | Demo Lab 01: dịch thuật ngôn ngữ kỹ thuật thành bản tóm tắt điều hành                          |
| Demo 2: Đánh giá phù hợp hồ sơ công việc | [PersonalCareerCopilot](../../../workshop/lab02-multi-agent/PersonalCareerCopilot)                     | Demo Lab 02: quy trình 4 tác nhân đánh giá phù hợp hồ sơ công việc và tạo đề xuất     |

> **Ghi chú cho người đào tạo:** Bộ slide và liên kết video sẽ được thêm khi các bản ghi được công bố. Cho đến lúc đó, hãy liên hệ người duy trì (xem [Liên hệ](#contacts)) để lấy tài nguyên mới nhất.

---

## Bắt đầu

Hội thảo này dạy các nhà phát triển cách xây dựng, thử nghiệm và triển khai các tác nhân AI lên **Dịch vụ Tác nhân Microsoft Foundry** dưới dạng **Tác nhân được lưu trữ** hoàn toàn từ VS Code, sử dụng tiện ích mở rộng **Microsoft Foundry Toolkit**.

Hội thảo được chia thành nhiều phần bao gồm slide, **2 demo trực tiếp**, và **2 bài thực hành**.

### Thời gian

#### Toàn bộ chương trình (khoảng 2 giờ)

| Thời gian       | Mô tả                                                               |
|-----------------|----------------------------------------------------------------------|
| 0:00 - 10:00    | Giới thiệu: tác nhân được lưu trữ, Dịch vụ Tác nhân Foundry, và bộ công cụ         |
| 10:00 - 20:00   | Demo: Tác nhân điều hành toàn diện                                     |
| 20:00 - 60:00   | Lab 01 - tác nhân đơn (xây dựng, thử nghiệm cục bộ, triển khai, vùng chơi)     |
| 60:00 - 110:00  | Lab 02 - quy trình đa tác nhân (Đánh giá phù hợp hồ sơ công việc)         |
| 110:00 - 120:00 | Tổng kết, hỏi đáp, và tài nguyên học tập tiếp theo                       |

#### Chương trình rút gọn (khoảng 75 phút)

| Thời gian       | Mô tả                                                               |
|----------------|-----------------------------------------------------------------------|
| 0:00 - 10:00  | Giới thiệu và tổng quan                                            |
| 10:00 - 20:00 | Demo: Tác nhân điều hành                                         |
| 20:00 - 70:00 | Chỉ Lab 01 (hướng dẫn người học tự học Lab 02)                   |
| 70:00 - 75:00 | Tổng kết và hỏi đáp                                              |

### Chuẩn bị

| Tài nguyên                    | Liên kết                                                                                      | Mô tả                                            |
|------------------------------|----------------------------------------------------------------------------------------------|--------------------------------------------------|
| Tài liệu hội thảo             | [Kho lưu trữ](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab)                                                        | Tài liệu hội thảo và mã nguồn                      |
| Hướng dẫn Lab 01              | [lab01-single-agent](../workshop/lab01-single-agent/README.md)                                                | Thực hành: tác nhân lưu trữ đơn                    |
| Hướng dẫn Lab 02              | [lab02-multi-agent](../workshop/lab02-multi-agent/README.md)                                                | Thực hành: quy trình đa tác nhân                    |
| Danh sách kiểm tra điều kiện  | [00-prerequisites.md](../workshop/lab01-single-agent/docs/00-prerequisites.md)                                             | Các công cụ, tài khoản, và quyền truy cập Azure cần thiết |
| Khởi đầu nhanh cho tác nhân lưu trữ (azd) | [Học](https://learn.microsoft.com/azure/foundry/agents/quickstarts/quickstart-hosted-agent?pivots=azd) | Khởi đầu chính thức để triển khai tác nhân lưu trữ với `azd` |
| Khu vực hỗ trợ tác nhân lưu trữ | [Học](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability) | Các khu vực hỗ trợ tác nhân lưu trữ (bản xem trước)         |

### Điều kiện cho người đào tạo

Trước khi thực hiện, đảm bảo bạn đã có:

- Một **đăng ký Azure** có quyền tạo tài nguyên (Quản trị viên hoặc Cộng tác viên trên nhóm tài nguyên).
- Truy cập vào **dự án Microsoft Foundry** trong [khu vực hỗ trợ tác nhân lưu trữ](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability).
- Hạn mức cho **gpt-4.1** (hoặc **gpt-4.1-mini**) trong dự án Foundry của bạn.
- Các công cụ sau được cài đặt:
  - [Visual Studio Code](https://code.visualstudio.com/)
  - [Tiện ích mở rộng Microsoft Foundry Toolkit](https://marketplace.visualstudio.com/items?itemName=ms-windows-ai-studio.windows-ai-studio)
  - [Azure CLI](https://learn.microsoft.com/cli/azure/install-azure-cli)
  - [Azure Developer CLI (`azd`)](https://learn.microsoft.com/azure/developer/azure-developer-cli/install-azd)
  - [Docker Desktop](https://www.docker.com/) (Không bắt buộc)
  - Python 3.12 trở lên

Chạy [Khởi đầu nhanh cho tác nhân lưu trữ với `azd`](https://learn.microsoft.com/azure/foundry/agents/quickstarts/quickstart-hosted-agent?pivots=azd) ít nhất một lần trước khi thực hiện để bạn có dự án Foundry, triển khai mô hình, và Azure Container Registry chuẩn dùng tham khảo khi người học gặp khó khăn.

---

## Hướng dẫn trình bày slide

Bộ slide theo đúng luồng như các bài lab. Các điểm nói nên đề xuất cho từng phần:

| Phần                        | Thông điệp chính                                                                                              |
|----------------------------|-------------------------------------------------------------------------------------------------------------|
| Tiêu đề và chương trình    | Khung hội thảo như *VS Code đến Foundry* không cần chuyển đổi cổng thông tin.                                |
| Tại sao dùng tác nhân lưu trữ? | Chạy quản lý, triển khai dựa trên ACR, API tương thích OpenAI `/responses`, gắn với dự án Foundry.         |
| Sơ đồ kiến trúc            | Trình bày [README kiến trúc](../README.md#architecture): scaffold, Inspector, ACR, Dịch vụ Tác nhân.        |
| Cấu tạo tác nhân lưu trữ   | `agent.yaml`, `Dockerfile`, `main.py`, `requirements.txt` - chức năng từng tập tin.                       |
| Demo trực tiếp: Tác nhân điều hành | Chuyển sang VS Code và chạy demo [`workshop/lab01-single-agent/agent/`](../../../workshop/lab01-single-agent/agent) toàn bộ (xem [Demo 1](#demo-1-executive-agent)). |
| Demo trực tiếp: Đánh giá phù hợp hồ sơ công việc | Chuyển sang VS Code và chạy demo [`PersonalCareerCopilot/`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot) 4 tác nhân (xem [Demo 2](#demo-2-resume-to-job-fit-evaluator)). |
| Giới thiệu Lab 01            | Giao cho người học. Chỉ dẫn tại [`workshop/lab01-single-agent/README.md`](../workshop/lab01-single-agent/README.md). |
| Mẫu thiết kế đa tác nhân     | Tuyến tính, đồng thời, hay chuyển giao - xem trước trước khi Lab 02 bắt đầu.                               |
| Giới thiệu Lab 02            | Giao cho người học. Chỉ dẫn tại [`workshop/lab02-multi-agent/README.md`](../workshop/lab02-multi-agent/README.md). |
| Tổng kết và tài nguyên       | Liên kết học tiếp từ phần [Tài nguyên bổ sung](#additional-resources).                                  |

---

## Các demo

Hai demo trực tiếp được bao gồm trong phần trình bày. Dành 10 phút cho mỗi demo.

| Demo                     | Lab   | Tệp tin                           | Nội dung trình bày                              |
|--------------------------|-------|---------------------------------|------------------------------------------------|
| Tác nhân điều hành        | Lab 01| [`workshop/lab01-single-agent/agent/`](../../../workshop/lab01-single-agent/agent) | Tác nhân lưu trữ đơn; dịch thuật thuật ngữ kỹ thuật thành bản tóm tắt điều hành |
| Đánh giá phù hợp hồ sơ công việc | Lab 02 | [`workshop/lab02-multi-agent/PersonalCareerCopilot/`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot) | Điều phối 4 tác nhân; chấm điểm phù hợp hồ sơ và tạo đề xuất |

### Demo 1: Tác nhân điều hành

Một tác nhân đơn lập trong [`workshop/lab01-single-agent/agent/`](../../../workshop/lab01-single-agent/agent). Dùng demo này làm demo 10 phút trước Lab 01.

1. Mở [`workshop/lab01-single-agent/agent/main.py`](../../../workshop/lab01-single-agent/agent/main.py) và trình bày định nghĩa tác nhân (prompt hệ thống, mô hình, framework).
2. Nhấn `F5` để khởi chạy **Agent Inspector** cục bộ.
3. Dán prompt mẫu từ [README](../README.md#see-it-in-action) và hiển thị phản hồi bản tóm tắt điều hành.
4. Trình bày [`workshop/lab01-single-agent/agent/agent.yaml`](../../../workshop/lab01-single-agent/agent/agent.yaml) và [`workshop/lab01-single-agent/agent/Dockerfile`](../../../workshop/lab01-single-agent/agent/Dockerfile) để giải thích các vật phẩm triển khai.
5. Minh họa quy trình triển khai (tạo Docker, đẩy lên ACR, tạo tác nhân lưu trữ) mà không cần chờ hoàn thành.

### Demo 2: Đánh giá phù hợp hồ sơ công việc

Quy trình 4 tác nhân trong [`workshop/lab02-multi-agent/PersonalCareerCopilot/`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot). Dùng demo này làm demo 10 phút trước Lab 02.

1. Mở [`PersonalCareerCopilot/main.py`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py) và trình bày cách các tác nhân được kết nối trong trình điều phối tuyến tính.
2. Nhấn `F5` để khởi chạy **Agent Inspector** cho quy trình đa tác nhân.
3. Dán mô tả công việc ngắn và hồ sơ mẫu vào trò chuyện của Inspector.
4. Trình bày theo quy trình 4 tác nhân: bộ phân tích hồ sơ, bộ trích xuất yêu cầu công việc, máy chấm điểm phù hợp, và máy viết đề xuất.
5. Chỉ ra cách đầu ra của tác nhân con trở thành ngữ cảnh cho tác nhân tiếp theo, nhấn mạnh mẫu chuyển giao.
6. Trình bày [`PersonalCareerCopilot/agent.yaml`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot/agent.yaml) để so sánh với tác nhân đơn tương ứng ở Demo 1.

---

## Mẹo trình bày

- **Đặt kỳ vọng sớm.** Tác nhân lưu trữ đang trong giai đoạn xem trước - thông báo giới hạn khu vực và hạn mức ngay từ đầu để người dự không bị bất ngờ khi thực hành.
- **Chạy nhiệm vụ chuẩn bị đầu tiên.** Cả hai bài lab đều có một nhiệm vụ `Validate prerequisites` trong VS Code - yêu cầu người dự chạy trước khi viết mã.
- **Giữ mở Agent Inspector.** Phần lớn khoảnh khắc “aha” xảy ra khi người học thấy chu trình `/responses` sáng lên cục bộ.
- **Có dự án dự phòng.** Nếu dự án Foundry của người học bị giới hạn hạn mức, chia sẻ dự án đã chuẩn bị sẵn để triển khai thay vì làm gián đoạn cả lớp.
- **Ghép đôi người học.** Lab 02 (đa tác nhân) sẽ dễ hơn rất nhiều khi người học có thể bàn luận điều phối cùng nhau.
- **Dùng các mô-đun tài liệu làm điểm dừng.** Thư mục `docs/` của mỗi bài lab được chia thành các mô-đun đánh số - dùng chúng làm điểm tạm nghỉ tự nhiên.
- **Tiền tải ảnh Docker cơ sở** trên máy lab chia sẻ để tránh giới hạn tốc độ từ registry.

---

## Khắc phục sự cố trong khi trình bày

| Triệu chứng                                | Việc đầu tiên cần thử                                                                                 |
|--------------------------------------------|-----------------------------------------------------------------------------------------------------|
| Agent Inspector không kết nối được          | Xác nhận cổng `8088` rảnh và nhiệm vụ `Run Agent HTTP Server` đang chạy.               |
| Trình gỡ lỗi không kết nối được             | Kiểm tra cổng `5679` rảnh; khởi động lại VS Code nếu `debugpy` đã bị chiếm.  |
| `azd up` lỗi xác thực             | Chạy `az login` và `azd auth login`, đảm bảo chọn đúng tenant.                          |
| Quá trình triển khai dừng ở bước đẩy ACR   | Kiểm tra Docker Desktop đang chạy và người dùng có `AcrPush` trên registry.             |
| Mô hình trả về 404 / triển khai không tìm thấy | Tên triển khai mô hình trong `agent.yaml` phải khớp với triển khai trong dự án Foundry.     |
| Tác nhân lưu trữ bị kẹt ở `Provisioning`         | Xác minh khu vực dự án có [hỗ trợ tác nhân lưu trữ](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability) và còn hạn mức.      |
| Playground trả về 401                      | Đăng nhập lại tiện ích Foundry từ thanh hoạt động của VS Code.                                   |

Để có hướng dẫn chi tiết hơn, mỗi bài lab đều có tài liệu `08-troubleshooting.md` riêng - dẫn người học đến đó:

- Lab 01: [`workshop/lab01-single-agent/docs/08-troubleshooting.md`](../workshop/lab01-single-agent/docs/08-troubleshooting.md)
- Lab 02: [`workshop/lab02-multi-agent/docs/08-troubleshooting.md`](../workshop/lab02-multi-agent/docs/08-troubleshooting.md)

---

## Tùy chỉnh buổi học này

Bạn có thể điều chỉnh hội thảo theo đối tượng người học. Các biến thể phổ biến:

- **Đối tượng phía backend:** dành nhiều thời gian hơn cho `agent.yaml`, Docker, và ACR; rút ngắn demo playground.
- **Đối tượng nhà phát triển không chuyên:** ở trong giao diện tiện ích Foundry để scaffold; giảm các bước CLI.
- **Thời gian 60 phút một kênh:** chỉ trình bày giới thiệu, demo, và Lab 01.
- **Chỉ định dạng dành cho hội thảo (không có slide):** mở cả hai README của phòng lab và sử dụng chúng làm kịch bản chính.

Nếu bạn mở rộng các phòng lab, vui lòng đóng góp các thay đổi qua PR để các người đào tạo khác được hưởng lợi.

---

## Tài nguyên bổ sung

- [Tài liệu Microsoft Foundry](https://learn.microsoft.com/azure/ai-foundry/)
- [Tổng quan về đại lý được lưu trữ](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents)
- [Bắt đầu nhanh: triển khai đại lý được lưu trữ đầu tiên của bạn (`azd`)](https://learn.microsoft.com/azure/foundry/agents/quickstarts/quickstart-hosted-agent?pivots=azd)
- [Triển khai đại lý được lưu trữ (hướng dẫn)](https://learn.microsoft.com/azure/foundry/agents/how-to/deploy-hosted-agent)
- [Microsoft Agent Framework](https://learn.microsoft.com/agent-framework/)
- [Bộ công cụ Microsoft Foundry cho VS Code](https://marketplace.visualstudio.com/items?itemName=ms-windows-ai-studio.windows-ai-studio)

---

## Liên hệ

Nếu bạn có câu hỏi về việc tổ chức phiên này, vui lòng mở một issue trên [kho lưu trữ hội thảo](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab/issues) và gắn thẻ người phụ trách.

| Vai trò             | Tên            | GitHub                                                  |
|---------------------|----------------|---------------------------------------------------------|
| Người phụ trách / liên hệ | Shivam Goyal   | [@ShivamGoyal03](https://github.com/ShivamGoyal03)      |

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Tuyên bố miễn trừ trách nhiệm**:
Tài liệu này đã được dịch bằng dịch vụ dịch thuật AI [Co-op Translator](https://github.com/Azure/co-op-translator). Mặc dù chúng tôi cố gắng đảm bảo độ chính xác, xin lưu ý rằng bản dịch tự động có thể chứa lỗi hoặc sai sót. Tài liệu gốc bằng ngôn ngữ gốc nên được coi là nguồn tin chính thức. Đối với thông tin quan trọng, nên sử dụng dịch vụ dịch thuật chuyên nghiệp bởi con người. Chúng tôi không chịu trách nhiệm về bất kỳ hiểu lầm hoặc giải thích sai nào phát sinh từ việc sử dụng bản dịch này.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->