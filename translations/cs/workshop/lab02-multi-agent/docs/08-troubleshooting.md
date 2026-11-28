# Modul 8 - Řešení problémů

Tento modul pokrývá běžné chyby, opravy a strategie ladění specifické pro workflow více-agentů.

## Problémy s výstupem agenta

### GapAnalyzer říká „Stále nemám odpovídající zprávu“

**Příznak:** Odezva GapAnalyzeru vás žádá, abyste vložili odpovídající zprávu s „Chybějícími dovednostmi“ a „Nedostatky v certifikaci“. To se stane i tehdy, když jste poslali jak životopis, tak popis práce.

**Příčina:** Text JD nebyl předán dál JD Agentovi. S `context_mode="last_agent"` je `resume_executor` jediný vykonavatel, který někdy vidí původní uživatelskou zprávu. Pokud `RESUME_PARSER_INSTRUCTIONS` nezahrnuje text JD ve svém výstupu, JD Agent nemá co analyzovat, MatchingAgent nemůže vypočítat skóre shody a GapAnalyzer dostává bezvýznamný vstup.

**Diagnóza:**

V logách serveru hledejte rozsah MatchingAgent. Pokud obsahuje:
```
Cannot compute a numeric fit score because no job description (JD) was provided
```
chybí nebo je poškozen průchod.

**Oprava:** Potvrďte, že `RESUME_PARSER_INSTRUCTIONS` v `main.py` obsahuje sekci `[JOB DESCRIPTION PASS-THROUGH]` a pravidlo:
```
The [JOB DESCRIPTION PASS-THROUGH] section MUST contain the FULL, UNMODIFIED JD text.
```
Také potvrďte, že `JOB_DESCRIPTION_INSTRUCTIONS` obsahuje přeposílací pravidlo `[PARSED RESUME PASS-THROUGH]`:
```
Copy [PARSED RESUME] verbatim - the Matching Agent depends on it downstream.
```
Pokud je kterýkoli blok instrukcí výchozí z průvodce scaffold, nahraďte jej úplnou verzí z [`PersonalCareerCopilot/main.py`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py).

### MatchingAgent vypisuje „Nelze vypočítat skóre shody - nebyl poskytnut JD“

Toto je stejná základní příčina jako výše. MatchingAgent obdržel výstup JD Agenta, ale sekce `[PARSED RESUME PASS-THROUGH]` chyběla nebo byla prázdná, takže nemohl porovnat dva profily. Potvrďte:
1. `JOB_DESCRIPTION_INSTRUCTIONS` obsahuje přeposílací pravidlo: `Copy [PARSED RESUME] verbatim - the Matching Agent depends on it downstream.`
2. `MATCHING_AGENT_INSTRUCTIONS` říká agentovi, aby hledal sekce `[JD REQUIREMENTS]` a `[PARSED RESUME PASS-THROUGH]`.

Nahraďte oba bloky instrukcí úplnými verzemi z [`PersonalCareerCopilot/main.py`](../../../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py).

### Odezva se zobrazuje dvakrát

**Příznak:** Výstup GapAnalyzeru (nebo celý výstup pipeline) se v odpovědi Agent Inspector objeví dvakrát.

**Příčina:** `WorkflowBuilder` používá OR-semantiku pro příchozí hrany - následující vykonavatel se spustí, jakmile **jakýkoli** předchůdce dokončí svou práci. Pokud `matching_executor` má dvě příchozí hrany (jednu z `resume_executor` a jednu z `jd_executor`), spustí se dvakrát: jednou když dokončí ResumeParser a podruhé když dokončí JD Agent. GapAnalyzer se pak také spustí dvakrát.

**Oprava:** Zajistěte, aby byl graf `WorkflowBuilder` striktně sekvenční pipeline bez fan-in:

```python
workflow_agent = (
    WorkflowBuilder(start_executor=resume_executor, output_executors=[gap_executor])
    .add_edge(resume_executor, jd_executor)
    .add_edge(jd_executor, matching_executor)    # NOT from resume_executor
    .add_edge(matching_executor, gap_executor)
    .build().as_agent()
)
```

Pokud máte zbytečný řádek `.add_edge(resume_executor, matching_executor)`, odstraňte ho. Přenos `[PARSED RESUME PASS-THROUGH]` ve výstupu JD Agenta již poskytuje MatchingAgentu přístup k životopisu.

---

## Problémy s prostředím a konfigurací

### Chybějící nebo nesprávné hodnoty `.env`

Soubor `.env` musí být v adresáři `PersonalCareerCopilot/` (stejná úroveň jako `main.py`):

```
PersonalCareerCopilot/
├── .env                  ← Must be here
├── main.py
├── agent.yaml
├── Dockerfile
└── requirements.txt
```

Očekávaný obsah `.env`:

**Cesta A - Foundry cloud:**

```env
FOUNDRY_PROJECT_ENDPOINT=https://<your-project-name>.services.ai.azure.com/api/projects/<your-project-id>
AZURE_AI_MODEL_DEPLOYMENT_NAME=gpt-4.1-mini
```

**Cesta B - Foundry lokální:**

```env
FOUNDRY_PROJECT_ENDPOINT=http://localhost:5273/v1
AZURE_AI_MODEL_DEPLOYMENT_NAME=phi-4-mini
```

> Obě cesty používají `FOUNDRY_PROJECT_ENDPOINT`. Hodnota se liší: cloud používá `https://` Foundry endpoint; lokální používá `http://localhost:5273/v1`. Spusťte `foundry model list` pro potvrzení přesné aliasu modelu pro Cestu B.

> **Jak najít svůj `FOUNDRY_PROJECT_ENDPOINT`:** 
- Otevřete postranní panel **Foundry Toolkit** ve VS Code → pravým tlačítkem klikněte na svůj projekt → **Kopírovat endpoint projektu**. 
- Nebo přejděte na [Azure Portal](https://portal.azure.com) → váš Foundry projekt → **Přehled** → **Endpoint projektu**.

> **Jak najít svůj `AZURE_AI_MODEL_DEPLOYMENT_NAME`:** V postranním panelu Foundry Toolkit rozbalte svůj projekt → **Modely** → najděte název nasazeného modelu (např. `gpt-4.1-mini`).

### Priorita proměnných prostředí

`main.py` používá `load_dotenv(override=True)`, což znamená:

| Priorita | Zdroj | Vyhraje, když jsou oba nastavené? |
|----------|--------|-------------------------------|
| 1 (nejvyšší) | Soubor `.env` | Ano |
| 2 | Proměnná prostředí shellu / kontejneru | Použije se, když stejný klíč není přítomen v `.env` |

Při lokálním vývoji je tedy soubor `.env` zdrojem pravdy (úprava `.env` okamžitě ovlivňuje běhy). Při hostovaném nasazení Foundry injektuje proměnné prostředí na úrovni kontejneru; protože `.env` není součástí nasazeného obrazu v této laboratorní konfiguraci, použijí se injektované hodnoty kontejneru.

---

## Kompatibilita verzí

### Matice verzí balíčků

Víceagentní pracovní postup vyžaduje specifické verze balíčků. Nesoulad verzí způsobuje chyby při běhu.

| Balíček | Požadovaná verze | Příkaz pro kontrolu |
|---------|-----------------|--------------------|
| `agent-framework-foundry` | nejnovější | `pip show agent-framework-foundry` |
| `agent-framework-foundry-hosting` | nejnovější | `pip show agent-framework-foundry-hosting` |
| `mcp` | `<2,>=1.24.0` | `pip show mcp` |
| `debugpy` | nejnovější | `pip show debugpy` |
| Python | 3.12+ | `python --version` |

### Běžné chyby verzí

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

### Ověřte všechny verze najednou

```powershell
pip list | Select-String "agent-framework|mcp|debugpy"
```

Očekávaný výstup:

```
agent-framework-foundry          x.x.x
agent-framework-foundry-hosting  x.x.x
debugpy                          x.x.x
mcp                              x.x.x
```

---

## Problémy s nasazením

### Kontejner se po nasazení nespustí

1. **Zkontrolujte protokoly kontejneru:**
   - Otevřete postranní panel **Foundry Toolkit** → pod vaším projektem klikněte na **Agenti** → záložka **Hosted Agent** → klikněte na svého agenta. Zkontrolujte **Stav** na záložce **Detaily**, pak otevřete záložku **Playground** a v panelu **Detaily relace** použijte záložku **Protokoly** k zobrazení výstupu kontejneru.
   - Hledejte Python stack trace nebo chyby chybějících modulů.

2. **Běžné chyby spuštění kontejneru:**

   | Chyba v protokolu | Příčina | Oprava |
   |-------------------|---------|--------|
   | `ModuleNotFoundError` | `requirements.txt` chybějící balíček | Přidejte balíček, znovu nasaďte |
   | `KeyError: 'FOUNDRY_PROJECT_ENDPOINT'` | `agent.yaml` nebo `.env` proměnné prostředí nenastaveny | Aktualizujte sekci `agent.yaml` → `environment_variables` (hostované) nebo `.env` (lokální) |
   | `azure.identity.CredentialUnavailableError` | Spravovaná identita není nakonfigurována | Foundry to nastavuje automaticky - ujistěte se, že nasazujete přes rozšíření |
   | `OSError: port 8088 already in use` | Dockerfile odkrývá nesprávný port nebo konflikt portů | Ověřte `EXPOSE 8088` v Dockerfile a `CMD ["python", "main.py"]` |
   | Kontejner ukončen s kódem 1 | Neošetřená výjimka v `main()` | Nejprve otestujte lokálně ([Modul 5](05-test-locally.md)), abyste chyby zachytili před nasazením |

3. **Znova nasaďte po opravě:**
   - `Ctrl+Shift+P` → **Foundry Toolkit: Deploy Hosted Agent** → vyberte stejného agenta → nasaďte novou verzi.

### Nasazení trvá příliš dlouho

Víceagentní kontejnery se spouští déle, protože při spuštění vytvoří 4 instance agenta. Normální doby spuštění:

| Fáze | Očekávaná délka trvání |
|-------|-----------------------|
| Sestavení obrazu kontejneru | 1-3 minuty |
| Push obrazu do ACR | 30-60 sekund |
| Spuštění kontejneru (jeden agent) | 15-30 sekund |
| Spuštění kontejneru (více agentů) | 30-120 sekund |
| Agent dostupný v Playgroundu | 1-2 minuty po "Spuštěno" |

> Pokud stav "Čeká" přetrvává déle než 5 minut, zkontrolujte protokoly kontejneru na chyby.

---

## RBAC a problémy s oprávněními

### `403 Forbidden` nebo `AuthorizationFailed`

Potřebujete roli **[Foundry User](https://aka.ms/foundry-ext-project-role)** ve svém Foundry projektu (dříve nazývanou **Azure AI User** - ID role beze změny):

1. Přejděte do [Azure Portal](https://portal.azure.com) → vašeho zdroje **projektu** Foundry.
2. Klikněte na **Řízení přístupu (IAM)** → **Přiřazení rolí**.
3. Vyhledejte své jméno → ověřte, že je uveden **Foundry User** (nebo starší označení **Azure AI User**).
4. Pokud chybí: **Přidat** → **Přidat přiřazení role** → vyhledejte **Foundry User** → přiřaďte k vašemu účtu.

Podrobnosti naleznete v dokumentaci [RBAC pro Microsoft Foundry](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry).

### Nasazení modelu není dostupné

Pokud agent vrací chyby související s modelem:

1. Ověřte, že je model nasazen: postranní panel Foundry → rozbalte projekt → **Models** → zkontrolujte `gpt-4.1-mini` (nebo váš model) se stavem **Succeeded**.
2. Ověřte, že název nasazení odpovídá: porovnejte `AZURE_AI_MODEL_DEPLOYMENT_NAME` v `.env` (nebo `agent.yaml`) s aktuálním názvem nasazení v postranním panelu.
3. Pokud nasazení vypršelo (bezplatná vrstva): znovu nasadit z [Model Catalog](https://learn.microsoft.com/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure) (`Ctrl+Shift+P` → **Foundry Toolkit: Open Model Catalog**).

---

## Problémy s Foundry Local (cesta B)

### Služba Foundry Local neběží

```powershell
# Check status
foundry local status

# Start the service if it is stopped
foundry local start
```

| Příznak | Příčina | Řešení |
|---------|-------|-----|
| Health check vrací `503` | Služba není spuštěná | `foundry local start` nebo klikněte na **Start** v postranním panelu Foundry Toolkit |
| Health check vypršel časový limit | Model se stále načítá | Po spuštění počkejte 30–60 s; větší modely načítají déle |
| `StatusCode: 404` na `/v1/health` | Špatný port | Výchozí je `5273`. Zkontrolujte `foundry local status` pro aktuální port |
| Nedostatek prostředků | Foundry Local potřebuje ~4 GB volné RAM | Zavřete jiné aplikace |
| Stažení modelu selhalo | Málo místa na disku | Modely jsou 2–8 GB. Uvolněte místo a poté `foundry model pull <name>` |

### Nesoulad názvu modelu

```powershell
# List downloaded models and their exact aliases
foundry model list
```

Nastavte `AZURE_AI_MODEL_DEPLOYMENT_NAME` v `.env` přesně podle zobrazeného aliasu (např. `phi-4-mini`, ne `Phi-4-mini`).

### `KeyError: 'FOUNDRY_PROJECT_ENDPOINT'` při lokálním spuštění (cesta B)

Laboratorní `main.py` používá `os.environ["FOUNDRY_PROJECT_ENDPOINT"]`. Foundry Local vyžaduje, aby tato proměnná ukazovala na lokální službu – **ne** `AZURE_AI_PROJECT_ENDPOINT`. Ujistěte se, že váš `.env` obsahuje:

```env
FOUNDRY_PROJECT_ENDPOINT=http://localhost:5273/v1
AZURE_AI_MODEL_DEPLOYMENT_NAME=phi-4-mini
```

### MCP nástroj stále provádí odchozí volání (cesta B)

To je očekávané. Nástroj `search_microsoft_learn_for_plan` získává vzdělávací zdroje z `https://learn.microsoft.com/api/mcp`. **Pouze dotaz na název dovednosti** cestuje po síti – text průvodního dopisu a JD se zpracovávají zcela na vašem zařízení a nikdy nejsou odesílány. Pokud je potřeba plně offline provoz, přidejte do nástroje `try/except` záložní variantu, která vrací statickou adresu URL `learn.microsoft.com`, když není možné kontaktovat koncový bod.

---

## Získání pomoci

Pokud jste zaseknutí po vyzkoušení výše uvedených řešení:

1. **Zkontrolujte serverové logy** – většina chyb produkuje traceback Pythonu v terminálu. Přečtěte si celý traceback.
2. **Vyhledejte text chyby** – zkopírujte text chyby a vyhledejte jej v [Microsoft Q&A for Foundry Agent Service](https://learn.microsoft.com/answers/tags/1581/foundry-agent-service).
3. **Otevřete problém** – založte issue v [repositáři workshopu](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab/issues) s:
   - chybovou zprávou nebo screenshotem
   - vašimi verzemi balíčků (`pip list | Select-String "agent-framework"`)
   - vaší verzí Pythonu (`python --version`)
   - informací, zda jde o lokální problém nebo po nasazení

---

### Kontrolní bod

- [ ] Umíte zkontrolovat a opravit problémy s konfigurací `.env`
- [ ] Umíte ověřit, že verze balíčků odpovídají požadované matici
- [ ] Umíte zkontrolovat logy kontejneru pro neúspěchy nasazení
- [ ] Umíte ověřit RBAC role v Azure Portalu

---

**Předchozí:** [07 - Ověření v Playground](07-verify-in-playground.md) · **Další:** [09 - Shrnutí →](09-summary.md) · **Domů:** [Lab 02 README](../README.md) · [Domovská stránka workshopu](../../../README.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Prohlášení o omezení odpovědnosti**:
Tento dokument byl přeložen pomocí AI překladatelské služby [Co-op Translator](https://github.com/Azure/co-op-translator). Přestože usilujeme o co největší přesnost, mějte prosím na paměti, že automatizované překlady mohou obsahovat chyby nebo nepřesnosti. Originální dokument v jeho mateřském jazyce by měl být považován za autoritativní zdroj. Pro kritické informace se doporučuje profesionální lidský překlad. Nejsme odpovědní za jakékoli nedorozumění nebo nesprávné interpretace vzniklé použitím tohoto překladu.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->