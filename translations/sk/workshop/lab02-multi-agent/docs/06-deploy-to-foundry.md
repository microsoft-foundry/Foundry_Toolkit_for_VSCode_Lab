# Modul 6 – Nasadenie do Foundry Agent Service

⏱️ ~10 min

V tomto module nasadíte lokálne otestovaný pracovný postup s viacerými agentmi do [Microsoft Foundry](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) ako **hostovaného agenta**. Proces nasadenia vytvorí obraz kontajnera Docker, odošle ho do [Azure Container Registry (ACR)](https://learn.microsoft.com/azure/container-registry/container-registry-intro)a vytvorí verziu hostovaného agenta v službe [Foundry Agent Service](https://learn.microsoft.com/azure/foundry/agents/how-to/publish-agent).

> **Kľúčový rozdiel oproti laboratórnemu cvičeniu 01:** Proces nasadenia je rovnaký. Foundry považuje váš pracovný postup s viacerými agentmi za jediného hostovaného agenta – zložitosť sa skrýva v kontajneri, no spôsob nasadenia je rovnaký `/responses` koncový bod.

### Postup nasadenia

```mermaid
flowchart LR
    A[VS Code: Deploy Hosted Agent] --> B[Docker build & push to ACR]
    B --> C[Foundry Agent Service: Create hosted agent version]
    C --> D[Hosted agent container starts in Foundry]
    D --> E[WorkflowBuilder runs 4 agents sequentially inside container]
    E --> F[Agent responds to /responses requests]
```

---

## Kontrola predpokladov

Pred nasadením overte všetky položky uvedené nižšie:

1. **Agent úspešne prechádza lokálnymi dymovými testami:**
   - Dokončili ste oba dymové testy v [module 5](05-test-locally.md) a pracovný postup vytvoril úplný výstup s kartami nedostatkov a adresami URL služby Microsoft Learn.

2. **Máte rolu [Foundry User](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) na nasadenie** (potrebujete minimálne rolu **Foundry Project Manager** na úrovni projektu):

   > **Poznámka:** Roly RBAC služby Foundry boli nedávno premenované – **Foundry User**, **Foundry Owner**, a **Foundry Project Manager** sa predtým nazývali Azure AI User, Azure AI Owner a Azure AI Project Manager. ID rolí a povolenia sa nezmenili.

   - Overte to na [Azure Portal](https://portal.azure.com) → vo svojom prostriedku Foundry **projekt** → **Riadenie prístupu (IAM)** → **Priradenia rolí** → potvrďte, že **Foundry User** (alebo vyššia rola) je priradená k vášmu kontu.

3. **Ste prihlásení do Azure vo VS Code:**
   - Skontrolujte ikonu účtov v ľavom dolnom rohu VS Code. Malo by sa zobrazovať meno vášho konta.

4. **`agent.yaml` obsahuje správne hodnoty:**
   - Otvorte `PersonalCareerCopilot/agent.yaml` a overte:
     ```yaml
     environment_variables:
       - name: AZURE_AI_MODEL_DEPLOYMENT_NAME
         value: ${AZURE_AI_MODEL_DEPLOYMENT_NAME}
     ```
   - `FOUNDRY_PROJECT_ENDPOINT` je **nie** tu uvedená – Foundry ju vloží za behu. Deklarovať treba iba `AZURE_AI_MODEL_DEPLOYMENT_NAME` .

5. **`requirements.txt` obsahuje správne verzie:**
   ```
   agent-framework-foundry
   agent-framework-foundry-hosting
   mcp<2,>=1.24.0
   debugpy
   ```

---

## Krok 1: Spustenie nasadenia

### Možnosť A: Nasadenie z nástroja Agent Inspector (odporúčané)

Ak agent beží po stlačení klávesu F5 a máte otvorený nástroj Agent Inspector:

1. Pozrite sa do **pravého horného rohu** panela Agent Inspector.
2. Kliknite na tlačidlo **Nasadiť** ikona cloudu so šípkou nahor ↑ (Otvorí sa sprievodca nasadením.).
3. Pravý horný roh nástroja Agent Inspector s tlačidlom Nasadiť

![ikona cloudu (Možnosť B: Nasadenie z palety príkazov)](../../../../../translated_images/sk/06-agent-inspector-deploy-button.cc0ac20f5b1a31b8.webp)

### Stlačením klávesov

1. otvoríte `Ctrl+Shift+P` Paletu príkazov **Zadajte:**.
2. Foundry Toolkit: Deploy Hosted Agent **a vyberte túto možnosť.** Otvorí sa sprievodca nasadením.
3. Krok 2: Konfigurácia nasadenia

---

## 2.1 Výber cieľového projektu

### V rozbaľovacom zozname sa zobrazia vaše projekty Foundry.

1. Vyberte projekt, ktorý ste používali počas celého workshopu
2. napr. (2.2 Výber súboru kontajnerového agenta `workshop-agents`).

### Zobrazí sa výzva na výber vstupného bodu agenta.

1. Prejdite do
2. a vyberte `workshop/lab02-multi-agent/PersonalCareerCopilot/` 2.3 Konfigurácia prostriedkov **`main.py`**.

### Nastavenie

| Odporúčaná hodnota | Poznámky | Spôsob nasadenia |
|---------|------------------|-------|
| **Kontajner** | **odporúčané** (alebo) Kód **Kontajner vytvorí obraz Docker; možnosť Kód odošle zdrojový kód ako súbor ZIP** | ukážka (Register kontajnerov) |
| **Predvolený ACR** | **Foundry vám ho vytvorí a bude spravovať** | CPU |
| **Predvolené. Pracovné postupy s viacerými agentmi nepotrebujú viac CPU, pretože volania modelu sú obmedzené I** | `0.5` | O/pamäťou |
| **Predvolená. Zvýšte ju, ak pridáte nástroje na spracovanie veľkých objemov údajov** | `1.0Gi` | Krok 3: Potvrdenie a nasadenie |

---

## Sprievodca zobrazí súhrn nasadenia.

1. Skontrolujte ho a kliknite na
2. Potvrdiť a nasadiť **Sledujte priebeh vo VS Code.**.
3. Čo sa deje počas nasadzovania

### Sledujte panel

Výstup **vo VS Code** a v rozbaľovacom zozname vyberte „Microsoft Foundry“ (Zostavenie Docker obrazu):

1. **– Vytvorí kontajner z vášho** Odoslanie Docker obrazu `Dockerfile`
   ```
   Step 1/6 : FROM python:3.12-slim
   Step 2/6 : WORKDIR /app
   ...
   Successfully built abc123def456
   ```

2. **– Odošle obraz do ACR** pri prvom nasadení to trvá 1 až 3 minúty (Registrácia agenta).

3. **– Foundry vytvorí hostovaného agenta pomocou** metadát. Názov agenta je `agent.yaml` Spustenie kontajnera `PersonalCareerCopilot`.

4. **– Kontajner sa spustí v spravovanej infraštruktúre Foundry s identitou spravovanou systémom.** Prvé nasadenie trvá dlhšie

> **Odošle sa každá vrstva Docker obrazu** (. Pri ďalších nasadeniach sa opätovne použijú vrstvy uložené vo vyrovnávacej pamäti, takže sú rýchlejšie.)Poznámky špecifické pre viacerých agentov

### Všetci štyria agenti sú v jednom kontajneri

- **Foundry vidí jediného hostovaného agenta. Graf WorkflowBuilder sa spúšťa interne..** Volania MCP smerujú von
- **Kontajner potrebuje prístup na internet, aby sa pripojil k.** . Spravovaná infraštruktúra Foundry to štandardne umožňuje. `https://learn.microsoft.com/api/mcp`Spravovaná identita
- **[Foundry pri nasadení automaticky vytvorí](https://learn.microsoft.com/azure/foundry/agents/concepts/agent-identity).** samostatnú identitu Entra pre každého agenta **pre každého hostovaného agenta. V hostovanom prostredí sa** automaticky preloží na identitu tohto agenta – konfigurácia spravovanej identity nie je potrebná. `DefaultAzureCredential` Krok 4: Overenie stavu nasadenia

---

## Otvorte bočný panel

1. Foundry Toolkit **kliknite na ikonu Foundry Toolkit na paneli aktivít** V časti vášho projektu v položke (Moje prostriedky).
2. kliknite na **Agenti**, a potom vyberte kartu **Hostovaný agent**, . **Kliknite na** PersonalCareerCopilot
3. alebo názov vášho agenta **Otvorí sa** (prostredie na testovanie hostovaného agenta).
4. na karte **Podrobnosti. Skontrolujte** Podrobnosti nasadenia **Stav** Otvorené prostredie na testovanie hostovaného agenta na karte Podrobnosti; v časti Podrobnosti nasadenia sa stav agenta zobrazuje ako Running **Stav** → **Význam**:

![aktívny](../../../../../translated_images/sk/06-foundry-sidebar-agent-status.a45994bfb5c21284.webp)

| Agent beží a je pripravený prijímať požiadavky | vytvára sa |
|--------|---------|
| **Kontajner sa spúšťa** | počkajte 30 až 60 sekúnd |
| **zlyhalo** | Spustenie kontajnera zlyhalo (skontrolujte záznamy – pozrite nižšie) |
| **Poznámka** | Karta (Podrobnosti) |

> **môže zobrazovať označenia ako „Running“ alebo „Started“, zatiaľ čo stav základného rozhrania API používa:** . Obe zobrazenia označujú rovnaký stav. **Spustenie viacerých agentov trvá dlhšie** než spustenie jedného agenta, pretože pri spúšťaní kontajnera sa vytvoria 4 inštancie agentov. `active`/`creating`počas až 2 minút je normálne.

> **Bežné chyby nasadenia a ich riešenia** Chyba 1: Nedostatočné povolenia – `creating` Riešenie

---

## Priraďte rolu

### Foundry User `agents/write`

```
Error: lacks the required data action 
Microsoft.CognitiveServices/accounts/AIServices/agents/write
```

**(predtým:** Azure AI User **[) na úrovni](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry)** projektu. Pozrite si (Modul 8 – Riešenie problémov **kde nájdete podrobné pokyny.**) Chyba 2: Docker nie je spustený **Riešenie** Spustite Docker Desktop. [Počkajte, kým sa zobrazí „Docker Desktop is running“.](08-troubleshooting.md) Overte:

### Windows

```
Error: Docker build failed / Cannot connect to Docker daemon
```

**Skontrolujte, či je v nastaveniach Docker Desktop povolený backend WSL 2.:**
1. Skúste to znova.
2. Chyba 3: pip install zlyhá počas zostavovania Docker obrazu
3. Riešenie `docker info`
4. **Overte, či sa:** zhoduje:
5. Ak zostavovanie stále zlyháva, sieť Docker môže blokovať PyPI. Skontrolujte

### nastavenia proxy servera.

```
Error: Could not find a version that satisfies the requirement agent-framework-foundry
```

**Chyba 4: Nástroj MCP zlyháva v hostovanom agentovi:** Ak nástroj Gap Analyzer po nasadení prestane vytvárať adresy URL služby Microsoft Learn: `requirements.txt` Príčina
```
agent-framework-foundry
agent-framework-foundry-hosting
mcp<2,>=1.24.0
debugpy
```

Sieťová politika môže blokovať odchádzajúce pripojenia HTTPS z kontajnera. `docker info` Riešenie

### Zvyčajne nejde o problém s predvolenou konfiguráciou Foundry.

Ak k tomu dôjde, skontrolujte, či virtuálna sieť projektu Foundry nemá NSG blokujúcu odchádzajúce pripojenia HTTPS.

**Nástroj MCP má vstavané záložné adresy URL, takže agent bude aj naďalej vytvárať výstup:** bez funkčných adries URL

**Kontrolný bod:**
1. Príkaz na nasadenie sa vo VS Code dokončil bez chýb
2. Agent sa zobrazuje na karte
3. Hostovaný agent (po kliknutí na).

---

### Agenti

- [ ] v rámci projektu na bočnom paneli Foundry Toolkit
- [ ] Názov agenta je **alebo názov, ktorý ste si zvolili** Stav kontajnera zobrazuje **Started** alebo
- [ ] Running `PersonalCareerCopilot` (V prípade chýb)
- [ ] Identifikovali ste chybu, použili opravu a úspešne znova nasadili agenta **Predchádzajúce** 05 – Testovanie lokálne **Ďalej**
- [ ] (07 – Overenie v prostredí Playground →) Nasadenie do Foundry Agent Service

---

**10 min:** [V tomto module nasadíte lokálne otestovaný pracovný postup s viacerými agentmi do](05-test-locally.md) · **Microsoft Foundry:** [ako](07-verify-in-playground.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Vyhlásenie o zodpovednosti**:
Tento dokument bol preložený pomocou AI prekladateľskej služby [Co-op Translator](https://github.com/Azure/co-op-translator). Hoci sa snažíme o presnosť, vezmite prosím na vedomie, že automatické preklady môžu obsahovať chyby alebo nepresnosti. Pôvodný dokument v jeho natívnom jazyku by mal byť považovaný za autoritatívny zdroj. Pre kritické informácie sa odporúča profesionálny ľudský preklad. Nie sme zodpovední za žiadne nedorozumenia alebo nesprávne interpretácie vyplývajúce z použitia tohto prekladu.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->