# Modül 7 - Özet ve Sonraki Adımlar

⏱️ ~5 dk

**Tebrikler!** Microsoft Foundry ve Foundry Toolkit for VS Code'u kullanarak barındırılan bir yapay zekâ aracısı oluşturdunuz, test ettiniz ve (Path A'daysanız) dağıttınız.

---

## Oluşturduklarınız

Bir **"Bir Yöneticiye Anlatır Gibi Açıkla"** aracısı:
- HTTP üzerinden teknik olay raporları veya operasyonel güncellemeler alır (`POST /responses`)
- Bunları sade bir dille yazılmış yönetici özetlerine dönüştürür
- Yapılandırılmış bir çıktı biçimini izler (Ne oldu / İş etkisi / Sonraki adım)
- Konu dışı istekleri ve istem enjeksiyonu girişimlerini reddeder
- Microsoft Foundry Agent Service'te kapsayıcı olarak paketlenmiş, barındırılan bir aracı olarak çalışır

---

## Öğrenilen temel kavramlar

| Kavram | Uyguladıklarınız |
|---------|-------------------|
| **Agent Framework mimarisi** | `FoundryChatClient` → `Agent` → `ResponsesHostServer` işlem hattı |
| **Barındırılan Aracı yaşam döngüsü** | İskelet oluştur → Yapılandır → Yerel olarak test et → Dağıt → Bulutta doğrula |
| **Sistem istemi mühendisliği** | Rol, hedef kitle, çıktı biçimi, kurallar, güvenlik kısıtlamaları ve örnekler |
| **Yerel ve barındırılan ortamlar arasındaki farklar** | Kimlik (kişisel kimlik bilgisi ve yönetilen kimlik), uç nokta, ağ yolu |
| **Güvenlik sınırları** | İstem enjeksiyonuna karşı koruma, role bağlılık, uç durumları uygun şekilde ele alma |
| **Foundry Toolkit iş akışı** | Proje oluşturma, model dağıtımı, aracı iskeleti oluşturma, Agent Inspector, tek tıklamayla dağıtım |

---

## Tamamladıklarınız

### Path A (Foundry aboneliği)

- [x] Foundry Toolkit'i kurdunuz ve dağıtılmış bir model içeren Foundry projesi oluşturdunuz
- [x] Otomatik oluşturulan proje yapısıyla barındırılan bir aracının iskeletini oluşturdunuz
- [x] Güvenlik kuralları içeren yapılandırılmış aracı yönergeleri yazdınız
- [x] 3 işlevsel senaryoyla yerel olarak test ettiniz (Agent Inspector)
- [x] Foundry Agent Service'e dağıttınız (kapsayıcı olarak paketlenmiş)
- [x] Bulut oyun alanında 4 uç durum/güvenlik testiyle doğruladınız

### Path B (Foundry Local)

- [x] Foundry Toolkit'i yerel bir model uç noktasıyla kurdunuz
- [x] Barındırılan bir aracı projesinin iskeletini oluşturdunuz
- [x] Güvenlik kuralları içeren yapılandırılmış aracı yönergeleri yazdınız
- [x] 3 işlevsel senaryoyla yerel olarak test ettiniz
- [x] Bulut kaynaklarına gerek kalmadan aracı davranışını doğruladınız

---

## Sonraki adımlar

### Öğrenmeye devam edin

| Kaynak | Açıklama |
|----------|-------------|
| **[Laboratuvar 02 - Çoklu Aracı Orkestrasyonu](../../lab02-multi-agent/docs/README.md)** | 4 aracılı bir iş akışı oluşturun (Özgeçmiş → İş Uygunluğu Değerlendiricisi) orkestrasyon kalıplarıyla |
| **[Aracınıza araçlar ekleyin](https://learn.microsoft.com/azure/foundry/agents/concepts/tool-catalog)** | Tool Catalog aracılığıyla API'lere, veritabanlarına veya özel işlevlere bağlanın |
| **[Bilgi ekleyin (RAG)](https://learn.microsoft.com/azure/foundry/agents/concepts/what-is-foundry-iq)** | Belgeler, vektör depoları veya Bing aramasıyla aracınızın yanıtlarını temellendirin |
| **[Microsoft Foundry belgeleri](https://learn.microsoft.com/azure/foundry/)** | Platformun tüm başvuru belgeleri |
| **[Agent Framework SDK başvuru belgeleri](https://learn.microsoft.com/agent-framework/)** | API belgeleri: `agent-framework` paket |
| **[Foundry Toolkit - Yenilikler](https://marketplace.visualstudio.com/items?itemName=ms-windows-ai-studio.windows-ai-studio&ssr=false#version-history)** | Uzantı sürüm notları ve değişiklik günlüğü |

### Aracınızı geliştirmek için fikirler

- **Bir tarih aracı ekleyin** - Aracının özetlere "bugün itibarıyla" bağlamı eklemesini sağlayın
- **Bir olay veritabanına bağlanın** - Bir araç işleviyle gerçek olay ayrıntılarını alın
- **Bing ile temellendirme aracı ekleyin** - Aracının ek bağlam için güncel haberleri aramasını sağlayın
- **Farklı modeller deneyin** - Çıktı kalitesini karşılaştırmak için `gpt-4.1` ile `gpt-4.1-mini` karşılaştırın
- **Foundry ile değerlendirin** - Aracı kalitesini geniş ölçekte ölçmek için Değerlendirmeler özelliğini kullanın

### Path B kullanıcıları için: Bulut dağıtımına yükseltin

Buluta dağıtmaya hazır olduğunuzda:
1. Bir Azure aboneliği alın ([azure.microsoft.com/ücretsiz](https://azure.microsoft.com/free/))
2. Tamamlayın [Modül 01, Kurulum](01-setup.md#step-2-set-up-based-on-your-access) (proje oluşturma, model dağıtımı, RBAC atama)
3. öğesini güncelleyin `.env` Foundry proje uç noktası ve model dağıtım adıyla
4. Şuradan devam edin: [Modül 05 - Foundry'ye dağıtma](05-deploy-to-foundry.md)

---

## Kaynakları temizleme (isteğe bağlı)

Bu atölye çalışması sırasında oluşturulan Azure kaynaklarını kaldırmak isterseniz:

### 1. seçenek: Kaynak grubunu silin (her şeyi kaldırır)

```bash
az group delete --name rg-hosted-agents-workshop --yes --no-wait
```

### 2. seçenek: Yalnızca barındırılan aracıyı silin

1. Şunu açın: [ai.azure.com](https://ai.azure.com) → projeniz → **Oluştur** → **Aracılar**.
2. Aracınıza tıklayın → **Sil**.

### 3. seçenek: Model dağıtımını silin

1. Foundry kenar çubuğunda projenizi genişletin → **Modeller**.
2. Model dağıtımına sağ tıklayın → **Sil**.

> **Maliyet notu:** Barındırılan aracılar yalnızca çalışırken maliyet oluşturur. Aracıyı durdurur veya silerseniz devam eden bir ücret alınmaz. Model dağıtımı, ayrılmış kapasite için küçük bir ücrete neden olabilir; işiniz bittiyse silin.

---

**Önceki:** [06 - Oyun Alanında Doğrulama](06-verify-in-playground.md) · **Sonraki:** [08 - Sorun Giderme (Başvuru) →](08-troubleshooting.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Feragatname**:
Bu belge, AI çeviri hizmeti [Co-op Translator](https://github.com/Azure/co-op-translator) kullanılarak çevrilmiştir. Doğruluk için çaba sarf etsek de, otomatik çevirilerin hata veya yanlışlık içerebileceğini lütfen unutmayınız. Orijinal belge, kendi dilinde yetkili kaynak olarak kabul edilmelidir. Kritik bilgiler için profesyonel insan çevirisi önerilir. Bu çevirinin kullanımı sonucu ortaya çıkabilecek yanlış anlamalardan veya yanlış yorumlamalardan sorumlu değiliz.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->