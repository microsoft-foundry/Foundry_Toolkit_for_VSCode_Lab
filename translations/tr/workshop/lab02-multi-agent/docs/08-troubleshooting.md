# Modül 8 - Sorun Giderme

Bu modülde çok etmenli iş akışına özgü yaygın hatalar, çözümleri ve hata ayıklama stratejileri ele alınır.

## Etmen çıktısı sorunları

### GapAnalyzer “Eşleşen rapor hâlâ elimde yok” diyor

**Belirti:** GapAnalyzer yanıtında “Missing Skills” ve “Certification Gaps” bölümleri bulunan eşleşen bir raporu yapıştırmanız isteniyor. Hem özgeçmiş hem de iş tanımı göndermiş olsanız bile bu durum gerçekleşiyor.

**Neden:** JD metni JD Agent'a aktarılmadı. `context_mode="last_agent"`, `resume_executor` kullanıcının özgün mesajını gören tek yürütücüdür. Eğer `RESUME_PARSER_INSTRUCTIONS` çıktısına JD metnini eklemezse JD Agent'ın ayrıştıracağı bir JD olmaz, MatchingAgent eşleşme puanı hesaplayamaz ve GapAnalyzer anlamsız bir girdi alır.

**Tanılama:**

Sunucu günlüklerinde MatchingAgent aralığını bulun. Şunu içeriyorsa:
```
Cannot compute a numeric fit score because no job description (JD) was provided
```
aktarımı eksik veya bozuk demektir.

**Çözüm:** Şunu doğrulayın: `RESUME_PARSER_INSTRUCTIONS` içinde `main.py` bir `[JOB DESCRIPTION PASS-THROUGH]` bölümü ve şu kural bulunuyor:
```
The [JOB DESCRIPTION PASS-THROUGH] section MUST contain the FULL, UNMODIFIED JD text.
```
Ayrıca şunu doğrulayın: `JOB_DESCRIPTION_INSTRUCTIONS` şu içeriğe sahip bir `[PARSED RESUME PASS-THROUGH]` aktarım kuralı var:
```
Copy [PARSED RESUME] verbatim - the Matching Agent depends on it downstream.
```
Talimat bloklarından biri iskelet sihirbazının oluşturduğu bir taslaksa, onu şuradaki eksiksiz sürümle değiştirin: [`PersonalCareerCopilot/main.py`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py).

### MatchingAgent “Puan hesaplanamıyor - JD sağlanmadı” çıktısı veriyor

Bu, yukarıdakiyle aynı temel nedendir. MatchingAgent, JD Agent'ın çıktısını aldı ancak `[PARSED RESUME PASS-THROUGH]` bölümü eksik veya boştu; bu nedenle iki profili karşılaştıramadı. Şunları doğrulayın:
1. `JOB_DESCRIPTION_INSTRUCTIONS` aktarım kuralını içeriyor: `Copy [PARSED RESUME] verbatim - the Matching Agent depends on it downstream.`
2. `MATCHING_AGENT_INSTRUCTIONS` etmene şunları aramasını söylüyor: `[JD REQUIREMENTS]` ve `[PARSED RESUME PASS-THROUGH]` bölümleri.

Her iki talimat bloğunu da şuradaki eksiksiz sürümleriyle değiştirin: [`PersonalCareerCopilot/main.py`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py).

### Yanıt iki kez görünüyor

**Belirti:** GapAnalyzer çıktısı (veya tüm işlem hattının çıktısı) Agent Inspector yanıtında iki kez görünüyor.

**Neden:** `WorkflowBuilder` gelen kenarlar için VEYA semantiğini kullanır; aşağı akıştaki bir yürütücü, **herhangi bir** öncülü tamamlanır tamamlanmaz çalışır. Eğer `matching_executor` iki gelen kenara sahipse (biri `resume_executor` diğeriyse `jd_executor`)kaynaklıysa iki kez çalışır: bir kez ResumeParser tamamlandığında, bir kez de JD Agent tamamlandığında. Böylece GapAnalyzer da iki kez çalışır.

**Çözüm:** Şunun `WorkflowBuilder` birleşme olmayan, kesin sıralı bir işlem hattı olduğundan emin olun:

```python
workflow_agent = (
    WorkflowBuilder(start_executor=resume_executor, output_executors=[gap_executor])
    .add_edge(resume_executor, jd_executor)
    .add_edge(jd_executor, matching_executor)    # NOT from resume_executor
    .add_edge(matching_executor, gap_executor)
    .build().as_agent()
)
```

Gereksiz bir `.add_edge(resume_executor, matching_executor)` satırınız varsa kaldırın. JD Agent çıktısındaki `[PARSED RESUME PASS-THROUGH]` aktarım, MatchingAgent'a özgeçmişe erişim sağlamak için zaten yeterlidir.

---

## Ortam ve yapılandırma sorunları

### Eksik veya hatalı `.env` değerleri

dosyası `.env` şurada bulunmalıdır: `PersonalCareerCopilot/` dizini (ile aynı düzeyde `main.py`):

```
PersonalCareerCopilot/
├── .env                  ← Must be here
├── main.py
├── agent.yaml
├── Dockerfile
└── requirements.txt
```

Beklenen `.env` içerik:

**A yolu - Foundry bulutu:**

```env
FOUNDRY_PROJECT_ENDPOINT=https://<your-project-name>.services.ai.azure.com/api/projects/<your-project-id>
AZURE_AI_MODEL_DEPLOYMENT_NAME=gpt-4.1-mini
```

**B yolu - Foundry Local:**

```env
FOUNDRY_PROJECT_ENDPOINT=http://localhost:5273/v1
AZURE_AI_MODEL_DEPLOYMENT_NAME=phi-4-mini
```

> Her iki yol da `FOUNDRY_PROJECT_ENDPOINT`kullanır. Değer farklıdır: bulut bir `https://` Foundry uç noktası kullanırken yerel ortam `http://localhost:5273/v1`kullanır. B yolundaki model diğer adını tam olarak doğrulamak için `foundry model list` komutunu çalıştırın.

> **Şunuzu bulma `FOUNDRY_PROJECT_ENDPOINT`:** 
- Şunu açın: **Foundry Toolkit** VS Code'daki kenar çubuğu → projenize sağ tıklayın → **Proje Uç Noktasını Kopyala**. 
- Ya da şuraya gidin: [Azure Portal](https://portal.azure.com) → Foundry projeniz → **Genel Bakış** → **Proje uç noktası**.

> **Şunuzu bulma `AZURE_AI_MODEL_DEPLOYMENT_NAME`:** Foundry Toolkit kenar çubuğunda projenizi genişletin → **Modeller** → dağıtılmış modelinizin adını bulun (ör. `gpt-4.1-mini`).

### Ortam değişkeni önceliği

`main.py` şunu kullanır: `load_dotenv(override=True)`; bu da şu anlama gelir:

| Öncelik | Kaynak | İkisi de ayarlanmışsa hangisi geçerli? |
|----------|--------|------------------------|
| 1 (en yüksek) | `.env` dosyası | Evet |
| 2 | Kabuk / konteyner ortam değişkeni | Yalnızca aynı anahtar şurada yoksa kullanılır: `.env` |

Yerel geliştirmede bu, `.env` tek doğruluk kaynağı olmasını sağlar (düzenlenmesi `.env` çalıştırmaları anında etkiler). Barındırılan dağıtımda Foundry, ortam değişkenlerini konteyner düzeyinde ekler; bu laboratuvar kurulumunda `.env` dağıtılan görüntünün parçası olmadığından, konteyner düzeyinde eklenen değerler kullanılır.

---

## Sürüm uyumluluğu

### Paket sürüm matrisi

Çok etmenli iş akışı belirli paket sürümlerini gerektirir. Uyuşmayan sürümler çalışma zamanı hatalarına neden olur.

| Paket | Gerekli Sürüm | Denetleme Komutu |
|---------|-----------------|---------------|
| `agent-framework-foundry` | en son | `pip show agent-framework-foundry` |
| `agent-framework-foundry-hosting` | en son | `pip show agent-framework-foundry-hosting` |
| `mcp` | `<2,>=1.24.0` | `pip show mcp` |
| `debugpy` | en son | `pip show debugpy` |
| Python | 3.12+ | `python --version` |

### Yaygın sürüm hataları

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

### Tüm sürümleri tek seferde doğrulayın

```powershell
pip list | Select-String "agent-framework|mcp|debugpy"
```

Beklenen çıktı:

```
agent-framework-foundry          x.x.x
agent-framework-foundry-hosting  x.x.x
debugpy                          x.x.x
mcp                              x.x.x
```

---

## Dağıtım sorunları

### Dağıtımdan sonra konteyner başlatılamıyor

1. **Konteyner günlüklerini denetleyin:**
   - Şunu açın: **Foundry Toolkit** kenar çubuğunu → projenizin altında şuna tıklayın: **Etmenler** → **Barındırılan Etmen** sekmesi → etmeninize tıklayın. Şuradaki **Durum** değerini **Ayrıntılar** sekmesinde denetleyin, ardından **Oyun Alanı** sekmesini açın ve **Günlükler** sekmesini **Oturum Ayrıntıları** bölmesinde kullanarak konteyner çıktısını görüntüleyin.
   - Python yığın izlerini veya eksik modül hatalarını arayın.

2. **Yaygın konteyner başlatma hataları:**

   | Günlüklerdeki hata | Neden | Çözüm |
   |--------------|-------|-----|
   | `ModuleNotFoundError` | `requirements.txt` bir paket eksik | Paketi ekleyin, yeniden dağıtın |
   | `KeyError: 'FOUNDRY_PROJECT_ENDPOINT'` | `agent.yaml` veya `.env` ortam değişkenleri ayarlanmamış | bölümünü güncelleyin `agent.yaml` → `environment_variables` bölümü (barındırılan) veya `.env` (yerel) |
   | `azure.identity.CredentialUnavailableError` | Yönetilen Kimlik yapılandırılmamış | Foundry bunu otomatik ayarlar; uzantı üzerinden dağıtım yaptığınızdan emin olun |
   | `OSError: port 8088 already in use` | Dockerfile yanlış bağlantı noktasını kullanıma açıyor veya bağlantı noktası çakışması var | Dockerfile'daki `EXPOSE 8088` değerini doğrulayın ve `CMD ["python", "main.py"]` |
   | Konteyner 1 koduyla çıkıyor | içinde işlenmeyen özel durum `main()` | Dağıtımdan önce hataları yakalamak için ([Modül 5](05-test-locally.md)) ile önce yerel olarak test edin |

3. **Düzeltmelerden sonra yeniden dağıtın:**
   - `Ctrl+Shift+P` → **Foundry Toolkit: Barındırılan Etmeni Dağıt** → aynı etmeni seçin → yeni bir sürüm dağıtın.

### Dağıtım çok uzun sürüyor

Çok etmenli konteynerlerin başlatılması daha uzun sürer; çünkü başlangıçta 4 etmen örneği oluştururlar. Normal başlatma süreleri:

| Aşama | Beklenen süre |
|-------|------------------|
| Konteyner görüntüsü oluşturma | 1-3 dakika |
| Görüntüyü ACR'ye gönderme | 30-60 saniye |
| Konteyner başlatma (tek etmen) | 15-30 saniye |
| Konteyner başlatma (çok etmenli) | 30-120 saniye |
| Etmen Oyun Alanı'nda kullanılabilir | “Started” durumundan 1-2 dakika sonra |

> “Pending” durumu 5 dakikadan uzun sürerse hata olup olmadığını görmek için konteyner günlüklerini denetleyin.

---

## RBAC ve izin sorunları

### `403 Forbidden` veya `AuthorizationFailed`

şu role sahip olmanız gerekir: **[Foundry User](https://aka.ms/foundry-ext-project-role)** Foundry projenizde (önceden şu adla biliniyordu: **Azure AI User** - rol kimliği değişmedi):

1. Şuraya gidin: [Azure Portal](https://portal.azure.com) → Foundry **projenizin** kaynağı.
2. Şuna tıklayın: **Erişim denetimi (IAM)** → **Rol atamaları**.
3. Adınızı arayın → şunlardan birinin **Foundry User** (veya eski etiketin **Azure AI User**) listelendiğini doğrulayın.
4. Listede yoksa: **Şunu seçin:** → **Rol ataması ekle** → şunu arayın: **Foundry User** → hesabınıza atayın.

Ayrıntılar için şu belgeye bakın: [Microsoft Foundry için RBAC](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) .

### Model dağıtımına erişilemiyor

Etmen modelle ilgili hatalar döndürüyorsa:

1. Modelin dağıtıldığını doğrulayın: Foundry kenar çubuğu → projeyi genişletin → **Modeller** → şunu arayın: `gpt-4.1-mini` (veya modelinizi) şu durumla: **Succeeded**.
2. Dağıtım adının eşleştiğini doğrulayın: şuradaki adı karşılaştırın: `AZURE_AI_MODEL_DEPLOYMENT_NAME` içinde `.env` (veya `agent.yaml`) kenar çubuğundaki gerçek dağıtım adıyla.
3. Dağıtımın süresi dolduysa (ücretsiz katman): şuradan yeniden dağıtın: [Model Kataloğu](https://learn.microsoft.com/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure) (`Ctrl+Shift+P` → **Foundry Toolkit: Model Kataloğunu Aç**).

---

## Foundry Local sorunları (B yolu)

### Foundry Local hizmeti çalışmıyor

```powershell
# Check status
foundry local status

# Start the service if it is stopped
foundry local start
```

| Belirti | Neden | Çözüm |
|---------|-------|-----|
| Sağlık denetimi şu sonucu döndürüyor: `503` | Hizmet başlatılmamış | `foundry local start` veya Foundry Toolkit kenar çubuğunda şuna tıklayın: **Başlat** Foundry Toolkit kenar çubuğunda |
| Sağlık denetimi zaman aşımına uğruyor | Model hâlâ yükleniyor | Başlattıktan sonra 30–60 sn bekleyin; büyük modellerin yüklenmesi daha uzun sürer |
| `StatusCode: 404` şurada `/v1/health` | Yanlış bağlantı noktası | Varsayılan değer `5273`. Gerçek bağlantı noktası için `foundry local status` değerini denetleyin |
| Yetersiz kaynak | Foundry Local için ~4 GB boş RAM gerekir | Diğer uygulamaları kapatın |
| Model indirilemiyor | Disk alanı az | Modeller 2–8 GB boyutundadır. Yer açın, ardından `foundry model pull <name>` |

### Model adı eşleşmiyor

```powershell
# List downloaded models and their exact aliases
foundry model list
```

Şunu ayarlayın: `AZURE_AI_MODEL_DEPLOYMENT_NAME` içinde `.env` gösterilen tam diğer ada (ör. `phi-4-mini`; şunu değil: `Phi-4-mini`).

### `KeyError: 'FOUNDRY_PROJECT_ENDPOINT'` yerel çalıştırmada (B yolu)

laboratuvarın `main.py` şunu kullanır: `os.environ["FOUNDRY_PROJECT_ENDPOINT"]`. Foundry Local, bu değişkenin yerel hizmeti göstermesini gerektirir; **şunu değil:** `AZURE_AI_PROJECT_ENDPOINT`. Şunun `.env` içerdiğinden emin olun:

```env
FOUNDRY_PROJECT_ENDPOINT=http://localhost:5273/v1
AZURE_AI_MODEL_DEPLOYMENT_NAME=phi-4-mini
```

### MCP aracı hâlâ dışarıya çağrı yapıyor (B yolu)

Bu beklenen bir durumdur. `search_microsoft_learn_for_plan` aracı, öğrenme kaynaklarını şuradan alır: `https://learn.microsoft.com/api/mcp`. **Yalnızca beceri adı sorgusu** ağ üzerinden gönderilir; özgeçmiş ve JD metni tamamen cihazınızda işlenir ve hiçbir zaman iletilmez. Tamamen çevrimdışı çalışma gerekiyorsa, araçta statik bir değer döndüren bir `try/except` geri dönüşü ekleyin: `learn.microsoft.com` uç nokta erişilemediğinde URL.

---

## Yardım alma

Yukarıdaki çözümleri denedikten sonra hâlâ takıldıysanız:

1. **Sunucu günlüklerini denetleyin** - Hataların çoğu terminalde bir Python yığın izi oluşturur. Tüm geri izlemeyi okuyun.
2. **Hata mesajını arayın** - Hata metnini kopyalayıp şurada arayın: [Foundry Agent Service için Microsoft Q&A](https://learn.microsoft.com/answers/tags/1581/foundry-agent-service).
3. **Sorun bildirin** - Şu depoda bir sorun kaydı oluşturun: [atölye deposu](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab/issues) ve şunları ekleyin:
   - Hata mesajı veya ekran görüntüsü
   - Paket sürümleriniz (`pip list | Select-String "agent-framework"`)
   - Python sürümünüz (`python --version`)
   - Sorunun yerel ortamda mı yoksa dağıtımdan sonra mı ortaya çıktığı

---

### Kontrol noktası

- [ ] Şunları nasıl denetleyip düzelteceğinizi biliyorsunuz: `.env` yapılandırma sorunları
- [ ] Paket sürümlerinin gerekli matrisle eşleştiğini doğrulayabilirsiniz
- [ ] Dağıtım hataları için konteyner günlüklerini nasıl denetleyeceğinizi biliyorsunuz
- [ ] Azure Portal'da RBAC rollerini doğrulayabilirsiniz

---

**Önceki:** [07 - Oyun Alanı'nda Doğrulama](07-verify-in-playground.md) · **Sonraki:** [09 - Özet →](09-summary.md) · **Ana Sayfa:** [Laboratuvar 02 README](../README.md) · [Atölye Ana Sayfası](../../../README.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Feragatname**:
Bu belge, AI çeviri hizmeti [Co-op Translator](https://github.com/Azure/co-op-translator) kullanılarak çevrilmiştir. Doğruluk için çaba sarf etsek de, otomatik çevirilerin hata veya yanlışlık içerebileceğini lütfen unutmayınız. Orijinal belge, kendi dilinde yetkili kaynak olarak kabul edilmelidir. Kritik bilgiler için profesyonel insan çevirisi önerilir. Bu çevirinin kullanımı sonucu ortaya çıkabilecek yanlış anlamalardan veya yanlış yorumlamalardan sorumlu değiliz.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->