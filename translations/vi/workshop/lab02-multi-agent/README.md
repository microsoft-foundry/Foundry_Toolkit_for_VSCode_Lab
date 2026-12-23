# Lab 02 - Quy trình làm việc đa tác nhân: Đánh giá Resume → Phù hợp công việc

## Tổng quan

Trong bài lab thực hành này, bạn sẽ xây dựng một **ứng dụng đa tác nhân theo quy trình làm việc** sử dụng Foundry Toolkit trong VS Code và triển khai nó trên Microsoft Foundry Agent Service.

**Bạn sẽ xây dựng:** một công cụ Đánh giá Resume → Phù hợp công việc phân tích hồ sơ xin việc và mô tả công việc, cho điểm mức độ phù hợp và tạo ra lộ trình học tập cá nhân hóa sử dụng tài nguyên Microsoft Learn.

---

## Kiến trúc

```mermaid
flowchart TD
    A["User Input"] --> B["Resume Parser"]
    B -->|"[PARSED RESUME] + [JOB DESCRIPTION PASS-THROUGH]"| C["Job Description Agent"]
    C -->|"[JD REQUIREMENTS] + [PARSED RESUME PASS-THROUGH]"| D["Matching Agent"]
    D -->|fit report + gaps| E["Gap Analyzer + Microsoft Learn MCP"]
    E -->|fit score + roadmap| F["Output"]

    style A fill:#4A90D9,color:#fff
    style B fill:#7B68EE,color:#fff
    style C fill:#7B68EE,color:#fff
    style D fill:#E67E22,color:#fff
    style E fill:#27AE60,color:#fff
    style F fill:#4A90D9,color:#fff
```

**Cách nó hoạt động:**
1. Người dùng dán hồ sơ xin việc và mô tả công việc.
2. **ResumeParser** phân tích hồ sơ xin việc và sao chép nguyên văn JD vào một mục `[JOB DESCRIPTION PASS-THROUGH]`.
3. **JD Agent** trích xuất các yêu cầu có cấu trúc từ phần chuyển tiếp, sau đó chuyển `[PARSED RESUME]` làm `[PARSED RESUME PASS-THROUGH]`.
4. **MatchingAgent** so sánh `[PARSED RESUME PASS-THROUGH]` với `[JD REQUIREMENTS]` và tạo ra điểm phù hợp.
5. **GapAnalyzer** biến các khoảng cách thành một lộ trình thực tiễn và lấy các liên kết Microsoft Learn thực tế qua MCP.

---

## Yêu cầu trước

Hoàn thành Lab 01 trước:

- [Lab 01 - Tác nhân đơn](../lab01-single-agent/README.md)

---

## Phần 1: Đọc các mô-đun theo thứ tự

Xem toàn bộ lộ trình học tập tại:

- [Tài liệu Lab 2 - Yêu cầu trước](docs/00-prerequisites.md)
- [Tài liệu Lab 2 - Toàn bộ lộ trình học](docs/README.md)
- [Hướng dẫn chạy PersonalCareerCopilot](PersonalCareerCopilot/README.md)

---

## Phần 2: Xây dựng và kiểm tra quy trình làm việc

1. Sử dụng trình hướng dẫn Foundry Toolkit để tạo cấu trúc dự án dựa trên quy trình làm việc.
2. Sao chép các khối prompt và sơ đồ quy trình làm việc từ `PersonalCareerCopilot/main.py` vào không gian làm việc của bạn.
3. Chạy cục bộ với Agent Inspector và xác minh tất cả bốn tác nhân cùng công cụ MCP.
4. Triển khai tác nhân được lưu trữ lên Foundry khi kiểm thử cục bộ thành công.

---

## Mẫu phối hợp tác nhân

Lab 02 sử dụng **dòng công việc tuần tự**: đầu ra của mỗi tác nhân sẽ được sử dụng làm đầu vào cho tác nhân tiếp theo, và quy trình làm việc trả về phản hồi cuối cùng từ tác nhân cuối cùng. Hai mẫu dưới đây làm cho điều này hoạt động:

- **Chuỗi tuần tự** - `WorkflowBuilder` kết nối ResumeParser → JD Agent → MatchingAgent → GapAnalyzer với một cuộc gọi `add_edge()` cho mỗi bước
- **Chuyển tiếp nội dung** - vì mỗi tác nhân chỉ thấy đầu ra của tác nhân trực tiếp phía trước, ResumeParser và JD Agent sao chép dữ liệu mà các tác nhân phía dưới cần vào các mục chuyển tiếp có nhãn

Tài liệu cũng giải thích lý do tại sao bài lab không sử dụng fan-out/fan-in và cách mở rộng sơ đồ với một tác nhân khác.

Xem [docs/04-orchestration-patterns.md](docs/04-orchestration-patterns.md).

---

**Trước:** [Lab 01 - Tác nhân đơn](../lab01-single-agent/README.md) · **Quay lại:** [Trang chủ Workshop](../../README.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Tuyên bố miễn trừ trách nhiệm**:
Tài liệu này đã được dịch bằng dịch vụ dịch thuật AI [Co-op Translator](https://github.com/Azure/co-op-translator). Mặc dù chúng tôi cố gắng đảm bảo độ chính xác, xin lưu ý rằng bản dịch tự động có thể chứa lỗi hoặc sai sót. Tài liệu gốc bằng ngôn ngữ gốc nên được coi là nguồn tin chính thức. Đối với thông tin quan trọng, nên sử dụng dịch vụ dịch thuật chuyên nghiệp bởi con người. Chúng tôi không chịu trách nhiệm về bất kỳ hiểu lầm hoặc giải thích sai nào phát sinh từ việc sử dụng bản dịch này.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->