# PersonalCareerCopilot - Hodnotič zhody životopisu s pracovnou pozíciou

Viacagentová aplikácia orientovaná na pracovný tok, ktorá hodnotí, ako dobre životopis zodpovedá popisu práce, a následne generuje personalizovanú cestovnú mapu učenia na odstránenie medzier.

---

## Agenti

| Agent | Úloha | Nástroje |
|-------|------|-------|
| **ResumeParser** | Extrahuje štruktúrované zručnosti, skúsenosti, certifikáty z textu životopisu | - |
| **JobDescriptionAgent** | Extrahuje požadované/preferované zručnosti, skúsenosti, certifikáty z popisu práce | - |
| **MatchingAgent** | Porovná profil vs požiadavky → skóre zhody (0-100) + zhodné/chýbajúce zručnosti | - |
| **GapAnalyzer** | Vytvára personalizovanú cestovnú mapu učenia s Microsoft Learn zdrojmi | `search_microsoft_learn_for_plan` (MCP) |

## Pracovný tok

```mermaid
flowchart LR
    UserInput["User Input: Resume + Job Description"] --> ResumeParser
    ResumeParser -- "parsed resume + JD relay" --> JobDescriptionAgent
    JobDescriptionAgent -- "JD requirements + resume relay" --> MatchingAgent
    MatchingAgent -- "fit report + gaps" --> GapAnalyzerMCP["Gap Analyzer +\nMicrosoft Learn MCP"]
    GapAnalyzerMCP --> FinalOutput["Final Output:\nFit Score + Roadmap"]
```

---

## Rýchly štart

### 1. Nastavenie prostredia

Táto zložka je referenčná implementácia pre pracovný tok v Lab 02. Jej `main.py` používa existujúce prompt bloky plus `WorkflowBuilder` na prepojenie všetkých štyroch agentov.

```powershell
cd workshop\lab02-multi-agent\PersonalCareerCopilot
python -m venv .venv
.\.venv\Scripts\Activate.ps1          # Windows PowerShell
# source .venv/bin/activate            # macOS / Linux
pip install -r requirements.txt
```

### 2. Konfigurácia prihlasovacích údajov

Vytvorte `.env` súbor v tejto zložke:

```powershell
copy .env .env.bak 2>$null; echo $null > .env
```

Upravte `.env`:

```env
FOUNDRY_PROJECT_ENDPOINT=https://<your-account>.services.ai.azure.com/api/projects/<your-project>
AZURE_AI_MODEL_DEPLOYMENT_NAME=gpt-4.1-mini
```

| Hodnota | Kde ju nájsť |
|-------|------------------|
| `FOUNDRY_PROJECT_ENDPOINT` | Foundry Toolkit bočný panel → kliknite pravým tlačidlom na projekt → **Kopírovať endpoint projektu** |
| `AZURE_AI_MODEL_DEPLOYMENT_NAME` | Foundry bočný panel → rozbaľte projekt → **Modely + endpointy** → názov nasadenia |

### 3. Spustenie lokálne

```powershell
python -m debugpy --listen 127.0.0.1:5679 main.py --port 8088
```

Alebo použite VS Code úlohu: `Ctrl+Shift+P` → **Úlohy: Spustiť úlohu** → **Spustiť Agent HTTP Server**.

Pre ladenie stlačením F5 použite **Ladenie Lokálneho Agent HTTP Servera**.

### 4. Testovanie s Agent Inspector

Otvorte Agent Inspector: `Ctrl+Shift+P` → **Foundry Toolkit: Otvoriť Agent Inspector**.

Vložte tento testovací prompt:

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

**Očakávané:** Skóre zhody (0-100), zhodné/chýbajúce zručnosti a personalizovaná cesta učenia s Microsoft Learn URL.

### 5. Nasadenie do Foundry

`Ctrl+Shift+P` → **Foundry Toolkit: Nasadiť hostovaného agenta** → vyberte projekt → potvrďte.

---

## Štruktúra projektu

```
PersonalCareerCopilot/
├── .env                ← Your credentials (git-ignored)
├── agent.yaml          ← Hosted agent definition (name, resources, env vars)
├── Dockerfile          ← Container image for Foundry deployment
├── main.py             ← 4-agent workflow (instructions, MCP tool, WorkflowBuilder)
└── requirements.txt    ← Python dependencies
```

## Kľúčové súbory

### `agent.yaml`

Definuje hostovaného agenta pre Foundry Agent Service:
- `kind: hosted` - beží ako spravovaný kontajner
- `protocols` - `responses` protokol s `version: 2.0.0`, vystavuje `/responses` HTTP endpoint
- `environment_variables` - `AZURE_AI_MODEL_DEPLOYMENT_NAME` je deklarovaný tu; `FOUNDRY_PROJECT_ENDPOINT` je automaticky vložený pri nasadení

### `main.py`

Obsahuje:
- **Agent inštrukcie** - štyri `*_INSTRUCTIONS` konštanty, jedna pre každého agenta
- **MCP nástroj** - `search_microsoft_learn_for_plan()` volá `https://learn.microsoft.com/api/mcp` cez Streamable HTTP
- **Vytvorenie agenta** - štyri `Agent()` + `AgentExecutor()` inštancie používajúce jeden `FoundryChatClient`
- **Graf pracovného toku** - `WorkflowBuilder` prepája agentov v sekvenčnom lanku: ResumeParser → JD Agent → MatchingAgent → GapAnalyzer
- **Štart servera** - `ResponsesHostServer` beží na porte 8088

### `requirements.txt`

| Balík | Účel |
|---------|----------|
| `agent-framework-foundry` | Jadro runtime: `Agent`, `AgentExecutor`, `WorkflowBuilder`, `@tool`, `FoundryChatClient` |
| `agent-framework-foundry-hosting` | `ResponsesHostServer` + integrácia s Foundry hostingom |
| `mcp<2,>=1.24.0` | MCP klient pre GapAnalyzer (`streamable_http_client`) |
| `debugpy` | Python ladenie (F5 vo VS Code) |

---

## Riešenie problémov

| Problém | Riešenie |
|-------|-----|
| `KeyError: 'FOUNDRY_PROJECT_ENDPOINT'` alebo `KeyError: 'AZURE_AI_MODEL_DEPLOYMENT_NAME'` | Vytvorte `.env` s nastavenými `FOUNDRY_PROJECT_ENDPOINT` a `AZURE_AI_MODEL_DEPLOYMENT_NAME` |
| `ModuleNotFoundError: No module named 'agent_framework'` | Aktivujte venv a spustite `pip install -r requirements.txt` |
| Žiadne Microsoft Learn URL vo výstupe | Skontrolujte internetové pripojenie k `https://learn.microsoft.com/api/mcp` |
| Len jedna karta s medzerou (skrátená) | Overte, že `GAP_ANALYZER_INSTRUCTIONS` obsahuje blok `CRITICAL:` |
| Port 8088 je obsadený | Zastavte iné servery: `netstat -ano \| findstr :8088` |

Pre podrobné riešenie problémov pozrite [Modul 8 - Riešenie problémov](../docs/08-troubleshooting.md).

---

**Kompletný návod:** [Lab 02 Dokumentácia](../docs/README.md) · **Späť na:** [Lab 02 README](../README.md) · [Domov Workshopu](../../../README.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Vyhlásenie o zodpovednosti**:
Tento dokument bol preložený pomocou AI prekladateľskej služby [Co-op Translator](https://github.com/Azure/co-op-translator). Hoci sa snažíme o presnosť, vezmite prosím na vedomie, že automatické preklady môžu obsahovať chyby alebo nepresnosti. Pôvodný dokument v jeho natívnom jazyku by mal byť považovaný za autoritatívny zdroj. Pre kritické informácie sa odporúča profesionálny ľudský preklad. Nie sme zodpovední za žiadne nedorozumenia alebo nesprávne interpretácie vyplývajúce z použitia tohto prekladu.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->