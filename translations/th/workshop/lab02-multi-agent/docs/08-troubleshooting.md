# โมดูล 8 - การแก้ไขปัญหา

โมดูลนี้ครอบคลุมข้อผิดพลาดที่พบบ่อย วิธีแก้ไข และกลยุทธ์การดีบักที่เกี่ยวข้องกับเวิร์กโฟลว์แบบหลายเอเจนต์โดยเฉพาะ

## ปัญหาเกี่ยวกับผลลัพธ์ของเอเจนต์

### GapAnalyzer แจ้งว่า “ฉันยังไม่มีรายงานที่ตรงกัน”

**อาการ:** คำตอบจาก GapAnalyzer ขอให้คุณวางรายงานที่ตรงกันซึ่งมี “Missing Skills” และ “Certification Gaps” ปัญหานี้เกิดขึ้นแม้ว่าคุณจะส่งทั้งเรซูเม่และรายละเอียดงานแล้วก็ตาม

**สาเหตุ:** ข้อความ JD ไม่ได้ถูกส่งต่อไปยัง JD Agent โดย `context_mode="last_agent"`, `resume_executor` เป็นตัวดำเนินการเพียงตัวเดียวที่เห็นข้อความต้นฉบับของผู้ใช้ หาก `RESUME_PARSER_INSTRUCTIONS` ไม่มีข้อความ JD ในผลลัพธ์ JD Agent ก็จะไม่มี JD ให้แยกวิเคราะห์ MatchingAgent จะคำนวณคะแนนความเหมาะสมไม่ได้ และ GapAnalyzer จะได้รับข้อมูลที่ไม่มีความหมาย

**การวินิจฉัย:**

ค้นหา span ของ MatchingAgent ในบันทึกเซิร์ฟเวอร์ หากมีข้อความต่อไปนี้:
```
Cannot compute a numeric fit score because no job description (JD) was provided
```
แสดงว่าการส่งต่อข้อมูลขาดหายหรือทำงานผิดพลาด

**วิธีแก้ไข:** ตรวจสอบว่า `RESUME_PARSER_INSTRUCTIONS` ใน `main.py` มีส่วน `[JOB DESCRIPTION PASS-THROUGH]` และกฎนี้:
```
The [JOB DESCRIPTION PASS-THROUGH] section MUST contain the FULL, UNMODIFIED JD text.
```
ตรวจสอบด้วยว่า `JOB_DESCRIPTION_INSTRUCTIONS` มีกฎ `[PARSED RESUME PASS-THROUGH]` สำหรับส่งต่อข้อมูล:
```
Copy [PARSED RESUME] verbatim - the Matching Agent depends on it downstream.
```
หากบล็อกคำสั่งใดเป็นเพียงโครงร่างจากตัวช่วยสร้าง scaffold ให้แทนที่ด้วยเวอร์ชันฉบับสมบูรณ์จาก [`PersonalCareerCopilot/main.py`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py).

### MatchingAgent แสดงข้อความ “Cannot compute fit score - no JD provided”

สาเหตุหลักเหมือนกับด้านบน MatchingAgent ได้รับผลลัพธ์จาก JD Agent แต่ไม่มีส่วน `[PARSED RESUME PASS-THROUGH]` หรือส่วนนั้นว่างเปล่า จึงเปรียบเทียบโปรไฟล์ทั้งสองไม่ได้ ตรวจสอบว่า:
1. `JOB_DESCRIPTION_INSTRUCTIONS` มีกฎสำหรับส่งต่อข้อมูล: `Copy [PARSED RESUME] verbatim - the Matching Agent depends on it downstream.`
2. `MATCHING_AGENT_INSTRUCTIONS` ระบุให้เอเจนต์ค้นหา `[JD REQUIREMENTS]` และส่วน `[PARSED RESUME PASS-THROUGH]` Replace both instruction blocks with the complete versions from

แทนที่บล็อกคำสั่งทั้งสองด้วยเวอร์ชันฉบับสมบูรณ์จาก [`PersonalCareerCopilot/main.py`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py).

### คำตอบปรากฏซ้ำสองครั้ง

**อาการ:** ผลลัพธ์จาก GapAnalyzer (หรือผลลัพธ์ของไปป์ไลน์ทั้งหมด) ปรากฏซ้ำสองครั้งในคำตอบจาก Agent Inspector

**สาเหตุ:** `WorkflowBuilder` ใช้ความหมายแบบ OR สำหรับขอบขาเข้า กล่าวคือ ตัวดำเนินการปลายทางจะเริ่มทำงานทันทีที่ **ตัวก่อนหน้าใด ๆ** ทำงานเสร็จ หาก `matching_executor` มีขอบขาเข้าสองเส้น (เส้นหนึ่งมาจาก `resume_executor` และอีกเส้นมาจาก `jd_executor`)ระบบจะเริ่มทำงานสองครั้ง: ครั้งแรกเมื่อ ResumeParser ทำงานเสร็จ และอีกครั้งเมื่อ JD Agent ทำงานเสร็จ จากนั้น GapAnalyzer ก็จะทำงานสองครั้งเช่นกัน

**วิธีแก้ไข:** ตรวจสอบให้แน่ใจว่า `WorkflowBuilder` กราฟเป็นไปป์ไลน์แบบลำดับต่อเนื่องอย่างเคร่งครัด โดยไม่มี fan-in:

```python
workflow_agent = (
    WorkflowBuilder(start_executor=resume_executor, output_executors=[gap_executor])
    .add_edge(resume_executor, jd_executor)
    .add_edge(jd_executor, matching_executor)    # NOT from resume_executor
    .add_edge(matching_executor, gap_executor)
    .build().as_agent()
)
```

หากมีบรรทัด `.add_edge(resume_executor, matching_executor)` ที่เกินมา ให้ลบออก การ `[PARSED RESUME PASS-THROUGH]` ส่งต่อข้อมูลในผลลัพธ์ของ JD Agent ทำให้ MatchingAgent เข้าถึงเรซูเม่ได้อยู่แล้ว

---

## ปัญหาด้านสภาพแวดล้อมและการกำหนดค่า

### ค่า `.env` ที่ขาดหายหรือไม่ถูกต้อง

ไฟล์ `.env` ต้องอยู่ในไดเรกทอรี `PersonalCareerCopilot/` เดียวกัน (ระดับเดียวกับ `main.py`):

```
PersonalCareerCopilot/
├── .env                  ← Must be here
├── main.py
├── agent.yaml
├── Dockerfile
└── requirements.txt
```

เนื้อหาที่คาดไว้: `.env` เนื้อหา:

**เส้นทาง A - Foundry บนคลาวด์:**

```env
FOUNDRY_PROJECT_ENDPOINT=https://<your-project-name>.services.ai.azure.com/api/projects/<your-project-id>
AZURE_AI_MODEL_DEPLOYMENT_NAME=gpt-4.1-mini
```

**เส้นทาง B - Foundry Local:**

```env
FOUNDRY_PROJECT_ENDPOINT=http://localhost:5273/v1
AZURE_AI_MODEL_DEPLOYMENT_NAME=phi-4-mini
```

> ทั้งสองเส้นทางใช้ `FOUNDRY_PROJECT_ENDPOINT`ค่าจะแตกต่างกัน: คลาวด์ใช้ปลายทาง `https://` ของ Foundry ส่วนภายในเครื่องใช้ `http://localhost:5273/v1`เรียกใช้ `foundry model list` เพื่อยืนยันชื่อแทนของโมเดลที่แน่นอนสำหรับเส้นทาง B

> **ค้นหา `FOUNDRY_PROJECT_ENDPOINT`:** 
- เปิดแถบด้านข้าง **Foundry Toolkit** ใน VS Code → คลิกขวาที่โปรเจกต์ของคุณ → **คัดลอก Project Endpoint**. 
- หรือไปที่ [Azure Portal](https://portal.azure.com) → โปรเจกต์ Foundry ของคุณ → **ภาพรวม** → **Project endpoint**.

> **ค้นหา `AZURE_AI_MODEL_DEPLOYMENT_NAME`:** ในแถบด้านข้าง Foundry Toolkit ให้ขยายโปรเจกต์ของคุณ → **โมเดล** → ค้นหาชื่อโมเดลที่คุณนำไปใช้งาน (เช่น `gpt-4.1-mini`).

### ลำดับความสำคัญของตัวแปรสภาพแวดล้อม

`main.py` ใช้ `load_dotenv(override=True)`ซึ่งหมายความว่า:

| ลำดับความสำคัญ | แหล่งที่มา | ใช้ค่านี้เมื่อกำหนดทั้งสองค่าไว้หรือไม่ |
|----------|--------|------------------------|
| 1 (สูงสุด) | `.env` ไฟล์ | ใช่ |
| 2 | เชลล์ / ตัวแปรสภาพแวดล้อมของคอนเทนเนอร์ | ใช้เมื่อไม่มีคีย์เดียวกันใน `.env` |

ในการพัฒนาในเครื่อง วิธีนี้ทำให้ `.env` เป็นแหล่งข้อมูลหลักที่เชื่อถือได้ (การแก้ไข `.env` มีผลกับการเรียกใช้ทันที). ในการนำไปใช้งานบนโฮสต์ Foundry จะกำหนดตัวแปรสภาพแวดล้อมที่ระดับคอนเทนเนอร์ เนื่องจาก `.env` ไม่ได้เป็นส่วนหนึ่งของอิมเมจที่นำไปใช้งานสำหรับการตั้งค่าแล็บนี้ จึงใช้ค่าที่กำหนดในคอนเทนเนอร์

---

## ความเข้ากันได้ของเวอร์ชัน

### ตารางเวอร์ชันแพ็กเกจ

เวิร์กโฟลว์แบบหลายเอเจนต์ต้องใช้เวอร์ชันแพ็กเกจเฉพาะ หากเวอร์ชันไม่ตรงกันจะทำให้เกิดข้อผิดพลาดขณะรันไทม์

| แพ็กเกจ | เวอร์ชันที่ต้องใช้ | คำสั่งตรวจสอบ |
|---------|-----------------|---------------|
| `agent-framework-foundry` | ล่าสุด | `pip show agent-framework-foundry` |
| `agent-framework-foundry-hosting` | ล่าสุด | `pip show agent-framework-foundry-hosting` |
| `mcp` | `<2,>=1.24.0` | `pip show mcp` |
| `debugpy` | ล่าสุด | `pip show debugpy` |
| Python | 3.12+ | `python --version` |

### ข้อผิดพลาดเกี่ยวกับเวอร์ชันที่พบบ่อย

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

### ตรวจสอบเวอร์ชันทั้งหมดพร้อมกัน

```powershell
pip list | Select-String "agent-framework|mcp|debugpy"
```

ผลลัพธ์ที่คาดไว้:

```
agent-framework-foundry          x.x.x
agent-framework-foundry-hosting  x.x.x
debugpy                          x.x.x
mcp                              x.x.x
```

---

## ปัญหาการนำไปใช้งาน

### คอนเทนเนอร์เริ่มทำงานไม่สำเร็จหลังการนำไปใช้งาน

1. **ตรวจสอบบันทึกของคอนเทนเนอร์:**
   - เปิดแถบด้านข้าง **Foundry Toolkit** ใต้โปรเจกต์ของคุณ ให้คลิก **Agents** → **แท็บ** Hosted Agent → คลิกเอเจนต์ของคุณ ตรวจสอบ **สถานะ** ในแท็บ **รายละเอียด** จากนั้นเปิดแท็บ **Playground** และใช้แท็บ **บันทึก** ในแผง **รายละเอียดเซสชัน** เพื่อดูผลลัพธ์ของคอนเทนเนอร์
   - ค้นหาร่องรอยสแตกของ Python หรือข้อผิดพลาดเกี่ยวกับโมดูลที่ขาดหายไป

2. **สาเหตุที่พบบ่อยเมื่อคอนเทนเนอร์เริ่มทำงานไม่สำเร็จ:**

   | ข้อผิดพลาดในบันทึก | สาเหตุ | วิธีแก้ไข |
   |--------------|-------|-----|
   | `ModuleNotFoundError` | `requirements.txt` ไม่มีแพ็กเกจ | เพิ่มแพ็กเกจแล้วนำไปใช้งานอีกครั้ง |
   | `KeyError: 'FOUNDRY_PROJECT_ENDPOINT'` | `agent.yaml` หรือ `.env` ไม่ได้ตั้งค่าตัวแปรสภาพแวดล้อม | อัปเดตส่วน `agent.yaml` → `environment_variables` ให้ถูกต้อง (บนโฮสต์) หรือ `.env` (ในเครื่อง) |
   | `azure.identity.CredentialUnavailableError` | ไม่ได้กำหนดค่า Managed Identity | Foundry ตั้งค่านี้ให้อัตโนมัติ โปรดตรวจสอบว่าคุณกำลังนำไปใช้งานผ่านส่วนขยาย |
   | `OSError: port 8088 already in use` | Dockerfile ระบุพอร์ตผิดหรือพอร์ตขัดแย้งกัน | ตรวจสอบ `EXPOSE 8088` ใน Dockerfile และ `CMD ["python", "main.py"]` |
   | คอนเทนเนอร์ปิดทำงานด้วยรหัส 1 | มีข้อยกเว้นที่ไม่ได้จัดการใน `main()` | ทดสอบในเครื่องก่อน ([โมดูล 5](05-test-locally.md)) เพื่อค้นหาข้อผิดพลาดก่อนนำไปใช้งาน |

3. **นำไปใช้งานอีกครั้งหลังแก้ไขแล้ว:**
   - `Ctrl+Shift+P` → **Foundry Toolkit: นำ Hosted Agent ไปใช้งาน** → เลือกเอเจนต์ตัวเดิม → นำเวอร์ชันใหม่ไปใช้งาน

### การนำไปใช้งานใช้เวลานานเกินไป

คอนเทนเนอร์แบบหลายเอเจนต์ใช้เวลาเริ่มต้นนานกว่า เพราะสร้างอินสแตนซ์เอเจนต์ 4 ตัวเมื่อเริ่มทำงาน เวลาเริ่มต้นปกติ:

| ขั้นตอน | ระยะเวลาที่คาดไว้ |
|-------|------------------|
| สร้างอิมเมจคอนเทนเนอร์ | 1-3 นาที |
| พุชอิมเมจไปยัง ACR | 30-60 วินาที |
| เริ่มคอนเทนเนอร์ (เอเจนต์เดียว) | 15-30 วินาที |
| เริ่มคอนเทนเนอร์ (หลายเอเจนต์) | 30-120 วินาที |
| เอเจนต์พร้อมใช้งานใน Playground | 1-2 นาทีหลังจากสถานะเป็น "Started" |

> หากสถานะ "Pending" ยังคงอยู่เกิน 5 นาที ให้ตรวจสอบบันทึกของคอนเทนเนอร์ว่ามีข้อผิดพลาดหรือไม่

---

## ปัญหา RBAC และสิทธิ์การเข้าถึง

### `403 Forbidden` หรือ `AuthorizationFailed`

คุณต้องมีบทบาท **[Foundry User](https://aka.ms/foundry-ext-project-role)** ในโปรเจกต์ Foundry ของคุณ (ก่อนหน้านี้มีชื่อว่า **Azure AI User** โดย ID ของบทบาทยังคงเดิม):

1. ไปที่ [Azure Portal](https://portal.azure.com) → ทรัพยากรโปรเจกต์ **Foundry** ของคุณ
2. คลิก **การควบคุมการเข้าถึง (IAM)** → **การกำหนดบทบาท**.
3. ค้นหาชื่อของคุณ → ยืนยันว่า **Foundry User** (หรือชื่อเดิม **Azure AI User**) ปรากฏอยู่ในรายการ
4. หากไม่มี: **เพิ่ม** → **การกำหนดบทบาท** → ค้นหา **Foundry User** → กำหนดให้กับบัญชีของคุณ

ดูเอกสารประกอบ [RBAC สำหรับ Microsoft Foundry](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) เพื่อดูรายละเอียด

### ไม่สามารถเข้าถึงการนำโมเดลไปใช้งานได้

หากเอเจนต์แสดงข้อผิดพลาดเกี่ยวกับโมเดล:

1. ตรวจสอบว่าได้นำโมเดลไปใช้งานแล้ว: แถบด้านข้าง Foundry → ขยายโปรเจกต์ → **โมเดล** → ตรวจสอบว่ามี `gpt-4.1-mini` (หรือโมเดลของคุณ) ที่มีสถานะ **สำเร็จ**.
2. ตรวจสอบว่าชื่อการนำไปใช้งานตรงกัน: เปรียบเทียบ `AZURE_AI_MODEL_DEPLOYMENT_NAME` ใน `.env` (หรือ `agent.yaml`) กับชื่อการนำไปใช้งานจริงในแถบด้านข้าง
3. หากการนำไปใช้งานหมดอายุ (ระดับฟรี): ให้นำไปใช้งานอีกครั้งจาก [แค็ตตาล็อกโมเดล](https://learn.microsoft.com/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure) (`Ctrl+Shift+P` → **Foundry Toolkit: เปิดแค็ตตาล็อกโมเดล**).

---

## ปัญหาเกี่ยวกับ Foundry Local (เส้นทาง B)

### บริการ Foundry Local ไม่ทำงาน

```powershell
# Check status
foundry local status

# Start the service if it is stopped
foundry local start
```

| อาการ | สาเหตุ | วิธีแก้ไข |
|---------|-------|-----|
| การตรวจสอบสถานะส่งคืนค่า `503` | ยังไม่ได้เริ่มบริการ | `foundry local start` หรือคลิก **เริ่ม** ในแถบด้านข้าง Foundry Toolkit |
| การตรวจสอบสถานะหมดเวลา | โมเดลยังโหลดไม่เสร็จ | รอ 30–60 วินาทีหลังเริ่มทำงาน โมเดลขนาดใหญ่จะใช้เวลานานกว่า |
| `StatusCode: 404` บน `/v1/health` | พอร์ตไม่ถูกต้อง | ค่าเริ่มต้นคือ `5273`. ตรวจสอบ `foundry local status` เพื่อดูพอร์ตจริง |
| ทรัพยากรไม่เพียงพอ | Foundry Local ต้องมี ~RAM ว่าง 4 GB | ปิดแอปพลิเคชันอื่น |
| ดาวน์โหลดโมเดลไม่สำเร็จ | พื้นที่ดิสก์เหลือน้อย | โมเดลมีขนาด 2–8 GB เพิ่มพื้นที่ว่าง แล้ว `foundry model pull <name>` |

### ชื่อโมเดลไม่ตรงกัน

```powershell
# List downloaded models and their exact aliases
foundry model list
```

กำหนด `AZURE_AI_MODEL_DEPLOYMENT_NAME` ใน `.env` ให้ตรงกับชื่อแทนที่แสดงทุกประการ (เช่น `phi-4-mini`, ไม่ใช่ `Phi-4-mini`).

### `KeyError: 'FOUNDRY_PROJECT_ENDPOINT'` เมื่อเรียกใช้ในเครื่อง (เส้นทาง B)

แล็บนี้ `main.py` ใช้ `os.environ["FOUNDRY_PROJECT_ENDPOINT"]`. Foundry Local ต้องใช้ตัวแปรนี้เพื่อชี้ไปยังบริการในเครื่อง **ไม่ใช่** `AZURE_AI_PROJECT_ENDPOINT`. ตรวจสอบว่า `.env` มีเนื้อหาดังนี้:

```env
FOUNDRY_PROJECT_ENDPOINT=http://localhost:5273/v1
AZURE_AI_MODEL_DEPLOYMENT_NAME=phi-4-mini
```

### เครื่องมือ MCP ยังคงเรียกบริการภายนอก (เส้นทาง B)

เป็นพฤติกรรมที่คาดไว้ เครื่องมือ `search_microsoft_learn_for_plan` จะดึงแหล่งข้อมูลการเรียนรู้จาก `https://learn.microsoft.com/api/mcp`. **มีเพียงคำค้นหาชื่อทักษะเท่านั้น** ที่ส่งผ่านเครือข่าย ส่วนข้อความเรซูเม่และ JD จะได้รับการประมวลผลทั้งหมดบนอุปกรณ์ของคุณและไม่ถูกส่งออกไป หากจำเป็นต้องทำงานแบบออฟไลน์อย่างสมบูรณ์ ให้เพิ่มทางเลือก `try/except` สำรองในเครื่องมือ ซึ่งส่งคืน `learn.microsoft.com` URL แบบคงที่เมื่อไม่สามารถเข้าถึงปลายทางได้

---

## ขอความช่วยเหลือ

หากลองวิธีแก้ไขข้างต้นแล้วยังติดปัญหา:

1. **ตรวจสอบบันทึกของเซิร์ฟเวอร์** - ข้อผิดพลาดส่วนใหญ่จะแสดงร่องรอยสแตกของ Python ในเทอร์มินัล อ่าน traceback ทั้งหมด
2. **ค้นหาข้อความแสดงข้อผิดพลาด** - คัดลอกข้อความข้อผิดพลาดแล้วค้นหาใน [Microsoft Q&A สำหรับ Foundry Agent Service](https://learn.microsoft.com/answers/tags/1581/foundry-agent-service).
3. **เปิดปัญหาใหม่** - แจ้งปัญหาใน [ที่เก็บโค้ดของเวิร์กช็อป](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab/issues) พร้อมข้อมูลต่อไปนี้:
   - ข้อความแสดงข้อผิดพลาดหรือภาพหน้าจอ
   - เวอร์ชันแพ็กเกจของคุณ (`pip list | Select-String "agent-framework"`)
   - เวอร์ชัน Python ของคุณ (`python --version`)
   - ปัญหาเกิดในเครื่องหรือหลังการนำไปใช้งาน

---

### จุดตรวจสอบ

- [ ] คุณทราบวิธีตรวจสอบและแก้ไขปัญหา `.env` เกี่ยวกับการกำหนดค่าแล้ว
- [ ] คุณตรวจสอบได้ว่าเวอร์ชันแพ็กเกจตรงกับตารางเวอร์ชันที่กำหนด
- [ ] คุณทราบวิธีตรวจสอบบันทึกของคอนเทนเนอร์เมื่อการนำไปใช้งานล้มเหลว
- [ ] คุณตรวจสอบบทบาท RBAC ใน Azure Portal ได้

---

**ก่อนหน้า:** [07 - ตรวจสอบใน Playground](07-verify-in-playground.md) · **ถัดไป:** [09 - สรุป →](09-summary.md) · **หน้าแรก:** [ไฟล์ README ของ Lab 02](../README.md) · [หน้าแรกของเวิร์กช็อป](../../../README.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**ปฏิเสธความรับผิดชอบ**:
เอกสารนี้ได้รับการแปลโดยใช้บริการแปลภาษา AI [Co-op Translator](https://github.com/Azure/co-op-translator) ขณะที่เราพยายามให้ความถูกต้อง โปรดทราบว่าการแปลโดยอัตโนมัติอาจมีข้อผิดพลาดหรือความไม่ถูกต้อง เอกสารต้นฉบับในภาษาต้นทางควรถูกพิจารณาเป็นแหล่งข้อมูลที่เชื่อถือได้ สำหรับข้อมูลที่สำคัญ แนะนำให้ใช้การแปลโดยมนุษย์มืออาชีพ เราไม่รับผิดชอบต่อความเข้าใจผิดหรือการตีความที่ผิดพลาดที่เกิดขึ้นจากการใช้การแปลนี้
<!-- CO-OP TRANSLATOR DISCLAIMER END -->