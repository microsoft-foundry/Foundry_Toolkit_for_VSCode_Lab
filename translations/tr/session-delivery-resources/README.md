# Bu oturum nasıl sunulur

Bu oturumu sunduğunuz için teşekkürler!

Atölyeyi sunmadan önce lütfen:

1. Bu belgeyi ve içerdiği tüm kaynakları baştan sona okuyun.
2. Oturum sunum kaydını ve atölyenin baştan sona anlatımını izleyin.
3. Her iki uygulamalı laboratuvarı da kendi makinenizde baştan sona tamamlayın **en az bir kez** etkinlikten önce.
4. Microsoft Foundry projenizi, model dağıtımlarınızı ve kotalarınızı doğrulayın.
5. Bir şey net değilse sorumlu kişiye ulaşın.

---

## Dosya özeti

| Kaynak                      | Bağlantı                                                                             | Açıklama                                                                                |
|-------------------------------|----------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------|
| Atölye slayt sunumu           | [Atölye Sunumu](../../../session-delivery-resources/foundry-toolkit-deck.pptx)                                               | Bu atölyenin sunucu notları ve gömülü demo videolarını içeren sunum slaytları        |
| Oturum sunum kaydı    | _Sorumlu kişi tarafından sağlanacak_                                               | Atölyeye giriş ve slaytların anlatım kaydı                                              |
| Atölyenin baştan sona kaydı | _Sorumlu kişi tarafından sağlanacak_                                               | Her iki laboratuvarın da katılımcı gözünden baştan sona kaydı                              |
| Atölye belgeleri        | [Depo](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab) | Kaynak deposu, laboratuvar README dosyaları ve adım adım modüller                                       |
| Laboratuvar 01 - tek aracı         | [Laboratuvar 01](../workshop/lab01-single-agent/README.md)                               | Uygulamalı laboratuvar: oluşturma, test etme ve dağıtma *Bir Yöneticiye Açıklar Gibi Anlat* barındırılan aracı     |
| Laboratuvar 02 - çok aracılı iş akışı | [Laboratuvar 02](../workshop/lab02-multi-agent/README.md)                                | Uygulamalı laboratuvar: 4 aracılı iş akışını oluşturma *Özgeçmiş ile İş Uygunluğu Değerlendiricisi* iş akışı                     |
| Demo 1: Yönetici Aracı             | [Lab01 aracı](../../../workshop/lab01-single-agent/agent)                                              | Laboratuvar 01 demosu: teknik jargonu yönetici özeti hâline getirme                          |
| Demo 2: Özgeçmiş ile İş Uygunluğu Değerlendiricisi | [PersonalCareerCopilot](../../../workshop/lab02-multi-agent/PersonalCareerCopilot)                     | Laboratuvar 02 demosu: özgeçmiş-iş uygunluğunu puanlayan ve öneriler oluşturan 4 aracılı iş akışı     |

> **Eğitmenler için not:** Slayt sunumu ve video bağlantıları kayıtlar yayımlandıktan sonra eklenecek. O zamana kadar en güncel materyaller için sorumlu kişiye (bakın: [İletişim](#contacts)) .

---

## Başlarken

Bu atölye, geliştiricilere yapay zekâ aracı oluşturmayı, test etmeyi ve dağıtmayı öğretir **Microsoft Foundry Agent Service'e** şu şekilde: **Barındırılan Aracılar** tamamen VS Code üzerinden, **Microsoft Foundry Toolkit** uzantısını kullanarak.

Atölye; slaytlar, **2 canlı demo**, ve **2 uygulamalı laboratuvar**.

### Zamanlama

#### Tam sunum (yaklaşık 2 saat)

| Süre            | Açıklama                                                          |
|-----------------|----------------------------------------------------------------------|
| 0:00 - 10:00    | Giriş: barındırılan aracılar, Foundry Agent Service ve araç seti         |
| 10:00 - 20:00   | Demo: Yönetici Aracı baştan sona                                     |
| 20:00 - 60:00   | Laboratuvar 01 - tek aracı (oluşturma, yerel olarak test etme, dağıtma, oyun alanı)     |
| 60:00 - 110:00  | Laboratuvar 02 - çok aracılı iş akışı (Özgeçmiş ile İş Uygunluğu Değerlendiricisi)         |
| 110:00 - 120:00 | Kapanış, soru-cevap ve öğrenmeye devam etme kaynakları                       |

#### Kısa sunum (yaklaşık 75 dakika)

| Süre          | Açıklama                                                  |
|---------------|--------------------------------------------------------------|
| 0:00 - 10:00  | Giriş ve genel bakış                                           |
| 10:00 - 20:00 | Demo: Yönetici Aracı                                        |
| 20:00 - 70:00 | Yalnızca Laboratuvar 01 (Katılımcıları kendi hızlarında tamamlamaları için Laboratuvar 02'ye yönlendirin)        |
| 70:00 - 75:00 | Kapanış ve soru-cevap                                              |

### Hazırlık

| Kaynak                       | Bağlantı                                                                                          | Açıklama                                       |
|--------------------------------|-----------------------------------------------------------------------------------------------|---------------------------------------------------|
| Atölye belgeleri         | [Depo](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab)             | Atölye belgeleri ve kaynak kodu                 |
| Laboratuvar 01 yönergeleri            | [lab01-single-agent](../workshop/lab01-single-agent/README.md)                                | Uygulamalı laboratuvar: tek barındırılan aracı                 |
| Laboratuvar 02 yönergeleri            | [lab02-multi-agent](../workshop/lab02-multi-agent/README.md)                                  | Uygulamalı laboratuvar: çok aracılı iş akışı                |
| Ön koşullar kontrol listesi        | [00-prerequisites.md](../workshop/lab01-single-agent/docs/00-prerequisites.md)                | Gerekli araçlar, hesaplar ve Azure erişimi        |
| Barındırılan aracılar hızlı başlangıç kılavuzu (azd) | [Öğren](https://learn.microsoft.com/azure/foundry/agents/quickstarts/quickstart-hosted-agent?pivots=azd) | Barındırılan bir aracıyı dağıtmaya yönelik resmî hızlı başlangıç kılavuzu `azd` |
| Barındırılan aracılara açık bölgeler | [Öğren](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability) | Barındırılan aracılar için desteklenen bölgeler (önizleme)     |

### Eğitmen ön koşulları

Sunumdan önce aşağıdakilere sahip olduğunuzdan emin olun:

- Bir **Azure aboneliği** ve kaynak oluşturma izni (Bir kaynak grubunda Sahip veya Katkıda Bulunan rolü).
- Erişim **Microsoft Foundry projesine** şu özellikte bir [barındırılan aracıları destekleyen bölgede](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability).
- Kotası **gpt-4.1** (veya **gpt-4.1-mini**) için Foundry projenizde.
- Yüklü şu araçlar:
  - [Visual Studio Code](https://code.visualstudio.com/)
  - [Microsoft Foundry Toolkit uzantısı](https://marketplace.visualstudio.com/items?itemName=ms-windows-ai-studio.windows-ai-studio)
  - [Azure CLI](https://learn.microsoft.com/cli/azure/install-azure-cli)
  - [Azure Developer CLI (`azd`)](https://learn.microsoft.com/azure/developer/azure-developer-cli/install-azd)
  - [Docker Desktop](https://www.docker.com/) (İsteğe bağlı)
  - Python 3.12 veya üzeri

Çalıştırın [Barındırılan aracılar hızlı başlangıç kılavuzunu `azd`](https://learn.microsoft.com/azure/foundry/agents/quickstarts/quickstart-hosted-agent?pivots=azd) sunumdan önce en az bir kez; böylece bir katılımcı takıldığında başvurabileceğiniz, çalıştığı bilinen bir Foundry projeniz, model dağıtımınız ve Azure Container Registry'niz olur.

---

## Slaytların anlatımı

Sunum, laboratuvarlarla aynı akışı izler. Her bölüm için önerilen konuşma noktaları:

| Bölüm                     | Temel mesaj                                                                                                  |
|-----------------------------|--------------------------------------------------------------------------------------------------------------|
| Başlık ve gündem            | Atölyeyi, *VS Code'dan Foundry'ye* portal değiştirmeyi gerektirmeyen bir süreç olarak çerçeveleyin.                                |
| Neden barındırılan aracılar?          | Yönetilen çalışma zamanı, ACR tabanlı dağıtım, OpenAI uyumlu `/responses` API; Foundry projeleriyle sınırlı kapsam.        |
| Mimari diyagramı        | Şu akış üzerinde durun: [README mimarisi](../README.md#architecture): iskelet oluşturma, Inspector, ACR, Agent Service.   |
| Barındırılan bir aracının yapısı   | `agent.yaml`, `Dockerfile`, `main.py`, `requirements.txt` - her dosyanın işlevi.                              |
| Canlı demo: Yönetici Aracı  | VS Code'a geçin ve [`workshop/lab01-single-agent/agent/`](../../../workshop/lab01-single-agent/agent) demoyu baştan sona çalıştırın (bkz. [Demo 1](#demo-1-executive-agent)). |
| Canlı demo: Özgeçmiş ile İş Uygunluğu Değerlendiricisi | VS Code'a geçin ve [`PersonalCareerCopilot/`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot) 4 aracılı demoyu (bkz. [Demo 2](#demo-2-resume-to-job-fit-evaluator)). |
| Laboratuvar 01 özeti                | Çalışmayı katılımcılara devredin. Şuraya yönlendirin: [`workshop/lab01-single-agent/README.md`](../workshop/lab01-single-agent/README.md). |
| Çok aracılı örüntüler        | Sıralı, eşzamanlı ve devirli yaklaşımlar - Laboratuvar 02 başlamadan önce ön izleme.                                           |
| Laboratuvar 02 özeti                | Çalışmayı katılımcılara devredin. Şuraya yönlendirin: [`workshop/lab02-multi-agent/README.md`](../workshop/lab02-multi-agent/README.md). |
| Kapanış ve kaynaklar       | Öğrenmeye devam etme bağlantıları [Ek kaynaklar](#additional-resources) bölümünden.                      |

---

## Demolar

Sunumda iki canlı demo yer alır. Her biri için 10 dakika ayırın.

| Demo | Laboratuvar | Dosyalar | Gösterilecekler |
|------|-----|-------|--------------|
| Yönetici Aracı | Laboratuvar 01 | [`workshop/lab01-single-agent/agent/`](../../../workshop/lab01-single-agent/agent) | Tek barındırılan aracı; teknik jargonu yönetici özeti hâline getirme |
| Özgeçmiş ile İş Uygunluğu Değerlendiricisi | Laboratuvar 02 | [`workshop/lab02-multi-agent/PersonalCareerCopilot/`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot) | 4 aracılı orkestrasyon; özgeçmiş-iş uygunluğunu puanlama ve öneri oluşturma |

### Demo 1: Yönetici Aracı

Bağımsız bir aracı [`workshop/lab01-single-agent/agent/`](../../../workshop/lab01-single-agent/agent). Laboratuvar 01'den önce 10 dakikalık demo olarak kullanın.

1. Açın [`workshop/lab01-single-agent/agent/main.py`](../../../workshop/lab01-single-agent/agent/main.py) ve aracı tanımını gözden geçirin (sistem istemi, model, çerçeve).
2. Başlatmak için `F5` tuşuna basın: **Agent Inspector'ı** yerel olarak.
3. Şuradaki örnek istemi yapıştırın: [README](../README.md#see-it-in-action) ve yönetici özeti yanıtını gösterin.
4. Gösterin [`workshop/lab01-single-agent/agent/agent.yaml`](../../../workshop/lab01-single-agent/agent/agent.yaml) ve [`workshop/lab01-single-agent/agent/Dockerfile`](../../../workshop/lab01-single-agent/agent/Dockerfile) dağıtım yapıtlarını açıklamak için.
5. Dağıtım akışını gösterin (Docker derlemesi, ACR'ye gönderme, barındırılan aracı oluşturma) işlemlerin tamamlanmasını beklemeden.

### Demo 2: Özgeçmiş ile İş Uygunluğu Değerlendiricisi

Şurada 4 aracılı bir iş akışı [`workshop/lab02-multi-agent/PersonalCareerCopilot/`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot). Laboratuvar 02'den önce 10 dakikalık demo olarak kullanın.

1. Açın [`PersonalCareerCopilot/main.py`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py) ve dört aracının sıralı bir orkestrasyonda nasıl birbirine bağlandığını gösterin.
2. Başlatmak için `F5` tuşuna basın: **Agent Inspector'ı** çok aracılı iş akışı için.
3. Inspector sohbetine kısa bir iş tanımı ve örnek bir özgeçmiş yapıştırın.
4. Dört aracılı işlem hattını gözden geçirin: özgeçmiş ayrıştırıcı, iş gereksinimi çıkarıcı, uygunluk puanlayıcı ve öneri yazarı.
5. Her alt aracının çıktısının bir sonraki aracının bağlamı hâline geldiğini ve böylece devir örüntüsünü vurgulayın.
6. Gösterin [`PersonalCareerCopilot/agent.yaml`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot/agent.yaml) Demo 1'deki tek aracılı karşılığıyla karşılaştırmak için.

---

## Sunum ipuçları

- **Beklentileri erkenden belirleyin.** Barındırılan aracılar önizleme aşamasındadır. Katılımcıların laboratuvarın ortasında şaşırmaması için bölge kısıtlarını ve kotaları en başta belirtin.
- **Önce ön koşullar görevini çalıştırın.** Her iki laboratuvar da bir `Validate prerequisites` VS Code görevi içerir; katılımcılardan herhangi bir kod yazmadan önce bunu çalıştırmalarını isteyin.
- **Agent Inspector'ı görünür tutun.** Öğrenenler yerel `/responses` gidiş-dönüşün çalıştığını gördüğünde çoğu "işte bu" anı yaşanır.
- **Yedek bir projeniz olsun.** Bir katılımcının Foundry projesi kota sınırına takılırsa grubu bekletmek yerine dağıtım adımı için önceden hazırlanmış bir proje paylaşın.
- **Katılımcıları eşleştirin.** Laboratuvar 02 (çok aracılı yapı) öğrenenler orkestrasyon hakkında bir eşle konuşabildiğinde belirgin biçimde kolaylaşır.
- **Belgelerdeki modülleri kontrol noktaları olarak kullanın.** Her laboratuvarın `docs/` klasörü numaralı modüllere ayrılmıştır; bunları doğal duraklama noktaları olarak kullanın.
- **Temel Docker imajını önceden indirin** kayıt defteri hız sınırlarına takılmamak için ortak laboratuvar makinelerine.

---

## Sunum sırasında sorun giderme

| Belirti                                      | Önce denenecek şey                                                                                       |
|----------------------------------------------|----------------------------------------------------------------------------------------------------------|
| Agent Inspector bağlanamıyor               | Bağlantı noktasının `8088` boş olduğunu ve `Run Agent HTTP Server` görevin çalıştığını doğrulayın.               |
| Hata ayıklayıcı eklenemiyor                     | Bağlantı noktasının `5679` boş olduğunu kontrol edin; `debugpy` zaten kullanılıyorsa VS Code'u yeniden başlatın.                           |
| `azd up` kimlik doğrulama hatası veriyor               | Çalıştırın `az login` ve `azd auth login`, doğru kiracının seçildiğinden emin olun.                              |
| Dağıtım, ACR'ye gönderme aşamasında takılıyor                 | Docker Desktop'ın çalıştığını ve kullanıcının kayıt defterinde `AcrPush` yetkisi olduğunu kontrol edin.                              |
| Model 404 döndürüyor / deployment-not-found     | içindeki model dağıtım adı `agent.yaml` Foundry projesindeki dağıtım adıyla eşleşmelidir.              |
| Barındırılan aracı şurada takılı kalıyor: `Provisioning`         | Proje bölgesinin [barındırılan aracıları desteklediğini](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability) ve kotanın kullanılabilir olduğunu doğrulayın. |
| Oyun alanı 401 döndürüyor                       | VS Code etkinlik çubuğundan Foundry uzantısında yeniden kimlik doğrulaması yapın.                                     |

Daha ayrıntılı yönergeler için her laboratuvarın kendi `08-troubleshooting.md` belgesi vardır; öğrenenleri bu belgeye yönlendirin:

- Laboratuvar 01: [`workshop/lab01-single-agent/docs/08-troubleshooting.md`](../workshop/lab01-single-agent/docs/08-troubleshooting.md)
- Laboratuvar 02: [`workshop/lab02-multi-agent/docs/08-troubleshooting.md`](../workshop/lab02-multi-agent/docs/08-troubleshooting.md)

---

## Bu oturumu özelleştirme

Atölyeyi hedef kitlenize uyarlayabilirsiniz. Yaygın değişiklikler:

- **Arka uç geliştirici kitleleri:** şunlara daha fazla zaman ayırın: `agent.yaml`, Docker ve ACR; oyun alanı demosunu kısaltın.
- **Vatandaş geliştirici kitleleri:** iskelet oluşturma için Foundry uzantısının kullanıcı arayüzünde kalın; CLI adımlarını azaltın.
- **Tek oturumda 60 dakika:** yalnızca girişi, demoyu ve Laboratuvar 01'i sunun.
- **Yalnızca atölye (slayt yok) biçimi:** her iki laboratuvar README dosyasını da açın ve ana kılavuz olarak kullanın.

Laboratuvarları genişletirseniz, diğer eğitmenlerin de yararlanabilmesi için lütfen değişiklikleri PR aracılığıyla katkıda bulunun.

---

## Ek kaynaklar

- [Microsoft Foundry belgeleri](https://learn.microsoft.com/azure/ai-foundry/)
- [Barındırılan aracılara genel bakış](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents)
- [Hızlı başlangıç: ilk barındırılan aracınızı dağıtın (`azd`)](https://learn.microsoft.com/azure/foundry/agents/quickstarts/quickstart-hosted-agent?pivots=azd)
- [Barındırılan bir aracıyı dağıtma (nasıl yapılır)](https://learn.microsoft.com/azure/foundry/agents/how-to/deploy-hosted-agent)
- [Microsoft Agent Framework](https://learn.microsoft.com/agent-framework/)
- [VS Code için Microsoft Foundry Toolkit](https://marketplace.visualstudio.com/items?itemName=ms-windows-ai-studio.windows-ai-studio)

---

## İletişim

Bu oturumu sunma hakkında sorularınız varsa, lütfen [atölye deposunda](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab/issues) bir sorun açın ve bakım sorumlusunu etiketleyin.

| Rol                | Ad           | GitHub                                                  |
|---------------------|----------------|---------------------------------------------------------|
| Bakım sorumlusu / iletişim| Shivam Goyal   | [@ShivamGoyal03](https://github.com/ShivamGoyal03)      |

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Feragatname**:
Bu belge, AI çeviri hizmeti [Co-op Translator](https://github.com/Azure/co-op-translator) kullanılarak çevrilmiştir. Doğruluk için çaba sarf etsek de, otomatik çevirilerin hata veya yanlışlık içerebileceğini lütfen unutmayınız. Orijinal belge, kendi dilinde yetkili kaynak olarak kabul edilmelidir. Kritik bilgiler için profesyonel insan çevirisi önerilir. Bu çevirinin kullanımı sonucu ortaya çıkabilecek yanlış anlamalardan veya yanlış yorumlamalardan sorumlu değiliz.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->