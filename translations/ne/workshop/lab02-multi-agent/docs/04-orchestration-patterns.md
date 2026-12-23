# मोड्युल ४ - अर्केस्ट्रेसनका ढाँचाहरू

⏱️ ~१० मिनेट

यस मोड्युलमा, Resume Job Fit Evaluator मा प्रयोग गरिएका अर्केस्ट्रेसनका ढाँचाहरू अन्वेषण गर्नुहुन्छ र कार्यप्रवाह ग्राफलाई कसरी पढ्ने, परिमार्जन गर्ने र विस्तार गर्ने भनेर सिक्नुहुन्छ। डेटा प्रवाहका समस्याहरू डिबग गर्न र आफ्नै [बहु-एजेन्ट कार्यप्रवाहहरू](https://learn.microsoft.com/agent-framework/workflows/).

---

## ढाँचा १: क्रमिक शृङ्खला

कार्यप्रवाहको आधारभूत ढाँचा भनेको **क्रमिक शृङ्खला** हो—प्रत्येक एजेन्टको आउटपुट सीधै अर्को एजेन्टमा जान्छ।

```mermaid
flowchart LR
    RP[Resume Parser] --> JD[JD Agent]
    JD --> MA[Matching Agent]
    MA --> GA[Gap Analyzer]
```

कोडमा, प्रत्येक `add_edge()` कलले शृङ्खलामा एउटा चरण सिर्जना गर्छ:

```python
.add_edge(resume_executor, jd_executor)       # ResumeParser output → JD Agent
.add_edge(jd_executor, matching_executor)     # JD Agent output → MatchingAgent
.add_edge(matching_executor, gap_executor)    # MatchingAgent output → GapAnalyzer
```

> **फ्यान-आउटको सट्टा क्रमिक किन/फ्यान-इन?** `WorkflowBuilder` ले **OR-सेम्यान्टिक्स** आगमन किनाराहरूका लागि प्रयोग गर्छ: कुनै डाउनस्ट्रिम एक्जिक्युटर **कुनै पनि** अघिल्लो एक्जिक्युटर पूरा हुनासाथ चल्छ। यदि `matching_executor` मा दुईवटा आगमन किनाराहरू (दुवैबाट `resume_executor` र `jd_executor`)आएका भए, यो दुई पटक चल्थ्यो—ResumeParser पूरा हुँदा एक पटक र JD Agent पूरा हुँदा फेरि अर्को पटक—जसले GapAnalyzer लाई पनि दुई पटक चलाउँथ्यो र आउटपुट दोहोरिएर देखिन्थ्यो। क्रमिक पाइपलाइनले यो समस्या पूर्ण रूपमा टार्छ।

## ढाँचा २: सामग्री रिले

किनकि `context_mode="last_agent"` को अर्थ प्रत्येक एक्जिक्युटरले केवल आफ्नो **प्रत्यक्ष अघिल्लो एक्जिक्युटरको आउटपुट**, मात्र देख्छ, क्रमिक शृङ्खलाका एजेन्टहरूले डाउनस्ट्रिम एजेन्टहरूलाई चाहिने कुनै पनि डेटा स्पष्ट रूपमा अगाडि पठाउनुपर्छ।

यस कार्यप्रवाहमा:
- **ResumeParser** JD लाई जस्ताको तस्तै प्रतिलिपि गरेर `[JOB DESCRIPTION PASS-THROUGH]` (मा राख्छ, ताकि JD Agent ले त्यसलाई फेला पार्न सकोस्).
- **JD Agent** लाई जस्ताको तस्तै प्रतिलिपि गरेर `[PARSED RESUME]` मा राख्छ, `[PARSED RESUME PASS-THROUGH]` (ताकि MatchingAgent ले दुवै प्रोफाइल तुलना गर्न सकोस्).

```
ResumeParser output
└─ [PARSED RESUME]               ← extracted by JD Agent
└─ [JOB DESCRIPTION PASS-THROUGH] ← extracted by JD Agent

JD Agent output
└─ [JD REQUIREMENTS]             ← extracted by MatchingAgent
└─ [PARSED RESUME PASS-THROUGH]  ← extracted by MatchingAgent
```

प्रत्येक रिले खण्डलाई **जस्ताको तस्तै** प्रतिलिपि गर्नुपर्छ—त्यसको सारांश बनाउँदा वा आफ्नै शब्दमा लेख्दा त्यसमा निर्भर डाउनस्ट्रिम एजेन्ट बिग्रन्छ।

---

## पूरा ग्राफ

क्रमिक शृङ्खला र सामग्री रिलेका ढाँचाहरू संयोजन गर्दा पूरा कार्यप्रवाह बन्छ:

```mermaid
flowchart LR
    U[User Input] --> RP[Resume Parser]
    RP --> JD[JD Agent]
    JD --> MA[Matching Agent]
    MA --> GA[Gap Analyzer + MCP]
    GA --> O[Final Output]
```

एजेन्ट स्थानीय रूपमा चलिरहेको बेला Agent Inspector ले यही ग्राफ संरचना देखाउँछ। स्क्रिनसटहरूका लागि [मोड्युल ५ - स्थानीय रूपमा परीक्षण गर्नुहोस्](05-test-locally.md) हेर्नुहोस्।

---

## WorkflowBuilder कोड पढ्दै

कार्यप्रवाह ग्राफ `main()` फङ्सनमा [`PersonalCareerCopilot/main.py`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py)तीनवटा `add_edge()` कलहरूले क्रमिक पाइपलाइन बनाउँछन्:

| # | किनारा | प्रभाव |
|---|------|--------|
| 1 | `resume_executor → jd_executor` | JD Agent ले प्राप्त गर्छ `[PARSED RESUME]` + `[JOB DESCRIPTION PASS-THROUGH]` |
| 2 | `jd_executor → matching_executor` | MatchingAgent ले प्राप्त गर्छ `[JD REQUIREMENTS]` + `[PARSED RESUME PASS-THROUGH]` |
| 3 | `matching_executor → gap_executor` | GapAnalyzer ले फिट रिपोर्ट + अन्तरहरूको सूची प्राप्त गर्छ |

---

## ग्राफ परिमार्जन गर्दै

### नयाँ एजेन्ट थप्दै

पाँचौँ एजेन्ट थप्न (उदाहरणका लागि, **InterviewPrepAgent** लाई GapAnalyzer पछि):

1. एउटा `INTERVIEW_PREP_INSTRUCTIONS` कन्स्टेन्ट परिभाषित गर्नुहोस्।
2. सिर्जना गर्नुहोस् `Agent` + `AgentExecutor` अब्जेक्टहरू (अहिलेका चारवटा एजेन्टमा भएको उही ढाँचाअनुसार).
3. थप्नुहोस् `.add_edge(gap_executor, interview_exec)` मा `WorkflowBuilder`.
4. अपडेट गर्नुहोस् `output_executors=[interview_exec]`.

> **महत्त्वपूर्ण:** `start_executor` कच्चा प्रयोगकर्ता इनपुट प्राप्त गर्ने एक मात्र एजेन्ट हो। अन्य सबै एजेन्टहरूले आफ्नो अपस्ट्रिम किनाराबाट आउटपुट प्राप्त गर्छन्।

---

## ग्राफका सामान्य गल्तीहरू

| गल्ती | लक्षण | समाधान |
|---------|---------|-----|
| मा जाने किनारा छुटेको `output_executors` | एजेन्ट चल्छ तर आउटपुट खाली हुन्छ | देखि `start_executor` मा प्रत्येक एजेन्टसम्म पुग्ने बाटो छ भनी सुनिश्चित गर्नुहोस् `output_executors` |
| चक्रीय निर्भरता | अनन्त लूप वा टाइमआउट | कुनै पनि एजेन्टले अपस्ट्रिम एजेन्टमा प्रतिक्रिया नपठाउने कुरा जाँच्नुहोस् |
| एजेन्ट `output_executors` मा आगमन किनारा नभएको | खाली आउटपुट | कम्तीमा एउटा `add_edge(source, that_agent)` |
| धेरैवटा `output_executors` फ्यान-इन बिना | आउटपुटमा एउटा मात्र एजेन्टको प्रतिक्रिया हुन्छ | एकल आउटपुट एजेन्ट प्रयोग गरेर नतिजा संयोजन गर्नुहोस्, वा धेरैवटा आउटपुट स्वीकार गर्नुहोस् |
| छुटेको `start_executor` | `ValueError` बिल्डको समयमा | सधैँ निर्दिष्ट गर्नुहोस् `start_executor` मा `WorkflowBuilder()` |

---

## ग्राफ डिबग गर्दै

### Agent Inspector प्रयोग गर्दै

1. F5 थिचेर एजेन्ट स्थानीय रूपमा सुरु गर्नुहोस्।
2. Agent Inspector खोल्नुहोस् (`Ctrl+Shift+P` → **Foundry Toolkit: Agent Inspector खोल्नुहोस्**).
3. परीक्षण सन्देश पठाउनुहोस्।
4. Inspector को प्रतिक्रिया प्यानलमा, **स्ट्रिमिङ आउटपुट** खोज्नुहोस्—यसले प्रत्येक एजेन्टको योगदान क्रमअनुसार देखाउँछ।


### लगिङ प्रयोग गर्दै

लगिङ थप्नुहोस् `main.py` डेटा प्रवाह ट्रेस गर्न:

```python
import logging
logger = logging.getLogger("resume-job-fit")

# In main(), after building the workflow:
logger.info("Workflow graph built with edges: RP→JD, JD→MA, MA→GA")
```

सर्भर लगहरूले एजेन्ट कार्यान्वयनको क्रम र MCP टुल कलहरू देखाउँछन्:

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

### जाँचसूची

- [ ] तपाईं कार्यप्रवाहका दुईवटा अर्केस्ट्रेसन ढाँचाहरू पहिचान गर्न सक्नुहुन्छ: क्रमिक शृङ्खला र सामग्री रिले
- [ ] तपाईंलाई थाहा छ किन `context_mode="last_agent"` ले एजेन्टहरूबीच स्पष्ट डेटा रिले आवश्यक पार्छ
- [ ] तपाईं पढ्न सक्नुहुन्छ `WorkflowBuilder` कोड र प्रत्येक `add_edge()` कललाई दृश्य ग्राफसँग मिलाउन सक्नुहुन्छ
- [ ] पाइपलाइनको अन्त्यमा नयाँ एजेन्ट कसरी थप्ने भन्ने तपाईंलाई थाहा छ
- [ ] तपाईं ग्राफका सामान्य गल्तीहरू र तिनका लक्षणहरू पहिचान गर्न सक्नुहुन्छ

---

**अघिल्लो:** [०३ - एजेन्टहरू र वातावरण कन्फिगर गर्नुहोस्](03-configure-agents.md) · **अर्को:** [०५ - स्थानीय रूपमा परीक्षण गर्नुहोस् →](05-test-locally.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**अस्वीकरण**:
यो दस्तावेज़ AI अनुवाद सेवा [Co-op Translator](https://github.com/Azure/co-op-translator) प्रयोग गरेर अनुवाद गरिएको हो। हामी सही हुन प्रयास गर्छौं, तर कृपया जानकार हुनुस् कि स्वचालित अनुवादमा त्रुटिहरू वा अशुद्धताहरू हुन सक्छन्। मूल दस्तावेज़ यसको मूल भाषामा आधिकारिक स्रोत मानिनुपर्छ। महत्वपूर्ण जानकारीका लागि व्यावसायिक मानव अनुवाद सिफारिस गरिन्छ। यस अनुवादको प्रयोगबाट उत्पन्न कुनै पनि गलत बुझाइ वा त्रुटिको लागि हामी जिम्मेवार छैनौं।
<!-- CO-OP TRANSLATOR DISCLAIMER END -->