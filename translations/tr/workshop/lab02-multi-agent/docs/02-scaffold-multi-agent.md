# Modül 2 - Çok Ajanlı Projenin İskeletini Oluşturma

⏱️ ~5 dk

Bu modülde, [Foundry Toolkit for VS Code](https://aka.ms/foundrytk) kullanarak **çok ajanlı bir projenin iskeletini oluşturursunuz**. Sihirbaz şunları oluşturur: `agent.yaml`, `main.py`, `Dockerfile`, `requirements.txt`, `.env`ve VS Code hata ayıklama yapılandırması; böylece Modül 3'teki 4 ajanlı iş akışını birbirine bağlamaya odaklanabilirsiniz.

> **Temel kavram:** İskelet, tek ajan içeren çalışan bir başlangıç yapısıdır. Yer tutucu mantığını `WorkflowBuilder` Modül 3'teki grafikle değiştirirsiniz. Kalıp kodu sıfırdan yazmanız gerekmez.

> **Başvuru uygulaması:** [`PersonalCareerCopilot/`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot) tam çalışan bir örnektir. İlerledikçe çalışmanızı bununla karşılaştırın.

### İskelet oluşturma sihirbazı akışı

```mermaid
flowchart LR
    A[Command Palette: Create New Hosted Agent] --> B[Language: Python]
    B --> C[API Type: Response API]
    C --> D[Template: Workflows]
    D --> E[Select Model]
    E --> F[Workspace Folder and Agent Name]
    F --> G[Generated Project]
```

---

## 1. Adım: Create Hosted Agent sihirbazını açın

1. Açmak için `Ctrl+Shift+P` tuşuna basarak **Komut Paleti'ni**.
2. Şunu yazın: **Foundry Toolkit: Create new Hosted Agent** ve seçin.
3. Sihirbaz, **Ajan Ayrıntıları** sekmesinde açılır.

> **Alternatif olarak:** Etkinlik Çubuğu'ndaki **Foundry Toolkit** simgesine tıklayın → **+** simgesinin yanındaki **Barındırılan Ajanlar'a** → **Yeni Barındırılan Ajan Oluştur'a tıklayın**.

---

## 2. Adım: Ayarları seçin

![Örnekten Barındırılan Ajan Oluştur - İş Akışları şablonunun seçili olduğu Ajan Ayrıntıları sekmesi](../../../../../translated_images/tr/02-scaffold-wizard-details.af4798708b4a87f4.webp)

1. Soldaki gezinme/seçenekleri bölümünde şunları seçin:

| Menü | Seçim | Notlar |
|--------|-----------|-------|
| **Dil** | Python | C# (.NET) de desteklenir |
| **Çerçeve** | Agent Framework | Şunları sağlar: `Agent`, `AgentExecutor`, `WorkflowBuilder` |
| **API türü** | Yanıt API'si | `POST /responses` - platform tarafından yönetilen geçmiş ve akış desteği |
| **Şablon** | **İş Akışları** | İstekleri birden fazla ajan üzerinden sırayla işler |

2. Seçtikten sonra **İleri'ye**

![Örnekten Barındırılan Ajan Oluştur - klasör adı PersonalCareerCopilot olarak gösterilen Oluştur sekmesi](../../../../../translated_images/tr/02-scaffold-wizard-create.ae0c285c309698ba.webp)

3. Sonraki pencerede şunları seçin:

| Menü | Seçim | Notlar |
|--------|-----------|-------|
| **Çalışma alanı klasörü** | Hedef klasöre göz atın | örneğin, `workshop/lab02-multi-agent/` bu depoda |
| **Ajan adı** | `PersonalCareerCopilot` | Bu, proje dizininin adı olur |
| **Model Dağıtımı** | Dağıtılan modelinizi seçin | örneğin, `gpt-4.1-mini` Lab 01'den |

4. Projeyi oluşturmak için **Oluştur'a** tıklayın. VS Code dosyaları oluşturur ve klasörü açar.

> **İpucu:** [`gpt-4.1-mini`](https://learn.microsoft.com/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure#gpt-41-series) çok ajanlı geliştirme için hız ve kalite arasında iyi bir denge sağlar.

---

## 3. Adım: Oluşturulan projeyi inceleyin

İskelet oluşturma tamamlandıktan sonra Gezgin'de şu dosyaların bulunduğunu doğrulayın (`Ctrl+Shift+E`):

```
📂 <your-agent-name>/
├── .azdignore          ← Files excluded from Azure Developer CLI deployments
├── .dockerignore       ← Files excluded from Docker builds
├── .env                ← Environment variables (placeholders - fill in Module 3)
├── .vscode/
│   ├── launch.json     ← Debug config (F5 → run + Agent Inspector)
│   └── tasks.json      ← VS Code task definitions
├── agent.yaml          ← Agent definition (kind: hosted, protocol: responses)
├── Dockerfile          ← Container config for deployment
├── main.py             ← Stub agent entry point (replace with WorkflowBuilder in Module 3)
└── requirements.txt    ← Python dependencies
```

> **Önemli:** Oluşturulan bu klasörü doğrudan VS Code'da açın; böylece `.vscode/launch.json` ve `tasks.json` F5 ile hata ayıklama için doğru şekilde uygulanır.

### Önemli dosyalar açıklaması

| Dosya | Amaç |
|------|---------|
| `agent.yaml` | Şunları bildirir: `kind: hosted`, ortam değişkenlerini eşler ve `/responses` protokolünü tanımlar |
| `main.py` | Başlangıç yapısı: bir `FoundryChatClient` → `Agent` → `ResponsesHostServer`. Bunu Modül 3'te 4 ajan ve `WorkflowBuilder` ile değiştirirsiniz |
| `Dockerfile` | `python:3.12-slim`kurar `requirements.txt`8088 numaralı bağlantı noktasını açığa çıkarır ve çalıştırır `python main.py` |
| `requirements.txt` | `agent-framework-foundry`, `agent-framework-foundry-hosting`, `mcp<2,>=1.24.0`, `debugpy` |

> **Başvuru:** Bkz. [`PersonalCareerCopilot/agent.yaml`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/agent.yaml) ve [`PersonalCareerCopilot/requirements.txt`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/requirements.txt) oluşturulan içeriğin tamamı için.

---

### ✅ Kontrol noktası

- [ ] Sihirbazla iskelet oluşturma tamamlandı - yeni proje klasörü Gezgin'de görünüyor
- [ ] Beklenen tüm dosyalar mevcut: `agent.yaml`, `main.py`, `Dockerfile`, `requirements.txt`, `.env`
- [ ] `agent.yaml` şunu gösterir: `kind: hosted` ve `protocol: responses`
- [ ] `main.py` içe aktarır `Agent`, `FoundryChatClient`, `ResponsesHostServer`
- [ ] İskeletin oluşturulduğu klasör, VS Code çalışma alanının kök dizini olarak açık
- [ ] Şunu anlıyorsunuz: `main.py` bir başlangıç yapısıdır - `WorkflowBuilder` Modül 3'te eklenir

---

**Önceki:** [01 - Çok Ajanlı Mimarinin Temellerini Anlama](01-understand-multi-agent.md) · **Sonraki:** [03 - Ajanları ve Ortamı Yapılandırma →](03-configure-agents.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Feragatname**:
Bu belge, AI çeviri hizmeti [Co-op Translator](https://github.com/Azure/co-op-translator) kullanılarak çevrilmiştir. Doğruluk için çaba sarf etsek de, otomatik çevirilerin hata veya yanlışlık içerebileceğini lütfen unutmayınız. Orijinal belge, kendi dilinde yetkili kaynak olarak kabul edilmelidir. Kritik bilgiler için profesyonel insan çevirisi önerilir. Bu çevirinin kullanımı sonucu ortaya çıkabilecek yanlış anlamalardan veya yanlış yorumlamalardan sorumlu değiliz.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->