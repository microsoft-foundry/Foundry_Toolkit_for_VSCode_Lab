# PersonalCareerCopilot - Hodnotitel shody životopisu s pracovním místem

Aplikace s více agenty zaměřená na pracovní postup, která hodnotí, jak dobře životopis odpovídá popisu práce, a následně generuje personalizovaný plán učení pro odstranění mezer.

---

## Agenti

| Agent | Role | Nástroje |
|-------|------|-------|
| **ResumeParser** | Extrahuje strukturované dovednosti, zkušenosti, certifikace z textu životopisu | - |
| **JobDescriptionAgent** | Extrahuje potřebné/preferované dovednosti, zkušenosti, certifikace z popisu práce | - |
| **MatchingAgent** | Porovnává profil vs požadavky → skóre shody (0-100) + shodné/chybějící dovednosti | - |
| **GapAnalyzer** | Tvoří personalizovaný plán učení s Microsoft Learn zdroji | `search_microsoft_learn_for_plan` (MCP) |

## Pracovní postup

```mermaid
flowchart LR
    UserInput["User Input: Resume + Job Description"] --> ResumeParser
    ResumeParser -- "parsed resume + JD relay" --> JobDescriptionAgent
    JobDescriptionAgent -- "JD requirements + resume relay" --> MatchingAgent
    MatchingAgent -- "fit report + gaps" --> GapAnalyzerMCP["Gap Analyzer +\nMicrosoft Learn MCP"]
    GapAnalyzerMCP --> FinalOutput["Final Output:\nFit Score + Roadmap"]
```

---

## Rychlý start

### 1. Nastavení prostředí

Tato složka je referenční implementací základní kostry Lab 02 založené na pracovním postupu. Její `main.py` využívá existující bloky promptů plus `WorkflowBuilder` k propojení čtyř agentů.

```powershell
cd workshop\lab02-multi-agent\PersonalCareerCopilot
python -m venv .venv
.\.venv\Scripts\Activate.ps1          # Windows PowerShell
# source .venv/bin/activate            # macOS / Linux
pip install -r requirements.txt
```

### 2. Konfigurace přihlašovacích údajů

Vytvořte v této složce soubor `.env`:

```powershell
copy .env .env.bak 2>$null; echo $null > .env
```

Upravte `.env`:

```env
FOUNDRY_PROJECT_ENDPOINT=https://<your-account>.services.ai.azure.com/api/projects/<your-project>
AZURE_AI_MODEL_DEPLOYMENT_NAME=gpt-4.1-mini
```

| Hodnota | Kde ji najít |
|-------|------------------|
| `FOUNDRY_PROJECT_ENDPOINT` | Postranní panel Foundry Toolkit → pravý klik na projekt → **Kopírovat koncový bod projektu** |
| `AZURE_AI_MODEL_DEPLOYMENT_NAME` | Postranní panel Foundry → rozbalte projekt → **Modely + koncové body** → název nasazení |

### 3. Spuštění lokálně

```powershell
python -m debugpy --listen 127.0.0.1:5679 main.py --port 8088
```

Nebo použijte VS Code úlohu: `Ctrl+Shift+P` → **Úlohy: Spustit úlohu** → **Spustit lokální HTTP server agenta**.

Pro ladění s F5 použijte **Ladit lokální HTTP server agenta**.

### 4. Testování s Agent Inspector

Otevřete Agent Inspector: `Ctrl+Shift+P` → **Foundry Toolkit: Otevřít Agent Inspector**.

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

**Očekáváno:** Skóre shody (0-100), shodné/chybějící dovednosti a personalizovaný plán učení s odkazy na Microsoft Learn.

### 5. Nasazení do Foundry

`Ctrl+Shift+P` → **Foundry Toolkit: Nasadit hostovaného agenta** → vyberte váš projekt → potvrďte.

---

## Struktura projektu

```
PersonalCareerCopilot/
├── .env                ← Your credentials (git-ignored)
├── agent.yaml          ← Hosted agent definition (name, resources, env vars)
├── Dockerfile          ← Container image for Foundry deployment
├── main.py             ← 4-agent workflow (instructions, MCP tool, WorkflowBuilder)
└── requirements.txt    ← Python dependencies
```

## Klíčové soubory

### `agent.yaml`

Definuje hostovaného agenta pro službu Foundry Agent Service:
- `kind: hosted` - běží jako spravovaný kontejner
- `protocols` - protokol `responses` s `version: 2.0.0`, vystavuje HTTP koncový bod `/responses`
- `environment_variables` - zde je deklarován `AZURE_AI_MODEL_DEPLOYMENT_NAME`; `FOUNDRY_PROJECT_ENDPOINT` je automaticky injektován při nasazení

### `main.py`

Obsahuje:
- **Instrukce pro agenty** - čtyři konstanty `*_INSTRUCTIONS`, jedna pro každého agenta
- **Nástroj MCP** - `search_microsoft_learn_for_plan()` volá `https://learn.microsoft.com/api/mcp` přes Streamable HTTP
- **Vytvoření agentů** - čtyři instance `Agent()` + `AgentExecutor()` sdílející jeden `FoundryChatClient`
- **Graf pracovního postupu** - `WorkflowBuilder` proplétá agenty jako sekvenční pipeline: ResumeParser → JD Agent → MatchingAgent → GapAnalyzer
- **Spuštění serveru** - `ResponsesHostServer` běží na portu 8088

### `requirements.txt`

| Balíček | Účel |
|---------|----------|
| `agent-framework-foundry` | Jádro běhového prostředí: `Agent`, `AgentExecutor`, `WorkflowBuilder`, `@tool`, `FoundryChatClient` |
| `agent-framework-foundry-hosting` | Integrace s hostingem Foundry + `ResponsesHostServer` |
| `mcp<2,>=1.24.0` | MCP klient pro GapAnalyzer (`streamable_http_client`) |
| `debugpy` | Ladění Pythonu (F5 ve VS Code) |

---

## Řešení problémů

| Problém | Řešení |
|-------|-----|
| `KeyError: 'FOUNDRY_PROJECT_ENDPOINT'` nebo `KeyError: 'AZURE_AI_MODEL_DEPLOYMENT_NAME'` | Vytvořte `.env` s nastavenými oběma `FOUNDRY_PROJECT_ENDPOINT` a `AZURE_AI_MODEL_DEPLOYMENT_NAME` |
| `ModuleNotFoundError: No module named 'agent_framework'` | Aktivujte venv a spusťte `pip install -r requirements.txt` |
| Žádné odkazy Microsoft Learn ve výstupu | Zkontrolujte připojení k internetu k `https://learn.microsoft.com/api/mcp` |
| Pouze 1 karta mezery (oříznutá) | Ověřte, že `GAP_ANALYZER_INSTRUCTIONS` obsahuje blok `CRITICAL:` |
| Port 8088 je obsazen | Zastavte jiné servery: `netstat -ano \| findstr :8088` |

Pro podrobné řešení problémů viz [Modul 8 - Řešení problémů](../docs/08-troubleshooting.md).

---

**Úplný průvodce:** [Lab 02 Docs](../docs/README.md) · **Zpět na:** [Lab 02 README](../README.md) · [Domů workshopu](../../../README.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Prohlášení o omezení odpovědnosti**:
Tento dokument byl přeložen pomocí AI překladatelské služby [Co-op Translator](https://github.com/Azure/co-op-translator). Přestože usilujeme o co největší přesnost, mějte prosím na paměti, že automatizované překlady mohou obsahovat chyby nebo nepřesnosti. Originální dokument v jeho mateřském jazyce by měl být považován za autoritativní zdroj. Pro kritické informace se doporučuje profesionální lidský překlad. Nejsme odpovědní za jakékoli nedorozumění nebo nesprávné interpretace vzniklé použitím tohoto překladu.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->