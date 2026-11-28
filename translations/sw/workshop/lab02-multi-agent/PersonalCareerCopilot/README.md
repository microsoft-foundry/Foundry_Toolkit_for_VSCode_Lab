# PersonalCareerCopilot - Mhadhari wa Ulinganifu wa CV kwa Kazi

Programu ya wakala wengi inayolenga mtiririko wa kazi inayotathmini jinsi CV inavyolingana na maelezo ya kazi, kisha huunda ramani ya kujifunza iliyobinafsishwa ili kufunika mapungufu.

---

## Wakala

| Wakala | Kazi | Zana |
|-------|------|-------|
| **ResumeParser** | Hutambua ujuzi uliopangwa, uzoefu, vyeti kutoka kwa maandishi ya CV | - |
| **JobDescriptionAgent** | Hutambua ujuzi unaohitajika/unaopendelea, uzoefu, vyeti kutoka kwa maelezo ya kazi | - |
| **MatchingAgent** | Hulinganisha wasifu dhidi ya mahitaji → alama ya ulinganifu (0-100) + ujuzi uliolingana/ushapotea | - |
| **GapAnalyzer** | Huunda ramani ya kujifunza iliyobinafsishwa kwa kutumia rasilimali za Microsoft Learn | `search_microsoft_learn_for_plan` (MCP) |

## Mtiririko wa Kazi

```mermaid
flowchart LR
    UserInput["User Input: Resume + Job Description"] --> ResumeParser
    ResumeParser -- "parsed resume + JD relay" --> JobDescriptionAgent
    JobDescriptionAgent -- "JD requirements + resume relay" --> MatchingAgent
    MatchingAgent -- "fit report + gaps" --> GapAnalyzerMCP["Gap Analyzer +\nMicrosoft Learn MCP"]
    GapAnalyzerMCP --> FinalOutput["Final Output:\nFit Score + Roadmap"]
```

---

## Mwanzo wa Haraka

### 1. Tengeneza mazingira

Folda hii ni utekelezaji wa marejeleo wa fremu ya Lab 02 inayotegemea mtiririko wa kazi. `main.py` yake hutumia vizuizi vya maelekezo vilivyopo pamoja na `WorkflowBuilder` kuunganisha wakala wanne pamoja.

```powershell
cd workshop\lab02-multi-agent\PersonalCareerCopilot
python -m venv .venv
.\.venv\Scripts\Activate.ps1          # Windows PowerShell
# source .venv/bin/activate            # macOS / Linux
pip install -r requirements.txt
```

### 2. Sanidi vyeti

Tengeneza faili `.env` katika folda hii:

```powershell
copy .env .env.bak 2>$null; echo $null > .env
```

Hariri `.env`:

```env
FOUNDRY_PROJECT_ENDPOINT=https://<your-account>.services.ai.azure.com/api/projects/<your-project>
AZURE_AI_MODEL_DEPLOYMENT_NAME=gpt-4.1-mini
```

| Thamani | Wapi pa kuipata |
|-------|------------------|
| `FOUNDRY_PROJECT_ENDPOINT` | Upau wa zana wa Foundry → bofya kulia mradi wako → **Nakili Mwisho wa Mradi** |
| `AZURE_AI_MODEL_DEPLOYMENT_NAME` | Upau wa Foundry → panua mradi → **Mifano + vitongoji** → jina la uenezaji |

### 3. Endesha kwa ndani (local)

```powershell
python -m debugpy --listen 127.0.0.1:5679 main.py --port 8088
```

Au tumia kazi ya VS Code: `Ctrl+Shift+P` → **Kazi: Run Task** → **Endesha Server ya Wakala ya HTTP**.

Kwa urekebishaji wa F5, tumia **Rekebisha Mwakala wa HTTP Lokal**.

### 4. Jaribu kwa Inspekta Wakala

Fungua Inspekta Wakala: `Ctrl+Shift+P` → **Foundry Toolkit: Fungua Inspekta Wakala**.

Bandika maelekezo yafuatayo ya majaribio:

```
Resume:
Jane Doe
Senior Software Engineer with 5 years of experience in Python, Django, and AWS.
Built microservices handling 10K+ requests/second. Led a team of 4 developers.
Certifications: AWS Solutions Architect Associate.
Education: B.S. Computer Science, State University.

Job Description:
Senior Cloud Engineer at Contoso Ltd.
Required: Python, Azure, Kubernetes, Terraform, CI/CD pipelines.
Preferred: Go, monitoring (Prometheus/Grafana), cost optimization.
Experience: 5+ years in cloud infrastructure.
Certifications: Azure Solutions Architect Expert preferred.
```

**Kinachotarajiwa:** Alama ya ulinganifu (0-100), ujuzi uliofanana/ushapotea, na ramani ya kujifunza iliyobinafsishwa yenye URL za Microsoft Learn.

### 5. Sambaza kwa Foundry

`Ctrl+Shift+P` → **Foundry Toolkit: Sambaza Wakala Aliyesimamiwa** → chagua mradi wako → thibitisha.

---

## Muundo wa Mradi

```
PersonalCareerCopilot/
├── .env                ← Your credentials (git-ignored)
├── agent.yaml          ← Hosted agent definition (name, resources, env vars)
├── Dockerfile          ← Container image for Foundry deployment
├── main.py             ← 4-agent workflow (instructions, MCP tool, WorkflowBuilder)
└── requirements.txt    ← Python dependencies
```

## Faili Muhimu

### `agent.yaml`

Hufafanua mwakala aliyosimamiwa kwa Huduma ya Wakala ya Foundry:
- `kind: hosted` - inaendesha kama chombo kinachosimamiwa
- `protocols` - itifaki ya `responses` na `version: 2.0.0`, inaonyesha kiungo cha HTTP cha `/responses`
- `environment_variables` - `AZURE_AI_MODEL_DEPLOYMENT_NAME` huainishwa hapa; `FOUNDRY_PROJECT_ENDPOINT` huingizwa moja kwa moja wakati wa usambazaji

### `main.py`

Ina:
- **Maelekezo ya wakala** - constants nne za `*_INSTRUCTIONS`, moja kwa kila wakala
- **Zana ya MCP** - `search_microsoft_learn_for_plan()` huita `https://learn.microsoft.com/api/mcp` kupitia HTTP inayoweza kupelekwa
- **Uundaji wa wakala** - wawakala wanne wa aina `Agent()` + `AgentExecutor()` wakishiriki mmoja `FoundryChatClient`
- **Mchoro wa mtiririko wa kazi** - `WorkflowBuilder` unaunganisha wakala kama mfululizo wa mtiririko: ResumeParser → JD Agent → MatchingAgent → GapAnalyzer
- **Kuanza server** - `ResponsesHostServer` inaendesha kwa bandari 8088

### `requirements.txt`

| Paketi | Kusudi |
|---------|----------|
| `agent-framework-foundry` | Msingi wa utekelezaji: `Agent`, `AgentExecutor`, `WorkflowBuilder`, `@tool`, `FoundryChatClient` |
| `agent-framework-foundry-hosting` | `ResponsesHostServer` + Muungano wa upangaji wa Foundry |
| `mcp<2,>=1.24.0` | Mteja wa MCP kwa GapAnalyzer (`streamable_http_client`) |
| `debugpy` | Urekebishaji wa Python (F5 katika VS Code) |

---

## Utatuzi wa Matatizo

| Tatizo | Suluhisho |
|-------|-----|
| `KeyError: 'FOUNDRY_PROJECT_ENDPOINT'` au `KeyError: 'AZURE_AI_MODEL_DEPLOYMENT_NAME'` | Tengeneza `.env` yenye uwekaji wa `FOUNDRY_PROJECT_ENDPOINT` na `AZURE_AI_MODEL_DEPLOYMENT_NAME` wote wawili |
| `ModuleNotFoundError: No module named 'agent_framework'` | Washa venv na endesha `pip install -r requirements.txt` |
| Hakuna URL za Microsoft Learn katika matokeo | Hakiki muunganisho wa intaneti kwa `https://learn.microsoft.com/api/mcp` |
| Kadi ya pengo 1 tu (imekatizwa) | Hakiki kuwa `GAP_ANALYZER_INSTRUCTIONS` ina kipengele cha `CRITICAL:` |
| Bandari 8088 inatumika | Zima server zingine: `netstat -ano \| findstr :8088` |

Kwa utatuzi wa kina, angalia [Module 8 - Troubleshooting](../docs/08-troubleshooting.md).

---

**Mwongozo kamili:** [Lab 02 Docs](../docs/README.md) · **Rudi kwa:** [Lab 02 README](../README.md) · [Nyumbani kwa Warsha](../../../README.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Kionyozo**:
Hati hii imetafsiriwa kwa kutumia huduma ya tafsiri ya AI [Co-op Translator](https://github.com/Azure/co-op-translator). Ingawa tunajitahidi kupata usahihi, tafadhali fahamu kwamba tafsiri za kiotomatiki zinaweza kuwa na makosa au upungufu wa usahihi. Hati ya asili katika lugha yake halisi inapaswa kuchukuliwa kama chanzo cha mamlaka. Kwa taarifa muhimu, tafsiri ya kitaalamu inayofanywa na binadamu inapendekezwa. Hatutojibu kwa kuelewa vibaya au tafsiri potofu zinazotokea kutokana na matumizi ya tafsiri hii.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->