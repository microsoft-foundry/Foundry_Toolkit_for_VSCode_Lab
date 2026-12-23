# โมดูล 6 - ปรับใช้กับ Foundry Agent Service

⏱️ ~ประมาณ 10 นาที

ในโมดูลนี้ คุณจะปรับใช้เวิร์กโฟลว์หลายเอเจนต์ที่ทดสอบในเครื่องแล้วไปยัง [Microsoft Foundry](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) ในรูปแบบ **Hosted Agent**. กระบวนการปรับใช้จะสร้างอิมเมจคอนเทนเนอร์ Docker ส่งไปยัง [Azure Container Registry (ACR)](https://learn.microsoft.com/azure/container-registry/container-registry-intro)และสร้างเวอร์ชัน hosted agent ใน [Foundry Agent Service](https://learn.microsoft.com/azure/foundry/agents/how-to/publish-agent).

> **ความแตกต่างสำคัญจาก Lab 01:** กระบวนการปรับใช้เหมือนกันทุกประการ Foundry มองเวิร์กโฟลว์หลายเอเจนต์ของคุณเป็น hosted agent เดียว โดยความซับซ้อนอยู่ภายในคอนเทนเนอร์ แต่ขั้นตอนการปรับใช้เหมือนเดิม `/responses` ปลายทาง

### ไปป์ไลน์การปรับใช้

```mermaid
flowchart LR
    A[VS Code: Deploy Hosted Agent] --> B[Docker build & push to ACR]
    B --> C[Foundry Agent Service: Create hosted agent version]
    C --> D[Hosted agent container starts in Foundry]
    D --> E[WorkflowBuilder runs 4 agents sequentially inside container]
    E --> F[Agent responds to /responses requests]
```

---

## ตรวจสอบข้อกำหนดเบื้องต้น

ก่อนปรับใช้ ให้ตรวจสอบทุกรายการด้านล่างนี้:

1. **เอเจนต์ผ่านการทดสอบ smoke test ในเครื่อง:**
   - คุณทำ smoke test ทั้งสองรายการใน [โมดูล 5](05-test-locally.md) ครบแล้ว และเวิร์กโฟลว์สร้างผลลัพธ์ได้ครบถ้วนพร้อมการ์ดช่องว่างและ URL ของ Microsoft Learn

2. **คุณมีบทบาท [Foundry User](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) หากต้องการปรับใช้** (อย่างน้อยคุณต้องมีบทบาท **Foundry Project Manager** ในขอบเขตของโปรเจกต์):

   > **หมายเหตุ:** เมื่อไม่นานมานี้มีการเปลี่ยนชื่อบทบาท RBAC ของ Foundry — **Foundry User**, **Foundry Owner**, และ **Foundry Project Manager** ก่อนหน้านี้ใช้ชื่อ Azure AI User, Azure AI Owner และ Azure AI Project Manager ตามลำดับ ID บทบาทและสิทธิ์ยังคงเดิม

   - ตรวจสอบใน [Azure Portal](https://portal.azure.com) → ทรัพยากร **โปรเจกต์** Foundry ของคุณ → **การควบคุมการเข้าถึง (IAM)** → **การกำหนดบทบาท** → ยืนยันว่า **Foundry User** (หรือบทบาทที่สูงกว่า) ปรากฏอยู่ในบัญชีของคุณ

3. **คุณลงชื่อเข้าใช้ Azure ใน VS Code แล้ว:**
   - ตรวจสอบไอคอน Accounts ที่มุมล่างซ้ายของ VS Code ควรเห็นชื่อบัญชีของคุณ

4. **`agent.yaml` มีค่าที่ถูกต้อง:**
   - เปิด `PersonalCareerCopilot/agent.yaml` แล้วตรวจสอบว่า:
     ```yaml
     environment_variables:
       - name: AZURE_AI_MODEL_DEPLOYMENT_NAME
         value: ${AZURE_AI_MODEL_DEPLOYMENT_NAME}
     ```
   - `FOUNDRY_PROJECT_ENDPOINT` คือ **ไม่** ปรากฏอยู่ที่นี่ — Foundry จะกำหนดค่านี้ให้ขณะรันไทม์ ต้องประกาศเพียง `AZURE_AI_MODEL_DEPLOYMENT_NAME` เท่านั้น

5. **`requirements.txt` มีเวอร์ชันที่ถูกต้อง:**
   ```
   agent-framework-foundry
   agent-framework-foundry-hosting
   mcp<2,>=1.24.0
   debugpy
   ```

---

## ขั้นตอนที่ 1: เริ่มการปรับใช้

### ตัวเลือก A: ปรับใช้จาก Agent Inspector (แนะนำ)

หากเอเจนต์กำลังทำงานผ่าน F5 โดยเปิด Agent Inspector อยู่:

1. ดูที่ **มุมขวาบน** ของแผง Agent Inspector
2. คลิกปุ่ม **ปรับใช้** ไอคอนรูปเมฆพร้อมลูกศรชี้ขึ้น ↑ (วิซาร์ดการปรับใช้จะเปิดขึ้น).
3. วิซาร์ดการปรับใช้จะเปิดขึ้น

![มุมขวาบนของ Agent Inspector ที่แสดงปุ่ม Deploy (ไอคอนรูปเมฆ)](../../../../../translated_images/th/06-agent-inspector-deploy-button.cc0ac20f5b1a31b8.webp)

### ตัวเลือก B: ปรับใช้จาก Command Palette

1. กด `Ctrl+Shift+P` เพื่อเปิด **Command Palette**.
2. พิมพ์: **Foundry Toolkit: Deploy Hosted Agent** แล้วเลือกคำสั่งนี้
3. วิซาร์ดการปรับใช้จะเปิดขึ้น

---

## ขั้นตอนที่ 2: กำหนดค่าการปรับใช้

### 2.1 เลือกโปรเจกต์เป้าหมาย

1. เมนูดรอปดาวน์จะแสดงโปรเจกต์ Foundry ของคุณ
2. เลือกโปรเจกต์ที่คุณใช้ตลอดเวิร์กช็อป (เช่น `workshop-agents`).

### 2.2 เลือกไฟล์เอเจนต์ของคอนเทนเนอร์

1. ระบบจะขอให้คุณเลือกจุดเริ่มต้นของเอเจนต์
2. ไปที่ `workshop/lab02-multi-agent/PersonalCareerCopilot/` แล้วเลือก **`main.py`**.

### 2.3 กำหนดค่าทรัพยากร

| การตั้งค่า | ค่าที่แนะนำ | หมายเหตุ |
|---------|------------------|-------|
| **วิธีการปรับใช้** | **คอนเทนเนอร์** (แนะนำ) หรือ **โค้ด** | คอนเทนเนอร์จะสร้างอิมเมจ Docker ส่วนโค้ดจะอัปโหลดซอร์สโค้ดเป็นไฟล์ ZIP (ตัวอย่าง) |
| **Container Registry** | **ACR เริ่มต้น** | Foundry จะสร้างและจัดการให้คุณหนึ่งรายการ |
| **CPU** | `0.5` | ค่าเริ่มต้น เวิร์กโฟลว์หลายเอเจนต์ไม่ต้องใช้ CPU เพิ่ม เนื่องจากการเรียกใช้โมเดลเป็นงานที่ผูกกับ I/O |
| **หน่วยความจำ** | `1.0Gi` | ค่าเริ่มต้น เพิ่มค่าได้หากคุณเพิ่มเครื่องมือประมวลผลข้อมูลขนาดใหญ่ |

---

## ขั้นตอนที่ 3: ยืนยันและปรับใช้

1. วิซาร์ดจะแสดงสรุปการปรับใช้
2. ตรวจสอบแล้วคลิก **ยืนยันและปรับใช้**.
3. ติดตามความคืบหน้าใน VS Code

### สิ่งที่เกิดขึ้นระหว่างการปรับใช้

ดูแผง **Output** ของ VS Code (เลือกดรอปดาวน์ "Microsoft Foundry"):

1. **การสร้าง Docker** - สร้างคอนเทนเนอร์จาก `Dockerfile`
   ```
   Step 1/6 : FROM python:3.12-slim
   Step 2/6 : WORKDIR /app
   ...
   Successfully built abc123def456
   ```

2. **การส่ง Docker** - ส่งอิมเมจไปยัง ACR (การปรับใช้ครั้งแรกใช้เวลา 1–3 นาที).

3. **การลงทะเบียนเอเจนต์** - Foundry สร้าง hosted agent โดยใช้ `agent.yaml` ข้อมูลเมตา ชื่อเอเจนต์คือ `PersonalCareerCopilot`.

4. **การเริ่มต้นคอนเทนเนอร์** - คอนเทนเนอร์เริ่มทำงานในโครงสร้างพื้นฐานที่ Foundry จัดการ พร้อมข้อมูลประจำตัวที่ระบบจัดการ

> **การปรับใช้ครั้งแรกใช้เวลานานกว่า** (Docker จะส่งทุกเลเยอร์)การปรับใช้ครั้งถัดไปจะใช้เลเยอร์ที่แคชไว้ซ้ำ จึงเร็วขึ้น

### หมายเหตุเฉพาะสำหรับหลายเอเจนต์

- **เอเจนต์ทั้งสี่อยู่ในคอนเทนเนอร์เดียว.** Foundry มองเห็นเป็น hosted agent เดียว กราฟ WorkflowBuilder จะทำงานภายใน
- **การเรียกใช้ MCP เชื่อมต่อออกไปภายนอก.** คอนเทนเนอร์ต้องเข้าถึงอินเทอร์เน็ตเพื่อเชื่อมต่อกับ `https://learn.microsoft.com/api/mcp`โครงสร้างพื้นฐานที่ Foundry จัดการมีการเข้าถึงนี้ให้โดยค่าเริ่มต้น
- **[Managed Identity](https://learn.microsoft.com/azure/foundry/agents/concepts/agent-identity).** Foundry จะสร้าง **ข้อมูลประจำตัว Entra เฉพาะสำหรับเอเจนต์แต่ละตัว** ให้กับ Hosted agent แต่ละตัวโดยอัตโนมัติขณะปรับใช้ ในสภาพแวดล้อม hosted `DefaultAzureCredential` จะจับคู่กับข้อมูลประจำตัวของเอเจนต์นี้โดยอัตโนมัติ ไม่จำเป็นต้องกำหนดค่า managed identity ด้วยตนเอง

---

## ขั้นตอนที่ 4: ตรวจสอบสถานะการปรับใช้

1. เปิดแถบด้านข้าง **Foundry Toolkit** คลิกไอคอน Foundry Toolkit ใน Activity Bar (คลิกไอคอน Foundry Toolkit ใน Activity Bar).
2. ใต้โปรเจกต์ของคุณใน **My Resources**, คลิก **Agents**, จากนั้นเลือกแท็บ **Hosted Agent** แท็บ
3. คลิก **PersonalCareerCopilot** (หรือชื่อเอเจนต์ของคุณ).
4. หน้าสนามทดลองของ **Hosted agent** จะเปิดขึ้นที่แท็บ **Details** ตรวจสอบ **Deployment Details** → **สถานะ**:

![หน้าสนามทดลองของ Hosted agent เปิดอยู่ที่แท็บ Details โดย Deployment Details แสดงสถานะของเอเจนต์เป็น Running](../../../../../translated_images/th/06-foundry-sidebar-agent-status.a45994bfb5c21284.webp)

| สถานะ | ความหมาย |
|--------|---------|
| **ใช้งานอยู่** | เอเจนต์กำลังทำงานและพร้อมรับคำขอ |
| **กำลังสร้าง** | คอนเทนเนอร์กำลังเริ่มทำงาน (รอ 30–60 วินาที) |
| **ล้มเหลว** | คอนเทนเนอร์เริ่มทำงานไม่สำเร็จ (ตรวจสอบบันทึก ดูด้านล่าง) |

> **หมายเหตุ:** แท็บ **Details** อาจแสดงป้ายกำกับอย่าง "Running" หรือ "Started" ขณะที่สถานะ API เบื้องหลังใช้ `active`/`creating`ทั้งสองแบบแสดงสถานะเดียวกัน

> **การเริ่มต้นหลายเอเจนต์ใช้เวลานานกว่า** เอเจนต์เดียว เนื่องจากคอนเทนเนอร์สร้างอินสแตนซ์เอเจนต์ 4 ตัวเมื่อเริ่มทำงาน `creating` การรอนานถึง 2 นาทีเป็นเรื่องปกติ

---

## ข้อผิดพลาดในการปรับใช้ที่พบบ่อยและวิธีแก้ไข

### ข้อผิดพลาด 1: ไม่มีสิทธิ์ - `agents/write`

```
Error: lacks the required data action 
Microsoft.CognitiveServices/accounts/AIServices/agents/write
```

**วิธีแก้ไข:** กำหนดบทบาท **[Foundry User](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry)** ให้กับโปรเจกต์ (เดิมชื่อ **Azure AI User**) ในระดับ **โปรเจกต์** ดู [โมดูล 8 - การแก้ไขปัญหา](08-troubleshooting.md) สำหรับคำแนะนำทีละขั้นตอน

### ข้อผิดพลาด 2: Docker ไม่ทำงาน

```
Error: Docker build failed / Cannot connect to Docker daemon
```

**วิธีแก้ไข:**
1. เริ่ม Docker Desktop
2. รอจนเห็นข้อความ "Docker Desktop is running"
3. ตรวจสอบ: `docker info`
4. **Windows:** ตรวจสอบว่าเปิดใช้ WSL 2 backend ในการตั้งค่า Docker Desktop แล้ว
5. ลองอีกครั้ง

### ข้อผิดพลาด 3: pip install ล้มเหลวระหว่างการสร้าง Docker

```
Error: Could not find a version that satisfies the requirement agent-framework-foundry
```

**วิธีแก้ไข:** ตรวจสอบว่า `requirements.txt` ตรงกัน:
```
agent-framework-foundry
agent-framework-foundry-hosting
mcp<2,>=1.24.0
debugpy
```

หากการสร้างยังล้มเหลว เครือข่าย Docker ของคุณอาจบล็อก PyPI ตรวจสอบ `docker info` การตั้งค่าพร็อกซี

### ข้อผิดพลาด 4: เครื่องมือ MCP ล้มเหลวใน hosted agent

หาก Gap Analyzer หยุดสร้าง URL ของ Microsoft Learn หลังการปรับใช้:

**สาเหตุหลัก:** นโยบายเครือข่ายอาจบล็อกการเชื่อมต่อ HTTPS ขาออกจากคอนเทนเนอร์

**วิธีแก้ไข:**
1. โดยปกติแล้วจะไม่เกิดปัญหานี้กับการกำหนดค่าเริ่มต้นของ Foundry
2. หากเกิดขึ้น ให้ตรวจสอบว่าเครือข่ายเสมือนของโปรเจกต์ Foundry มี NSG ที่บล็อก HTTPS ขาออกหรือไม่
3. เครื่องมือ MCP มี URL สำรองในตัว ดังนั้นเอเจนต์ยังคงสร้างผลลัพธ์ได้ (โดยไม่มี URL แบบเรียลไทม์).

---

### จุดตรวจสอบ

- [ ] คำสั่งปรับใช้ทำงานเสร็จโดยไม่มีข้อผิดพลาดใน VS Code
- [ ] เอเจนต์ปรากฏในแท็บ **Hosted Agent** เมื่อคลิก **Agents** ใต้โปรเจกต์ของคุณในแถบด้านข้าง Foundry Toolkit
- [ ] ชื่อเอเจนต์คือ `PersonalCareerCopilot` (หรือชื่อที่คุณเลือก)
- [ ] สถานะคอนเทนเนอร์แสดงเป็น **Started** หรือ **Running**
- [ ] (หากมีข้อผิดพลาด) คุณระบุข้อผิดพลาด ใช้วิธีแก้ไข และปรับใช้ใหม่จนสำเร็จแล้ว

---

**ก่อนหน้า:** [05 - ทดสอบในเครื่อง](05-test-locally.md) · **ถัดไป:** [07 - ตรวจสอบใน Playground →](07-verify-in-playground.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**ปฏิเสธความรับผิดชอบ**:
เอกสารนี้ได้รับการแปลโดยใช้บริการแปลภาษา AI [Co-op Translator](https://github.com/Azure/co-op-translator) ขณะที่เราพยายามให้ความถูกต้อง โปรดทราบว่าการแปลโดยอัตโนมัติอาจมีข้อผิดพลาดหรือความไม่ถูกต้อง เอกสารต้นฉบับในภาษาต้นทางควรถูกพิจารณาเป็นแหล่งข้อมูลที่เชื่อถือได้ สำหรับข้อมูลที่สำคัญ แนะนำให้ใช้การแปลโดยมนุษย์มืออาชีพ เราไม่รับผิดชอบต่อความเข้าใจผิดหรือการตีความที่ผิดพลาดที่เกิดขึ้นจากการใช้การแปลนี้
<!-- CO-OP TRANSLATOR DISCLAIMER END -->