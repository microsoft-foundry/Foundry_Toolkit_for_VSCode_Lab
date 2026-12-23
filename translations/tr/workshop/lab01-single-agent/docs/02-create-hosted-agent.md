# Modül 2 - Yeni Barındırılan Aracı Oluştur

⏱️ ~5 dk

Bu modülde, Foundry Toolkit'i kullanarak **barındırılan bir aracı projesi iskeleti oluşturursunuz**. İskelet oluşturucu tüm proje yapısını oluşturur - `agent.yaml`, `main.py`, `Dockerfile`, `requirements.txt`ve VS Code hata ayıklama yapılandırmasını - böylece aracının davranışını özelleştirmeye odaklanabilirsiniz.

> **Temel kavram:** Bu laboratuvardaki `agent/` klasörü, Foundry Toolkit'in oluşturduğu yapıya örnektir. Bu dosyaları sıfırdan yazmazsınız.

### İskelet oluşturma sihirbazının akışı

```mermaid
flowchart LR
    A["Command Palette:
    Create new Hosted Agent"] --> B["Language:
    Python"]
    B --> C["Framework:
    Agent Framework"]
    C --> D["API type:
    Response API"]
    D --> E["Template:
    Basic"]
    E --> F["Workspace folder
    & agent name"]
    F --> G["Generated project"]

    style A fill:#4A90D9,color:#fff
    style B fill:#7B68EE,color:#fff
    style C fill:#7B68EE,color:#fff
    style D fill:#7B68EE,color:#fff
    style E fill:#7B68EE,color:#fff
    style F fill:#7B68EE,color:#fff
    style G fill:#27AE60,color:#fff
```

---

## 1. Adım: Barındırılan Aracı Oluştur sihirbazını açın

1. Açmak için `Ctrl+Shift+P` tuşuna basın: **Komut Paleti**.
2. Şunu yazın: **Foundry Toolkit: Create new Hosted Agent** ve seçin.

> **Alternatif: Foundry Portal üzerinden oluşturma**
> Tarayıcıyı tercih ediyorsanız projenizi şu adreste oluşturabilirsiniz: [https://ai.azure.com](https://ai.azure.com). Proje sağlandıktan sonra VS Code'a dönün ve projeye bağlanmak için **Foundry Toolkit** kenar çubuğunu kullanın.

> **Alternatif:** Foundry Toolkit kenar çubuğunda projenizin altındaki **Agents** üzerine gelin, **+** simgesine tıklayın ve **Create in Code With Template'i seçin**.

## 2. Adım: Ayarları seçin

![Örnekten Barındırılan Aracı Oluştur - Dil, Çerçeve, Protokol ve Şablon filtrelerini gösteren Aracı Ayrıntıları sekmesi](../../../../../translated_images/tr/02-hosted-agents-sample.0aabd1638936c591.webp)

1. Soldaki gezinme bölmesinde/seçenekler bölümünde şunları seçin:

| Menü | Seçim | Notlar |
|--------|-----------|-------|
| **Dil** | Python | C# # da desteklenir |
| **Çerçeve** | Agent Framework | Agent Framework SDK'sını kullanan basit bir başlangıç noktası |
| **API türü** | Response API | `POST /responses` - konuşmaya dayalıdır ve geçmiş platform tarafından yönetilir |
| **Şablon** | Temel | Agent Framework SDK'sını kullanan basit bir başlangıç noktası |

2. Seçtikten sonra **İleri'ye tıklayın**

![Barındırılan Aracı Oluştur - Çalışma Alanı Klasörü, Klasör Adı ve Ortam Kurulumu seçeneklerini gösteren Oluştur sekmesi](../../../../../translated_images/tr/02-create-hosted-agents.9f10b6a566df3053.webp)

3. Sonraki pencerede şunları seçin:

| Menü | Seçim | Notlar |
|--------|-----------|-------|
| **Çalışma alanı klasörü** | Bir hedef klasör seçin | örneğin, `/workspace/Foundry_Toolkit_for_VSCode_Lab/` veya bu depodaki bir alt klasör |
| **Aracı adı** | Bir ad girin | örneğin, `executive-summary-agent` |
| **Ortam Kurulumu** | şimdilik kurulumu atlayın |  |

Aracımızı oluşturmak için **oluştur'a tıklayın** Yeni bir klasör, barındırılan aracı adıyla oluşturulur.

## 3. Adım: Oluşturulan projeyi inceleyin

İskelet oluşturma tamamlandıktan sonra, Gezgin'de şu dosyaların bulunduğunu doğrulayın (`Ctrl+Shift+E`):

```
📂 executive-summary-agent/
├── .env                ← Environment variables (placeholders)
├── .vscode/
│   ├── launch.json     ← Debug config (F5 → run + Agent Inspector)
│   └── tasks.json      ← VS Code task definitions
├── agent.yaml          ← Agent definition (kind: hosted)
├── Dockerfile          ← Container config for deployment
├── main.py             ← Agent entry point (your main code)
└── requirements.txt    ← Python dependencies
```

### Önemli dosyaların açıklaması

| Dosya | Amaç |
|------|---------|
| `agent.yaml` | Aracıyı şu şekilde tanımlar: `kind: hosted`, ortam değişkenlerini eşler ve `/responses` protokolünü tanımlar |
| `main.py` | Bir ... oluşturur `FoundryChatClient` → bunu bir ... içine sarar `Agent` talimatlarla birlikte → ... üzerinden sunar `ResponsesHostServer` 8088 numaralı bağlantı noktasında |
| `Dockerfile` | Şunu kullanır `python:3.12-slim`, bağımlılıkları yükler, 8088 numaralı bağlantı noktasını kullanıma açar ve çalıştırır `main.py` |
| `requirements.txt` | `agent-framework-foundry`, `agent-framework-foundry-hosting`, `mcp`, `debugpy` |

> **Önemli:** İskeleti oluşturulan aracının klasörünü doğrudan VS Code'da açın (klasörün kendisini `agent/` — klasörün kendisini) böylece `.vscode/launch.json` ve `tasks.json` F5 ile hata ayıklama için düzgün çalışır.

---

### ✅ Kontrol noktası

- [ ] Beklenen tüm dosyaları içeren iskelet proje oluşturuldu
- [ ] `agent.yaml` şunu gösterir `kind: hosted` ve `protocol: responses`
- [ ] `main.py` içe aktarır `Agent`, `FoundryChatClient`, `ResponsesHostServer`
- [ ] Aracının klasörü, çalışma alanı kökü olarak VS Code'da açık

---

**Önceki:** [01 - Kurulum](01-setup.md) · **Sonraki:** [03 - Yapılandırma ve Kod →](03-configure-and-code.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Feragatname**:
Bu belge, AI çeviri hizmeti [Co-op Translator](https://github.com/Azure/co-op-translator) kullanılarak çevrilmiştir. Doğruluk için çaba sarf etsek de, otomatik çevirilerin hata veya yanlışlık içerebileceğini lütfen unutmayınız. Orijinal belge, kendi dilinde yetkili kaynak olarak kabul edilmelidir. Kritik bilgiler için profesyonel insan çevirisi önerilir. Bu çevirinin kullanımı sonucu ortaya çıkabilecek yanlış anlamalardan veya yanlış yorumlamalardan sorumlu değiliz.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->