# 2. modul – Többügynökös projekt vázlatának elkészítése

⏱️ ~5 perc

Ebben a modulban a [Foundry Toolkit for VS Code](https://aka.ms/foundrytk) segítségével **vázlatot készítesz egy többügynökös projekthez**. A varázsló generálja a `agent.yaml`, `main.py`, `Dockerfile`, `requirements.txt`, `.env` fájlokat, valamint a VS Code hibakeresési konfigurációt – így a 3. modulban a négyügynökös munkafolyamat összekapcsolására koncentrálhatsz.

> **Kulcsfogalom:** A vázlat egy működő stub egy ügynökkel. A helyőrző logikát a 3. modulban a `WorkflowBuilder` gráffal helyettesíted. Nem kell nulláról megírnod a sablont.

> **Referencia implementáció:** [`PersonalCareerCopilot/`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot) egy teljes, működő példa. Használd a munkád összehasonlításához menet közben.

### Scaffold varázsló folyamata

```mermaid
flowchart LR
    A[Command Palette: Create New Hosted Agent] --> B[Language: Python]
    B --> C[API Type: Response API]
    C --> D[Template: Workflows]
    D --> E[Select Model]
    E --> F[Workspace Folder and Agent Name]
    F --> G[Generated Project]
```

---

## 1. lépés: Nyisd meg a Create Hosted Agent varázslót

1. Nyomd meg a `Ctrl+Shift+P` billentyűt a **Parancspaletta** megnyitásához.
2. Írd be: **Foundry Toolkit: Create new Hosted Agent** és válaszd ki.
3. A varázsló az **Agent Details** fülön nyílik meg.

> **Alternatíva:** Kattints a **Foundry Toolkit** ikonra az Activity Bar-ban → kattints a **+** ikonra a **Hosted Agents** mellett → **Create New Hosted Agent**.

---

## 2. lépés: Válaszd ki a beállításokat

![Create Hosted Agent from Sample - Agent Details tab with Workflows template selected](../../../../../translated_images/hu/02-scaffold-wizard-details.af4798708b4a87f4.webp)

1. A bal oldali navigációs/opciós részben válaszd ki a következőket:

| Menü | Kiválasztás | Megjegyzések |
|--------|-----------|-------|
| **Nyelv** | Python | C# (.NET) szintén támogatott |
| **Keretrendszer** | Agent Framework | Biztosítja `Agent`, `AgentExecutor`, `WorkflowBuilder` funkciókat |
| **API típus** | Response API | `POST /responses` - platform által kezelt előzmények, streaming támogatás |
| **Sablon** | **Workflows** | Egymás után több ágenseken keresztül kezeli a kéréseket |

2. Miután kiválasztottad, kattints a **Next** gombra

![Create Hosted Agent from Sample - Create tab showing PersonalCareerCopilot as the folder name](../../../../../translated_images/hu/02-scaffold-wizard-create.ae0c285c309698ba.webp)

3. A következő ablakban válaszd ki a következőket:

| Menü | Kiválasztás | Megjegyzések |
|--------|-----------|-------|
| **Munkaterület mappája** | Tallózd ki a célnak megfelelő mappát | pl. `workshop/lab02-multi-agent/` ebben a repóban |
| **Agent neve** | `PersonalCareerCopilot` | Ez lesz a projekt könyvtár neve |
| **Modell telepítés** | Válaszd ki a telepített modelledet | pl. `gpt-4.1-mini` az 01-es laborból |

4. Kattints a **Create** gombra a projekt felépítéséhez. A VS Code generálja a fájlokat és megnyitja a mappát.

> **Tipp:** [`gpt-4.1-mini`](https://learn.microsoft.com/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure#gpt-41-series) jól egyensúlyoz a sebesség és a minőség között több-agens fejlesztéshez.

---

## 3. lépés: Ellenőrizd a generált projektet

A scaffold elkészülte után ellenőrizd, hogy látod ezeket a fájlokat a Felfedezőben (`Ctrl+Shift+E`):

```
📂 <your-agent-name>/
├── .azdignore          ← Files excluded from Azure Developer CLI deployments
├── .dockerignore       ← Files excluded from Docker builds
├── .env                ← Environment variables (placeholders - fill in Module 3)
├── .vscode/
│   ├── launch.json     ← Debug config (F5 → run + Agent Inspector)
│   └── tasks.json      ← VS Code task definitions
├── agent.yaml          ← Agent definition (kind: hosted, protocol: responses)
├── Dockerfile          ← Container config for deployment
├── main.py             ← Stub agent entry point (replace with WorkflowBuilder in Module 3)
└── requirements.txt    ← Python dependencies
```

> **Fontos:** Nyisd meg ezt az előre létrehozott mappát közvetlenül a VS Code-ban, hogy `.vscode/launch.json` és `tasks.json` helyesen érvényesüljenek az F5 hibakereséshez.

### A legfontosabb fájlok magyarázata

| Fájl | Cél |
|------|---------|
| `agent.yaml` | Deklarálja `kind: hosted`, leképezi a környezeti változókat, definiálja a `/responses` protokollt |
| `main.py` | Stub: egy `FoundryChatClient` → `Agent` → `ResponsesHostServer`. Ezt cseréled 4 ágensre + `WorkflowBuilder` a 3. modulban |
| `Dockerfile` | `python:3.12-slim`, telepíti `requirements.txt`, megnyitja a 8088-as portot, futtatja `python main.py` |
| `requirements.txt` | `agent-framework-foundry`, `agent-framework-foundry-hosting`, `mcp<2,>=1.24.0`, `debugpy` |

> **Referencia:** Lásd [`PersonalCareerCopilot/agent.yaml`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/agent.yaml) és [`PersonalCareerCopilot/requirements.txt`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/requirements.txt) a teljes generált tartalomért.

---

### ✅ Ellenőrző pont

- [ ] A Scaffold varázsló befejeződött - új projektmappa látható a Felfedezőben
- [ ] Minden várható fájl jelen van: `agent.yaml`, `main.py`, `Dockerfile`, `requirements.txt`, `.env`
- [ ] `agent.yaml` mutatja `kind: hosted` és `protocol: responses`
- [ ] `main.py` importálja `Agent`, `FoundryChatClient`, `ResponsesHostServer`
- [ ] A scaffoldolt mappa meg van nyitva VS Code munkaterület gyökerének
- [ ] Érted, hogy `main.py` egy stub - `WorkflowBuilder` hozzáadódik a 3. modulban

---

**Előző:** [01 - Ismerd meg a Multi-Agent Architektúrát](01-understand-multi-agent.md) · **Következő:** [03 - Agensek és Környezet konfigurálása →](03-configure-agents.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Jogi nyilatkozat**:
Ez a dokumentum az AI fordítási szolgáltatás, a [Co-op Translator](https://github.com/Azure/co-op-translator) segítségével készült. Bár az pontosságra törekszünk, kérjük, vegye figyelembe, hogy az automatikus fordítások hibákat vagy pontatlanságokat tartalmazhatnak. Az eredeti dokumentum az anyanyelvén tekintendő hiteles forrásnak. Fontos információk esetén professzionális emberi fordítást javasolunk. Nem vállalunk felelősséget semmilyen félreértésért vagy téves értelmezésért, amely ebből a fordításból ered.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->