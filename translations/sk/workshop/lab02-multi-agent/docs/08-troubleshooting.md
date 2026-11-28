# Modul 8 - Riešenie problémov

Tento modul sa zaoberá bežnými chybami, opravami a stratégiami ladenia špecifickými pre workflow s viacerými agentmi.

## Problémy s výstupom agenta

### GapAnalyzer hovorí „Ešte stále nemám zodpovedajúcu správu“

**Príznak:** Odpoveď GapAnalyzer vás požiada, aby ste vložili report zhody s „Chýbajúcimi zručnosťami“ a „Medzerami v certifikácii.“ Toto sa stane aj vtedy, keď ste poslali životopis aj popis práce.

**Príčina:** Text JD nebol odoslaný ďalej agentovi JD. S `context_mode="last_agent"` je `resume_executor` jediný vykonávač, ktorý kedy vidí pôvodnú správu používateľa. Ak `RESUME_PARSER_INSTRUCTIONS` nezahrnie text JD vo svojom výstupe, agent JD nemá žiaden JD na spracovanie, MatchingAgent nemôže vypočítať skóre zhody a GapAnalyzer dostane nezmyselný vstup.

**Diagnóza:**

V serverových logoch hľadajte span MatchingAgent. Ak obsahuje:
```
Cannot compute a numeric fit score because no job description (JD) was provided
```
prechod chýba alebo je prerušený.

**Oprava:** Overte, že `RESUME_PARSER_INSTRUCTIONS` v `main.py` obsahuje sekciu `[JOB DESCRIPTION PASS-THROUGH]` a pravidlo:
```
The [JOB DESCRIPTION PASS-THROUGH] section MUST contain the FULL, UNMODIFIED JD text.
```
Tiež potvrďte, že `JOB_DESCRIPTION_INSTRUCTIONS` obsahuje pravidlo relé `[PARSED RESUME PASS-THROUGH]`:
```
Copy [PARSED RESUME] verbatim - the Matching Agent depends on it downstream.
```
Ak je ktorýkoľvek inštrukčný blok zástupcom zo sprievodcu scaffold, nahraďte ho úplnou verziou z [`PersonalCareerCopilot/main.py`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py).

### Výstup MatchingAgent “Cannot compute fit score - no JD provided”

Toto je rovnaká základná príčina ako vyššie. MatchingAgent dostal výstup JD Agenta, ale sekcia `[PARSED RESUME PASS-THROUGH]` chýbala alebo bola prázdna, takže nemohol porovnať oba profily. Overte:
1. `JOB_DESCRIPTION_INSTRUCTIONS` obsahuje pravidlo relé: `Copy [PARSED RESUME] verbatim - the Matching Agent depends on it downstream.`
2. `MATCHING_AGENT_INSTRUCTIONS` hovorí agentovi, aby hľadal sekcie `[JD REQUIREMENTS]` a `[PARSED RESUME PASS-THROUGH]`.

Nahraďte oba inštrukčné bloky úplnými verziami z [`PersonalCareerCopilot/main.py`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py).

### Odpoveď sa zobrazuje dvakrát

**Príznak:** Výstup GapAnalyzer (alebo celý výstup pipeline) sa zobrazuje dvakrát v odpovedi Agent Inspectora.

**Príčina:** `WorkflowBuilder` používa OR-semantiku pre prichádzajúce hrany - downstream executor sa aktivuje, akonáhle **akýkoľvek** predchodca dokončí svoju úlohu. Ak `matching_executor` má dve prichádzajúce hrany (jednu z `resume_executor` a druhú z `jd_executor`), spustí sa dvakrát: raz, keď skončí ResumeParser a druhý krát, keď skončí JD Agent. GapAnalyzer potom tiež beží dvakrát.

**Riešenie:** Zabezpečte, aby graf `WorkflowBuilder` bol striktne sekvenčný pipeline bez fan-in:

```python
workflow_agent = (
    WorkflowBuilder(start_executor=resume_executor, output_executors=[gap_executor])
    .add_edge(resume_executor, jd_executor)
    .add_edge(jd_executor, matching_executor)    # NOT from resume_executor
    .add_edge(matching_executor, gap_executor)
    .build().as_agent()
)
```

Ak máte zbytočný riadok `.add_edge(resume_executor, matching_executor)`, odstráňte ho. Príspevok relé `[PARSED RESUME PASS-THROUGH]` vo výstupe JD Agenta už poskytuje MatchingAgent prístup k životopisu.

---

## Problémy s prostredím a konfiguráciou

### Chýbajúce alebo nesprávne hodnoty `.env`

Súbor `.env` musí byť v adresári `PersonalCareerCopilot/` (na rovnakom úrovni ako `main.py`):

```
PersonalCareerCopilot/
├── .env                  ← Must be here
├── main.py
├── agent.yaml
├── Dockerfile
└── requirements.txt
```

Očakávaný obsah `.env`:

**Cesta A - Foundry cloud:**

```env
FOUNDRY_PROJECT_ENDPOINT=https://<your-project-name>.services.ai.azure.com/api/projects/<your-project-id>
AZURE_AI_MODEL_DEPLOYMENT_NAME=gpt-4.1-mini
```

**Cesta B - Foundry Local:**

```env
FOUNDRY_PROJECT_ENDPOINT=http://localhost:5273/v1
AZURE_AI_MODEL_DEPLOYMENT_NAME=phi-4-mini
```

> Obe cesty používajú `FOUNDRY_PROJECT_ENDPOINT`. Hodnota sa líši: cloud používa endpoint Foundry `https://`; lokálne sa používa `http://localhost:5273/v1`. Spustite `foundry model list` na potvrdenie presného aliasu modelu pre Cestu B.

> **Ako nájsť svoj `FOUNDRY_PROJECT_ENDPOINT`:** 
- Otvorte bočný panel **Foundry Toolkit** vo VS Code → kliknite pravým tlačidlom myši na svoj projekt → **Kopírovať endpoint projektu**. 
- Alebo choďte do [Azure Portal](https://portal.azure.com) → svoj Foundry projekt → **Prehľad** → **Endpoint projektu**.

> **Ako nájsť svoj `AZURE_AI_MODEL_DEPLOYMENT_NAME`:** V bočnom paneli Foundry Toolkit rozbaľte svoj projekt → **Modely** → nájdite názov nasadeného modelu (napr. `gpt-4.1-mini`).

### Priorita premenných prostredia

`main.py` používa `load_dotenv(override=True)`, čo znamená:

| Priorita | Zdroj | Vyhrá keď sú oboje nastavené? |
|----------|--------|------------------------|
| 1 (najvyššia) | Súbor `.env` | Áno |
| 2 | Premenná shellu / kontajnera | Používa sa, keď kľúč nie je prítomný v `.env` |

Pri lokálnom vývoji to znamená, že `.env` je zdrojom pravdy (úprava `.env` okamžite ovplyvní behy). Pri hosťovanej nasadení Foundry vkladá premenné prostredia na úrovni kontajnera; keďže `.env` nie je súčasťou nasadeného obrazu pre túto lab zostavu, používajú sa vložené hodnoty kontajnera.

---

## Kompatibilita verzií

### Matica verzií balíkov

Viacagentný pracovný tok vyžaduje špecifické verzie balíkov. Nesúlad verzií spôsobuje chyby za behu.

| Balík | Požadovaná verzia | Príkaz na kontrolu |
|---------|-----------------|---------------|
| `agent-framework-foundry` | najnovší | `pip show agent-framework-foundry` |
| `agent-framework-foundry-hosting` | najnovší | `pip show agent-framework-foundry-hosting` |
| `mcp` | `<2,>=1.24.0` | `pip show mcp` |
| `debugpy` | najnovší | `pip show debugpy` |
| Python | 3.12+ | `python --version` |

### Bežné chyby verzií

**`ImportError: cannot import name 'WorkflowBuilder' from 'agent_framework'`**

```powershell
# Fix: reinstall agent-framework-foundry
pip install agent-framework-foundry agent-framework-foundry-hosting
```

**`AttributeError: module 'mcp.client' has no attribute 'streamable_http'`**

```powershell
# Fix: upgrade mcp package
pip install mcp --upgrade
```

### Overenie všetkých verzií naraz

```powershell
pip list | Select-String "agent-framework|mcp|debugpy"
```

Očakávaný výstup:

```
agent-framework-foundry          x.x.x
agent-framework-foundry-hosting  x.x.x
debugpy                          x.x.x
mcp                              x.x.x
```

---

## Problémy s nasadením

### Kontajner sa po nasadení nespustí

1. **Skontrolujte logy kontajnera:**
   - Otvorte bočný panel **Foundry Toolkit** → pod svojim projektom kliknite **Agenti** → záložka **Hosted Agent** → kliknite na svojho agenta. Skontrolujte **Stav** na záložke **Detaily**, potom otvorte záložku **Playground** a v paneli **Detaily relácie** použite záložku **Logy**, aby ste videli výstup kontajnera.
   - Hľadajte Python stack trace alebo chyby chýbajúcich modulov.

2. **Bežné príčiny neštartu kontajnera:**

   | Chyba v logoch | Príčina | Riešenie |
   |--------------|-------|-----|
   | `ModuleNotFoundError` | chýba balík `requirements.txt` | Pridajte balík, znovu nasadte |
   | `KeyError: 'FOUNDRY_PROJECT_ENDPOINT'` | premenné prostredia `agent.yaml` alebo `.env` nie sú nastavené | Aktualizujte sekciu `agent.yaml` → `environment_variables` (hostované) alebo `.env` (lokálne) |
   | `azure.identity.CredentialUnavailableError` | Managed Identity nie je nakonfigurované | Foundry to nastavuje automaticky - uistite sa, že nasadzujete cez rozšírenie |
   | `OSError: port 8088 already in use` | Dockerfile vystavuje nesprávny port alebo konflikt portov | Overte `EXPOSE 8088` v Dockerfile a `CMD ["python", "main.py"]` |
   | Kontajner končí s kódom 1 | Nezachytená výnimka v `main()` | Najskôr testujte lokálne ([Modul 5](05-test-locally.md)) na zachytenie chýb pred nasadením |

3. **Znovu nasadiť po oprave:**
   - `Ctrl+Shift+P` → **Foundry Toolkit: Deploy Hosted Agent** → vyberte toho istého agenta → nasadiť novú verziu.

### Nasadenie trvá príliš dlho

Kontajnery viacagentnej architektúry sa spúšťajú pomalšie, pretože pri štarte vytvárajú 4 inštancie agentov. Normálne časy spustenia:

| Etapa | Očakávaná doba trvania |
|-------|------------------|
| Vytváranie obrazu kontajnera | 1-3 minúty |
| Push obrazu do ACR | 30-60 sekúnd |
| Štart kontajnera (jediný agent) | 15-30 sekúnd |
| Štart kontajnera (viacagentný) | 30-120 sekúnd |
| Agent dostupný v Playground | 1-2 minúty po "Štart" |

> Ak stav "Čaká" pretrváva dlhšie ako 5 minút, skontrolujte logy kontajnera na chyby.

---

## Problémy s RBAC a povoleniami

### `403 Forbidden` alebo `AuthorizationFailed`

Potrebujete **[Foundry User](https://aka.ms/foundry-ext-project-role)** rolu na svojom Foundry projekte (predtým nazývanú **Azure AI User** - ID roly nezmenené):

1. Choďte do [Azure Portal](https://portal.azure.com) → zdroj vášho Foundry **projektu**.
2. Kliknite na **Access control (IAM)** → **Priradenie rolí**.
3. Vyhľadajte svoje meno → overte, že je uvedený **Foundry User** (alebo starý názov **Azure AI User**).
4. Ak chýba: **Pridať** → **Pridať priradenie role** → vyhľadať **Foundry User** → priradiť svojmu účtu.

Pozrite si dokumentáciu [RBAC pre Microsoft Foundry](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) pre podrobnosti.

### Modelové nasadenie nie je prístupné

Ak agent vracia chyby súvisiace s modelom:

1. Overte, že je model nasadený: bočný panel Foundry → rozbaľte projekt → **Modely** → skontrolujte, či `gpt-4.1-mini` (alebo váš model) má stav **Succeeded**.
2. Overte, že názov nasadenia zodpovedá: porovnajte `AZURE_AI_MODEL_DEPLOYMENT_NAME` v `.env` (alebo `agent.yaml`) so skutočným názvom nasadenia v bočnom paneli.
3. Ak nasadenie vypršalo (free tier): znova nasadiť z [Model Catalog](https://learn.microsoft.com/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure) (`Ctrl+Shift+P` → **Foundry Toolkit: Open Model Catalog**).

---

## Problémy Foundry Local (Cesta B)

### Služba Foundry Local nie je spustená

```powershell
# Check status
foundry local status

# Start the service if it is stopped
foundry local start
```

| Príznak | Príčina | Riešenie |
|---------|-------|-----|
| Health check vráti `503` | Služba nie je spustená | `foundry local start` alebo kliknite na **Spustiť** v bočnom paneli Foundry Toolkit |
| Health check vyprší | Model sa ešte načítava | Počkajte 30–60 s po spustení; väčšie modely trvajú dlhšie |
| `StatusCode: 404` na `/v1/health` | Nesprávny port | Predvolené je `5273`. Skontrolujte `foundry local status` pre aktuálny port |
| Nedostatok zdrojov | Foundry Local potrebuje ~4 GB voľnej RAM | Zavrite iné aplikácie |
| Sťahovanie modelu zlyháva | Málo miesta na disku | Modely majú 2–8 GB. Uvoľnite miesto, potom `foundry model pull <name>` |

### Nezhoda názvu modelu

```powershell
# List downloaded models and their exact aliases
foundry model list
```

Nastavte `AZURE_AI_MODEL_DEPLOYMENT_NAME` v `.env` na presný alias v zobrazení (napr. `phi-4-mini`, nie `Phi-4-mini`).

### `KeyError: 'FOUNDRY_PROJECT_ENDPOINT'` pri lokálnom spustení (Cesta B)

Lab používa `main.py`, ktorý využíva `os.environ["FOUNDRY_PROJECT_ENDPOINT"]`. Foundry Local vyžaduje, aby táto premenná smerovala na lokálnu službu - **nie** do `AZURE_AI_PROJECT_ENDPOINT`. Uistite sa, že váš `.env` obsahuje:

```env
FOUNDRY_PROJECT_ENDPOINT=http://localhost:5273/v1
AZURE_AI_MODEL_DEPLOYMENT_NAME=phi-4-mini
```

### MCP nástroj stále robí odchádzajúce volanie (Cesta B)

Toto je očakávané. Nástroj `search_microsoft_learn_for_plan` sťahuje výukové zdroje z `https://learn.microsoft.com/api/mcp`. **Iba dopyt podľa názvu zručnosti** cestuje po sieti - životopis a text JD sa spracúvajú kompletne na vašom zariadení a nikdy sa neodosielajú. Ak je potrebná plná offline prevádzka, pridajte do nástroja `try/except` záložný mechanizmus, ktorý vráti statickú URL `learn.microsoft.com`, keď endpoint nie je dostupný.

---

## Získavanie pomoci

Ak ste zaseknutí po vyskúšaní vyššie uvedených opráv:

1. **Skontrolujte logy servera** - Väčšina chýb vyprodukuje Python stack trace v termináli. Prečítajte si celý traceback.
2. **Vyhľadajte text chyby** - Skopírujte chybový text a vyhľadajte v [Microsoft Q&A pre Foundry Agent Service](https://learn.microsoft.com/answers/tags/1581/foundry-agent-service).
3. **Otvorte issue** - Podajte issue v [repozitári workshopu](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab/issues) s:
   - Chybovou správou alebo obrazovkou
   - Verziami balíkov (`pip list | Select-String "agent-framework"`)
   - Verziou Pythonu (`python --version`)
   - Či je problém lokálny alebo po nasadení

---

### Kontrolný zoznam

- [ ] Viete, ako skontrolovať a opraviť problémy konfigurácie `.env`
- [ ] Viete overiť, že verzie balíkov zodpovedajú požadovanej matrici
- [ ] Viete, ako skontrolovať logy kontajnerov pri neúspešnom nasadení
- [ ] Viete overiť RBAC role v Azure Portáli

---

**Predchádzajúce:** [07 - Overenie v Playground](07-verify-in-playground.md) · **Ďalšie:** [09 - Zhrnutie →](09-summary.md) · **Domov:** [Lab 02 README](../README.md) · [Domov workshopu](../../../README.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Vyhlásenie o zodpovednosti**:
Tento dokument bol preložený pomocou AI prekladateľskej služby [Co-op Translator](https://github.com/Azure/co-op-translator). Hoci sa snažíme o presnosť, vezmite prosím na vedomie, že automatické preklady môžu obsahovať chyby alebo nepresnosti. Pôvodný dokument v jeho natívnom jazyku by mal byť považovaný za autoritatívny zdroj. Pre kritické informácie sa odporúča profesionálny ľudský preklad. Nie sme zodpovední za žiadne nedorozumenia alebo nesprávne interpretácie vyplývajúce z použitia tohto prekladu.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->