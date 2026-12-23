# Modül 7 - Playground'da doğrulama

⏱️ ~10 dk

Bu modülde, dağıtılmış çok aracılı iş akışınızı VS Code ve Foundry Portal'da test ederek aracının yerel testlerdekiyle aynı şekilde davrandığını doğrulayacaksınız.

---

## Dağıtımdan sonra neden yeniden test etmeli?

Barındırılan ortam, yerel ortamdan birkaç önemli açıdan farklıdır:

| | Yerel | Barındırılan |
|--|-------|--------|
| **Kimlik** | Kişisel oturum açma bilgileriniz (`DefaultAzureCredential`) | Her aracı için ayrılmış Entra kimliği (dağıtım sırasında otomatik olarak sağlanır) |
| **Uç nokta** | `http://localhost:8088/responses` | Foundry Agent Service tarafından yönetilen URL |
| **Ağ** | Bilgisayarınız → Azure OpenAI + MCP | Azure omurgası (daha düşük gecikme) |

Yanlış yapılandırılmış bir ortam değişkeni, RBAC sorunu veya engellenmiş bir MCP giden bağlantısı ilk olarak burada ortaya çıkar.

---

## Seçenek A: VS Code Playground'da test edin (önce bunu yapmanız önerilir)

### 1. Adım: Barındırılan aracınıza gidin

1. Şuna tıklayın: **Foundry Toolkit** Etkinlik Çubuğu'ndaki simge.
2. Şunun altında **Kaynaklarım**, şuna tıklayın: **Agents** projenizin altında, **Barındırılan Aracı** sekmesini seçin, ardından aracınıza tıklayın.

![Details sekmesinde açık olan, Deployment Details bölümünde aracının durumu Running olarak gösterilen barındırılan aracı playground'u](../../../../../translated_images/tr/06-foundry-sidebar-agent-status.a45994bfb5c21284.webp)

### 2. Adım: Durumu kontrol edin

1. Şu **barındırılan aracı playground'u** şu sekmede açılır: **Details** sekmesi.
2. Şunu doğrulayın: **Deployment Details** → **Status** değerinin **etkin** (olduğunu. VS Code'da "Running" veya "Started" görüntülenebilir; ikisi de aynı hazır durumu belirtir.).

### 3. Adım: Playground'u açın

1. Şuna tıklayın: **Playground** sekmesi.
2. Bir VS Code sekmesinde sohbet penceresi açılır.

### 4. Adım: Duman testlerinizi çalıştırın

Aşağıdaki üç duman testini çalıştırın. Test 1'de, şu bölümdeki istemi yeniden kullanın: [Modül 5](05-test-locally.md). Her iletiyi Playground giriş kutusuna yazın ve **Send** (veya **Enter**).

#### Test 1 - Tam özgeçmiş + iş tanımı (standart akış)

Modül 5, Test 1'deki tam özgeçmiş + iş tanımı istemini yapıştırın (Jane Doe + Contoso Ltd'de Kıdemli Bulut Mühendisi).

**Beklenen::**
- puan dökümüyle birlikte uygunluk puanı (100 puanlık ölçek)
- Eşleşen Beceriler bölümü
- Eksik Beceriler bölümü
- **Her eksik beceri için bir boşluk kartı** Microsoft Learn URL'leriyle birlikte
- Zaman çizelgesi içeren öğrenme yol haritası

#### Test 2 - Hızlı kısa test (minimum girdi)

```
RESUME: 3 years Python developer, knows Django and PostgreSQL, no cloud experience.

JOB: Cloud DevOps Engineer requiring AWS, Kubernetes, Terraform, CI/CD. 5 years needed.
```

**Beklenen::**
- Daha düşük uygunluk puanı (< 40)
- Aşamalı öğrenme yoluyla dürüst bir değerlendirme
- Birden fazla boşluk kartı (AWS, Kubernetes, Terraform, CI/CD, deneyim açığı)

#### Test 3 - Yüksek uyumlu aday

```
RESUME:
10 years Azure Cloud Architect. AZ-305 certified. Expert in AKS, Terraform, Azure DevOps, 
Azure Functions, Helm, Prometheus, Grafana, Python, Go. Led platform team of 8.

JOB:
Senior Cloud Engineer. Required: AKS, Terraform, Azure DevOps, Python. Preferred: Helm, Go.
5+ years experience. AZ-305 preferred.
```

**Beklenen::**
- Yüksek uygunluk puanı (≥ 80)
- Mülakata hazırlanmaya ve becerileri geliştirmeye odaklanma
- Az sayıda veya hiç boşluk kartı olmaması
- Hazırlığa odaklanan kısa bir zaman çizelgesi

### 5. Adım: Yerel sonuçlarla karşılaştırın

Yerel yanıtları kaydettiğiniz Modül 5 notlarınızı veya tarayıcı sekmesini açın. Her test için:

- Yanıtta **aynı yapı** ((uygunluk puanı, boşluk kartları, yol haritası) var mı?)?
- Yanıt **aynı puanlama ölçütünü** ((100 puanlık döküm) izliyor mu?)?
- Boşluk kartlarında hâlâ **Microsoft Learn URL'leri** var mı?
- Her eksik beceri için **bir boşluk kartı** (ve kartlar kısaltılmamış mı?)?

> **Küçük ifade farklılıkları normaldir** - model deterministik değildir. Yapıya, puanlama tutarlılığına ve MCP araçlarının kullanımına odaklanın.

---

## Seçenek B: Foundry Portal'da test edin

Şu [Foundry Portal](https://ai.azure.com) ekip arkadaşlarınızla veya paydaşlarla paylaşmaya uygun, web tabanlı bir playground sunar.

### 1. Adım: Foundry Portal'ı açın

1. Tarayıcınızı açın ve şu adrese gidin: [https://ai.azure.com](https://ai.azure.com).
2. Atölye boyunca kullandığınız Azure hesabıyla oturum açın.

### 2. Adım: Projenize gidin

1. Ana sayfada, **Son projeler** bölümünü sol kenar çubuğunda bulun.
2. Proje adınıza tıklayın (ör. `workshop-agents`).
3. Görmüyorsanız, şuna tıklayın: **Tüm projeler** ve projenizi arayın.

### 3. Adım: Dağıtılmış aracınızı bulun

1. Projenin sol gezinme menüsünde şuna tıklayın: **Build** → **Agents** (veya şu **Agents** bölümünü bulun).
2. Bir aracı listesi görmeniz gerekir. Dağıtılmış aracınızı bulun (ör. `PersonalCareerCopilot`).
3. Ayrıntı sayfasını açmak için aracının adına tıklayın.

### 4. Adım: Playground'u açın

1. Aracı sayfası şu sekmede açılır: **Playground** sekmesi. Başka bir sekme seçiliyse şuna tıklayın: **Playground**.
2. Şunu kontrol edin: **Version** seçicisi, sağ üstte az önce dağıttığınız sürümü gösteriyor.
3. Bir sohbet arayüzü açılır.

### 5. Adım: Aynı duman testlerini çalıştırın

Yukarıdaki VS Code Playground bölümündeki üç testin tamamını tekrarlayın. Her yanıtı hem yerel sonuçlarla (Modül 5) hem de VS Code Playground sonuçlarıyla (yukarıdaki Seçenek A).

---

## Çok aracılı iş akışına özgü doğrulama

Temel doğruluğun ötesinde, çok aracılı iş akışına özgü şu davranışları doğrulayın:

### MCP aracı yürütme

| Kontrol edilecekler | Nasıl doğrulanır | Başarı koşulu |
|-------|---------------|----------------|
| MCP çağrıları başarılı | Boşluk kartları URL içeriyor `learn.microsoft.com` URL'ler | Gerçek URL'ler; yedek mesajlar değil |
| Birden çok MCP çağrısı | Her Yüksek/veya Orta öncelikli boşlukta kaynak bulunuyor | Yalnızca ilk boşluk kartında değil |
| MCP yedek davranışı çalışıyor | URL'ler yoksa yedek metin olup olmadığını kontrol edin | Aracı yine de boşluk kartları oluşturuyor (URL olsun veya olmasın) |

### Aracı koordinasyonu

| Kontrol edilecekler | Nasıl doğrulanır | Başarı koşulu |
|-------|---------------|----------------|
| 4 aracının tümü çalıştı | Çıktı hem uygunluk puanını HEM de boşluk kartlarını içeriyor | Puan MatchingAgent'tan, kartlar GapAnalyzer'dan geliyor |
| Sıralı yürütme | Yanıt süresi makul (< 2 dk) | Eğer > 3 dk ise terminal günlüğünde hata olup olmadığını kontrol edin |
| Veri akışı bütünlüğü | Boşluk kartları, eşleşme raporundaki becerilere atıfta bulunuyor | İş tanımında bulunmayan, uydurulmuş beceriler yok |

---

## Doğrulama ölçütleri

Çok aracılı iş akışınızın barındırılan ortamdaki davranışını değerlendirmek için bu ölçütleri kullanın:

| # | Ölçütler | Başarı koşulu | Başarılı mı? |
|---|----------|---------------|-------|
| 1 | **İşlevsel doğruluk** | Aracı, özgeçmiş + iş tanımı için uygunluk puanı ve boşluk analiziyle yanıt veriyor | |
| 2 | **Puanlama tutarlılığı** | Uygunluk puanı, puan dökümüyle birlikte 100 puanlık ölçeği kullanıyor | |
| 3 | **Boşluk kartlarının eksiksizliği** | Her eksik beceri için bir kart (kısaltılmamış veya birleştirilmemiş) | |
| 4 | **MCP aracı entegrasyonu** | Boşluk kartları gerçek Microsoft Learn URL'leri içeriyor | |
| 5 | **Yapısal tutarlılık** | Yerel ve barındırılan çalıştırmaların çıktı yapısı eşleşiyor | |
| 6 | **Yanıt süresi** | Barındırılan aracı, tam değerlendirmeyi 2 dakika içinde yanıtlıyor | |
| 7 | **Hata yok** | HTTP 500 hatası, zaman aşımı veya boş yanıt yok | |

> "Başarılı" sayılması için, en az bir playground'da yapılan 3 duman testinin tümünde 7 ölçütün tamamının karşılanması gerekir (VS Code veya Portal).

---

## Playground sorunlarını giderme

| Belirti | Olası neden | Çözüm |
|---------|-------------|-----|
| Playground yüklenmiyor | Kapsayıcı şu `active` state | durumunda değil [Modül 6](06-deploy-to-foundry.md), dağıtım durumunu doğrulayın. Eğer `creating` |
| Aracı boş yanıt veriyor | Model dağıtım adı uyuşmazlığı | Şunu kontrol edin: `agent.yaml` → `environment_variables` → `AZURE_AI_MODEL_DEPLOYMENT_NAME` dağıtılan modelinizle eşleşiyor |
| Aracı hata mesajı veriyor | [RBAC](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) izni eksik | Şu rolü atayın: **[Foundry User](https://aka.ms/foundry-ext-project-role)** (önceki adı Azure AI User) proje kapsamında |
| Boşluk kartlarında Microsoft Learn URL'leri yok | MCP giden bağlantısı engellenmiş veya MCP sunucusu kullanılamıyor | Kapsayıcının şu adrese erişip erişemediğini kontrol edin: `learn.microsoft.com`. Bkz. [Modül 8](08-troubleshooting.md) |
| Yalnızca 1 boşluk kartı (kısaltılmış) | GapAnalyzer yönergelerinde "CRITICAL" bloğu eksik | Şunu gözden geçirin: [Modül 3, 2.4. Adım](03-configure-agents.md) |
| Uygunluk puanı yerel sonuçtan çok farklı | Farklı bir model veya yönerge dağıtılmış | Karşılaştırın: `agent.yaml` ortam değişkenlerini yerel değerlerle `.env`. Gerekirse yeniden dağıtın |
| Portal'da "Agent not found" hatası | Dağıtım hâlâ yayılıyor veya başarısız oldu | 2 dakika bekleyin ve yenileyin. Hâlâ görünmüyorsa şuradan yeniden dağıtın: [Modül 6](06-deploy-to-foundry.md) |

---

### Kontrol noktası

- [ ] Aracı VS Code Playground'da test edildi - 3 duman testinin tümü başarılı
- [ ] Aracı şu ortamda test edildi: [Foundry Portal](https://ai.azure.com) Playground - 3 duman testinin tümü başarılı
- [ ] Yanıtların yapısı yerel testlerle tutarlı (uygunluk puanı, boşluk kartları, yol haritası)
- [ ] Boşluk kartlarında Microsoft Learn URL'leri mevcut (MCP aracı barındırılan ortamda çalışıyor)
- [ ] Her eksik beceri için bir boşluk kartı (kısaltma yok)
- [ ] Test sırasında hata veya zaman aşımı olmadı
- [ ] Doğrulama ölçütleri tamamlandı (7 ölçütün tümü başarılı)

---

**Önceki:** [06 - Foundry'ye dağıtım](06-deploy-to-foundry.md) · **Sonraki:** [08 - Sorun giderme →](08-troubleshooting.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Feragatname**:
Bu belge, AI çeviri hizmeti [Co-op Translator](https://github.com/Azure/co-op-translator) kullanılarak çevrilmiştir. Doğruluk için çaba sarf etsek de, otomatik çevirilerin hata veya yanlışlık içerebileceğini lütfen unutmayınız. Orijinal belge, kendi dilinde yetkili kaynak olarak kabul edilmelidir. Kritik bilgiler için profesyonel insan çevirisi önerilir. Bu çevirinin kullanımı sonucu ortaya çıkabilecek yanlış anlamalardan veya yanlış yorumlamalardan sorumlu değiliz.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->