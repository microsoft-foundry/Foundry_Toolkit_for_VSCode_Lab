# Modül 4 - Orkestrasyon Kalıpları

⏱️ ~10 dk

Bu modülde, Resume Job Fit Evaluator'da kullanılan orkestrasyon kalıplarını inceleyecek ve iş akışı grafiğini nasıl okuyacağınızı, değiştireceğinizi ve genişleteceğinizi öğreneceksiniz. Bu kalıpları anlamak, veri akışı sorunlarını ayıklamak ve kendi [çok etmenli iş akışlarınızı](https://learn.microsoft.com/agent-framework/workflows/).

---

## Kalıp 1: Sıralı zincir

İş akışındaki temel kalıp, bir **sıralı zincirdir** ; her etmenin çıktısı doğrudan bir sonrakine aktarılır.

```mermaid
flowchart LR
    RP[Resume Parser] --> JD[JD Agent]
    JD --> MA[Matching Agent]
    MA --> GA[Gap Analyzer]
```

Kodda, her `add_edge()` çağrısı zincirde bir adım oluşturur:

```python
.add_edge(resume_executor, jd_executor)       # ResumeParser output → JD Agent
.add_edge(jd_executor, matching_executor)     # JD Agent output → MatchingAgent
.add_edge(matching_executor, gap_executor)    # MatchingAgent output → GapAnalyzer
```

> **Neden sıralı, fan-out/fan-in değil??** `WorkflowBuilder` kullanır **VEYA semantiğini** gelen kenarlar için: aşağı akıştaki bir yürütücü, **herhangi bir** öncül tamamlanır tamamlanmaz çalışır. Eğer `matching_executor` iki gelen kenarı olsaydı (hem `resume_executor` hem de `jd_executor`)olacak şekilde, ResumeParser tamamlandığında bir kez, JD Agent tamamlandığında da bir kez çalışırdı; bu da GapAnalyzer'ın iki kez çalışmasına ve çıktının iki kez görünmesine yol açardı. Sıralı işlem hattı bu durumu tamamen önler.

## Kalıp 2: İçerik Aktarımı

Çünkü `context_mode="last_agent"` her yürütücünün yalnızca **doğrudan önceki yürütücünün çıktısını**, görmesini sağlar; bu nedenle sıralı zincirdeki etmenler, aşağı akıştaki etmenlerin ihtiyaç duyduğu verileri açıkça ileri aktarmalıdır.

Bu iş akışında:
- **ResumeParser** JD'yi olduğu gibi `[JOB DESCRIPTION PASS-THROUGH]` (içine kopyalar; böylece JD Agent onu bulabilir).
- **JD Agent** ise `[PARSED RESUME]` içine olduğu gibi kopyalar; böylece MatchingAgent iki profili de karşılaştırabilir `[PARSED RESUME PASS-THROUGH]` (içine).

```
ResumeParser output
└─ [PARSED RESUME]               ← extracted by JD Agent
└─ [JOB DESCRIPTION PASS-THROUGH] ← extracted by JD Agent

JD Agent output
└─ [JD REQUIREMENTS]             ← extracted by MatchingAgent
└─ [PARSED RESUME PASS-THROUGH]  ← extracted by MatchingAgent
```

Her aktarım bölümü **olduğu gibi** kopyalanmalıdır; özetlemek veya başka sözcüklerle ifade etmek, ona bağlı olan aşağı akış etmeninin çalışmasını bozar.

---

## Grafiğin tamamı

Sıralı zincir ve içerik aktarımı kalıplarını birleştirmek, iş akışının tamamını oluşturur:

```mermaid
flowchart LR
    U[User Input] --> RP[Resume Parser]
    RP --> JD[JD Agent]
    JD --> MA[Matching Agent]
    MA --> GA[Gap Analyzer + MCP]
    GA --> O[Final Output]
```

Etmen çalışırken Agent Inspector, aynı grafik yapısını yerel ortamda da gösterir. Ekran görüntüleri için [Modül 5 - Yerel Olarak Test Et](05-test-locally.md) bölümüne bakın.

---

## WorkflowBuilder kodunu okuma

İş akışı grafiği, `main()` içindeki [`PersonalCareerCopilot/main.py`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py)işlevinde oluşturulur. Üç `add_edge()` çağrısı, sıralı işlem hattını oluşturur:

| # | Kenar | Etkisi |
|---|------|--------|
| 1 | `resume_executor → jd_executor` | JD Agent şunu alır: `[PARSED RESUME]` + `[JOB DESCRIPTION PASS-THROUGH]` |
| 2 | `jd_executor → matching_executor` | MatchingAgent şunu alır: `[JD REQUIREMENTS]` + `[PARSED RESUME PASS-THROUGH]` |
| 3 | `matching_executor → gap_executor` | GapAnalyzer, uygunluk raporunu ve boşluk listesini alır |

---

## Grafiği değiştirme

### Yeni bir etmen ekleme

Beşinci bir etmen eklemek için (ör. bir **InterviewPrepAgent'i** GapAnalyzer'dan sonra eklemek için):

1. Bir `INTERVIEW_PREP_INSTRUCTIONS` sabiti tanımlayın.
2. Mevcut dört etmendekiyle `Agent` + `AgentExecutor` aynı kalıbı izleyen nesneler oluşturun (gibi).
3. ekleyin `.add_edge(gap_executor, interview_exec)` içine `WorkflowBuilder`.
4. güncelleyin `output_executors=[interview_exec]`.

> **Önemli:** `start_executor` ham kullanıcı girdisini alan tek etmendir. Diğer tüm etmenler, yukarı akıştaki kenarlarından gelen çıktıyı alır.

---

## Sık karşılaşılan grafik hataları

| Hata | Belirti | Düzeltme |
|---------|---------|-----|
| Şuna giden kenar eksik: `output_executors` | Etmen çalışıyor ancak çıktısı boş | Şundan `start_executor` içindeki her etmene giden bir yol bulunduğundan emin olun `output_executors` |
| Döngüsel bağımlılık | Sonsuz döngü veya zaman aşımı | Hiçbir etmenin yukarı akıştaki bir etmene geri besleme yapmadığını kontrol edin |
| İçindeki etmen `output_executors` gelen kenarı yok | Boş çıktı | En az bir tane ekleyin `add_edge(source, that_agent)` |
| Birden fazla `output_executors` fan-in olmadan | Çıktı yalnızca bir etmenin yanıtını içeriyor | Yanıtları bir araya getiren tek bir çıktı etmeni kullanın veya birden fazla çıktıyı kabul edin |
| Eksik `start_executor` | `ValueError` oluşturma sırasında | Her zaman belirtin `start_executor` içinde `WorkflowBuilder()` |

---

## Grafikte hata ayıklama

### Agent Inspector'ı kullanma

1. Etmeni F5 ile yerel olarak başlatın.
2. Agent Inspector'ı açın (`Ctrl+Shift+P` → **Foundry Toolkit: Agent Inspector'ı Aç**).
3. Bir test mesajı gönderin.
4. Inspector'ın yanıt panelinde **akış çıktısını** arayın; bu çıktı, her etmenin katkısını sırasıyla gösterir.


### Günlük kaydını kullanma

Veri akışını izlemek için `main.py` öğesine günlük kaydı ekleyin:

```python
import logging
logger = logging.getLogger("resume-job-fit")

# In main(), after building the workflow:
logger.info("Workflow graph built with edges: RP→JD, JD→MA, MA→GA")
```

Sunucu günlükleri, etmenlerin yürütülme sırasını ve MCP araç çağrılarını gösterir:

```
INFO:agent_framework:Executing agent: ResumeParser
INFO:agent_framework:Executing agent: JobDescriptionAgent
INFO:agent_framework:Executing agent: MatchingAgent
INFO:agent_framework:Executing agent: GapAnalyzer
INFO:agent_framework:Tool call: search_microsoft_learn_for_plan(skill="Kubernetes")
POST https://learn.microsoft.com/api/mcp → 200
INFO:agent_framework:Tool call: search_microsoft_learn_for_plan(skill="Terraform")
POST https://learn.microsoft.com/api/mcp → 200
```

---

### Kontrol noktası

- [ ] İş akışındaki iki orkestrasyon kalıbını belirleyebilirsiniz: sıralı zincir ve içerik aktarımı
- [ ] Neden `context_mode="last_agent"` etmenler arasında açık veri aktarımı gerektiğini anlıyorsunuz
- [ ] kodunu okuyabilir ve her `WorkflowBuilder` çağrısını görsel grafikteki karşılığıyla eşleştirebilirsiniz `add_edge()` kodunu
- [ ] İşlem hattının sonuna yeni bir etmen eklemeyi biliyorsunuz
- [ ] Sık karşılaşılan grafik hatalarını ve belirtilerini belirleyebilirsiniz

---

**Önceki:** [03 - Etmenleri ve Ortamı Yapılandırma](03-configure-agents.md) · **Sonraki:** [05 - Yerel Olarak Test Et →](05-test-locally.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Feragatname**:
Bu belge, AI çeviri hizmeti [Co-op Translator](https://github.com/Azure/co-op-translator) kullanılarak çevrilmiştir. Doğruluk için çaba sarf etsek de, otomatik çevirilerin hata veya yanlışlık içerebileceğini lütfen unutmayınız. Orijinal belge, kendi dilinde yetkili kaynak olarak kabul edilmelidir. Kritik bilgiler için profesyonel insan çevirisi önerilir. Bu çevirinin kullanımı sonucu ortaya çıkabilecek yanlış anlamalardan veya yanlış yorumlamalardan sorumlu değiliz.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->