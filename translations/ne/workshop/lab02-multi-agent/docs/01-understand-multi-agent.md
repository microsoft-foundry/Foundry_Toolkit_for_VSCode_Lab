# मोड्युल १ - संरचना बुझ्नुहोस्

⏱️ ~५ मिनेट

कुनै पनि कोड लेख्नुअघि, तपाईंले के बनाउँदै हुनुहुन्छ र यो कसरी काम गर्छ भन्नेबारे छोटो जानकारी यहाँ छ।

---

## तपाईं के बनाउँदै हुनुहुन्छ

तपाईंले एउटा **बायोडाटा** र एउटा **रोजगार विवरण**. कार्यप्रवाहले यी नतिजा दिन्छ:

- मिलान स्कोर (विवरणसहित ०–१००)
- सीप र प्रमाणपत्रका कमीहरूको सूची
- प्रत्येक कमीका लागि Microsoft Learn का लिङ्कसहित व्यक्तिगत सिकाइ मार्गचित्र

---

## चार एजेन्टहरू

एकै एजेन्टले सबै काम एकैपटक पार्स, स्कोर र योजना बनाउन खोज्दा प्रायः हतारमा र सतही नतिजा दिन्छ। कामलाई चार विशेष एजेन्टमा बाँड्दा राम्रो नतिजा प्राप्त हुन्छ:

| एजेन्ट | यसले के गर्छ |
|-------|-------------|
| **ResumeParser** | बायोडाटा पार्स गर्छ; JD लाई जस्ताको तस्तै प्रतिलिपि गरेर `[JOB DESCRIPTION PASS-THROUGH]` पछिल्ला एजेन्टहरूका लागि |
| **JobDescriptionAgent** | पास-थ्रुबाट JD का आवश्यकताहरू निकाल्छ; `[PARSED RESUME]` अगाडि पठाउँछ `[PARSED RESUME PASS-THROUGH]` |
| **MatchingAgent** | दुवै लेबल गरिएका खण्डहरूको तुलना गर्छ; ०–१०० को मिलान स्कोर र कमीहरूको सूची तयार गर्छ |
| **GapAnalyzer** | सिकाइ मार्गचित्र बनाउँछ; प्रत्येक कमीका लागि Microsoft Learn मा खोजी गर्छ |

---

## अर्केस्ट्रेसन ग्राफ

कार्यप्रवाह एउटा **क्रमिक पाइपलाइन** हो - प्रत्येक एजेन्टले आफ्नो आउटपुट अर्को एजेन्टलाई दिन्छ:

```mermaid
flowchart LR
    A["User Input"] --> B["Resume Parser"]
    B -- "parsed resume + JD relay" --> C["Job Description Agent"]
    C -- "JD requirements + resume relay" --> D["Matching Agent"]
    D -- "fit report + gaps" --> E["Gap Analyzer + MCP"]
    E --> F["Final Output"]

    style A fill:#4A90D9,color:#fff
    style B fill:#7B68EE,color:#fff
    style C fill:#7B68EE,color:#fff
    style D fill:#E67E22,color:#fff
    style E fill:#27AE60,color:#fff
    style F fill:#4A90D9,color:#fff
```

1. **ResumeParser** प्रयोगकर्ताको इनपुट प्राप्त गर्छ, बायोडाटा पार्स गर्छ र JD लाई प्रतिलिपि गर्छ `[JOB DESCRIPTION PASS-THROUGH]`.
2. **JD Agent** संरचित आवश्यकताहरू निकाल्छ र `[PARSED RESUME PASS-THROUGH]` अगाडि पठाउँछ।
3. **MatchingAgent** दुवै खण्डको तुलना गरी मिलान स्कोर र कमीहरूको सूची तयार गर्छ।
4. **GapAnalyzer** मार्गचित्र तयार गर्छ र प्रत्येक कमीका लागि Microsoft Learn MCP उपकरण चलाउँछ।

---

## यो कोडसँग कसरी मेल खान्छ

मा `main.py`तपाईंले यो ग्राफलाई यसरी वर्णन गर्नुहुन्छ `WorkflowBuilder`:

```python
workflow_agent = (
    WorkflowBuilder(
        start_executor=resume_executor,       # first agent to receive user input
        output_executors=[gap_executor],      # last agent - its output is the response
    )
    .add_edge(resume_executor, jd_executor)       # ResumeParser → JD Agent
    .add_edge(jd_executor, matching_executor)     # JD Agent → MatchingAgent
    .add_edge(matching_executor, gap_executor)    # MatchingAgent → GapAnalyzer
    .build()
    .as_agent()
)
```

प्रत्येक `Agent` लाई एउटा भित्र राखिएको हुन्छ `AgentExecutor`. `add_edge()` कलहरूले कडाइका साथ क्रमिक पाइपलाइन परिभाषित गर्छन् - प्रत्येक एजेन्टले आफ्नो ठीक अघिल्लो एजेन्टको आउटपुट मात्र प्राप्त गर्छ।

> `context_mode="last_agent"` यसको अर्थ प्रत्येक एक्जिक्युटरले आफ्नो ठीक अघिल्लो एजेन्टको आउटपुट मात्र देख्छ। ResumeParser र JD Agent ले लेबल गरिएका खण्डहरूमा डेटा अगाडि पठाउँछन्, ताकि पछिका प्रत्येक एजेन्टसँग आवश्यक सबै कुरा होस्।

---

## MCP उपकरण

GapAnalyzer सँग एउटा उपकरण छ: `search_microsoft_learn_for_plan`यो यसमा जडान हुन्छ `https://learn.microsoft.com/api/mcp` र प्रत्येक सीपको कमीका लागि Microsoft Learn का वास्तविक लिङ्कहरू फर्काउँछ।

उपकरण चल्दा यी लगहरू देख्नुहुनेछ - यी सबै अपेक्षित हुन्:

```
GET  https://learn.microsoft.com/api/mcp → 405   ← connection probe, normal
POST https://learn.microsoft.com/api/mcp → 200   ← actual tool call
DELETE https://learn.microsoft.com/api/mcp → 405 ← cleanup probe, normal
```

चिन्ता गर्नुपर्ने कुरा केवल तब हो, यदि `POST` ले त्रुटि फर्काउँछ।

---

**अघөх:** [०० - पूर्वआवश्यकताहरू](00-prerequisites.md) · **अर्को:** [०२ - परियोजनाको प्रारम्भिक संरचना तयार गर्नुहोस् →](02-scaffold-multi-agent.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**अस्वीकरण**:
यो दस्तावेज़ AI अनुवाद सेवा [Co-op Translator](https://github.com/Azure/co-op-translator) प्रयोग गरेर अनुवाद गरिएको हो। हामी सही हुन प्रयास गर्छौं, तर कृपया जानकार हुनुस् कि स्वचालित अनुवादमा त्रुटिहरू वा अशुद्धताहरू हुन सक्छन्। मूल दस्तावेज़ यसको मूल भाषामा आधिकारिक स्रोत मानिनुपर्छ। महत्वपूर्ण जानकारीका लागि व्यावसायिक मानव अनुवाद सिफारिस गरिन्छ। यस अनुवादको प्रयोगबाट उत्पन्न कुनै पनि गलत बुझाइ वा त्रुटिको लागि हामी जिम्मेवार छैनौं।
<!-- CO-OP TRANSLATOR DISCLAIMER END -->