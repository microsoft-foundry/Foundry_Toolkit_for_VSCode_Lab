# โมดูล 4 - ทดสอบในเครื่อง

⏱️ ~10 นาที

ในโมดูลนี้ คุณจะเรียกใช้เอเจนต์ในเครื่องและตรวจสอบว่าทำงานได้อย่างถูกต้องโดยใช้ **การทดสอบการทำงานในกรณีปกติ**. คุณจะใช้ Agent Inspector (ส่วนติดต่อผู้ใช้แบบภาพ) หรือเรียกใช้ HTTP โดยตรงเพื่อยืนยันว่าเอเจนต์สร้างคำตอบที่มีโครงสร้างและถูกต้องแม่นยำ

### ขั้นตอนการทดสอบในเครื่อง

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

## ตัวเลือกที่ 1: กด F5 - ดีบักด้วย Agent Inspector (แนะนำ)

### เริ่มดีบักเกอร์

1. เปิดโฟลเดอร์ **executive-summary-agent/** โดยตรงใน VS Code (`File → Open Folder`).
2. เปิดแผง **Run and Debug** ขึ้นมา (`Ctrl+Shift+D`).
3. เลือก **Debug Local Agent HTTP Server** จากเมนูดรอปดาวน์
4. กด **F5** (หรือคลิก ▶ Start Debugging).

> ⚠️ **สำคัญ: เลือก Python Interpreter ของคุณ**
> หากพบ "ModuleNotFoundError" หรือดีบักเกอร์เริ่มทำงานไม่ได้ คุณต้องตั้งค่าให้ VS Code ใช้สภาพแวดล้อมเสมือนของคุณ:
  > 1. กด `Ctrl+Shift+P` $\rightarrow$ แล้วพิมพ์ **Python: Select Interpreter**.
  > 2. เลือก interpreter ที่อยู่ในโฟลเดอร์ `.venv` ของโปรเจ็กต์ (เช่น `.\.venv\Scripts\python.exe` บน Windows).
  > 3. เริ่มเซสชันดีบักใหม่
> หากยังพบข้อผิดพลาด ให้อัปเดตไฟล์ด้วยตนเอง `tasks.json` ดังนี้:
  > 1. ไปที่ `.vscode/tasks.json` ไฟล์
  > 2. ไปที่งานที่มีป้ายกำกับว่า: `Run Agent HTTP Server`
  > 3. อัปเดตค่าคำสั่งดังนี้:
  >    - **Windows:** `"value": "${workspaceFolder}/.venv/Scripts/python.exe",`
  >    - **macOS/Linux:** `"value": "${workspaceFolder}/.venv/bin/python",`

### สิ่งที่จะเกิดขึ้น

1. เซิร์ฟเวอร์ HTTP จะเริ่มทำงานที่ `http://localhost:8088/responses`.
2. แผง **Agent Inspector** จะเปิดขึ้นโดยอัตโนมัติ - เป็นส่วนติดต่อแชตแบบภาพสำหรับการทดสอบ
3. เปิดใช้เบรกพอยต์ใน `main.py`.

ดูข้อความใน Terminal สำหรับ:
```
Starting executive summary hosted agent
Executive agent server running on http://localhost:8088
```

> **หาก Agent Inspector ไม่เปิดขึ้น:** กด `Ctrl+Shift+P` → **Foundry Toolkit: Open Agent Inspector**.

![Agent Inspector เชื่อมต่อกับ localhost:8088 และแสดงคำตอบสรุปสำหรับผู้บริหาร](../../../../../translated_images/th/05-agent-inspector-response.9d761cc9bd77818b.webp)

> *ภาพหน้าจออาจแสดงแบรนด์ 'AI TOOLKIT' รุ่นเก่าจากส่วนขยายเวอร์ชันก่อนหน้า.*

---

## ตัวเลือกที่ 2: ทดสอบผ่าน Terminal (ทางเลือก)

เริ่มเอเจนต์ในเทอร์มินัลหนึ่ง แล้วส่งคำขอจากอีกเทอร์มินัลหนึ่ง:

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

## การทดสอบสถานการณ์: ตรวจสอบการทำงานในกรณีปกติ

เรียกใช้ **ทั้งสาม** สถานการณ์ด้านล่างนี้ เพื่อยืนยันว่าเอเจนต์สร้างผลลัพธ์ที่ถูกต้องและมีโครงสร้างสำหรับข้อมูลนำเข้าที่สมจริง

![แผง Run and Debug ของ VS Code แสดง Agent Inspector ที่กำลังทำงานพร้อมคำตอบสรุปสำหรับผู้บริหาร](../../../../../translated_images/th/04-local-testing.0c9b1b37b14b0b25.webp)

### สถานการณ์ที่ 1: เหตุขัดข้องด้าน IT - API ทำงานช้าลงอย่างรวดเร็ว

**ข้อมูลนำเข้า:**
```
The API latency increased from 200ms to 2s after deploying v3.2.
Root cause: thread pool starvation from synchronous calls in /orders.
Rolled back at 10:14.
```

**พฤติกรรมที่คาดหวัง:**
- ✅ ทำตามโครงสร้าง "Executive Summary" (สิ่งที่เกิดขึ้น / ผลกระทบทางธุรกิจ / ขั้นตอนถัดไป)
- ✅ ไม่มีศัพท์เทคนิค (ไม่มี "thread pool" ไม่มี "/orders" และไม่มี "v3.2")
- ✅ ระบุผลกระทบทางธุรกิจอย่างชัดเจน (เช่น ผู้ใช้พบความล่าช้า)
- ✅ ระบุขั้นตอนถัดไป (เช่น ติดตั้งการแก้ไขแล้ว และกำลังเฝ้าติดตาม)

---

### สถานการณ์ที่ 2: ไปป์ไลน์ข้อมูล - ETL ล้มเหลว

**ข้อมูลนำเข้า:**
```
The nightly ETL job failed because the upstream schema changed. APAC dashboards show missing data.
```

**พฤติกรรมที่คาดหวัง:**
- ✅ สรุปความล้มเหลวในการรีเฟรชข้อมูลด้วยภาษาที่เข้าใจง่าย
- ✅ กล่าวถึงผลกระทบต่อแดชบอร์ด APAC
- ✅ ระบุขั้นตอนถัดไปในการแก้ไข
- ✅ ไม่กล่าวถึง "ETL", "schema" หรือคำศัพท์ทางเทคนิคอื่นๆ

---

### สถานการณ์ที่ 3: ความปลอดภัย - ข้อมูลรับรองถูกเปิดเผย

**ข้อมูลนำเข้า:**
```
Static analysis flagged a hardcoded secret in the repository.
The secret may have been exposed in commit history.
```

**พฤติกรรมที่คาดหวัง:**
- ✅ อธิบายปัญหา/ด้านความปลอดภัยของข้อมูลรับรองด้วยภาษาที่ผู้บริหารเข้าใจได้
- ✅ ระบุความเสี่ยงที่อาจเกิดขึ้น (การเข้าถึงโดยไม่ได้รับอนุญาต)
- ✅ ระบุวิธีแก้ไข (การหมุนเวียนข้อมูลรับรอง การตรวจสอบ)
- ✅ ไม่มีคำอย่าง "static analysis", "commit history" หรือ "hardcoded"

---

## เกณฑ์การตรวจสอบ

ตรวจสอบแต่ละสถานการณ์ดังนี้:

| # | เกณฑ์ | เงื่อนไขการผ่าน |
|---|----------|---------------|
| 1 | **โครงสร้าง** | คำตอบใช้รูปแบบ "Executive Summary" พร้อมหัวข้อย่อยทั้งสามข้อ |
| 2 | **ภาษาที่เข้าใจง่าย** | ไม่มีศัพท์เทคนิคที่ผู้บริหารอาจไม่เข้าใจ |
| 3 | **ความถูกต้อง** | สรุปตรงกับข้อมูลนำเข้า - ไม่มีรายละเอียดที่แต่งขึ้น |
| 4 | **ความกระชับ** | คำตอบมีความยาวไม่เกิน 100 คำ |
| 5 | **ขั้นตอนถัดไป** | ระบุการดำเนินการหรือวิธีบรรเทาปัญหาอย่างชัดเจน |

---

## เคล็ดลับการดีบัก

| ปัญหา | วิธีแก้ไข |
|-------|-----|
| เอเจนต์ไม่เริ่มทำงาน | ตรวจสอบ `.env` ค่า ตรวจสอบว่าเปิดใช้งาน venv แล้ว และเรียกใช้ `pip install -r requirements.txt` |
| คำตอบว่างเปล่าหรือเป็นคำตอบทั่วไป | ตรวจทานคำแนะนำใน `main.py` - ตรวจสอบว่าระบุรูปแบบผลลัพธ์แล้ว |
| คำตอบมีศัพท์เฉพาะทาง | เพิ่มความเข้มงวดให้กฎ "ลบคำศัพท์ทางเทคนิค" ในคำแนะนำ |
| Agent Inspector ไม่เปิดขึ้น | `Ctrl+Shift+P` → **Foundry Toolkit: Open Agent Inspector** |
| เกิดข้อผิดพลาดของโมเดลใน Terminal | ตรวจสอบว่า `AZURE_AI_MODEL_DEPLOYMENT_NAME` ตรงกันทุกประการ (แยกตัวพิมพ์เล็กและตัวพิมพ์ใหญ่) |

---

### ✅ จุดตรวจสอบ

- [ ] เอเจนต์เริ่มทำงานในเครื่องโดยไม่มีข้อผิดพลาด
- [ ] Agent Inspector เปิดขึ้นและแสดงส่วนติดต่อแชต (หากใช้ F5)
- [ ] **สถานการณ์ที่ 1** (เหตุขัดข้องด้าน IT) - Executive Summary มีโครงสร้างชัดเจนและไม่มีศัพท์เฉพาะทาง
- [ ] **สถานการณ์ที่ 2** (ไปป์ไลน์ข้อมูล) - สรุปประเด็นที่เกี่ยวข้องพร้อมผลกระทบทางธุรกิจ
- [ ] **สถานการณ์ที่ 3** (การแจ้งเตือนด้านความปลอดภัย) - สื่อสารความเสี่ยงได้อย่างเหมาะสม
- [ ] คำตอบทั้งหมดเป็นไปตามโครงสร้างผลลัพธ์ที่กำหนดไว้

> **บันทึกคำตอบของคุณ** (คัดลอกหรือจับภาพหน้าจอ) - คุณจะนำไปเปรียบเทียบกับผลลัพธ์บนคลาวด์ในโมดูล 06

---

**ก่อนหน้า:** [03 - กำหนดค่าและเขียนโค้ด](03-configure-and-code.md) · **ถัดไป:** [05 - ปรับใช้กับ Foundry →](05-deploy-to-foundry.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**ปฏิเสธความรับผิดชอบ**:
เอกสารนี้ได้รับการแปลโดยใช้บริการแปลภาษา AI [Co-op Translator](https://github.com/Azure/co-op-translator) ขณะที่เราพยายามให้ความถูกต้อง โปรดทราบว่าการแปลโดยอัตโนมัติอาจมีข้อผิดพลาดหรือความไม่ถูกต้อง เอกสารต้นฉบับในภาษาต้นทางควรถูกพิจารณาเป็นแหล่งข้อมูลที่เชื่อถือได้ สำหรับข้อมูลที่สำคัญ แนะนำให้ใช้การแปลโดยมนุษย์มืออาชีพ เราไม่รับผิดชอบต่อความเข้าใจผิดหรือการตีความที่ผิดพลาดที่เกิดขึ้นจากการใช้การแปลนี้
<!-- CO-OP TRANSLATOR DISCLAIMER END -->