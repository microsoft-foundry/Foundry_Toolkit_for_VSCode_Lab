# Modul 6 – Nasazení do Foundry Agent Service

⏱️ ~10 min

V tomto modulu nasadíte lokálně otestovaný víceagentní pracovní postup do služby [Microsoft Foundry](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) jako **hostovaného agenta**. Proces nasazení sestaví obraz kontejneru Docker, nahraje ho do služby [Azure Container Registry (ACR)](https://learn.microsoft.com/azure/container-registry/container-registry-intro)a vytvoří verzi hostovaného agenta ve službě [Foundry Agent Service](https://learn.microsoft.com/azure/foundry/agents/how-to/publish-agent).

> **Hlavní rozdíl oproti laboratoři 01:** Proces nasazení je stejný. Foundry považuje váš víceagentní pracovní postup za jediného hostovaného agenta – složitost je uvnitř kontejneru, ale způsob nasazení je stejný `/responses` koncový bod.

### Postup nasazení

```mermaid
flowchart LR
    A[VS Code: Deploy Hosted Agent] --> B[Docker build & push to ACR]
    B --> C[Foundry Agent Service: Create hosted agent version]
    C --> D[Hosted agent container starts in Foundry]
    D --> E[WorkflowBuilder runs 4 agents sequentially inside container]
    E --> F[Agent responds to /responses requests]
```

---

## Kontrola předpokladů

Před nasazením ověřte všechny následující položky:

1. **Agent úspěšně prochází místními kouřovými testy:**
   - Dokončili jste oba kouřové testy v [Modulu 5](05-test-locally.md) a pracovní postup vytvořil úplný výstup s kartami mezer a adresami URL Microsoft Learn.

2. **Máte roli [Foundry User](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) role** (k nasazení potřebujete alespoň roli **Foundry Project Manager** na úrovni projektu):

   > **Poznámka:** Role RBAC ve Foundry byly nedávno přejmenovány – role **Foundry User**, **Foundry Owner**, a **Foundry Project Manager** se dříve jmenovaly Azure AI User, Azure AI Owner a Azure AI Project Manager. ID rolí a oprávnění zůstala beze změny.

   - Ověřte na webu [Azure Portal](https://portal.azure.com) → otevřete prostředek svého projektu **projektu** → **Řízení přístupu (IAM)** → **Přiřazení rolí** → potvrďte, že je pro váš účet uvedena role **Foundry User** (nebo vyšší) .

3. **Jste přihlášeni k Azure ve VS Code:**
   - Zkontrolujte ikonu Účty v levém dolním rohu VS Code. Mělo by být vidět jméno vašeho účtu.

4. **`agent.yaml` má správné hodnoty:**
   - Otevřete `PersonalCareerCopilot/agent.yaml` a ověřte:
     ```yaml
     environment_variables:
       - name: AZURE_AI_MODEL_DEPLOYMENT_NAME
         value: ${AZURE_AI_MODEL_DEPLOYMENT_NAME}
     ```
   - `FOUNDRY_PROJECT_ENDPOINT` se **nezobrazuje** zde – Foundry ji vloží za běhu. Je potřeba deklarovat pouze `AZURE_AI_MODEL_DEPLOYMENT_NAME` .

5. **`requirements.txt` má správné verze:**
   ```
   agent-framework-foundry
   agent-framework-foundry-hosting
   mcp<2,>=1.24.0
   debugpy
   ```

---

## Krok 1: Zahájení nasazení

### Možnost A: Nasazení z Agent Inspectoru (doporučeno)

Pokud je agent spuštěný pomocí klávesy F5 a je otevřený Agent Inspector:

1. Podívejte se do **pravého horního rohu** panelu Agent Inspector.
2. Klikněte na tlačítko **Deploy** ikona cloudu se šipkou nahoru ↑ (Otevře se průvodce nasazením.).
3. Otevře se průvodce nasazením.

![Pravý horní roh Agent Inspectoru s tlačítkem Deploy (ikona cloudu)](../../../../../translated_images/cs/06-agent-inspector-deploy-button.cc0ac20f5b1a31b8.webp)

### Možnost B: Nasazení z palety příkazů

1. Stisknutím kláves `Ctrl+Shift+P` otevřete **paletu příkazů**.
2. Zadejte: **Foundry Toolkit: Deploy Hosted Agent** a vyberte tuto položku.
3. Otevře se průvodce nasazením.

---

## Krok 2: Konfigurace nasazení

### 2.1 Výběr cílového projektu

1. V rozevíracím seznamu se zobrazí vaše projekty Foundry.
2. Vyberte projekt, který jste používali po celou dobu workshopu (např. `workshop-agents`).

### 2.2 Výběr souboru agenta kontejneru

1. Budete vyzváni k výběru vstupního bodu agenta.
2. Přejděte do `workshop/lab02-multi-agent/PersonalCareerCopilot/` a vyberte **`main.py`**.

### 2.3 Konfigurace prostředků

| Nastavení | Doporučená hodnota | Poznámky |
|---------|------------------|-------|
| **Metoda nasazení** | **Kontejner** (doporučeno) nebo **kód** | Kontejner sestaví obraz Dockeru; Kód nahraje zdrojové soubory jako soubor ZIP (verze Preview) |
| **Registr kontejnerů** | **Výchozí ACR** | Foundry vám ho vytvoří a bude spravovat |
| **CPU** | `0.5` | Výchozí. Víceagentní pracovní postupy nepotřebují více CPU, protože volání modelu jsou I/O-bound |
| **Paměť** | `1.0Gi` | Výchozí. Zvyšte hodnotu, pokud přidáte nástroje pro zpracování velkého množství dat |

---

## Krok 3: Potvrzení a nasazení

1. Průvodce zobrazí souhrn nasazení.
2. Zkontrolujte ho a klikněte na **Confirm and Deploy**.
3. Sledujte průběh ve VS Code.

### Co se děje během nasazení

Sledujte panel **Výstup** ve VS Code (vyberte v rozevíracím seznamu možnost „Microsoft Foundry“):

1. **Sestavení Dockeru** – Sestaví kontejner z vašeho `Dockerfile`
   ```
   Step 1/6 : FROM python:3.12-slim
   Step 2/6 : WORKDIR /app
   ...
   Successfully built abc123def456
   ```

2. **Nahrání obrazu Dockeru** – Nahraje obraz do ACR (Při prvním nasazení to trvá 1–3 minuty).

3. **Registrace agenta** – Foundry vytvoří hostovaného agenta pomocí `agent.yaml` metadat. Název agenta je `PersonalCareerCopilot`.

4. **Spuštění kontejneru** – Kontejner se spustí v infrastruktuře spravované službou Foundry a používá identitu spravovanou systémem.

> **První nasazení trvá déle** (Docker nahraje všechny vrstvy). Při dalších nasazeních se znovu použijí vrstvy uložené v mezipaměti, takže nasazení proběhne rychleji.

### Poznámky ke scénářům s více agenty

- **Všichni čtyři agenti jsou v jednom kontejneru.** Foundry vidí jediného hostovaného agenta. Graf WorkflowBuilder běží interně.
- **Volání MCP směřují ven.** Kontejner potřebuje přístup k internetu, aby se spojil s `https://learn.microsoft.com/api/mcp`. Infrastruktura spravovaná službou Foundry tento přístup ve výchozím nastavení poskytuje.
- **[Spravovaná identita](https://learn.microsoft.com/azure/foundry/agents/concepts/agent-identity).** Foundry automaticky vytvoří **vyhrazenou identitu Entra pro každého agenta** pro každého hostovaného agenta při nasazení. V hostovaném prostředí se `DefaultAzureCredential` automaticky přeloží na identitu tohoto agenta – není potřeba ručně konfigurovat spravovanou identitu.

---

## Krok 4: Ověření stavu nasazení

1. Otevřete **Foundry Toolkit** postranní panel (klikněte na ikonu Foundry Toolkit na panelu aktivit).
2. V části svého projektu v sekci **Moje prostředky**, klikněte na **Agenti**, a pak vyberte kartu **Hostovaný agent** .
3. Klikněte na **PersonalCareerCopilot** (nebo na název svého agenta).
4. Otevře se **testovací prostředí hostovaného agenta** na kartě **Podrobnosti** . Zkontrolujte **Podrobnosti nasazení** → **Stav**:

![Otevřené testovací prostředí hostovaného agenta na kartě Podrobnosti; v části Podrobnosti nasazení je stav agenta Running](../../../../../translated_images/cs/06-foundry-sidebar-agent-status.a45994bfb5c21284.webp)

| Stav | Význam |
|--------|---------|
| **aktivní** | Agent běží a je připraven přijímat požadavky |
| **vytváření** | Kontejner se spouští (počkejte 30–60 sekund) |
| **selhalo** | Kontejner se nepodařilo spustit (zkontrolujte protokoly – viz níže) |

> **Poznámka:** Na kartě **Podrobnosti** se mohou zobrazovat štítky jako „Running“ nebo „Started“, zatímco stav v podkladovém rozhraní API používá hodnotu `active`/`creating`. Obě zobrazení označují tentýž stav.

> **Spuštění více agentů trvá déle** než spuštění jednoho agenta, protože se při startu kontejneru vytvářejí 4 instance agentů. `creating` Hodnota až 2 minuty je běžná.

---

## Časté chyby nasazení a jejich řešení

### Chyba 1: Odepřeno oprávnění – `agents/write`

```
Error: lacks the required data action 
Microsoft.CognitiveServices/accounts/AIServices/agents/write
```

**Řešení:** Přiřaďte roli **[Foundry User](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry)** role (dříve **Azure AI User**) na úrovni **projektu. Viz** Modul 8 – Řešení problémů [s podrobným návodem.](08-troubleshooting.md) s podrobným návodem.

### Chyba 2: Docker neběží

```
Error: Docker build failed / Cannot connect to Docker daemon
```

**Řešení:**
1. Spusťte Docker Desktop.
2. Počkejte, až se zobrazí zpráva „Docker Desktop is running“.
3. Ověřte: `docker info`
4. **Windows:** Zkontrolujte, zda je v nastavení Docker Desktop povolen backend WSL 2.
5. Opakujte pokus.

### Chyba 3: pip install selže během sestavování Dockeru

```
Error: Could not find a version that satisfies the requirement agent-framework-foundry
```

**Řešení:** Ověřte, že `requirements.txt` odpovídá:
```
agent-framework-foundry
agent-framework-foundry-hosting
mcp<2,>=1.24.0
debugpy
```

Pokud sestavení stále selhává, síť Dockeru může blokovat PyPI. Zkontrolujte `docker info` nastavení proxy serveru.

### Chyba 4: Nástroj MCP v hostovaném agentovi selhává

Pokud Gap Analyzer po nasazení přestane vytvářet adresy URL Microsoft Learn:

**Příčina:** Síťová politika může blokovat odchozí připojení HTTPS z kontejneru.

**Řešení:**
1. Ve výchozí konfiguraci Foundry k tomu obvykle nedochází.
2. Pokud k tomu dojde, zkontrolujte, zda virtuální síť projektu Foundry nemá NSG blokující odchozí připojení HTTPS.
3. Nástroj MCP obsahuje záložní adresy URL, takže agent bude stále vytvářet výstup (bez funkčních adres URL).

---

### Kontrolní bod

- [ ] Příkaz k nasazení se ve VS Code dokončil bez chyb
- [ ] Agent se zobrazuje na kartě **Hostovaný agent** po kliknutí na **Agenti** v části projektu na postranním panelu Foundry Toolkit
- [ ] Název agenta je `PersonalCareerCopilot` (nebo vámi zvolený název)
- [ ] Stav kontejneru je **Started** nebo **Running**
- [ ] (V případě chyb) Zjistili jste chybu, použili opravu a úspěšně znovu provedli nasazení

---

**Předchozí:** [05 – Místní testování](05-test-locally.md) · **Další:** [07 – Ověření v testovacím prostředí →](07-verify-in-playground.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Prohlášení o omezení odpovědnosti**:
Tento dokument byl přeložen pomocí AI překladatelské služby [Co-op Translator](https://github.com/Azure/co-op-translator). Přestože usilujeme o co největší přesnost, mějte prosím na paměti, že automatizované překlady mohou obsahovat chyby nebo nepřesnosti. Originální dokument v jeho mateřském jazyce by měl být považován za autoritativní zdroj. Pro kritické informace se doporučuje profesionální lidský překlad. Nejsme odpovědní za jakékoli nedorozumění nebo nesprávné interpretace vzniklé použitím tohoto překladu.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->