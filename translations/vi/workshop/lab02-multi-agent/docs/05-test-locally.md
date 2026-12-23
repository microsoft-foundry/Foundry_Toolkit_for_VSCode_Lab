# Mô-đun 5 - Kiểm thử cục bộ

⏱️ ~15 phút

Trong mô-đun này, bạn chạy quy trình làm việc đa tác tử trên máy cục bộ, kiểm thử bằng Agent Inspector và xác minh cả bốn tác tử cùng công cụ MCP hoạt động chính xác trước khi triển khai.

---

## Bước 1: Khởi động máy chủ tác tử

### Tùy chọn A: Sử dụng tác vụ VS Code (khuyên dùng)

1. Mở `workshop/lab02-multi-agent/PersonalCareerCopilot/` làm thư mục VS Code của bạn.
2. Nhấn `Ctrl+Shift+P` → nhập **Tasks: Run Task** → chọn **Run Agent HTTP Server**.
3. Tác vụ khởi động máy chủ với debugpy được đính kèm trên cổng `5679` và tác tử trên cổng `8088`.
4. Chờ cho đến khi đầu ra hiển thị thông báo khởi động, sau đó là thông báo sẵn sàng của chính máy chủ (các dòng nhật ký khác có thể xuất hiện xen giữa):

```
INFO:resume-job-fit:Starting Resume -> Job Fit Evaluator HTTP server...
...
INFO:hypercorn.error:Running on http://0.0.0.0:8088 (CTRL + C to quit)
```

### Tùy chọn B: Sử dụng F5 (chế độ gỡ lỗi)

1. Nhấn `F5` → chọn **Debug Local Agent HTTP Server**.
2. Máy chủ khởi động với khả năng hỗ trợ điểm ngắt đầy đủ - hữu ích khi kiểm tra phản hồi MCP hoặc đầu ra của tác tử.

---

## Bước 2: Mở Agent Inspector

1. Nhấn `Ctrl+Shift+P` → nhập **Foundry Toolkit: Open Agent Inspector**.
2. Agent Inspector mở dưới dạng bảng VS Code được kết nối với `http://localhost:8088`.
3. Bạn sẽ thấy giao diện tác tử sẵn sàng nhận tin nhắn.

![Agent Inspector đã mở và sẵn sàng - Playground hiển thị lời nhắc chào mừng](../../../../../translated_images/vi/04-debug-console-matching-input.ed5c06395e25aec0.webp)

> **Nếu Agent Inspector không mở:** Đảm bảo máy chủ đã khởi động hoàn toàn (bạn thấy `Running on http://0.0.0.0:8088` nhật ký). Nếu cổng 5679 đang bận, xem [Mô-đun 8 - Khắc phục sự cố](08-troubleshooting.md).

---

## Bước 2b: (Tùy chọn) Mở Workflow Visualizer

Foundry Toolkit bao gồm một **Workflow Visualizer** theo thời gian thực, hiển thị cách các tác tử tương tác khi đồ thị thực thi. Công cụ này đặc biệt hữu ích khi gỡ lỗi đa tác tử.

1. Nhấn `Ctrl+Shift+P` → nhập **Foundry Toolkit: Open Visualizer for Hosted Agents**.
2. Một tab VS Code mới sẽ mở, hiển thị đồ thị thực thi trực tiếp.
3. Khi bạn gửi tin nhắn trong Agent Inspector, trình trực quan hóa sẽ tự động cập nhật - các nút màu xanh lá biểu thị tác tử đã hoàn tất, còn các cạnh hoạt họa cho thấy dữ liệu đang luân chuyển giữa chúng.

> **Xung đột cổng:** Nếu cổng của trình trực quan hóa đã được sử dụng, hãy đổi cổng đó trong VS Code Settings → **Extensions** → **Microsoft Foundry Configuration** → **Hosted Agents: Visualizer Port**.

---

## Bước 3: Chạy kiểm thử nhanh

Chạy lần lượt hai bài kiểm thử này. Mỗi bài kiểm thử một phần ngày càng lớn hơn của quy trình làm việc.

### Kiểm thử 1: Sơ yếu lý lịch cơ bản + mô tả công việc

Dán nội dung sau vào Agent Inspector:

```
Resume:
Jane Doe
Senior Software Engineer with 5 years of experience in Python, Django, and AWS.
Built microservices handling 10K+ requests/second. Led a team of 4 developers.
Certifications: AWS Solutions Architect Associate.
Education: B.S. Computer Science, State University.

Job Description:
Senior Cloud Engineer at Contoso Ltd.
Required: Python, Azure, Kubernetes, Terraform, CI/CD pipelines.
Preferred: Go, monitoring (Prometheus/Grafana), cost optimization.
Experience: 5+ years in cloud infrastructure.
Certifications: Azure Solutions Architect Expert preferred.
```

**Cấu trúc đầu ra dự kiến:**

Phản hồi phải chứa đầu ra từ cả bốn tác tử theo thứ tự:

1. **Đầu ra của Resume Parser** - Hai phần có nhãn: `[PARSED RESUME]` (hồ sơ ứng viên với các kỹ năng được nhóm) và `[JOB DESCRIPTION PASS-THROUGH]` (nội dung JD nguyên văn được chuyển cho JD Agent)
2. **Đầu ra của JD Agent** - Các yêu cầu có cấu trúc, trong đó kỹ năng bắt buộc và kỹ năng ưu tiên được phân biệt
3. **Đầu ra của Matching Agent** - Điểm phù hợp (0-100) kèm phần phân tích, kỹ năng phù hợp, kỹ năng còn thiếu và khoảng trống
4. **Đầu ra của Gap Analyzer** - Thẻ khoảng trống riêng cho từng kỹ năng còn thiếu, mỗi thẻ có URL Microsoft Learn

![Agent Inspector hiển thị phản hồi hoàn chỉnh với điểm phù hợp, thẻ khoảng trống và URL Microsoft Learn](../../../../../translated_images/vi/05-inspector-test1-complete-response.8c63a52995899333.webp)

![Bảng phản hồi của Agent Inspector hiển thị tài nguyên học tập cùng liên kết Microsoft Learn](../../../../../translated_images/vi/04-inspector-streaming-output.df2781aaa02df6bc.webp)

### Những điều cần xác minh trong Kiểm thử 1

| Kiểm tra | Kết quả dự kiến | Đạt? |
|-------|----------|-------|
| Phản hồi có điểm phù hợp | Một số từ 0-100 kèm phần phân tích | |
| Các kỹ năng phù hợp được liệt kê | Python, CI/CD (một phần), v.v. | |
| Các kỹ năng còn thiếu được liệt kê | Azure, Kubernetes, Terraform, v.v. | |
| Có thẻ khoảng trống cho từng kỹ năng còn thiếu | Một thẻ cho mỗi kỹ năng | |
| Có URL Microsoft Learn | Liên kết `learn.microsoft.com` thật | |
| Không có thông báo lỗi trong phản hồi | Đầu ra có cấu trúc rõ ràng | |

### Kiểm thử 2: Trường hợp biên - ứng viên có độ phù hợp cao

Dán một sơ yếu lý lịch gần như khớp với JD để xác minh GapAnalyzer xử lý các tình huống có độ phù hợp cao:

```
Resume:
Alex Chen
Senior Cloud Engineer with 7 years of experience.
Skills: Python, Azure (AKS, Functions, DevOps), Kubernetes, Terraform, CI/CD (GitHub Actions, Azure Pipelines), Go, Prometheus, Grafana, cost optimization.
Certifications: Azure Solutions Architect Expert, Azure DevOps Engineer Expert.
Led infrastructure migration to Azure for 3 enterprise clients.
Education: M.S. Computer Science, Tech University.

Job Description:
Senior Cloud Engineer at Contoso Ltd.
Required: Python, Azure, Kubernetes, Terraform, CI/CD pipelines.
Preferred: Go, monitoring (Prometheus/Grafana), cost optimization.
Experience: 5+ years in cloud infrastructure.
Certifications: Azure Solutions Architect Expert preferred.
```

**Hành vi dự kiến:**
- Điểm phù hợp phải là **80+** (hầu hết kỹ năng đều phù hợp)
- Các thẻ khoảng trống nên tập trung vào việc hoàn thiện/khả năng sẵn sàng phỏng vấn thay vì học kiến thức nền tảng
- Hướng dẫn của GapAnalyzer ghi: "Nếu điểm phù hợp >= 80, tập trung vào việc hoàn thiện/khả năng sẵn sàng phỏng vấn"

---

## Bước 4: Kiểm thử bằng dữ liệu của bạn (tùy chọn)

Thử dán sơ yếu lý lịch của bạn cùng một mô tả công việc thực tế. Việc này giúp xác minh:

- Các tác tử xử lý được nhiều định dạng sơ yếu lý lịch khác nhau (theo trình tự thời gian, theo chức năng, kết hợp)
- JD Agent xử lý được nhiều kiểu JD khác nhau (gạch đầu dòng, đoạn văn, có cấu trúc)
- Công cụ MCP trả về tài nguyên phù hợp với các kỹ năng thực tế
- Các thẻ khoảng trống được cá nhân hóa theo hồ sơ cụ thể của bạn

> **Quyền riêng tư - Đường dẫn A (Foundry trên đám mây):** Văn bản sơ yếu lý lịch và JD được gửi đến triển khai Azure OpenAI của bạn để suy luận. Cơ sở hạ tầng của workshop không ghi nhật ký hoặc lưu trữ dữ liệu này. Hãy dùng tên giữ chỗ (ví dụ: "Jane Doe") nếu bạn muốn.
>
> **Quyền riêng tư - Đường dẫn B (Foundry Local):** Cả bốn tác tử đều thực hiện suy luận hoàn toàn trên thiết bị của bạn. Văn bản sơ yếu lý lịch và mô tả công việc của bạn **không bao giờ rời khỏi máy tính**. Lệnh gọi ra bên ngoài duy nhất là công cụ MCP truy xuất tài nguyên từ `https://learn.microsoft.com/api/mcp`; truy vấn đó chỉ chứa tên kỹ năng, không chứa dữ liệu cá nhân của bạn.

---

### Điểm kiểm tra

- [ ] Máy chủ khởi động thành công trên cổng `8088` (nhật ký hiển thị `Running on http://0.0.0.0:8088`)
- [ ] Agent Inspector đã mở và kết nối với tác tử
- [ ] Kiểm thử 1: Phản hồi hoàn chỉnh có điểm phù hợp, kỹ năng phù hợp/kỹ năng còn thiếu, thẻ khoảng trống và URL Microsoft Learn
- [ ] Kiểm thử 2: Ứng viên có độ phù hợp cao đạt điểm từ 80 trở lên với các đề xuất tập trung vào việc hoàn thiện
- [ ] Có đầy đủ mọi thẻ khoảng trống (mỗi kỹ năng còn thiếu một thẻ, không bị cắt bớt)
- [ ] Không có lỗi hoặc dấu vết ngăn xếp trong cửa sổ dòng lệnh của máy chủ

---

**Trước:** [04 - Các mẫu điều phối](04-orchestration-patterns.md) · **Tiếp theo:** [06 - Triển khai lên Foundry →](06-deploy-to-foundry.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Tuyên bố miễn trừ trách nhiệm**:
Tài liệu này đã được dịch bằng dịch vụ dịch thuật AI [Co-op Translator](https://github.com/Azure/co-op-translator). Mặc dù chúng tôi cố gắng đảm bảo độ chính xác, xin lưu ý rằng bản dịch tự động có thể chứa lỗi hoặc sai sót. Tài liệu gốc bằng ngôn ngữ gốc nên được coi là nguồn tin chính thức. Đối với thông tin quan trọng, nên sử dụng dịch vụ dịch thuật chuyên nghiệp bởi con người. Chúng tôi không chịu trách nhiệm về bất kỳ hiểu lầm hoặc giải thích sai nào phát sinh từ việc sử dụng bản dịch này.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->