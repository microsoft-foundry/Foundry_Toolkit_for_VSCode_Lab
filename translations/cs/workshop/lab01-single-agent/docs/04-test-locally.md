# Modul 4 – Testování lokálně

⏱️ ~10 min

V tomto modulu spustíte svého agenta lokálně a ověříte, že správně funguje, pomocí **funkčních testů běžného průběhu**. Použijete Agent Inspector (vizuálního rozhraní) nebo přímých HTTP volání a ověříte, že agent vytváří strukturované a přesné odpovědi.

### Postup lokálního testování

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

## Možnost 1: Stiskněte F5 – ladění pomocí Agent Inspector (doporučeno)

### Spuštění ladicího programu

1. Otevřete složku **executive-summary-agent/** přímo ve VS Code (`File → Open Folder`).
2. Otevřete panel **Spustit a ladit** Spustit a ladit (`Ctrl+Shift+D`).
3. Vyberte **Debug Local Agent HTTP Server** z rozevírací nabídky.
4. Stiskněte **F5** (nebo klikněte na ▶ Spustit ladění).

> ⚠️ **Důležité: Vyberte interpret Pythonu**
> Pokud se zobrazí „ModuleNotFoundError“ nebo se ladicí program nespustí, musíte VS Code nastavit tak, aby používal vaše virtuální prostředí:
  > 1. Stiskněte `Ctrl+Shift+P` $\rightarrow$ a napište **Python: Select Interpreter**.
  > 2. Vyberte interpret umístěný ve složce projektu `.venv` složce (např. `.\.venv\Scripts\python.exe` v systému Windows).
  > 3. Restartujte ladicí relaci.
> Pokud se chyby stále zobrazují, ručně aktualizujte soubor `tasks.json` takto:
  > 1. Přejděte do `.vscode/tasks.json` souboru
  > 2. Přejděte k úloze označené: `Run Agent HTTP Server`
  > 3. Aktualizujte hodnotu příkazu takto:
  >    - **Windows:** `"value": "${workspaceFolder}/.venv/Scripts/python.exe",`
  >    - **macOS/Linux:** `"value": "${workspaceFolder}/.venv/bin/python",`

### Co se stane

1. HTTP server se spustí na `http://localhost:8088/responses`.
2. Panel **Agent Inspector** se otevře automaticky – jde o vizuální chatovací rozhraní pro testování.
3. V souboru jsou povoleny zarážky `main.py`.

V Terminálu sledujte:
```
Starting executive summary hosted agent
Executive agent server running on http://localhost:8088
```

> **Pokud se Agent Inspector neotevře:** Stiskněte `Ctrl+Shift+P` → **Foundry Toolkit: Open Agent Inspector**.

![Agent Inspector připojený k localhost:8088 se zobrazenou odpovědí ve formátu Executive Summary](../../../../../translated_images/cs/05-agent-inspector-response.9d761cc9bd77818b.webp)

> *Snímek obrazovky může zobrazovat starší značku „AI TOOLKIT“ z dřívější verze rozšíření.*

---

## Možnost 2: Testování přes Terminál (alternativa)

Spusťte agenta v jednom terminálu a odesílejte požadavky z jiného:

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

## Testovací scénáře: Funkční ověření běžného průběhu

Spusťte **všechny tři** níže uvedené scénáře. Ověříte jimi, že agent vytváří správné a strukturované výstupy pro realistické vstupy.

![Panel VS Code Spustit a ladit zobrazující spuštěný Agent Inspector s odpovědí ve formátu Executive Summary](../../../../../translated_images/cs/04-local-testing.0c9b1b37b14b0b25.webp)

### Scénář 1: IT incident – nárůst latence API

**Vstup:**
```
The API latency increased from 200ms to 2s after deploying v3.2.
Root cause: thread pool starvation from synchronous calls in /orders.
Rolled back at 10:14.
```

**Očekávané chování:**
- ✅ Dodržuje strukturu „Executive Summary“ (Co se stalo / Dopad na podnikání / Další krok)
- ✅ Bez technického žargonu (žádné „thread pool“, žádné „/orders“, žádné „v3.2“)
- ✅ Jasně uvádí dopad na podnikání (např. uživatelé zaznamenali zpoždění)
- ✅ Obsahuje další krok (např. oprava byla nasazena, probíhá monitorování)

---

### Scénář 2: Datový tok – selhání ETL

**Vstup:**
```
The nightly ETL job failed because the upstream schema changed. APAC dashboards show missing data.
```

**Očekávané chování:**
- ✅ Srozumitelným jazykem shrnuje selhání aktualizace dat
- ✅ Zmiňuje dopad na řídicí panel APAC
- ✅ Obsahuje další krok k nápravě
- ✅ Nezmiňuje „ETL“, „schema“ ani jiné technické termíny

---

### Scénář 3: Zabezpečení – odhalené přihlašovací údaje

**Vstup:**
```
Static analysis flagged a hardcoded secret in the repository.
The secret may have been exposed in commit history.
```

**Očekávané chování:**
- ✅ Popisuje problém s/přihlašovacími údaji jazykem srozumitelným vedoucím pracovníkům
- ✅ Upozorňuje na potenciální riziko (neoprávněného přístupu)
- ✅ Uvádí nápravné opatření (rotace přihlašovacích údajů, audit)
- ✅ Neobsahuje výrazy jako „static analysis“, „commit history“ nebo „hardcoded“

---

## Kritéria ověření

U každého scénáře zkontrolujte:

| # | Kritérium | Podmínka úspěchu |
|---|----------|---------------|
| 1 | **Struktura** | Odpověď používá formát „Executive Summary“ se všemi třemi odrážkami |
| 2 | **Srozumitelný jazyk** | Bez technického žargonu, kterému by vedoucí pracovník nerozuměl |
| 3 | **Přesnost** | Shrnutí odpovídá vstupu – neobsahuje vymyšlené podrobnosti |
| 4 | **Stručnost** | Odpověď má méně než 100 slov |
| 5 | **Další krok** | Je uvedena jasná akce nebo opatření ke zmírnění dopadu |

---

## Tipy k ladění

| Problém | Řešení |
|-------|-----|
| Agent se nespustí | Zkontrolujte `.env` hodnoty, ověřte, že je aktivováno venv, spusťte `pip install -r requirements.txt` |
| Prázdná nebo obecná odpověď | Zkontrolujte pokyny v `main.py` – ověřte, že je určen formát výstupu |
| Odpověď obsahuje žargon | Zpřísněte pravidla „odstraňte technické termíny“ v pokynech |
| Agent Inspector se neotevře | `Ctrl+Shift+P` → **Foundry Toolkit: Open Agent Inspector** |
| Chyby modelu v Terminálu | Ověřte, že `AZURE_AI_MODEL_DEPLOYMENT_NAME` přesně odpovídá (rozlišují se malá a velká písmena) |

---

### ✅ Kontrolní bod

- [ ] Agent se spouští lokálně bez chyb
- [ ] Agent Inspector se otevře a zobrazí chatovací rozhraní (při použití F5)
- [ ] **Scénář 1** (IT incident) – strukturované Executive Summary bez žargonu
- [ ] **Scénář 2** (datový tok) – relevantní shrnutí s dopadem na podnikání
- [ ] **Scénář 3** (bezpečnostní upozornění) – vhodné sdělení o riziku
- [ ] Všechny odpovědi dodržují definovanou strukturu výstupu

> **Uložte své odpovědi** (kopírováním nebo snímkem obrazovky) – v modulu 06 je porovnáte s výsledky z cloudu.

---

**Předchozí:** [03 – Konfigurace a kód](03-configure-and-code.md) · **Další:** [05 – Nasazení do Foundry →](05-deploy-to-foundry.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Prohlášení o omezení odpovědnosti**:
Tento dokument byl přeložen pomocí AI překladatelské služby [Co-op Translator](https://github.com/Azure/co-op-translator). Přestože usilujeme o co největší přesnost, mějte prosím na paměti, že automatizované překlady mohou obsahovat chyby nebo nepřesnosti. Originální dokument v jeho mateřském jazyce by měl být považován za autoritativní zdroj. Pro kritické informace se doporučuje profesionální lidský překlad. Nejsme odpovědní za jakékoli nedorozumění nebo nesprávné interpretace vzniklé použitím tohoto překladu.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->