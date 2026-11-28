# PersonalCareerCopilot - Önéletrajz → Állásalkalmasság értékelő

Egy munkafolyamat-központú többügynökös alkalmazás, amely értékeli, mennyire egyezik egy önéletrajz egy álláshirdetéssel, majd személyre szabott tanulási tervet generál a hiányosságok pótlására.

---

## Ügynökök

| Ügynök | Szerep | Eszközök |
|-------|------|-------|
| **ResumeParser** | Strukturált képességek, tapasztalat, tanúsítványok kinyerése az önéletrajz szövegéből | - |
| **JobDescriptionAgent** | Követelt/preferált képességek, tapasztalatok, tanúsítványok kinyerése az álláshirdetésből | - |
| **MatchingAgent** | Profil összehasonlítása a követelményekkel → illeszkedési pontszám (0-100) + egyező/hiányzó képességek | - |
| **GapAnalyzer** | Személyre szabott tanulási terv készítése Microsoft Learn erőforrásokkal | `search_microsoft_learn_for_plan` (MCP) |

## Munkafolyamat

```mermaid
flowchart LR
    UserInput["User Input: Resume + Job Description"] --> ResumeParser
    ResumeParser -- "parsed resume + JD relay" --> JobDescriptionAgent
    JobDescriptionAgent -- "JD requirements + resume relay" --> MatchingAgent
    MatchingAgent -- "fit report + gaps" --> GapAnalyzerMCP["Gap Analyzer +\nMicrosoft Learn MCP"]
    GapAnalyzerMCP --> FinalOutput["Final Output:\nFit Score + Roadmap"]
```

---

## Gyors kezdés

### 1. Környezet beállítása

Ez a mappa a munkafolyamat-alapú Lab 02 sablon referencia megvalósítása. Az `main.py` a meglévő prompt blokkokat és az `WorkflowBuilder` használja a négy ügynök összekapcsolására.

```powershell
cd workshop\lab02-multi-agent\PersonalCareerCopilot
python -m venv .venv
.\.venv\Scripts\Activate.ps1          # Windows PowerShell
# source .venv/bin/activate            # macOS / Linux
pip install -r requirements.txt
```

### 2. Hitelesítő adatok konfigurálása

Hozz létre egy `.env` fájlt ebben a mappában:

```powershell
copy .env .env.bak 2>$null; echo $null > .env
```

Szerkeszd a `.env` fájlt:

```env
FOUNDRY_PROJECT_ENDPOINT=https://<your-account>.services.ai.azure.com/api/projects/<your-project>
AZURE_AI_MODEL_DEPLOYMENT_NAME=gpt-4.1-mini
```

| Érték | Hol található |
|-------|------------------|
| `FOUNDRY_PROJECT_ENDPOINT` | Foundry Toolkit oldalsáv → jobb klikk a projektre → **Projekt végpont másolása** |
| `AZURE_AI_MODEL_DEPLOYMENT_NAME` | Foundry oldalsáv → projekt kibontása → **Modellek + végpontok** → telepítés neve |

### 3. Futattás helyben

```powershell
python -m debugpy --listen 127.0.0.1:5679 main.py --port 8088
```

Vagy használd a VS Code feladatot: `Ctrl+Shift+P` → **Feladatok: Feladat futtatása** → **Agent HTTP kiszolgáló futtatása**.

Hibakereséshez F5-tel használd a **Debug Local Agent HTTP Server** opciót.

### 4. Tesztelés Agent Inspectorral

Nyisd meg az Agent Inspectort: `Ctrl+Shift+P` → **Foundry Toolkit: Agent Inspector megnyitása**.

Illeszd be ezt a teszt promptot:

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

**Elvárt:** Illeszkedési pontszám (0-100), egyező/hiányzó képességek, valamint személyre szabott tanulási terv Microsoft Learn URL-ekkel.

### 5. Telepítés Foundry-ba

`Ctrl+Shift+P` → **Foundry Toolkit: Hostolt ügynök telepítése** → válaszd ki a projekted → erősítsd meg.

---

## Projekt struktúra

```
PersonalCareerCopilot/
├── .env                ← Your credentials (git-ignored)
├── agent.yaml          ← Hosted agent definition (name, resources, env vars)
├── Dockerfile          ← Container image for Foundry deployment
├── main.py             ← 4-agent workflow (instructions, MCP tool, WorkflowBuilder)
└── requirements.txt    ← Python dependencies
```

## Fontos fájlok

### `agent.yaml`

Meghatározza a hostolt ügynököt a Foundry Agent Service szolgáltatáshoz:
- `kind: hosted` - menedzselt konténerként fut
- `protocols` - `responses` protokoll `version: 2.0.0`-dal, kiteszi a `/responses` HTTP végpontot
- `environment_variables` - itt kerül deklarálásra a `AZURE_AI_MODEL_DEPLOYMENT_NAME`; a `FOUNDRY_PROJECT_ENDPOINT` automatikusan injektálódik telepítéskor

### `main.py`

Tartalma:
- **Ügynöki utasítások** - négy `*_INSTRUCTIONS` konstans, egy ügynökönként
- **MCP eszköz** - `search_microsoft_learn_for_plan()` hívja a `https://learn.microsoft.com/api/mcp`-t Streamable HTTP-n keresztül
- **Ügynök létrehozás** - négy `Agent()` + `AgentExecutor()` példány, melyek egy `FoundryChatClient`-t osztanak meg
- **Munkafolyamat gráf** - `WorkflowBuilder` szekvenciális csővezetékként kapcsolja az ügynököket: ResumeParser → JD Agent → MatchingAgent → GapAnalyzer
- **Szerver indítás** - `ResponsesHostServer` a 8088-as porton fut

### `requirements.txt`

| Csomag | Funkció |
|---------|----------|
| `agent-framework-foundry` | Alap futtatókörnyezet: `Agent`, `AgentExecutor`, `WorkflowBuilder`, `@tool`, `FoundryChatClient` |
| `agent-framework-foundry-hosting` | `ResponsesHostServer` + Foundry hoszt integráció |
| `mcp<2,>=1.24.0` | MCP kliens a GapAnalyzer számára (`streamable_http_client`) |
| `debugpy` | Python hibakeresés (F5 VS Code-ban) |

---

## Hibaelhárítás

| Probléma | Megoldás |
|-------|-----|
| `KeyError: 'FOUNDRY_PROJECT_ENDPOINT'` vagy `KeyError: 'AZURE_AI_MODEL_DEPLOYMENT_NAME'` | Hozd létre a `.env`-t mindkét `FOUNDRY_PROJECT_ENDPOINT` és `AZURE_AI_MODEL_DEPLOYMENT_NAME` beállítással |
| `ModuleNotFoundError: No module named 'agent_framework'` | Aktiváld a venv-t és futtasd a `pip install -r requirements.txt`-t |
| Microsoft Learn URL-ek hiányoznak a kimenetből | Ellenőrizd az `https://learn.microsoft.com/api/mcp` internetkapcsolatot |
| Csak 1 hiányosság kártya jelenik meg (levágva) | Ellenőrizd, hogy az `GAP_ANALYZER_INSTRUCTIONS` tartalmazza az `CRITICAL:` blokkot |
| A 8088-as port foglalt | Állítsd le a többi szervert: `netstat -ano \| findstr :8088` |

Részletes hibaelhárításhoz lásd [Module 8 - Troubleshooting](../docs/08-troubleshooting.md).

---

**Teljes bemutató:** [Lab 02 Docs](../docs/README.md) · **Vissza:** [Lab 02 README](../README.md) · [Workshop otthona](../../../README.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Jogi nyilatkozat**:
Ez a dokumentum az AI fordítási szolgáltatás, a [Co-op Translator](https://github.com/Azure/co-op-translator) segítségével készült. Bár az pontosságra törekszünk, kérjük, vegye figyelembe, hogy az automatikus fordítások hibákat vagy pontatlanságokat tartalmazhatnak. Az eredeti dokumentum az anyanyelvén tekintendő hiteles forrásnak. Fontos információk esetén professzionális emberi fordítást javasolunk. Nem vállalunk felelősséget semmilyen félreértésért vagy téves értelmezésért, amely ebből a fordításból ered.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->