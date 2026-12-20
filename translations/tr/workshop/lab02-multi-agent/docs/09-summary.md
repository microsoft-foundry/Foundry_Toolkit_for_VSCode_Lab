# Modül 9 - Özet ve Sonraki Adımlar

⏱️ ~5 dk

**Tebrikler!** oluşturdunuz, test ettiniz ve (A Yolundaysanız) Microsoft Foundry ve VS Code için Foundry Toolkit'i kullanarak çok aracılı bir iş akışı dağıttınız.

---

## Oluşturduklarınız

çok aracılı barındırılan bir iş akışı olan **Özgeçmiş → İş Uyumu Değerlendiricisi** şunları yapar:
- HTTP üzerinden bir özgeçmiş ve iş tanımı alır (`POST /responses`)
- Ardışık bir işlem hattında dört uzmanlaşmış aracı çalıştırır; her aracı, sonraki aracının ihtiyaç duyduğu verileri iletir
- Bir uyum puanı döndürür (0–100 arasında, ayrıntılı bir dökümle birlikte), beceri ve sertifika eksiklerinin listesini ve her eksik için gerçek Microsoft Learn bağlantıları içeren kişiselleştirilmiş bir öğrenme yol haritasını sunar
- Microsoft Learn MCP sunucusunu çağırır (`https://learn.microsoft.com/api/mcp`) belirlenen her beceri eksiği için resmî öğrenme kaynaklarını almak üzere
- Microsoft Foundry Agent Service'te tek bir kapsayıcıya alınmış, barındırılan aracı olarak çalışır

---

## Öğrenilen temel kavramlar

| Kavram | Uyguladıklarınız |
|---------|-------------------|
| **Çok aracılı düzenleme** | `WorkflowBuilder` ile ardışık işlem hattı `add_edge()` |
| **Ajan uzmanlaşması** | Odaklı dört ajan, genel amaçlı tek bir ajandan daha iyi sonuç verir |
| **İçerik Yönlendirici deseni** | ResumeParser aynı zamanda yönlendirici görevi görür; JD metnini bir `[JOB DESCRIPTION PASS-THROUGH]` bölümünde saklayarak sonraki ajanların erişmesini sağlar (gereklidir; çünkü `context_mode="last_agent"` yalnızca `start_executor` ham kullanıcı mesajını görür) |
| **İçerik Aktarma deseni** | JD Agent, `[PARSED RESUME PASS-THROUGH]` metnini ileterek MatchingAgent'ın her iki profili de almasını sağlar; birleştirme grafikleriyle oluşan OR semantiği kaynaklı çift tetiklemeyi önler |
| **MCP araç tümleştirmesi** | `@tool` + `streamable_http_client` harici bir MCP sunucusunu çağırma |
| **Barındırılan Ajan yaşam döngüsü** | İskelet oluştur → Yapılandır → Yerel olarak test et → Dağıt → Bulutta doğrula |
| **`context_mode="last_agent"`** | Her yürütücü yalnızca doğrudan önceki adımın çıktısını görür |
| **Foundry Toolkit iş akışı** | İskelet oluşturma sihirbazı, Agent Inspector, Workflow Visualizer, tek tıklamayla dağıtım |

---

## Tamamladıklarınız

<details open>
<summary><strong>🅰️ A Yolu - Foundry aboneliği</strong></summary>

- [x] Lab 01 kurulumunu doğruladınız: proje, model ve RBAC hâlâ etkin
- [x] Workflows şablonunu kullanarak çok aracılı bir proje için iskelet oluşturdunuz
- [x] Dört ajan için yönerge kümeleri yazdınız (ResumeParser, JD Agent, MatchingAgent, GapAnalyzer)
- [x] Microsoft Learn MCP aracını şununla tümleştirdiniz: `streamable_http_client`
- [x] İş akışı grafiğini şununla birbirine bağladınız: `WorkflowBuilder` (içerik aktarımı içeren ardışık işlem hattı)
- [x] 2 duman testiyle yerel olarak test ettiniz (Agent Inspector) - uyum puanı, eksik kartları ve MCP URL'leri
- [x] Foundry Agent Service'e dağıttınız (kapsayıcıya alınmış, yönetilen kimlik)
- [x] Bulut oyun alanında doğruladınız - sonuçların yapısal tutarlılığı yerel sonuçlarla aynı

</details>

<details open>
<summary><strong>🅱️ B Yolu - Foundry Local</strong></summary>

- [x] Lab 01 kurulumunu doğruladınız: Foundry Local, yerel bir modelle çalışıyor
- [x] Workflows şablonunu kullanarak çok aracılı bir proje için iskelet oluşturdunuz
- [x] Dört ajan için yönerge kümeleri yazıp iş akışı grafiğini birbirine bağladınız
- [x] Microsoft Learn MCP aracını tümleştirdiniz
- [x] 2 duman testiyle yerel olarak test ettiniz
- [x] Bulut kaynaklarına gerek duymadan çok aracılı davranışı doğruladınız

</details>

---

## Sonraki adımlar

### Öğrenmeye devam edin

| Kaynak | Açıklama |
|----------|-------------|
| **[Agent Framework SDK başvuru belgeleri](https://learn.microsoft.com/agent-framework/)** | API belgeleri: `agent-framework-foundry`, `WorkflowBuilder`, `AgentExecutor` |
| **[MCP araç kataloğu](https://learn.microsoft.com/azure/foundry/agents/how-to/tools/model-context-protocol)** | Ajanları diğer MCP sunucularına bağlayın (Bing, GitHub, özel) |
| **[Bilgi ekleyin (RAG)](https://learn.microsoft.com/azure/foundry/agents/concepts/what-is-foundry-iq)** | Ajanları belgeler, vektör depoları veya Bing aramasıyla temellendirin |
| **[Foundry Değerlendirmeleri](https://learn.microsoft.com/azure/foundry/concepts/evaluation-overview)** | Otomatik değerlendiricilerle ajan kalitesini büyük ölçekte ölçün |
| **[Microsoft Foundry belgeleri](https://learn.microsoft.com/azure/foundry/)** | Platformun tüm başvuru belgeleri |
| **[Foundry Toolkit - Yenilikler](https://marketplace.visualstudio.com/items?itemName=ms-windows-ai-studio.windows-ai-studio&ssr=false#version-history)** | Uzantı sürüm notları ve değişiklik günlüğü |

### Bu iş akışını genişletme fikirleri

- **5. bir ajan ekleyin** - Eksik raporuna göre olası mülakat soruları hazırlayan bir mülakat koçu
- **Bing ile temellendirme aracı ekleyin** - JD Agent'ın gereksinimleri zenginleştirmek için benzer iş ilanlarını aramasını sağlayın
- **Bir özgeçmiş veritabanına bağlanın** - Özel bir `@tool`
- **Farklı modeller deneyin** - `gpt-4.1` ile karşılaştırın `gpt-4.1-mini` çıktı kalitesini ve gecikmeyi
- **Foundry ile değerlendirin** - Uyum raporlarını altın veri kümesine göre puanlamak için Değerlendirmeler özelliğini kullanın

### B Yolu kullanıcıları için: Bulut dağıtımına geçin

Buluta dağıtmaya hazır olduğunuzda:
1. Bir Azure aboneliği alın ([azure.microsoft.com/ücretsiz](https://azure.microsoft.com/free/))
2. Tamamlayın [Lab 01, Modül 01'i](../../lab01-single-agent/docs/01-setup.md) (proje oluşturma, model dağıtma, RBAC atama)
3. Güncelleyin `.env` Foundry proje uç noktası ve model dağıtım adıyla
4. Şuradan devam edin: [Modül 06 - Foundry'ye dağıtım](06-deploy-to-foundry.md)

---

## Kaynakları temizleme (isteğe bağlı)

Bu atölye çalışması sırasında oluşturulan Azure kaynaklarını kaldırmak isterseniz:

### 1. seçenek: Kaynak grubunu silin (her şeyi kaldırır)

```powershell
az group delete --name rg-hosted-agents-workshop --yes --no-wait
```

### 2. seçenek: Yalnızca barındırılan ajanı silin

1. Şurayı açın: [ai.azure.com](https://ai.azure.com) → projeniz → **Oluştur** → **Ajanlar**.
2. Şunu bulun: **PersonalCareerCopilot** → tıklayın: **Sil**.

### 3. seçenek: Model dağıtımını silin

1. Foundry kenar çubuğunda projenizi genişletin → **Modeller**.
2. Model dağıtımına sağ tıklayın → **Sil**.

> **Maliyet notu:** Barındırılan ajanlar yalnızca çalışırken maliyete neden olur. Ajanı durdurur veya silerseniz devam eden bir ücret alınmaz. Model dağıtımı, ayrılmış kapasite için düşük bir ücrete neden olabilir; işiniz bittiyse dağıtımı silin.

---

**Önceki:** [08 - Sorun Giderme](08-troubleshooting.md) · **Ana Sayfa:** [Lab 02 README](../README.md) · [Atölye Çalışması Ana Sayfası](../../../README.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Feragatname**:
Bu belge, AI çeviri hizmeti [Co-op Translator](https://github.com/Azure/co-op-translator) kullanılarak çevrilmiştir. Doğruluk için çaba sarf etsek de, otomatik çevirilerin hata veya yanlışlık içerebileceğini lütfen unutmayınız. Orijinal belge, kendi dilinde yetkili kaynak olarak kabul edilmelidir. Kritik bilgiler için profesyonel insan çevirisi önerilir. Bu çevirinin kullanımı sonucu ortaya çıkabilecek yanlış anlamalardan veya yanlış yorumlamalardan sorumlu değiliz.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->