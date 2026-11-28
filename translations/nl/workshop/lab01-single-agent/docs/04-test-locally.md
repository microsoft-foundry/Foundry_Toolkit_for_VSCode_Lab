# Module 4 - Lokaal testen

⏱️ ~10 min

In deze module start je je agent lokaal en controleer je of hij correct werkt met behulp van **happy-path functionele tests**. Je gebruikt de Agent Inspector (visuele gebruikersinterface) of directe HTTP-aanroepen om te bevestigen dat de agent gestructureerde, nauwkeurige antwoorden produceert.

### Stroom van lokaal testen

```mermaid
flowchart TD
    A["Start agent server"] --> B["Open Agent Inspector"]
    B --> C["Send test input"]
    C --> D["Agent produces 
    structured output"]
    D --> E["Validate output 
    against expected behavior"]
    style A fill:#4A90D9,color:#fff
    style B fill:#7B68EE,color:#fff
    style C fill:#7B68EE,color:#fff
    style D fill:#E67E22,color:#fff
    style E fill:#27AE60,color:#fff
```

---

## Optie 1: Druk op F5 - Debug met Agent Inspector (aanbevolen)

### Start de debugger

1. Open de map **executive-summary-agent/** direct in VS Code (`File → Open Folder`).
2. Open het **Uitvoeren en debuggen**-paneel (`Ctrl+Shift+D`).
3. Selecteer **Debug Local Agent HTTP Server** in de vervolgkeuzelijst.
4. Druk op **F5** (of klik op ▶ Start Debuggen).

> ⚠️ **Kritiek: Selecteer je Python Interpreter**
> Als je "ModuleNotFoundError" krijgt of de debugger niet start, moet je VS Code vertellen om je virtuele omgeving te gebruiken:
  > 1. Druk op `Ctrl+Shift+P` $\rightarrow$ typ **Python: Interpreter Selecteren**.
  > 2. Selecteer de interpreter die zich bevindt in de `.venv` map van je project (bijv. `.\.venv\Scripts\python.exe` op Windows).
  > 3. Herstart de debug-sessie.
> Als je nog steeds fouten krijgt, werk dan handmatig je `tasks.json` bestand bij als volgt:
  > 1. Navigeer naar het `.vscode/tasks.json` bestand
  > 2. Ga naar de taak met het label: `Run Agent HTTP Server`
  > 3. Werk de opdrachtwaarde bij als volgt:
  >    - **Windows:** `"value": "${workspaceFolder}/.venv/Scripts/python.exe",`
  >    - **macOS/Linux:** `"value": "${workspaceFolder}/.venv/bin/python",`

### Wat gebeurt er

1. De HTTP-server start op `http://localhost:8088/responses`.
2. Het **Agent Inspector**-paneel opent automatisch - een visuele chatinterface voor testen.
3. Breakpoints zijn ingeschakeld in `main.py`.

Houd de Terminal in de gaten voor:
```
Starting executive summary hosted agent
Executive agent server running on http://localhost:8088
```

> **Als de Agent Inspector niet opent:** Druk `Ctrl+Shift+P` → **Foundry Toolkit: Open Agent Inspector**.

![Agent Inspector verbonden met localhost:8088 met weergave van een Executive Summary response](../../../../../translated_images/nl/05-agent-inspector-response.9d761cc9bd77818b.webp)

> *Screenshot kan oudere 'AI TOOLKIT' branding tonen van een eerdere extensieversie.*

---

## Optie 2: Test via Terminal (alternatief)

Start de agent in één terminal, stuur verzoeken vanuit een andere:

```bash
# Terminal 1: Start agent
cd executive-summary-agent/
source .venv/bin/activate
python main.py
```

```bash
# Terminal 2: Send test (curl)
curl -sS -X POST http://localhost:8088/responses \
  -H "Content-Type: application/json" \
  -d '{"input": "The API latency increased due to thread pool exhaustion caused by sync calls in v3.2.", "stream": false}'
```

---

## Scenario tests: Happy-path functionele validatie

Voer **alle drie** onderstaande scenario's uit. Deze valideren dat je agent correcte, gestructureerde output produceert voor realistische input.

![VS Code Run and Debug-paneel dat Agent Inspector toont met executive summary response](../../../../../translated_images/nl/04-local-testing.0c9b1b37b14b0b25.webp)

### Scenario 1: IT-incident - API latency spike

**Input:**
```
The API latency increased from 200ms to 2s after deploying v3.2.
Root cause: thread pool starvation from synchronous calls in /orders.
Rolled back at 10:14.
```

**Verwachte gedrag:**
- ✅ Volgt de "Executive Summary" structuur (Wat gebeurde er / Zakelijke impact / Volgende stap)
- ✅ Geen technische jargon (geen "thread pool", geen "/orders", geen "v3.2")
- ✅ Geeft duidelijk zakelijke impact aan (bijv. gebruikers ervoeren vertragingen)
- ✅ Bevat een volgende stap (bijv. oplossing uitgerold, monitoring ingesteld)

---

### Scenario 2: Data Pipeline - ETL-fout

**Input:**
```
The nightly ETL job failed because the upstream schema changed. APAC dashboards show missing data.
```

**Verwachte gedrag:**
- ✅ Vat de data refresh-fout samen in eenvoudige taal
- ✅ Noemt de impact op het APAC-dashboard
- ✅ Bevat een herstelstap
- ✅ Noemt GEEN termen als "ETL", "schema" of andere technische termen

---

### Scenario 3: Beveiliging - Blootgestelde credential

**Input:**
```
Static analysis flagged a hardcoded secret in the repository.
The secret may have been exposed in commit history.
```

**Verwachte gedrag:**
- ✅ Beschrijft een credential/beveiligingsprobleem in begrijpelijke taal voor executives
- ✅ Benadrukt het potentiële risico (ongeautoriseerde toegang)
- ✅ Geeft herstelactie aan (credential rotation, audit)
- ✅ Bevat GEEN termen zoals "static analysis", "commit history", of "hardcoded"

---

## Validatiecriteria

Controleer voor elk scenario:

| # | Criteria | Slaag-voorwaarde |
|---|----------|---------------|
| 1 | **Structuur** | Antwoord gebruikt "Executive Summary" formaat met alle drie de punten |
| 2 | **Eenvoudige taal** | Geen technische jargon die een executive niet zou begrijpen |
| 3 | **Nauwkeurigheid** | Samenvatting weerspiegelt de input - geen verzonnen details |
| 4 | **Bondigheid** | Antwoord is minder dan 100 woorden |
| 5 | **Volgende stap** | Een duidelijke actie of mitigatie wordt genoemd |

---

## Debugtips

| Probleem | Oplossing |
|-------|-----|
| Agent start niet | Controleer `.env` waarden, verifieer dat venv is geactiveerd, voer `pip install -r requirements.txt` uit |
| Leeg of generiek antwoord | Bekijk instructies in `main.py` - zorg dat het uitvoerformaat is gespecificeerd |
| Antwoord bevat jargon | Versterk regels "verwijder technische termen" in instructies |
| Agent Inspector opent niet | `Ctrl+Shift+P` → **Foundry Toolkit: Open Agent Inspector** |
| Modelfouten in Terminal | Controleer of `AZURE_AI_MODEL_DEPLOYMENT_NAME` exact overeenkomt (hoofdlettergevoelig) |

---

### ✅ Controlepunt

- [ ] Agent start lokaal zonder fouten
- [ ] Agent Inspector opent en toont een chatinterface (indien gebruik van F5)
- [ ] **Scenario 1** (IT-incident) - gestructureerde Executive Summary, geen jargon
- [ ] **Scenario 2** (data pipeline) - relevante samenvatting met zakelijke impact
- [ ] **Scenario 3** (beveiligingsmelding) - gepaste risicocommunicatie
- [ ] Alle antwoorden volgen de gedefinieerde uitvoerstructuur

> **Bewaar je antwoorden** (kopieer of maak een screenshot) - je vergelijkt ze met cloudresultaten in Module 06.

---

**Vorige:** [03 - Configureer & Codeer](03-configure-and-code.md) · **Volgende:** [05 - Deploy naar Foundry →](05-deploy-to-foundry.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Disclaimer**:
Dit document is vertaald met behulp van de AI vertaaldienst [Co-op Translator](https://github.com/Azure/co-op-translator). Hoewel we streven naar nauwkeurigheid, dient u er rekening mee te houden dat geautomatiseerde vertalingen fouten of onnauwkeurigheden kunnen bevatten. Het originele document in de oorspronkelijke taal moet worden beschouwd als de gezaghebbende bron. Voor kritieke informatie wordt professionele menselijke vertaling aanbevolen. Wij zijn niet aansprakelijk voor eventuele misverstanden of verkeerde interpretaties die voortvloeien uit het gebruik van deze vertaling.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->