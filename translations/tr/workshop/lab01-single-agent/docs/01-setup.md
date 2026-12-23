# Kurulum: Uzantı, Proje ve Model

⏱️ ~15 dk

Bu modülde Foundry Toolkit uzantısını kurup doğrulayacak, bir (veya) Foundry projesine bağlanacak ve ajanınızın kullanacağı bir modeli dağıtacaksınız.

## 1. Adım: Foundry Toolkit'i yükleyin

**VS Code için Foundry Toolkit** bu atölyenin temel uzantısıdır. Proje oluşturma, model dağıtımı, ajan iskeleti oluşturma, yerel test (Agent Inspector)ve buluta dağıtım özelliklerinin tümünü VS Code içinden sunar.

1. VS Code'u açın, ardından `Ctrl+Shift+X` tuşlarına basarak **Uzantılar** bölmesini açın.
2. Şunu arayın: **Foundry Toolkit**.
3. Şunu yükleyin: **VS Code için Foundry Toolkit** (Yayıncı: Microsoft, Kimlik: `ms-windows-ai-studio.windows-ai-studio`).
4. Yüklemeden sonra **Foundry Toolkit** simgesi Etkinlik Çubuğu'nda görünür (sol kenar çubuğu).

> *Not: Eski uzantı sürümlerinde Etkinlik Çubuğu'nda "AI TOOLKIT" görüntülenebilir. İşlevsellik aynıdır.*

![VS Code Etkinlik Çubuğu'nda seçili Foundry Toolkit simgesi; kenar çubuğunda Kaynaklarım gösteriliyor (Models, Agents, Tools, Knowledge ve Evaluations bölümlerini içeren proje) ve Geliştirici Araçları](../../../../../translated_images/tr/01-foundry-sidebar-view.38c79ec78b053df4.webp)

## 2. Adım: Erişiminize göre kurulum yapın

> **Yolunuzu seçin:** Kurulumunuza uyan aşağıdaki bölümü genişletin. Yalnızca **bir** yolu tamamlamanız yeterlidir.

<details>
<summary><strong>🅰️ A Yolu - Azure bulutu (Azure aboneliği gerektirir)</strong></summary>

### Azure CLI

1. Şuradan yükleyin: [learn.microsoft.com/cli/azure/install-azure-cli](https://learn.microsoft.com/cli/azure/install-azure-cli).
2. Doğrulayın: `az --version` (2.80.0+ sürümü beklenir).
3. Oturum açın: `az login`

### Kimlik Doğrulama Seçenekleri

Microsoft Agent Framework [Microsoft Agent Framework](https://learn.microsoft.com/agent-framework/overview/) şunu kullanır: [`DefaultAzureCredential`](https://learn.microsoft.com/azure/developer/python/sdk/authentication/credential-chains#defaultazurecredential-overview) birden fazla kimlik doğrulama yöntemini sırayla deneyen. Ortamınıza uygun olanı seçin:

#### 1. Seçenek: VS Code Hesapları (atölyeler için önerilir)
1. Şuna tıklayın: **Hesaplar** simgesi (kişi silüeti) VS Code'un sol alt köşesinde.
2. Şunu seçin: **Microsoft Foundry'yi kullanmak için oturum açın** (veya **Azure ile oturum açın**).
3. Bir tarayıcı açılır; aboneliğinize erişimi olan Azure hesabıyla oturum açın.
4. VS Code'a geri dönün. Sol alt köşede hesap adınızı görmeniz gerekir.

#### 2. Seçenek: Azure CLI
```bash
az login
az account set --subscription "<your-subscription-id>"
```

#### 3. Seçenek: Hizmet Sorumlusu (Kurumsal/CI)
Kilitli ortamlarda veya CI/CD işlem hatlarında, bu ortam değişkenlerini `.env` dosyanızda ayarlayın:
```env
AZURE_TENANT_ID=<your-tenant-id>
AZURE_CLIENT_ID=<your-client-id>
AZURE_CLIENT_SECRET=<your-client-secret>
```

> **Nasıl `DefaultAzureCredential` çalışır:** Önce ortam değişkenlerini, ardından yönetilen kimliği, VS Code oturum açma yöntemini ve Azure CLI'ı dener; başarılı olan ilk yöntemi kullanır. Şuraya bakın: [kimlik bilgisi zinciri belgeleri](https://learn.microsoft.com/azure/developer/python/sdk/authentication/credential-chains#defaultazurecredential-overview).

### Azure Developer CLI (azd)

1. Yükleyin: `winget install microsoft.azd` (Windows) veya şuraya bakın: [yükleme belgeleri](https://learn.microsoft.com/azure/developer/azure-developer-cli/install-azd).
2. Doğrulayın: `azd version`
3. Oturum açın: `azd auth login`

### Docker Desktop (isteğe bağlı)

Docker yalnızca yerel olarak kapsayıcı oluşturmak istiyorsanız gereklidir. Foundry uzantısı, dağıtım sırasında derlemeleri otomatik olarak gerçekleştirir.

1. Şuradan yükleyin: [docs.docker.com/get-docker](https://docs.docker.com/get-docker/).
2. Doğrulayın: `docker info`

### Azure aboneliği ve RBAC

1. Şurada oturum açın: [portal.azure.com](https://portal.azure.com).
2. Şuraya gidin: **Abonelikler** ve en az bir aboneliğin **Etkin**.
3. olduğunu doğrulayın. Şunu not edin: **Abonelik Kimliği** — 01. Modül'de gerekecek.

![Etkin bir aboneliği ve Abonelik Kimliğini gösteren Azure Portal Abonelikler bölmesi](../../../../../translated_images/tr/00-azure-portal-subscriptions.062ae2c370326bac.webp)

#### RBAC Senaryoları Tablosu

[Barındırılan Ajan](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) dağıtımı, standart Azure **veri eylemi** izinlerinde bulunmayan `Owner` ve `Contributor` rollerin **içermediği** izinleri gerektirir. Hangi rollere ihtiyacınız olduğunu belirlemek için aşağıdaki tabloyu kullanın:

| Senaryo | Gerekli roller | Atanacakları yer |
|----------|---------------|----------------------|
| Yeni Foundry projesi oluşturma | **Azure AI Owner** Foundry kaynağında | Azure Portal'daki Foundry kaynağı |
| Mevcut projeye dağıtma (yeni kaynaklar) | **Azure AI Owner** + **Contributor** abonelikte | Abonelik + Foundry kaynağı |
| Tamamen yapılandırılmış projeye dağıtma | **Reader** hesapta + **Azure AI User** projede | Azure Portal'daki Hesap + Proje |
| Yalnızca yerel test (dağıtım yok) | **Azure AI User** projede | Azure Portal'daki Proje |

> **Önemli nokta:** Azure `Owner` ve `Contributor` rolleri yalnızca *yönetim* izinlerini ((ARM işlemleri))kapsar. Şunlar için [**Azure AI User**](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry#built-in-roles) (veya daha üst düzey bir rol) gerekir: *veri eylemleri* gibi `agents/write` ajan oluşturmak ve dağıtmak için gereken işlemler.

## Foundry projesine bağlanın veya proje oluşturun

![VS Code Komut Paleti'ndeki Foundry Toolkit komutları](../../../../../translated_images/tr/01-command-palette-foundry-commands.a5967a795e0fc9be.webp)

1. tuşlarına basın `Ctrl+Shift+P` → şunu yazın: **Foundry Toolkit: Create Project** → seçin.
2. Açılır listeden **Azure aboneliğinizi** seçin.
3. Bir **kaynak grubu** (seçin veya oluşturun; örneğin, `rg-hosted-agents-workshop`).
4. Barındırılan ajanları destekleyen bir **bölge** seçin: `East US`, `West US 2`veya `Sweden Central`. Bkz. [bölge kullanılabilirliği](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability).
5. Bir proje adı girin (örneğin, `workshop-agents`).
6. Hazırlama işleminin tamamlanması için 2–5 dakika bekleyin. VS Code'da bir ilerleme bildirimi görünür.
7. İşlem tamamlandığında projeniz **Foundry Toolkit** kenar çubuğunda, **Kaynaklarım**.

![altında görünür.](../../../../../translated_images/tr/02-foundry-sidebar-new-project.eb1e27c07d876c41.webp)

## Model dağıtın ve RBAC atayın

Barındırılan ajanınızın yanıt üretmek için bir yapay zekâ modeline ihtiyacı vardır.

#### Model Seçim Matrisi
İhtiyaçlarınıza bağlı olarak farklı model katmanları arasından seçim yapabilirsiniz:

| Model | En uygun kullanım | Maliyet | Notlar |
|-------|----------|------|-------|
| `gpt-4.1` | Yüksek kaliteli, incelikli yanıtlar | Daha yüksek | En iyi sonuçlar; son testler için önerilir |
| `gpt-4.1-mini/gpt-5-mini` | Hızlı yineleme, daha düşük maliyet | Daha düşük | Atölye geliştirme ve hızlı testler için uygun |
| `gpt-4.1-nano` | Basit görevler | En düşük | En uygun maliyetli seçenek, ancak yanıtları daha basittir |

1. tuşlarına basın `Ctrl+Shift+P` → **Foundry Toolkit: Open Model Catalog** (veya kenar çubuğunda **Model Kataloğu'na** Geliştirici Araçları **altında** → **tıklayın**).
2. Katalogda **gpt-4.1** arayın.
3. Şunu bulun: **OpenAI GPT-4.1-mini** (veya `gpt-5-mini` daha iyi kalite için) ve **Dağıt'a**.

![Microsoft Foundry'ye dağıtılabilecek gpt-4.1 modellerini gösteren Model Kataloğu](../../../../../translated_images/tr/02-model-catalog-gpt41.4a48eddc2c53e3cc.webp)

4. Dağıtım yapılandırmasında:
   - **Dağıtım adı:** Varsayılan adı bırakın veya özel bir ad girin. **Bu adı unutmayın.**
   - **Hedef:** Şunu seçin: **Foundry Toolkit'e dağıt** → projenizi seçin.
5. Şuna tıklayın: **Dağıt** ve 1–3 dakika bekleyin.

> **Öneri:** Atölye için `gpt-4.1-mini/gpt-5-mini` kullanın; hızlıdır, uygun fiyatlıdır ve iyi sonuçlar üretir.

### Değerlerinizi not edin

Dağıtımdan sonra şu iki değeri not edin (03. Modül'de gerekecekler):

| Değer | Nerede bulunur |
|-------|-----------------|
| **Proje uç noktası** | Kenar çubuğunda projenize tıklayın → ayrıntı görünümünde URL gösterilir (örneğin, `https://<account>.services.ai.azure.com/api/projects/<project>`) |
| **Model dağıtım adı** | Projeyi genişletin → **Models** → dağıtılan modelinizin yanındaki ad (örneğin, `gpt-4.1-mini/gpt-5-mini`) |

### RBAC rolü atayın

> ⚠️ **Bu, en sık atlanan adımdır.** Doğru rol olmadan 05. Modül'deki dağıtım başarısız olur.

#### Hangi role ihtiyacım var?
Senaryonuza bağlı olarak aşağıdaki rol birleşimlerine ihtiyacınız vardır:

| Senaryo | Gerekli roller | Atanacakları yer |
|----------|---------------|----------------------|
| Yeni Foundry projesi oluşturma | **Azure AI Owner** Foundry kaynağında | Azure Portal'daki Foundry kaynağı |
| Mevcut projeye dağıtma (yeni kaynaklar) | **Azure AI Owner** + **Contributor** abonelikte | Abonelik + Foundry kaynağı |
| Tamamen yapılandırılmış projeye dağıtma | **Reader** hesapta + **Azure AI User** projede | Azure Portal'daki Hesap + Proje |

**Önemli nokta:** Azure `Owner` ve `Contributor` rolleri yalnızca *yönetim* izinlerini kapsar. Şunlar için **Azure AI User** (veya daha üst düzey bir rol) gerekir: *veri eylemleri* gibi `agents/write` ajan oluşturmak ve dağıtmak için gereken işlemler.

1. Açın: [portal.azure.com](https://portal.azure.com).
2. Şunu arayın: **Foundry projenizin** adı → türü **"Foundry Toolkit projesi"** (olan sonuca tıklayın; üst hesaba DEĞİL).
3. Şuna tıklayın: **Erişim denetimi (IAM)** sol gezinme menüsünde.
4. Şuna tıklayın: **+ Ekle** → **Rol ataması ekle**.
5. **Rol sekmesi:** Şunu arayın: **Azure AI User**, seçin ve şuna tıklayın: **İleri**.
6. **Üyeler sekmesi:** Şunu seçin: **Kullanıcı, grup veya hizmet sorumlusu** → şuna tıklayın: **+ Üyeleri seç** → kendinizi bulun ve seçin → şuna tıklayın: **Seç**.
7. Şuna tıklayın: **Gözden geçir + ata** → **Gözden geçir + ata** tekrar.
8. **Yayılması için 1–2 dakika bekleyin.** yayılmasını bekleyin.

> **Bu rolün nedeni?** Azure `Owner`/`Contributor` yalnızca yönetim izinleri verir. Şu **Azure AI User** rolü, `agents/write` ajan oluşturmak ve dağıtmak için gereken veri eylemini verir. Bkz. [Foundry RBAC belgeleri](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry#built-in-roles).

![Azure AI User rol atamasını gösteren Azure Portal Erişim Denetimi IAM sayfası](../../../../../translated_images/tr/02-azure-portal-iam-add-role.70e6e2c2c80f4c3f.webp)

</details>

<details>
<summary><strong>🅱️ B Yolu - Yerel / ücretsiz katman (Azure aboneliği gerekmez)</strong></summary>

### Foundry Local

Foundry Local, yapay zekâ modellerini kendi makinenizde çalıştırmanızı sağlar; bulut hesabına ihtiyaç yoktur. Foundry Toolkit üzerinden Foundry Local modellerine, model kataloğunu kullanarak şu şekilde erişebilirsiniz:

1. Foundry Toolkit uzantısına gidin.
2. Foundry Toolkit gezinti menüsünde **Geliştirici Araçları** > bölümüne gidin ve **Model Kataloğu'nu**
3. Yeni pencerede **yerel** seçeneğini gezinme çubuğundan seçin. 
4. Aşağı kaydırarak **Phi 4 Mini,** seçeneğine gelin ve **ekle düğmesine** tıklayın; modelin indirildiğini belirten bir açılır pencere görünür.
5. Model indirildikten sonra sonraki adıma geçebilirsiniz.

</details>

### ✅ Kontrol Noktası


- [ ] `Ctrl+Shift+P` → "Foundry Toolkit" kullanılabilir komutları gösteriyor
- [ ] Foundry Toolkit uzantısı yüklü ve kenar çubuğu hatasız yükleniyor
- [ ] VS Code açılıyor ve düzgün çalışıyor
- [ ] `python --version` 3.12+ sürümünü gösteriyor
- [ ] VS Code Etkinlik Çubuğu'nda Foundry Toolkit simgesi görünüyor
- [ ] **A Yolu:** `az login` başarılı; abonelik Etkin
- [ ] **B Yolu:** Foundry Local çalışıyor (`foundry local status`)
- [ ] **A Yolu:** Foundry projesi kenar çubuğunda görünüyor, model dağıtılmış ve Azure AI User rolü atanmış
- [ ] **B Yolu:** Foundry Local bir modelle çalışıyor
- [ ] Şunları not ettiniz: **uç noktanızı** ve **model dağıtım adını**



**Önceki:** [00 - Ön Koşullar](00-prerequisites.md) · **Sonraki:** [02 - Barındırılan Ajan Oluşturma →](02-create-hosted-agent.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Feragatname**:
Bu belge, AI çeviri hizmeti [Co-op Translator](https://github.com/Azure/co-op-translator) kullanılarak çevrilmiştir. Doğruluk için çaba sarf etsek de, otomatik çevirilerin hata veya yanlışlık içerebileceğini lütfen unutmayınız. Orijinal belge, kendi dilinde yetkili kaynak olarak kabul edilmelidir. Kritik bilgiler için profesyonel insan çevirisi önerilir. Bu çevirinin kullanımı sonucu ortaya çıkabilecek yanlış anlamalardan veya yanlış yorumlamalardan sorumlu değiliz.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->