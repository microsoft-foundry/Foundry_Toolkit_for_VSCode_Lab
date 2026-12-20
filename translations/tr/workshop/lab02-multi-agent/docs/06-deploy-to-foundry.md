# Modül 6 - Foundry Agent Service'e dağıtım

⏱️ ~10 dk

Bu modülde, yerel olarak test ettiğiniz çok aracılı iş akışını şuraya dağıtacaksınız: [Microsoft Foundry](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) olarak bir **Barındırılan Aracı**. Dağıtım işlemi bir Docker kapsayıcı görüntüsü oluşturur, bunu şuraya gönderir: [Azure Container Registry (ACR)](https://learn.microsoft.com/azure/container-registry/container-registry-intro)ve içinde barındırılan bir aracı sürümü oluşturur: [Foundry Agent Service](https://learn.microsoft.com/azure/foundry/agents/how-to/publish-agent).

> **Lab 01'den temel fark:** Dağıtım işlemi aynıdır. Foundry, çok aracılı iş akışınızı tek bir barındırılan aracı olarak ele alır; karmaşıklık kapsayıcının içindedir, ancak dağıtım yüzeyi aynıdır `/responses` uç noktası.

### Dağıtım işlem hattı

```mermaid
flowchart LR
    A[VS Code: Deploy Hosted Agent] --> B[Docker build & push to ACR]
    B --> C[Foundry Agent Service: Create hosted agent version]
    C --> D[Hosted agent container starts in Foundry]
    D --> E[WorkflowBuilder runs 4 agents sequentially inside container]
    E --> F[Agent responds to /responses requests]
```

---

## Ön koşulları denetleme

Dağıtımdan önce aşağıdaki her öğeyi doğrulayın:

1. **Aracı yerel duman testlerini başarıyla geçiyor:**
   - Her iki duman testini de tamamladınız: [Modül 5](05-test-locally.md) ve iş akışı, boşluk kartları ve Microsoft Learn URL'leri içeren eksiksiz bir çıktı üretti.

2. **Şu role sahipsiniz: [Foundry User](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) rolü** (Dağıtım için en az şu role ihtiyacınız vardır: **Foundry Project Manager** proje kapsamındaki):

   > **Not:** Foundry RBAC rolleri yakın zamanda yeniden adlandırıldı: **Foundry User**, **Foundry Owner**, ve **Foundry Project Manager** önceden Azure AI User, Azure AI Owner ve Azure AI Project Manager olarak adlandırılıyordu. Rol kimlikleri ve izinler değişmedi.

   - Şurada doğrulayın: [Azure Portal](https://portal.azure.com) → Foundry'nizin **proje** kaynağı → **Erişim denetimi (IAM)** → **Rol atamaları** → şunu doğrulayın: **Foundry User** (veya daha üstü) hesabınız için listeleniyor.

3. **Azure'da VS Code ile oturum açtınız:**
   - VS Code'un sol alt köşesindeki Hesaplar simgesini kontrol edin. Hesap adınız görünür olmalıdır.

4. **`agent.yaml` doğru değerlere sahip:**
   - Açın `PersonalCareerCopilot/agent.yaml` ve şunları doğrulayın:
     ```yaml
     environment_variables:
       - name: AZURE_AI_MODEL_DEPLOYMENT_NAME
         value: ${AZURE_AI_MODEL_DEPLOYMENT_NAME}
     ```
   - `FOUNDRY_PROJECT_ENDPOINT` şu **değil** burada listeleniyor; Foundry bunu çalışma zamanında ekler. Yalnızca `AZURE_AI_MODEL_DEPLOYMENT_NAME` bildirilmesi gerekir.

5. **`requirements.txt` doğru sürümlere sahip:**
   ```
   agent-framework-foundry
   agent-framework-foundry-hosting
   mcp<2,>=1.24.0
   debugpy
   ```

---

## 1. Adım: Dağıtımı başlatın

### Seçenek A: Agent Inspector'dan dağıtım (önerilen)

Agent Inspector açıkken aracı F5 ile çalışıyorsa:

1. Şuraya bakın: **sağ üst köşesine** Agent Inspector panelinin.
2. Şuna tıklayın: **Dağıt** düğmesine (yukarı ok simgesi ↑ bulunan bulut).
3. Dağıtım sihirbazı açılır.

![Deploy düğmesini gösteren Agent Inspector'ın sağ üst köşesi (bulut simgesi)](../../../../../translated_images/tr/06-agent-inspector-deploy-button.cc0ac20f5b1a31b8.webp)

### Seçenek B: Komut Paleti'nden dağıtım

1. Açmak için `Ctrl+Shift+P` tuşlarına basın: **Komut Paleti'ni**.
2. Şunu yazın: **Foundry Toolkit: Deploy Hosted Agent** ve seçin.
3. Dağıtım sihirbazı açılır.

---

## 2. Adım: Dağıtımı yapılandırın

### 2.1 Hedef projeyi seçin

1. Bir açılır listede Foundry projeleriniz gösterilir.
2. Atölye boyunca kullandığınız projeyi seçin (ör. `workshop-agents`).

### 2.2 Kapsayıcı aracısı dosyasını seçin

1. Aracı giriş noktasını seçmeniz istenir.
2. Şuraya gidin: `workshop/lab02-multi-agent/PersonalCareerCopilot/` ve şunu seçin: **`main.py`**.

### 2.3 Kaynakları yapılandırın

| Ayar | Önerilen değer | Notlar |
|---------|------------------|-------|
| **Dağıtım yöntemi** | **Kapsayıcı** (önerilen) veya **Kod** | Kapsayıcı bir Docker görüntüsü oluşturur; Kod ise kaynak kodunu ZIP olarak yükler (önizleme) |
| **Kapsayıcı kayıt defteri** | **Varsayılan ACR** | Foundry sizin için bir tane oluşturur ve yönetir |
| **CPU** | `0.5` | Varsayılan. Çok aracılı iş akışları daha fazla CPU gerektirmez çünkü model çağrıları G//Ç ağırlıklıdır |
| **Bellek** | `1.0Gi` | Varsayılan. Büyük veri işleme araçları eklerseniz artırın |

---

## 3. Adım: Onaylayın ve dağıtın

1. Sihirbaz bir dağıtım özeti gösterir.
2. Gözden geçirin ve şuna tıklayın: **Onayla ve Dağıt**.
3. İlerlemeyi VS Code'da izleyin.

### Dağıtım sırasında neler olur?

VS Code'un **Çıktı** panelini izleyin ("Microsoft Foundry" açılır listesini seçin):

1. **Docker derlemesi** - Kapsayıcıyı şuradan oluşturur: `Dockerfile`
   ```
   Step 1/6 : FROM python:3.12-slim
   Step 2/6 : WORKDIR /app
   ...
   Successfully built abc123def456
   ```

2. **Docker gönderimi** - Görüntüyü ACR'ye gönderir (İlk dağıtımda 1-3 dakika).

3. **Aracı kaydı** - Foundry, şunu kullanarak barındırılan bir aracı oluşturur: `agent.yaml` meta verileri. Aracının adı `PersonalCareerCopilot`.

4. **Kapsayıcı başlatma** - Kapsayıcı, Foundry'nin yönettiği altyapıda sistem tarafından yönetilen bir kimlikle başlatılır.

> **İlk dağıtım daha uzun sürer** (Docker tüm katmanları gönderir). Sonraki dağıtımlarda önbelleğe alınmış katmanlar yeniden kullanılır ve işlem daha hızlıdır.

### Çok aracılı sistemlere özgü notlar

- **Dört aracının tümü tek bir kapsayıcının içindedir.** Foundry tek bir barındırılan aracı görür. WorkflowBuilder grafiği dahili olarak çalışır.
- **MCP çağrıları dışarıya gider.** Kapsayıcının şuraya erişmek için internet bağlantısına ihtiyacı vardır: `https://learn.microsoft.com/api/mcp`. Foundry'nin yönettiği altyapı bunu varsayılan olarak sağlar.
- **[Yönetilen Kimlik](https://learn.microsoft.com/azure/foundry/agents/concepts/agent-identity).** Foundry otomatik olarak bir **her araca özel Entra kimliği** dağıtım sırasında her barındırılan aracı için oluşturur. Barındırılan ortamda, `DefaultAzureCredential` otomatik olarak bu aracı kimliğine çözümlenir; yönetilen kimliği elle yapılandırmanız gerekmez.

---

## 4. Adım: Dağıtım durumunu doğrulayın

1. Açın: **Foundry Toolkit** kenar çubuğunu (Etkinlik Çubuğu'ndaki Foundry Toolkit simgesine tıklayın).
2. projenizin altındaki **Kaynaklarım**, öğesine tıklayın: **Aracılar**, ardından şu sekmeyi seçin: **Barındırılan Aracı** .
3. Şuna tıklayın: **PersonalCareerCopilot** (veya aracınızın adına).
4. Barındırılan aracı oyun alanı **şu sekmede açılır:** Ayrıntılar **sekmesinde. Şunu kontrol edin:** Dağıtım Ayrıntıları **Durum** → **Durum**:

![Ayrıntılar sekmesinde açık barındırılan aracı oyun alanı; Dağıtım Ayrıntıları, aracının durumunu Çalışıyor olarak gösteriyor](../../../../../translated_images/tr/06-foundry-sidebar-agent-status.a45994bfb5c21284.webp)

| Durum | Anlamı |
|--------|---------|
| **etkin** | Aracı çalışıyor ve istekleri kabul etmeye hazır |
| **oluşturuluyor** | Kapsayıcı başlatılıyor (30–60 saniye bekleyin) |
| **başarısız** | Kapsayıcı başlatılamadı (günlükleri kontrol edin; aşağıya bakın) |

> **Not:** Ayrıntılar **sekmesinde "Running" veya "Started" gibi etiketler görüntülenebilir; temel API durumu ise** kullanır `active`/`creating`. Her iki gösterim de aynı durumu belirtir.

> **Çok aracılı sistemlerin başlatılması daha uzun sürer** çünkü kapsayıcı başlatılırken 4 aracı örneği oluşturulur. `creating` en fazla 2 dakika sürmesi normaldir.

---

## Yaygın dağıtım hataları ve çözümleri

### Hata 1: İzin reddedildi - `agents/write`

```
Error: lacks the required data action 
Microsoft.CognitiveServices/accounts/AIServices/agents/write
```

**Çözüm:** Şu rolü atayın: **[Foundry User](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry)** rolünü (önceden **Azure AI User**) olarak adlandırılıyordu **proje** düzeyinde. Adım adım yönergeler için şuraya bakın: [Modül 8 - Sorun Giderme](08-troubleshooting.md) .

### Hata 2: Docker çalışmıyor

```
Error: Docker build failed / Cannot connect to Docker daemon
```

**Çözüm:**
1. Docker Desktop'ı başlatın.
2. "Docker Desktop çalışıyor" iletisini bekleyin.
3. Doğrulayın: `docker info`
4. **Windows:** Docker Desktop ayarlarında WSL 2 arka ucunun etkin olduğundan emin olun.
5. Yeniden deneyin.

### Hata 3: Docker derlemesi sırasında pip install başarısız oluyor

```
Error: Could not find a version that satisfies the requirement agent-framework-foundry
```

**Çözüm:** Şunu doğrulayın: `requirements.txt` eşleşiyor:
```
agent-framework-foundry
agent-framework-foundry-hosting
mcp<2,>=1.24.0
debugpy
```

Derleme hâlâ başarısız oluyorsa Docker ağınız PyPI'ye erişimi engelliyor olabilir. Şunu kontrol edin: `docker info` proxy ayarlarını.

### Hata 4: Barındırılan aracıda MCP aracı başarısız oluyor

Dağıtımdan sonra Gap Analyzer artık Microsoft Learn URL'leri üretmiyorsa:

**Temel neden:** Ağ ilkesi, kapsayıcıdan giden HTTPS trafiğini engelliyor olabilir.

**Çözüm:**
1. Bu genellikle Foundry'nin varsayılan yapılandırmasında sorun değildir.
2. Bu durum oluşursa Foundry projesinin sanal ağında giden HTTPS'yi engelleyen bir NSG olup olmadığını kontrol edin.
3. MCP aracı yerleşik geri dönüş URL'lerine sahiptir; bu nedenle aracı yine de çıktı üretir (canlı URL'ler olmadan).

---

### Kontrol noktası

- [ ] Dağıtım komutu VS Code'da hatasız tamamlandı
- [ ] Aracı, tıkladığınızda **Barındırılan Aracı** sekmesinde görünüyor **Aracılar** Foundry Toolkit kenar çubuğunda projenizin altında
- [ ] Aracı adı `PersonalCareerCopilot` (veya seçtiğiniz ad)
- [ ] Kapsayıcı durumu **Başlatıldı** ya da **Çalışıyor**
- [ ] (Hatalar varsa) Hatayı belirlediniz, çözümü uyguladınız ve başarıyla yeniden dağıttınız

---

**Önceki:** [05 - Yerel Olarak Test Et](05-test-locally.md) · **Sonraki:** [07 - Oyun Alanında Doğrula →](07-verify-in-playground.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Feragatname**:
Bu belge, AI çeviri hizmeti [Co-op Translator](https://github.com/Azure/co-op-translator) kullanılarak çevrilmiştir. Doğruluk için çaba sarf etsek de, otomatik çevirilerin hata veya yanlışlık içerebileceğini lütfen unutmayınız. Orijinal belge, kendi dilinde yetkili kaynak olarak kabul edilmelidir. Kritik bilgiler için profesyonel insan çevirisi önerilir. Bu çevirinin kullanımı sonucu ortaya çıkabilecek yanlış anlamalardan veya yanlış yorumlamalardan sorumlu değiliz.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->