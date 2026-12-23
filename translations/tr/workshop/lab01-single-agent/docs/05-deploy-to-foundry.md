# Modül 5 - Foundry Agent Service'e dağıtım

⏱️ ~10 dk

> ⚠️ **B Yolu kullanıcıları:** Bu modül için Foundry aboneliği gerekir. Foundry Local kullanıyorsanız, şuraya geçin [Module 07 - Summary](07-summary.md). Yerel geliştirme iş akışını başarıyla tamamladınız!

Bu modülde, yerel olarak test ettiğiniz aracıyı Microsoft Foundry'ye bir **Hosted Agent**. Dağıtım, bir kapsayıcı görüntüsü oluşturur, bunu Azure Container Registry'ye gönderir ve aracıyı Foundry'nin yönetilen altyapısında başlatır.

### Dağıtım işlem hattı

```mermaid
flowchart LR
    A["Dockerfile
    main.py"] -->|docker build| B["Container
    Image"]
    B -->|docker push| C["Azure Container
    Registry (ACR)"]
    C -->|register agent| D["Foundry Agent
    Service"]
    D -->|start container| E["/responses
    endpoint ready"]

    style A fill:#9B59B6,color:#fff
    style B fill:#9B59B6,color:#fff
    style C fill:#E67E22,color:#fff
    style D fill:#3498DB,color:#fff
    style E fill:#27AE60,color:#fff
```

---

## Ön koşulları denetleme

Dağıtımdan önce şunları doğrulayın:

- [ ] Aracı, şu modüldeki 3 yerel senaryonun tamamını başarıyla çalıştırıyor: [Module 04](04-test-locally.md)
- [ ] Proje düzeyinde **Azure AI User** rolüne sahipsiniz ([Module 01, Assign RBAC](01-setup.md#deploy-a-model--assign-rbac))
- [ ] VS Code'da Azure'da oturum açtınız (Hesaplar simgesinde adınız görünüyor)

---

## 1. Adım: Dağıtımı başlatın

### A seçeneği: Agent Inspector'dan dağıtın (önerilen)

Agent Inspector açıksa (test sırasında):
1. Sağ üst köşedeki **Deploy** düğmesine tıklayın (bulut simgesi ↑).

### B seçeneği: Komut Paleti'nden dağıtın

1. Şuna basın: `Ctrl+Shift+P` → **Foundry Toolkit: Deploy Hosted Agent**.

---

## 2. Adım: Dağıtımı yapılandırın

Sihirbaz sizden şunları ister:

![Proje yapılandırması](../../../../../translated_images/tr/05-foundry-project-setup.ca6ad16a6484e054.webp)

| İstem | Seçim |
|--------|-----------|
| **Abonelik** | Azure aboneliğiniz |
| **Hedef proje** | Foundry projeniz (ör. `workshop-agents`) |

Aracınızı yapılandırmak için **İleri'ye** tıklayın.

![Temel yapılandırma](../../../../../translated_images/tr/05-configure-basics.4d5f3d6b0d96f033.webp)

| İstem | Seçim |
|--------|-----------|
| **Dağıtım yöntemi** | Kapsayıcı |
| **Kapsayıcı kayıt defteri** | **Varsayılan ACR** (Microsoft Foundry sizin için bir tane oluşturur ve yönetir) |
| **Şuraya dağıt** | Yeni aracı (adı, `executive-summary-agent`) |

Aracınızı gözden geçirip dağıtmak için **İleri'ye** tıklayın.

![Gözden geçir ve dağıt](../../../../../translated_images/tr/05-review-deploy.12b449d426bff886.webp)

| İstem | Seçim |
|--------|-----------|
| **CPU ve bellek** | **0,5 CPU çekirdeği, 1,0 Gi bellek** (varsayılan değer; atölye için yeterli) |

---

## 3. Adım: Dağıtın ve izleyin

1. Tıklayın: **Deploy**.
2. Şunu izleyin: **Output** paneli (seçin **Microsoft Foundry'yi** açılır listeden).
3. Dağıtım şu aşamalardan geçer:
   - **Docker derlemesi** - Dockerfile'ınızdan kapsayıcı oluşturur
   - **Docker gönderimi** - görüntüyü ACR'ye gönderir (ilk dağıtımda 1–3 dakika)
   - **Aracı kaydı** - Foundry'de barındırılan aracı oluşturur
   - **Kapsayıcıyı başlatma** - sistem tarafından yönetilen kimlikle başlatır

4. Tamamlandığında bir bildirim görünür:
   > **executive-summary-agent başarıyla dağıtıldı.** `View logs` `Run agent`

5. Agent Playground'u açmak için **Run agent** öğesine tıklayın.

![Çalışıyor durumundaki Agent Playground'u gösteren dağıtım başarısı](../../../../../translated_images/tr/05-deployed-asset.b59e6a5eef31c0b1.webp)

### Dağıtım durumu değerleri

| Durum | Anlamı |
|--------|---------|
| **Çalışıyor** | Kapsayıcı hazır, aracı yanıt veriyor |
| **Beklemede** | Kapsayıcı başlatılıyor - 30–60 saniye bekleyin |
| **Başarısız** | Günlükleri denetleyin (sorun giderme bölümüne bakın) |

---

## Yaygın dağıtım hataları

| Hata | Temel neden | Çözüm |
|-------|-----------|-----|
| `agents/write` permission denied | Eksik **Azure AI User** proje düzeyindeki rol | [Module 01, Assign RBAC](01-setup.md#deploy-a-model--assign-rbac) |
| Docker çalışmıyor | Docker Desktop başlatılmamış | Docker Desktop'ı başlatın → çalıştığını doğrulayın `docker info` |
| ACR yetkilendirmesi | Yönetilen kimlik görüntüyü çekemiyor | Şuraya bakın: [Module 08 - Troubleshooting](08-troubleshooting.md) |

---

### ✅ Kontrol noktası

- [ ] Dağıtım hatasız tamamlandı
- [ ] Aracı, Foundry Toolkit kenar çubuğunda projenizin altındaki **Hosted Agent** sekmesine tıkladığınızda **Agents** sekmesinde görünüyor
- [ ] Kapsayıcı durumu **Running**
- [ ] Aracı ayrıntılarını ve uç nokta URL'sini gösteren Agent Playground sekmesi açıldı

---

**Önceki:** [04 - Yerel Olarak Test Etme](04-test-locally.md) · **Sonraki:** [06 - Playground'da Doğrulama →](06-verify-in-playground.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Feragatname**:
Bu belge, AI çeviri hizmeti [Co-op Translator](https://github.com/Azure/co-op-translator) kullanılarak çevrilmiştir. Doğruluk için çaba sarf etsek de, otomatik çevirilerin hata veya yanlışlık içerebileceğini lütfen unutmayınız. Orijinal belge, kendi dilinde yetkili kaynak olarak kabul edilmelidir. Kritik bilgiler için profesyonel insan çevirisi önerilir. Bu çevirinin kullanımı sonucu ortaya çıkabilecek yanlış anlamalardan veya yanlış yorumlamalardan sorumlu değiliz.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->