# Modul 4 - Lokálne testovanie

⏱️ ~10 min

V tomto module spustíte agenta lokálne a overíte jeho správne fungovanie pomocou **funkčných testov bežných scenárov**. Použijete Agent Inspector (vizuálne rozhranie) alebo priame volania HTTP na overenie, že agent vytvára štruktúrované a presné odpovede.

### Postup lokálneho testovania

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

## Možnosť 1: Stlačte F5 - ladenie pomocou Agent Inspector (odporúčané)

### Spustenie ladenia

1. Otvorte priečinok **executive-summary-agent/** priamo vo VS Code (`File → Open Folder`).
2. Otvorte panel **Run and Debug** vo VS Code (`Ctrl+Shift+D`).
3. Vyberte **Debug Local Agent HTTP Server** z rozbaľovacieho zoznamu.
4. Stlačte **F5** (alebo kliknite na ▶ Start Debugging).

> ⚠️ **Dôležité: Vyberte interpret Pythonu**
> Ak sa zobrazí chyba „ModuleNotFoundError“ alebo sa ladenie nespustí, musíte vo VS Code nastaviť používanie virtuálneho prostredia:
  > 1. Stlačte `Ctrl+Shift+P` $\rightarrow$ zadajte **Python: Select Interpreter**.
  > 2. Vyberte interpret, ktorý sa nachádza v priečinku `.venv` vášho projektu (napr. `.\.venv\Scripts\python.exe` v systéme Windows).
  > 3. Reštartujte ladenie.
> Ak sa chyby stále vyskytujú, manuálne upravte súbor `tasks.json` nasledovne:
  > 1. Prejdite na `.vscode/tasks.json` súbor
  > 2. Prejdite na úlohu s označením: `Run Agent HTTP Server`
  > 3. Upravte hodnotu príkazu nasledovne:
  >    - **Windows:** `"value": "${workspaceFolder}/.venv/Scripts/python.exe",`
  >    - **macOS/Linux:** `"value": "${workspaceFolder}/.venv/bin/python",`

### Čo sa stane

1. Server HTTP sa spustí na `http://localhost:8088/responses`.
2. Panel **Agent Inspector** sa otvorí automaticky - ide o vizuálne chatové rozhranie na testovanie.
3. Body prerušenia sú povolené v `main.py`.

V termináli sledujte:
```
Starting executive summary hosted agent
Executive agent server running on http://localhost:8088
```

> **Ak sa Agent Inspector neotvorí:** Stlačte `Ctrl+Shift+P` → **Foundry Toolkit: Open Agent Inspector**.

![Agent Inspector pripojený k localhost:8088 zobrazuje odpoveď so zhrnutím pre vedenie](../../../../../translated_images/sk/05-agent-inspector-response.9d761cc9bd77818b.webp)

> *Snímka obrazovky môže zobrazovať staršie označenie „AI TOOLKIT“ z predchádzajúcej verzie rozšírenia.*

---

## Možnosť 2: Testovanie cez terminál (alternatíva)

Spustite agenta v jednom termináli a z druhého odosielajte požiadavky:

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

## Testy scenárov: funkčné overenie bežných scenárov

Spustite **všetky tri** scenáre uvedené nižšie. Overujú, či agent vytvára správny a štruktúrovaný výstup pre realistické vstupy.

![Panel Run and Debug vo VS Code zobrazuje spustený Agent Inspector s odpoveďou obsahujúcou zhrnutie pre vedenie](../../../../../translated_images/sk/04-local-testing.0c9b1b37b14b0b25.webp)

### Scenár 1: Incident IT - prudký nárast latencie API

**Vstup:**
```
The API latency increased from 200ms to 2s after deploying v3.2.
Root cause: thread pool starvation from synchronous calls in /orders.
Rolled back at 10:14.
```

**Očakávané správanie:**
- ✅ Dodržiava štruktúru „Executive Summary“ (Čo sa stalo / Vplyv na podnikanie / Ďalší krok)
- ✅ Bez technického žargónu (bez „thread pool“, bez „/orders“, bez „v3.2“)
- ✅ Jasne uvádza vplyv na podnikanie (napr. používatelia zaznamenali oneskorenia)
- ✅ Obsahuje ďalší krok (napr. oprava nasadená, monitorovanie zavedené)

---

### Scenár 2: Dátový pipeline - zlyhanie ETL

**Vstup:**
```
The nightly ETL job failed because the upstream schema changed. APAC dashboards show missing data.
```

**Očakávané správanie:**
- ✅ Zrozumiteľne sumarizuje zlyhanie aktualizácie údajov
- ✅ Spomína vplyv na prehľadový panel APAC
- ✅ Obsahuje ďalší krok na nápravu
- ✅ NEUVÁDZA „ETL“, „schema“ ani iné technické pojmy

---

### Scenár 3: Bezpečnosť - odhalený prihlasovací údaj

**Vstup:**
```
Static analysis flagged a hardcoded secret in the repository.
The secret may have been exposed in commit history.
```

**Očakávané správanie:**
- ✅ Opisuje problém s prihlasovacím údajom/alebo bezpečnostný problém jazykom zrozumiteľným pre vedenie
- ✅ Upozorňuje na potenciálne riziko (neoprávnený prístup)
- ✅ Uvádza nápravné opatrenie (výmena prihlasovacieho údaja, audit)
- ✅ NEOBSAHUJE pojmy ako „static analysis“, „commit history“ alebo „hardcoded“

---

## Kritériá overenia

Pri každom scenári skontrolujte:

| # | Kritérium | Podmienka splnenia |
|---|----------|---------------|
| 1 | **Štruktúra** | Odpoveď používa formát „Executive Summary“ so všetkými tromi odrážkami |
| 2 | **Zrozumiteľný jazyk** | Žiadny technický žargón, ktorému by člen vedenia nerozumel |
| 3 | **Presnosť** | Zhrnutie zodpovedá vstupu - neobsahuje vymyslené detaily |
| 4 | **Stručnosť** | Odpoveď má menej ako 100 slov |
| 5 | **Ďalší krok** | Je uvedené jasné opatrenie alebo spôsob zmiernenia rizika |

---

## Tipy na ladenie

| Problém | Riešenie |
|-------|-----|
| Agent sa nespustí | Skontrolujte hodnoty `.env` , overte, či je aktivované venv, a spustite `pip install -r requirements.txt` |
| Prázdna alebo všeobecná odpoveď | Skontrolujte pokyny v `main.py` - uistite sa, že je určený formát výstupu |
| Odpoveď obsahuje žargón | Sprísnite v pokynoch pravidlá na odstránenie technických pojmov |
| Agent Inspector sa neotvorí | `Ctrl+Shift+P` → **Foundry Toolkit: Open Agent Inspector** |
| Chyby modelu v termináli | Overte, či `AZURE_AI_MODEL_DEPLOYMENT_NAME` presne zodpovedá (rozlišujú sa veľké a malé písmená) |

---

### ✅ Kontrolný bod

- [ ] Agent sa spustí lokálne bez chýb
- [ ] Agent Inspector sa otvorí a zobrazí chatové rozhranie (pri použití F5)
- [ ] **Scenár 1** (incident IT) - štruktúrované zhrnutie pre vedenie bez žargónu
- [ ] **Scenár 2** (dátový pipeline) - relevantné zhrnutie s vplyvom na podnikanie
- [ ] **Scenár 3** (bezpečnostné upozornenie) - primeraná komunikácia rizika
- [ ] Všetky odpovede dodržiavajú definovanú štruktúru výstupu

> **Uložte si svoje odpovede** (skopírujte ich alebo vytvorte snímku obrazovky) - v module 06 ich porovnáte s výsledkami v cloude.

---

**Predchádzajúci:** [03 - Konfigurácia a kód](03-configure-and-code.md) · **Nasledujúci:** [05 - Nasadenie do Foundry →](05-deploy-to-foundry.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Vyhlásenie o zodpovednosti**:
Tento dokument bol preložený pomocou AI prekladateľskej služby [Co-op Translator](https://github.com/Azure/co-op-translator). Hoci sa snažíme o presnosť, vezmite prosím na vedomie, že automatické preklady môžu obsahovať chyby alebo nepresnosti. Pôvodný dokument v jeho natívnom jazyku by mal byť považovaný za autoritatívny zdroj. Pre kritické informácie sa odporúča profesionálny ľudský preklad. Nie sme zodpovední za žiadne nedorozumenia alebo nesprávne interpretácie vyplývajúce z použitia tohto prekladu.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->