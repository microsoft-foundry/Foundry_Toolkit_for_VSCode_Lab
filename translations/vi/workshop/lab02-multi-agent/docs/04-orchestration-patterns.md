# Mô-đun 4 - Các mẫu điều phối

⏱️ ~10 phút

Trong mô-đun này, bạn khám phá các mẫu điều phối được sử dụng trong Resume Job Fit Evaluator và học cách đọc, chỉnh sửa, và mở rộng biểu đồ quy trình. Hiểu các mẫu này là điều cần thiết để gỡ lỗi các vấn đề luồng dữ liệu và xây dựng các [luồng công việc đa tác nhân](https://learn.microsoft.com/agent-framework/workflows/) của riêng bạn.

---

## Mẫu 1: Chuỗi tuần tự

Mẫu cơ bản trong quy trình làm việc là một **chuỗi tuần tự** - output của mỗi tác nhân được truyền trực tiếp vào tác nhân kế tiếp.

```mermaid
flowchart LR
    RP[Resume Parser] --> JD[JD Agent]
    JD --> MA[Matching Agent]
    MA --> GA[Gap Analyzer]
```

Trong mã, mỗi gọi `add_edge()` tạo ra một bước trong chuỗi:

```python
.add_edge(resume_executor, jd_executor)       # ResumeParser output → JD Agent
.add_edge(jd_executor, matching_executor)     # JD Agent output → MatchingAgent
.add_edge(matching_executor, gap_executor)    # MatchingAgent output → GapAnalyzer
```

> **Tại sao tuần tự, không phải fan-out/fan-in?** `WorkflowBuilder` sử dụng **ngữ nghĩa OR** cho các cạnh đầu vào: một thực thi phía hạ nguồn sẽ kích hoạt ngay khi **bất kỳ** người tiền nhiệm nào hoàn thành. Nếu `matching_executor` có hai cạnh đầu vào (từ cả `resume_executor` và `jd_executor`), nó sẽ kích hoạt hai lần - một lần khi ResumeParser kết thúc và một lần khi JD Agent kết thúc - khiến GapAnalyzer cũng chạy hai lần và output xuất hiện hai lần. Chuỗi pipeline tuần tự tránh hoàn toàn điều này.

## Mẫu 2: Truyền tải nội dung

Vì `context_mode="last_agent"` có nghĩa là mỗi thực thi chỉ thấy output **người tiền nhiệm trực tiếp của mình**, các tác nhân trong chuỗi tuần tự phải truyền rõ ràng bất kỳ dữ liệu nào mà các tác nhân phía hạ nguồn cần.

Trong quy trình này:
- **ResumeParser** sao chép JD nguyên văn vào `[JOB DESCRIPTION PASS-THROUGH]` (để JD Agent có thể tìm thấy nó).
- **JD Agent** sao chép `[PARSED RESUME]` nguyên văn vào `[PARSED RESUME PASS-THROUGH]` (để MatchingAgent có thể so sánh cả hai hồ sơ).

```
ResumeParser output
└─ [PARSED RESUME]               ← extracted by JD Agent
└─ [JOB DESCRIPTION PASS-THROUGH] ← extracted by JD Agent

JD Agent output
└─ [JD REQUIREMENTS]             ← extracted by MatchingAgent
└─ [PARSED RESUME PASS-THROUGH]  ← extracted by MatchingAgent
```

Mỗi phần truyền tiếp phải được sao chép **nguyên văn** - tóm tắt hoặc diễn giải lại sẽ làm hỏng tác nhân hạ nguồn phụ thuộc vào nó.

---

## Biểu đồ hoàn chỉnh

Kết hợp các mẫu chuỗi tuần tự và truyền tải nội dung tạo ra quy trình đầy đủ:

```mermaid
flowchart LR
    U[User Input] --> RP[Resume Parser]
    RP --> JD[JD Agent]
    JD --> MA[Matching Agent]
    MA --> GA[Gap Analyzer + MCP]
    GA --> O[Final Output]
```

Công cụ Agent Inspector cũng hiển thị cấu trúc biểu đồ tương tự khi tác nhân đang chạy cục bộ. Tham khảo [Mô-đun 5 - Test Locally](05-test-locally.md) để xem ảnh chụp màn hình.

---

## Đọc mã WorkflowBuilder

Biểu đồ quy trình được xây dựng trong hàm `main()` trong [`PersonalCareerCopilot/main.py`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py). Ba lệnh gọi `add_edge()` xây dựng pipeline tuần tự:

| # | Cạnh | Hiệu ứng |
|---|-------|----------|
| 1 | `resume_executor → jd_executor` | JD Agent nhận `[PARSED RESUME]` + `[JOB DESCRIPTION PASS-THROUGH]` |
| 2 | `jd_executor → matching_executor` | MatchingAgent nhận `[JD REQUIREMENTS]` + `[PARSED RESUME PASS-THROUGH]` |
| 3 | `matching_executor → gap_executor` | GapAnalyzer nhận báo cáo phù hợp + danh sách khoảng trống |

---

## Điều chỉnh biểu đồ

### Thêm một tác nhân mới

Để thêm tác nhân thứ năm (ví dụ, một **InterviewPrepAgent** sau GapAnalyzer):

1. Định nghĩa một hằng số `INTERVIEW_PREP_INSTRUCTIONS`.
2. Tạo các đối tượng `Agent` + `AgentExecutor` (theo mẫu giống như bốn tác nhân hiện có).
3. Thêm `.add_edge(gap_executor, interview_exec)` trong `WorkflowBuilder`.
4. Cập nhật `output_executors=[interview_exec]`.

> **Quan trọng:** `start_executor` là tác nhân duy nhất nhận đầu vào thô từ người dùng. Tất cả các tác nhân khác nhận output từ cạnh thượng nguồn của họ.

---

## Các lỗi phổ biến trong biểu đồ

| Lỗi | Triệu chứng | Sửa |
|---------|------------|-----|
| Thiếu cạnh tới `output_executors` | Tác nhân chạy nhưng output trống | Đảm bảo luôn có đường dẫn từ `start_executor` đến mọi tác nhân trong `output_executors` |
| Phụ thuộc vòng | Vòng lặp vô hạn hoặc hết thời gian | Kiểm tra không có tác nhân nào phản hồi lại tác nhân thượng nguồn |
| Tác nhân trong `output_executors` không có cạnh đầu vào | Output trống | Thêm ít nhất một `add_edge(source, that_agent)` |
| Nhiều `output_executors` không có fan-in | Output chỉ chứa phản hồi của một tác nhân | Sử dụng một tác nhân đầu ra duy nhất để tổng hợp, hoặc chấp nhận nhiều output |
| Thiếu `start_executor` | `ValueError` khi xây dựng | Luôn chỉ định `start_executor` trong `WorkflowBuilder()` |

---

## Gỡ lỗi biểu đồ

### Sử dụng Agent Inspector

1. Khởi động tác nhân cục bộ với phím F5.
2. Mở Agent Inspector (`Ctrl+Shift+P` → **Foundry Toolkit: Mở Agent Inspector**).
3. Gửi một tin nhắn thử nghiệm.
4. Trong bảng phản hồi của Inspector, tìm **output streaming** - nó hiển thị đóng góp của từng tác nhân theo trình tự.


### Sử dụng ghi nhật ký

Thêm ghi nhật ký vào `main.py` để theo dõi luồng dữ liệu:

```python
import logging
logger = logging.getLogger("resume-job-fit")

# In main(), after building the workflow:
logger.info("Workflow graph built with edges: RP→JD, JD→MA, MA→GA")
```

Nhật ký máy chủ hiển thị thứ tự thực thi tác nhân và các lệnh gọi công cụ MCP:

```
INFO:agent_framework:Executing agent: ResumeParser
INFO:agent_framework:Executing agent: JobDescriptionAgent
INFO:agent_framework:Executing agent: MatchingAgent
INFO:agent_framework:Executing agent: GapAnalyzer
INFO:agent_framework:Tool call: search_microsoft_learn_for_plan(skill="Kubernetes")
POST https://learn.microsoft.com/api/mcp → 200
INFO:agent_framework:Tool call: search_microsoft_learn_for_plan(skill="Terraform")
POST https://learn.microsoft.com/api/mcp → 200
```

---

### Kiểm tra

- [ ] Bạn có thể nhận biết hai mẫu điều phối trong quy trình: chuỗi tuần tự và truyền tải nội dung
- [ ] Bạn hiểu tại sao `context_mode="last_agent"` yêu cầu truyền dữ liệu rõ ràng giữa các tác nhân
- [ ] Bạn có thể đọc mã `WorkflowBuilder` và ánh xạ mỗi lần gọi `add_edge()` tới biểu đồ trực quan
- [ ] Bạn biết cách thêm một tác nhân mới vào cuối pipeline
- [ ] Bạn có thể nhận biết các lỗi phổ biến trong biểu đồ và triệu chứng của chúng

---

**Trước:** [03 - Cấu hình Tác nhân & Môi trường](03-configure-agents.md) · **Tiếp:** [05 - Test Locally →](05-test-locally.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Tuyên bố miễn trừ trách nhiệm**:
Tài liệu này đã được dịch bằng dịch vụ dịch thuật AI [Co-op Translator](https://github.com/Azure/co-op-translator). Mặc dù chúng tôi cố gắng đảm bảo độ chính xác, xin lưu ý rằng bản dịch tự động có thể chứa lỗi hoặc sai sót. Tài liệu gốc bằng ngôn ngữ gốc nên được coi là nguồn tin chính thức. Đối với thông tin quan trọng, nên sử dụng dịch vụ dịch thuật chuyên nghiệp bởi con người. Chúng tôi không chịu trách nhiệm về bất kỳ hiểu lầm hoặc giải thích sai nào phát sinh từ việc sử dụng bản dịch này.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->