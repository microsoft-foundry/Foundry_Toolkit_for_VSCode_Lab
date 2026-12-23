# Mô-đun 4 - Kiểm thử cục bộ

⏱️ ~10 phút

Trong mô-đun này, bạn chạy agent trên máy cục bộ và xác thực rằng agent hoạt động chính xác bằng cách sử dụng **các bài kiểm thử chức năng theo luồng thành công**. Bạn sẽ sử dụng Agent Inspector (giao diện người dùng trực quan) hoặc các lệnh gọi HTTP trực tiếp để xác nhận agent tạo ra phản hồi có cấu trúc và chính xác.

### Quy trình kiểm thử cục bộ

```mermaid
flowchart TD
    A["Start agent server"] --> B["Open Agent Inspector"]
    B --> C["Send test input"]
    C --> D["Agent produces 
    structured output"]
    D --> E["Validate output 
    against expected behavior"]
    style A fill:#4A90D9,color:#fff
    style B fill:#7B68EE,color:#fff
    style C fill:#7B68EE,color:#fff
    style D fill:#E67E22,color:#fff
    style E fill:#27AE60,color:#fff
```

---

## Tùy chọn 1: Nhấn F5 - Gỡ lỗi bằng Agent Inspector (được khuyên dùng)

### Khởi chạy trình gỡ lỗi

1. Mở **executive-summary-agent/** thư mục trực tiếp trong VS Code (`File → Open Folder`).
2. Mở **Chạy và gỡ lỗi** ngăn (`Ctrl+Shift+D`).
3. Chọn **Debug Local Agent HTTP Server** trong danh sách thả xuống.
4. Nhấn **F5** (hoặc nhấp vào ▶ Bắt đầu gỡ lỗi).

> ⚠️ **Quan trọng: Chọn trình thông dịch Python**
> Nếu bạn gặp lỗi "ModuleNotFoundError" hoặc trình gỡ lỗi không khởi động được, bạn phải yêu cầu VS Code sử dụng môi trường ảo của mình:
  > 1. Nhấn `Ctrl+Shift+P` $\rightarrow$ nhập **Python: Select Interpreter**.
  > 2. Chọn trình thông dịch nằm trong `.venv` thư mục (ví dụ: `.\.venv\Scripts\python.exe` trên Windows).
  > 3. Khởi động lại phiên gỡ lỗi.
> Nếu vẫn gặp lỗi, hãy cập nhật thủ công tệp của bạn `tasks.json` như sau:
  > 1. Điều hướng đến `.vscode/tasks.json` tệp
  > 2. Chuyển đến tác vụ có nhãn: `Run Agent HTTP Server`
  > 3. Cập nhật giá trị lệnh như sau:
  >    - **Windows:** `"value": "${workspaceFolder}/.venv/Scripts/python.exe",`
  >    - **macOS/Linux:** `"value": "${workspaceFolder}/.venv/bin/python",`

### Điều gì sẽ xảy ra

1. Máy chủ HTTP khởi động tại `http://localhost:8088/responses`.
2. Ngăn **Agent Inspector** tự động mở ra - một giao diện trò chuyện trực quan để kiểm thử.
3. Các điểm dừng được bật trong `main.py`.

Theo dõi Terminal để tìm:
```
Starting executive summary hosted agent
Executive agent server running on http://localhost:8088
```

> **Nếu Agent Inspector không mở:** Nhấn `Ctrl+Shift+P` → **Foundry Toolkit: Open Agent Inspector**.

![Agent Inspector đã kết nối với localhost:8088 và hiển thị phản hồi Tóm tắt điều hành](../../../../../translated_images/vi/05-agent-inspector-response.9d761cc9bd77818b.webp)

> *Ảnh chụp màn hình có thể hiển thị thương hiệu 'AI TOOLKIT' cũ hơn từ phiên bản tiện ích mở rộng trước đây.*

---

## Tùy chọn 2: Kiểm thử qua Terminal (phương án thay thế)

Khởi chạy agent trong một terminal, gửi yêu cầu từ terminal khác:

```bash
# Terminal 1: Start agent
cd executive-summary-agent/
source .venv/bin/activate
python main.py
```

```bash
# Terminal 2: Send test (curl)
curl -sS -X POST http://localhost:8088/responses \
  -H "Content-Type: application/json" \
  -d '{"input": "The API latency increased due to thread pool exhaustion caused by sync calls in v3.2.", "stream": false}'
```

---

## Kiểm thử tình huống: Xác thực chức năng theo luồng thành công

Chạy **cả ba** tình huống bên dưới. Các tình huống này xác thực rằng agent tạo ra đầu ra có cấu trúc và chính xác cho những dữ liệu đầu vào thực tế.

![Ngăn Chạy và gỡ lỗi của VS Code hiển thị Agent Inspector đang chạy với phản hồi tóm tắt điều hành](../../../../../translated_images/vi/04-local-testing.0c9b1b37b14b0b25.webp)

### Tình huống 1: Sự cố CNTT - Độ trễ API tăng đột biến

**Đầu vào:**
```
The API latency increased from 200ms to 2s after deploying v3.2.
Root cause: thread pool starvation from synchronous calls in /orders.
Rolled back at 10:14.
```

**Hành vi mong đợi:**
- ✅ Tuân theo cấu trúc "Tóm tắt điều hành" (Điều gì đã xảy ra / Ảnh hưởng đến hoạt động kinh doanh / Bước tiếp theo)
- ✅ Không dùng thuật ngữ chuyên môn (không có "thread pool", không có "/orders", không có "v3.2")
- ✅ Nêu rõ ảnh hưởng đến hoạt động kinh doanh (ví dụ: người dùng gặp phải tình trạng chậm trễ)
- ✅ Có bước tiếp theo (ví dụ: đã triển khai bản sửa lỗi, đang theo dõi)

---

### Tình huống 2: Quy trình dữ liệu - Lỗi ETL

**Đầu vào:**
```
The nightly ETL job failed because the upstream schema changed. APAC dashboards show missing data.
```

**Hành vi mong đợi:**
- ✅ Tóm tắt lỗi làm mới dữ liệu bằng ngôn ngữ dễ hiểu
- ✅ Đề cập đến ảnh hưởng đối với bảng thông tin APAC
- ✅ Có bước tiếp theo để khắc phục
- ✅ KHÔNG đề cập đến "ETL", "schema" hoặc các thuật ngữ kỹ thuật khác

---

### Tình huống 3: Bảo mật - Thông tin xác thực bị lộ

**Đầu vào:**
```
Static analysis flagged a hardcoded secret in the repository.
The secret may have been exposed in commit history.
```

**Hành vi mong đợi:**
- ✅ Mô tả một vấn đề/bảo mật thông tin xác thực bằng ngôn ngữ phù hợp với lãnh đạo
- ✅ Nêu rõ rủi ro tiềm ẩn (truy cập trái phép)
- ✅ Nêu biện pháp khắc phục (xoay vòng thông tin xác thực, kiểm tra)
- ✅ KHÔNG bao gồm các thuật ngữ như "static analysis", "commit history" hoặc "hardcoded"

---

## Tiêu chí xác thực

Với mỗi tình huống, hãy kiểm tra:

| # | Tiêu chí | Điều kiện đạt |
|---|----------|---------------|
| 1 | **Cấu trúc** | Phản hồi sử dụng định dạng "Tóm tắt điều hành" với đủ cả ba gạch đầu dòng |
| 2 | **Ngôn ngữ dễ hiểu** | Không có thuật ngữ chuyên môn mà lãnh đạo khó hiểu |
| 3 | **Độ chính xác** | Bản tóm tắt phản ánh đúng thông tin đầu vào - không bịa thêm chi tiết |
| 4 | **Ngắn gọn** | Phản hồi dưới 100 từ |
| 5 | **Bước tiếp theo** | Nêu rõ hành động hoặc biện pháp giảm thiểu |

---

## Mẹo gỡ lỗi

| Vấn đề | Cách khắc phục |
|-------|-----|
| Agent không khởi động | Kiểm tra `.env` các giá trị, xác minh venv đã được kích hoạt, chạy `pip install -r requirements.txt` |
| Phản hồi trống hoặc chung chung | Xem lại hướng dẫn trong `main.py` - đảm bảo đã chỉ định định dạng đầu ra |
| Phản hồi có thuật ngữ chuyên môn | Tăng cường các quy tắc "loại bỏ thuật ngữ kỹ thuật" trong hướng dẫn |
| Agent Inspector không mở | `Ctrl+Shift+P` → **Foundry Toolkit: Open Agent Inspector** |
| Lỗi mô hình trong Terminal | Xác minh `AZURE_AI_MODEL_DEPLOYMENT_NAME` khớp chính xác (phân biệt chữ hoa chữ thường) |

---

### ✅ Điểm kiểm tra

- [ ] Agent khởi động cục bộ mà không có lỗi
- [ ] Agent Inspector mở ra và hiển thị giao diện trò chuyện (nếu dùng F5)
- [ ] **Tình huống 1** (sự cố CNTT) - Tóm tắt điều hành có cấu trúc, không dùng thuật ngữ chuyên môn
- [ ] **Tình huống 2** (quy trình dữ liệu) - bản tóm tắt phù hợp, nêu rõ ảnh hưởng đến hoạt động kinh doanh
- [ ] **Tình huống 3** (cảnh báo bảo mật) - truyền đạt rủi ro phù hợp
- [ ] Tất cả phản hồi đều tuân theo cấu trúc đầu ra đã xác định

> **Lưu các phản hồi của bạn** (sao chép hoặc chụp ảnh màn hình) - bạn sẽ so sánh chúng với kết quả trên đám mây trong Mô-đun 06.

---

**Trước:** [03 - Cấu hình & Viết mã](03-configure-and-code.md) · **Tiếp:** [05 - Triển khai lên Foundry →](05-deploy-to-foundry.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Tuyên bố miễn trừ trách nhiệm**:
Tài liệu này đã được dịch bằng dịch vụ dịch thuật AI [Co-op Translator](https://github.com/Azure/co-op-translator). Mặc dù chúng tôi cố gắng đảm bảo độ chính xác, xin lưu ý rằng bản dịch tự động có thể chứa lỗi hoặc sai sót. Tài liệu gốc bằng ngôn ngữ gốc nên được coi là nguồn tin chính thức. Đối với thông tin quan trọng, nên sử dụng dịch vụ dịch thuật chuyên nghiệp bởi con người. Chúng tôi không chịu trách nhiệm về bất kỳ hiểu lầm hoặc giải thích sai nào phát sinh từ việc sử dụng bản dịch này.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->