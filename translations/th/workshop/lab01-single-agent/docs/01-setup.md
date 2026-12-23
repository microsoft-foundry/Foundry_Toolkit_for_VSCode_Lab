# การตั้งค่า: ส่วนขยาย โปรเจ็กต์ และโมเดล

⏱️ ~15 นาที

ในโมดูลนี้ คุณจะติดตั้งและตรวจสอบส่วนขยาย Foundry Toolkit สร้าง (หรือเชื่อมต่อกับ) โปรเจ็กต์ Foundry และปรับใช้โมเดลที่เอเจนต์ของคุณจะใช้

## ขั้นตอนที่ 1: ติดตั้ง Foundry Toolkit

**Foundry Toolkit for VS Code** เป็นส่วนขยายหลักสำหรับเวิร์กช็อปนี้ มีฟีเจอร์สร้างโปรเจ็กต์ ปรับใช้โมเดล สร้างโครงเอเจนต์ ทดสอบในเครื่อง (Agent Inspector)และปรับใช้บนคลาวด์ ทั้งหมดนี้ทำได้จาก VS Code

1. เปิด VS Code แล้วกด `Ctrl+Shift+X` เพื่อเปิดแผง **ส่วนขยาย** ขึ้นมา
2. ค้นหา **Foundry Toolkit**.
3. ติดตั้ง **Foundry Toolkit for VS Code** (ผู้เผยแพร่: Microsoft, ID: `ms-windows-ai-studio.windows-ai-studio`).
4. หลังติดตั้งแล้ว ไอคอน **Foundry Toolkit** จะปรากฏในแถบกิจกรรม (แถบด้านข้างซ้าย).

> *หมายเหตุ: ในส่วนขยายเวอร์ชันเก่า แถบกิจกรรมอาจแสดงคำว่า "AI TOOLKIT" ฟังก์ชันการทำงานเหมือนกัน.*

![เลือกไอคอน Foundry Toolkit ในแถบกิจกรรมของ VS Code โดยแถบด้านข้างแสดง My Resources (โปรเจ็กต์ที่มี Models, Agents, Tools, Knowledge และ Evaluations) และ Developer Tools](../../../../../translated_images/th/01-foundry-sidebar-view.38c79ec78b053df4.webp)

## ขั้นตอนที่ 2: ตั้งค่าตามสิทธิ์การเข้าถึงของคุณ

> **เลือกเส้นทางของคุณ:** ขยายส่วนด้านล่างที่ตรงกับการตั้งค่าของคุณ คุณต้องทำให้เสร็จเพียง **หนึ่ง** เส้นทางเท่านั้น

<details>
<summary><strong>🅰️ เส้นทาง A - Azure cloud (ต้องมีการสมัครใช้งาน Azure)</strong></summary>

### Azure CLI

1. ติดตั้งจาก [learn.microsoft.com/cli/azure/install-azure-cli](https://learn.microsoft.com/cli/azure/install-azure-cli).
2. ตรวจสอบ: `az --version` (ควรได้เวอร์ชัน 2.80.0 ขึ้นไป).
3. ลงชื่อเข้าใช้: `az login`

### ตัวเลือกการรับรองความถูกต้อง

ส่วน [Microsoft Agent Framework](https://learn.microsoft.com/agent-framework/overview/) ใช้ [`DefaultAzureCredential`](https://learn.microsoft.com/azure/developer/python/sdk/authentication/credential-chains#defaultazurecredential-overview) ซึ่งจะลองใช้วิธีการรับรองความถูกต้องหลายวิธีตามลำดับ เลือกวิธีที่เหมาะกับสภาพแวดล้อมของคุณ:

#### ตัวเลือกที่ 1: บัญชี VS Code (แนะนำสำหรับเวิร์กช็อป)
1. คลิกไอคอน **บัญชี** รูป (เงาคน) ที่มุมล่างซ้ายของ VS Code
2. เลือก **ลงชื่อเข้าใช้เพื่อใช้ Microsoft Foundry** (หรือ **ลงชื่อเข้าใช้ด้วย Azure**).
3. เบราว์เซอร์จะเปิดขึ้น - ลงชื่อเข้าใช้ด้วยบัญชี Azure ที่มีสิทธิ์เข้าถึงการสมัครใช้งานของคุณ
4. กลับไปที่ VS Code คุณควรเห็นชื่อบัญชีของคุณที่มุมล่างซ้าย

#### ตัวเลือกที่ 2: Azure CLI
```bash
az login
az account set --subscription "<your-subscription-id>"
```

#### ตัวเลือกที่ 3: Service Principal (องค์กร/CI)
สำหรับสภาพแวดล้อมที่มีการจำกัดสิทธิ์ หรือ CI/และ CD ให้ตั้งค่าตัวแปรสภาพแวดล้อมเหล่านี้ในไฟล์ `.env` :
```env
AZURE_TENANT_ID=<your-tenant-id>
AZURE_CLIENT_ID=<your-client-id>
AZURE_CLIENT_SECRET=<your-client-secret>
```

> **วิธีการ `DefaultAzureCredential` ทำงาน:** ระบบจะลองใช้ตัวแปรสภาพแวดล้อมก่อน จากนั้นจึงลองใช้ managed identity, การลงชื่อเข้าใช้ VS Code และ Azure CLI ตามลำดับ และใช้วิธีแรกที่สำเร็จ ดู [เอกสารเกี่ยวกับ credential chain](https://learn.microsoft.com/azure/developer/python/sdk/authentication/credential-chains#defaultazurecredential-overview).

### Azure Developer CLI (azd)

1. ติดตั้ง: `winget install microsoft.azd` (Windows) หรือดู [เอกสารการติดตั้ง](https://learn.microsoft.com/azure/developer/azure-developer-cli/install-azd).
2. ตรวจสอบ: `azd version`
3. ลงชื่อเข้าใช้: `azd auth login`

### Docker Desktop (ไม่บังคับ)

จำเป็นต้องใช้ Docker เฉพาะกรณีที่คุณต้องการสร้างคอนเทนเนอร์ในเครื่อง ส่วนขยาย Foundry จะจัดการการสร้างโดยอัตโนมัติระหว่างการปรับใช้

1. ติดตั้งจาก [docs.docker.com/get-docker](https://docs.docker.com/get-docker/).
2. ตรวจสอบ: `docker info`

### การสมัครใช้งาน Azure และ RBAC

1. ลงชื่อเข้าใช้ที่ [portal.azure.com](https://portal.azure.com).
2. ไปที่ **การสมัครใช้งาน** และยืนยันว่ามีอย่างน้อยหนึ่งรายการที่มีสถานะ **ใช้งานอยู่**.
3. จด **Subscription ID** ไว้ คุณจะต้องใช้ในโมดูล 01

![หน้าการสมัครใช้งานใน Azure Portal แสดงการสมัครใช้งานที่ใช้งานอยู่พร้อม Subscription ID](../../../../../translated_images/th/00-azure-portal-subscriptions.062ae2c370326bac.webp)

#### ตารางสถานการณ์ RBAC

[เอเจนต์ที่โฮสต์](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) การปรับใช้ต้องใช้สิทธิ์ **การดำเนินการกับข้อมูล** ซึ่งบทบาท Azure มาตรฐาน เช่น `Owner` และ `Contributor` ไม่มี **รวมอยู่** ใช้ตารางด้านล่างเพื่อพิจารณาว่าคุณต้องใช้บทบาทใด:

| สถานการณ์ | บทบาทที่ต้องใช้ | ตำแหน่งที่กำหนดบทบาท |
|----------|---------------|----------------------|
| สร้างโปรเจ็กต์ Foundry ใหม่ | **Azure AI Owner** บนทรัพยากร Foundry | ทรัพยากร Foundry ใน Azure Portal |
| ปรับใช้กับโปรเจ็กต์ที่มีอยู่ (ทรัพยากรใหม่) | **Azure AI Owner** + **Contributor** ในการสมัครใช้งาน | การสมัครใช้งาน + ทรัพยากร Foundry |
| ปรับใช้กับโปรเจ็กต์ที่กำหนดค่าไว้ครบถ้วน | **Reader** บนบัญชี + **Azure AI User** บนโปรเจ็กต์ | บัญชี + โปรเจ็กต์ใน Azure Portal |
| ทดสอบในเครื่องเท่านั้น (ไม่มีการปรับใช้) | **Azure AI User** บนโปรเจ็กต์ | โปรเจ็กต์ใน Azure Portal |

> **ประเด็นสำคัญ:** บทบาท `Owner` Azure `Contributor` ครอบคลุมเฉพาะ *การจัดการ* สิทธิ์ (การดำเนินการ ARM). คุณต้องมี [**Azure AI User**](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry#built-in-roles) (หรือสูงกว่า) สำหรับ *การดำเนินการกับข้อมูล* เช่น `agents/write` ซึ่งจำเป็นต่อการสร้างและปรับใช้เอเจนต์

## เชื่อมต่อหรือสร้างโปรเจ็กต์ Foundry

![คำสั่ง Foundry Toolkit ใน Command Palette ของ VS Code](../../../../../translated_images/th/01-command-palette-foundry-commands.a5967a795e0fc9be.webp)

1. กด `Ctrl+Shift+P` → พิมพ์ **Foundry Toolkit: Create Project** → เลือกรายการนั้น
2. เลือก **การสมัครใช้งาน Azure** จากเมนูดรอปดาวน์
3. เลือกหรือสร้าง **กลุ่มทรัพยากร** (เช่น `rg-hosted-agents-workshop`).
4. เลือก **ภูมิภาค** ที่รองรับเอเจนต์ที่โฮสต์: `East US`, `West US 2`, หรือ `Sweden Central`. ดู [ความพร้อมใช้งานในแต่ละภูมิภาค](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability).
5. ป้อนชื่อโปรเจ็กต์ (เช่น `workshop-agents`).
6. รอ 2–5 นาทีเพื่อจัดเตรียมทรัพยากร จะมีการแจ้งความคืบหน้าใน VS Code
7. เมื่อเสร็จแล้ว โปรเจ็กต์ของคุณจะปรากฏในแถบด้านข้าง **Foundry Toolkit** ใต้หัวข้อ **My Resources**.

![แถบด้านข้าง Foundry Toolkit แสดงโปรเจ็กต์ใต้ My Resources พร้อมโหนด Models และ Agents](../../../../../translated_images/th/02-foundry-sidebar-new-project.eb1e27c07d876c41.webp)

## ปรับใช้โมเดลและกำหนด RBAC

เอเจนต์ที่โฮสต์ของคุณต้องใช้โมเดล AI เพื่อสร้างคำตอบ

#### ตารางเปรียบเทียบการเลือกโมเดล
คุณสามารถเลือกโมเดลระดับต่าง ๆ ได้ตามความต้องการ:

| โมเดล | เหมาะสำหรับ | ค่าใช้จ่าย | หมายเหตุ |
|-------|----------|------|-------|
| `gpt-4.1` | คำตอบคุณภาพสูงและมีรายละเอียดแยบยล | สูงกว่า | ได้ผลลัพธ์ดีที่สุด แนะนำสำหรับการทดสอบขั้นสุดท้าย |
| `gpt-4.1-mini/gpt-5-mini` | ทดลองซ้ำได้รวดเร็ว ค่าใช้จ่ายต่ำกว่า | ต่ำกว่า | เหมาะสำหรับพัฒนาเวิร์กช็อปและทดสอบอย่างรวดเร็ว |
| `gpt-4.1-nano` | งานที่ไม่ซับซ้อน | ต่ำที่สุด | คุ้มค่าที่สุด แต่คำตอบเรียบง่ายกว่า |

1. กด `Ctrl+Shift+P` → **Foundry Toolkit: Open Model Catalog** (หรือคลิก **Model Catalog** ในแถบด้านข้างใต้ **Developer Tools** → **Discover**).
2. ค้นหา **gpt-4.1** ในแค็ตตาล็อก
3. ค้นหา **OpenAI GPT-4.1-mini** (หรือ `gpt-5-mini` เพื่อให้ได้คุณภาพที่ดีกว่า) แล้วคลิก **ปรับใช้**.

![Model Catalog แสดงโมเดล gpt-4.1 ที่พร้อมให้ปรับใช้กับ Microsoft Foundry](../../../../../translated_images/th/02-model-catalog-gpt41.4a48eddc2c53e3cc.webp)

4. ในการกำหนดค่าการปรับใช้:
   - **ชื่อการปรับใช้:** ใช้ค่าเริ่มต้นหรือป้อนชื่อที่กำหนดเอง **จดจำชื่อนี้ไว้.**
   - **เป้าหมาย:** เลือก **ปรับใช้กับ Foundry Toolkit** → เลือกโปรเจ็กต์ของคุณ
5. คลิก **ปรับใช้** แล้วรอ 1–3 นาที

> **คำแนะนำ:** ใช้ `gpt-4.1-mini/gpt-5-mini` สำหรับเวิร์กช็อป - ทำงานเร็ว ราคาไม่แพง และให้ผลลัพธ์ที่ดี

### จดค่าของคุณไว้

หลังจากปรับใช้แล้ว ให้จดค่าทั้งสองนี้ไว้ (คุณจะต้องใช้ในโมดูล 03):

| ค่า | ดูได้ที่ |
|-------|-----------------|
| **Project endpoint** | คลิกโปรเจ็กต์ของคุณในแถบด้านข้าง → มุมมองรายละเอียดจะแสดง URL (เช่น `https://<account>.services.ai.azure.com/api/projects/<project>`) |
| **ชื่อการปรับใช้โมเดล** | ขยายโปรเจ็กต์ → **Models** → ชื่อที่อยู่ข้างโมเดลที่คุณปรับใช้ (เช่น `gpt-4.1-mini/gpt-5-mini`) |

### กำหนดบทบาท RBAC

> ⚠️ **ขั้นตอนนี้เป็นขั้นตอนที่มักถูกมองข้ามมากที่สุด.** หากไม่มีบทบาทที่ถูกต้อง การปรับใช้ในโมดูล 05 จะล้มเหลว

#### ฉันต้องใช้บทบาทใด
คุณต้องใช้ชุดบทบาทต่อไปนี้ ทั้งนี้ขึ้นอยู่กับสถานการณ์ของคุณ:

| สถานการณ์ | บทบาทที่ต้องใช้ | ตำแหน่งที่กำหนดบทบาท |
|----------|---------------|----------------------|
| สร้างโปรเจ็กต์ Foundry ใหม่ | **Azure AI Owner** บนทรัพยากร Foundry | ทรัพยากร Foundry ใน Azure Portal |
| ปรับใช้กับโปรเจ็กต์ที่มีอยู่ (ทรัพยากรใหม่) | **Azure AI Owner** + **Contributor** ในการสมัครใช้งาน | การสมัครใช้งาน + ทรัพยากร Foundry |
| ปรับใช้กับโปรเจ็กต์ที่กำหนดค่าไว้ครบถ้วน | **Reader** บนบัญชี + **Azure AI User** บนโปรเจ็กต์ | บัญชี + โปรเจ็กต์ใน Azure Portal |

**ประเด็นสำคัญ:** บทบาท `Owner` Azure `Contributor` ครอบคลุมเฉพาะ *การจัดการ* สิทธิ์ คุณต้องมี **Azure AI User** (หรือสูงกว่า) สำหรับ *การดำเนินการกับข้อมูล* เช่น `agents/write` ซึ่งจำเป็นต่อการสร้างและปรับใช้เอเจนต์

1. เปิด [portal.azure.com](https://portal.azure.com).
2. ค้นหา **ชื่อโปรเจ็กต์ Foundry** → คลิกผลลัพธ์ประเภท **"โปรเจ็กต์ Foundry Toolkit"** (ไม่ใช่บัญชีหลัก).
3. คลิก **การควบคุมการเข้าถึง (IAM)** ในเมนูนำทางด้านซ้าย
4. คลิก **+ เพิ่ม** → **เพิ่มการกำหนดบทบาท**.
5. **แท็บบทบาท:** ค้นหา **Azure AI User**, เลือกบทบาท แล้วคลิก **ถัดไป**.
6. **แท็บสมาชิก:** เลือก **ผู้ใช้ กลุ่ม หรือ Service Principal** → คลิก **+ เลือกสมาชิก** → ค้นหาและเลือกบัญชีของคุณ → คลิก **เลือก**.
7. คลิก **ตรวจทาน + กำหนด** → **ตรวจทาน + กำหนด** อีกครั้ง
8. **รอ 1–2 นาที** เพื่อให้การเปลี่ยนแปลงมีผล

> **เหตุผลที่ต้องใช้บทบาทนี้?** บทบาท `Owner`/`Contributor` Azure **ให้สิทธิ์การจัดการเท่านั้น ส่วนบทบาท** Azure AI User `agents/write` ให้สิทธิ์การดำเนินการกับข้อมูลที่จำเป็นต่อการสร้างและปรับใช้เอเจนต์ ดู [เอกสาร RBAC ของ Foundry](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry#built-in-roles).

![หน้า Access Control IAM ใน Azure Portal แสดงการกำหนดบทบาท Azure AI User](../../../../../translated_images/th/02-azure-portal-iam-add-role.70e6e2c2c80f4c3f.webp)

</details>

<details>
<summary><strong>🅱️ เส้นทาง B - ในเครื่อง / ระดับใช้งานฟรี (ไม่ต้องมีการสมัครใช้งาน Azure)</strong></summary>

### Foundry Local

Foundry Local ช่วยให้คุณเรียกใช้โมเดล AI บนเครื่องของคุณเองได้ โดยไม่ต้องมีบัญชีคลาวด์ คุณสามารถเข้าถึงโมเดล Foundry Local ผ่าน Foundry Toolkit โดยใช้แค็ตตาล็อกโมเดลได้ดังนี้:

1. ไปที่ส่วนขยาย Foundry Toolkit
2. ในเมนูนำทางของ Foundry Toolkit ให้ไปที่ **Developer Tools** > แล้วเลือก **Model Catalog**
3. ในหน้าต่างใหม่ ให้เลือก **local** จากแถบนำทาง 
4. เลื่อนลงไปที่ **Phi 4 Mini,** แล้วคลิก **ปุ่มเพิ่ม** จะมีหน้าต่างป๊อปอัปแจ้งว่ากำลังดาวน์โหลดโมเดล
5. เมื่อดาวน์โหลดโมเดลเสร็จแล้ว คุณสามารถดำเนินการขั้นตอนถัดไปได้

</details>

### ✅ จุดตรวจสอบ


- [ ] `Ctrl+Shift+P` → "Foundry Toolkit" แสดงคำสั่งที่พร้อมใช้งาน
- [ ] ติดตั้งส่วนขยาย Foundry Toolkit แล้ว และแถบด้านข้างโหลดโดยไม่มีข้อผิดพลาด
- [ ] VS Code เปิดและทำงานได้ถูกต้อง
- [ ] `python --version` แสดงเวอร์ชัน 3.12 ขึ้นไป
- [ ] มองเห็นไอคอน Foundry Toolkit ในแถบกิจกรรมของ VS Code
- [ ] **เส้นทาง A:** `az login` ดำเนินการสำเร็จ การสมัครใช้งานมีสถานะใช้งานอยู่
- [ ] **เส้นทาง B:** Foundry Local กำลังทำงาน (`foundry local status`)
- [ ] **เส้นทาง A:** มองเห็นโปรเจ็กต์ Foundry ในแถบด้านข้าง ปรับใช้โมเดลแล้ว และกำหนดบทบาท Azure AI User แล้ว
- [ ] **เส้นทาง B:** Foundry Local ทำงานพร้อมโมเดล
- [ ] คุณจด **endpoint** และ **ชื่อการปรับใช้โมเดล**



**ก่อนหน้า:** [00 - ข้อกำหนดเบื้องต้น](00-prerequisites.md) · **ถัดไป:** [02 - สร้างเอเจนต์ที่โฮสต์ →](02-create-hosted-agent.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**ปฏิเสธความรับผิดชอบ**:
เอกสารนี้ได้รับการแปลโดยใช้บริการแปลภาษา AI [Co-op Translator](https://github.com/Azure/co-op-translator) ขณะที่เราพยายามให้ความถูกต้อง โปรดทราบว่าการแปลโดยอัตโนมัติอาจมีข้อผิดพลาดหรือความไม่ถูกต้อง เอกสารต้นฉบับในภาษาต้นทางควรถูกพิจารณาเป็นแหล่งข้อมูลที่เชื่อถือได้ สำหรับข้อมูลที่สำคัญ แนะนำให้ใช้การแปลโดยมนุษย์มืออาชีพ เราไม่รับผิดชอบต่อความเข้าใจผิดหรือการตีความที่ผิดพลาดที่เกิดขึ้นจากการใช้การแปลนี้
<!-- CO-OP TRANSLATOR DISCLAIMER END -->