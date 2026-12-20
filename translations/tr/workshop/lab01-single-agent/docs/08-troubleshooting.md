# Modül 8 - Sorun giderme

Bu modül, yaygın sorunlar için bir başvuru kılavuzudur. Yer imlerine ekleyin ve bir sorun çıktığında tekrar başvurun.

---

## 1. İzin hataları

### 1.1 `agents/write` permission denied

```
Error: lacks the required data action 
Microsoft.CognitiveServices/accounts/AIServices/agents/write
```

**Temel neden:** Eksik `Azure AI User` rolün **proje** düzeyinde olması, bu #1 atölye hatasıdır.

**Çözüm:**
1. Şunu açın: [portal.azure.com](https://portal.azure.com).
2. Foundry **projenizin** adını arayın → türü **"Microsoft Foundry project"** (üst hesap DEĞİL).
3. **Erişim denetimi (IAM)** → **+ Ekle** → **Rol ataması ekle**.
4. Rol: **Azure AI User** → İleri.
5. Üyeler: Kendinizi seçin → Gözden geçir ve ata → Gözden geçir ve ata.
6. **1–2 dakika bekleyin** → yeniden deneyin.

> **Neden Owner/ve Contributor yeterli değil:** Bu roller yalnızca *yönetim* eylemleri için izin verir. Aracı işlemleri için `agents/write` *veri eylemi*, gerekir; bu yalnızca `Azure AI User`, `Azure AI Developer`veya `Azure AI Owner`içinde bulunur. Bkz. [Foundry RBAC belgeleri](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry).

### 1.2 `AuthorizationFailed` sağlama sırasında

**Çözüm:** Yöneticinizden şunlardan birini yapmasını isteyin: size kaynak grubunda **Contributor** rolünü ataması ya da projeyi sizin için oluşturup projede size **Azure AI User** rolünü vermesi.

### 1.3 `SubscriptionNotRegistered`

```bash
az provider register --namespace Microsoft.CognitiveServices
az provider show --namespace Microsoft.CognitiveServices --query "registrationState"
# Wait until: "Registered"
```

---

## 2. Docker hataları

> Docker **isteğe bağlıdır**. Bunlar yalnızca Docker Desktop yüklüyse ve uzantı yerel derleme yapmayı deniyorsa geçerlidir.

### 2.1 Docker arka plan hizmeti çalışmıyor

**Çözüm:** Docker Desktop'ı başlatın → durumun "running" olmasını bekleyin → şu komutla doğrulayın: `docker info` → yeniden deneyin.

### 2.2 Derleme bağımlılık hatalarıyla başarısız oluyor

**Çözüm:** Yazımı `requirements.txt` doğrulayın, önce yerel olarak test edin: `pip install -r requirements.txt`.

### 2.3 Platform uyumsuzluğu (Apple Silicon)

```bash
docker build --platform linux/amd64 -t myagent:v1 .
```

---

## 3. Kimlik doğrulama hataları

### 3.1 `DefaultAzureCredential` başarısız oluyor

**Çözüm (şu sırayla deneyin):**
1. `az login` (kimliğinizi yeniden doğrulayın)
2. `az account set --subscription "<id>"` (doğru abonelik)
3. VS Code → Hesaplar → Oturumu Kapat → tekrar Oturum Aç
4. Doğrulayın: `az account get-access-token --resource https://cognitiveservices.azure.com`

### 3.2 Belirteç yerel ortamda çalışıyor ancak barındırılan ortamda çalışmıyor

**Beklenen davranış:** Barındırılan aracılar kimlik bilgileriniz yerine sistem tarafından yönetilen kimliği kullanır. Barındırılan aracı kimlik doğrulama hataları veriyorsa:
- Şunu doğrulayın: `AZURE_AI_MODEL_DEPLOYMENT_NAME` içinde `agent.yaml` model dağıtımınızın adına çözümlenir (`FOUNDRY_PROJECT_ENDPOINT` çalışma zamanında Foundry tarafından eklenir; bunu `agent.yaml`)
- içinde tanımlamayın. Projenin yönetilen kimliğinin modele erişimi olduğunu kontrol edin

---

## 4. Model hataları

### 4.1 Model dağıtımı bulunamadı

**Çözüm:** Ad **büyük/küçük harfe duyarlıdır**. Şunu karşılaştırın: `.env` → `AZURE_AI_MODEL_DEPLOYMENT_NAME` Foundry kenar çubuğu → Modeller bölümündeki tam ad.

### 4.2 Beklenmeyen model çıktısı

**Çözüm:** Şunu gözden geçirin: `AGENT_INSTRUCTIONS` içinde `main.py` (kesilmemiş mi?). Farklı bir model deneyin (`gpt-4.1` yerine `gpt-4.1-mini`).

---

## 5. Dağıtım hataları

### 5.1 ACR çekme işlemi için yetki yok

**Çözüm:** Azure Portal → Container Registry → Erişim denetimi (IAM) → Ekle **AcrPull** rolünü Foundry projesinin yönetilen kimliğine atayın.

### 5.2 Aracı başlatılamıyor ("Pending" veya "Failed" durumunda kalıyor)

Kenar çubuğundaki kapsayıcı günlüklerini kontrol edin. Yaygın nedenler:

| Günlük iletisi | Çözüm |
|-------------|-----|
| `ModuleNotFoundError` | Eksik paketi şuraya ekleyin: `requirements.txt`, ardından yeniden dağıtın |
| `ValueError: Missing required environment variables` | Şunu doğrulayın: `AZURE_AI_MODEL_DEPLOYMENT_NAME` şurada tanımlanmış `agent.yaml` altında `environment_variables` ve bir değeri var; ardından yeniden dağıtın. `FOUNDRY_PROJECT_ENDPOINT` çalışma zamanında Foundry tarafından eklenir |
| `Address already in use` | 8088 bağlantı noktasına yalnızca tek bir işlemin bağlandığından emin olun |

### 5.3 Dağıtım zaman aşımına uğruyor

**Çözüm:** İnternet bağlantısını kontrol edin. İlk dağıtımda >100 MB veri yüklenir. Proxy arkasında mısınız? Docker Desktop proxy ayarlarını yapılandırın.

---

## 6. B Yolu - Foundry Local

### 6.1 Foundry Local başlatılamıyor

| Sorun | Çözüm |
|-------|-----|
| `foundry: command not found` | Yeniden yükleyin: `winget install Microsoft.FoundryLocal` |
| Yetersiz kaynak | Foundry Local için ~4 GB boş RAM gerekir. Diğer uygulamaları kapatın. |
| Model indirilemiyor | Disk alanını kontrol edin (modeller 2–8 GB boyutundadır). Yeniden deneyin: `foundry local models pull <name>` |

### 6.2 Foundry Local model hataları

| Sorun | Çözüm |
|-------|-----|
| Yavaş yanıtlar | Beklenen bir durumdur; GPU'nuz yoksa yerel modeller CPU'da çalışır. Sabırlı olun. |
| Düşük kaliteli çıktı | Donanımınız elveriyorsa daha büyük bir model deneyin. `phi-4-mini` iyi bir denge sunar. |
| Bağlantı reddedildi | Foundry Local'ın çalıştığını doğrulayın: `foundry local status`. Gerekirse yeniden başlatın. |

---

## 7. Hızlı başvuru: RBAC rolleri

| Rol | Kapsam | Sağladığı izinler |
|------|-------|--------|
| **Azure AI User** | Proje | Veri eylemleri: `agents/write`, `agents/read` |
| **Azure AI Developer** | Proje/Hesap | Veri eylemleri + proje oluşturma |
| **Azure AI Owner** | Hesap | Tam erişim + rol yönetimi |
| **Contributor** | Abonelik/RG | Yalnızca yönetim eylemleri (**veri eylemi** yok) |
| **Owner** | Abonelik/RG | Yönetim + rol atama (**veri eylemi** yok) |

---

## 8. Atölye tamamlama kontrol listesi

| # | Öğe | Modül |
|---|------|--------|
| 1 | Ön koşullar yüklendi ve doğrulandı | [00](00-prerequisites.md) |
| 2 | Foundry Toolkit uzantısı yüklendi, projeye bağlanıldı (veya B Yolu yapılandırıldı) | [01](01-setup.md) |
| 3 | Barındırılan aracı iskeleti oluşturuldu | [02](02-create-hosted-agent.md) |
| 4 | `.env` yapılandırıldı, talimatlar yazıldı, bağımlılıklar yüklendi | [03](03-configure-and-code.md) |
| 5 | Aracı yerel olarak test edildi - 3 işlevsel senaryo başarılı | [04](04-test-locally.md) |
| 6 | Foundry'ye dağıtıldı (yalnızca A Yolu) | [05](05-deploy-to-foundry.md) |
| 7 | Uç durum/güvenlik testleri bulutta başarılı (yalnızca A Yolu) | [06](06-verify-in-playground.md) |
| 8 | Özet gözden geçirildi, sonraki adımlar belirlendi | [07](07-summary.md) |

---

**Önceki:** [07 - Özet](07-summary.md) · **Ana sayfa:** [Atölye README'si](../../../README.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Feragatname**:
Bu belge, AI çeviri hizmeti [Co-op Translator](https://github.com/Azure/co-op-translator) kullanılarak çevrilmiştir. Doğruluk için çaba sarf etsek de, otomatik çevirilerin hata veya yanlışlık içerebileceğini lütfen unutmayınız. Orijinal belge, kendi dilinde yetkili kaynak olarak kabul edilmelidir. Kritik bilgiler için profesyonel insan çevirisi önerilir. Bu çevirinin kullanımı sonucu ortaya çıkabilecek yanlış anlamalardan veya yanlış yorumlamalardan sorumlu değiliz.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->