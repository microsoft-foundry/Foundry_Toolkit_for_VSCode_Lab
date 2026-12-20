# Jak vést tuto lekci

Děkujeme, že vedete tuto lekci!

Před vedením workshopu prosím:

1. Přečtěte si celý tento dokument i všechny zahrnuté materiály.
2. Zhlédněte záznam vedení lekce a kompletní průchod workshopem.
3. Projděte si oba praktické laby od začátku do konce na vlastním počítači **alespoň jednou** před akcí.
4. Ověřte svůj projekt Microsoft Foundry, nasazení modelů a kvóty.
5. Pokud vám něco není jasné, obraťte se na správce.

---

## Přehled souborů

| Materiál                      | Odkaz                                                                             | Popis                                                                                |
|-------------------------------|----------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------|
| Sada snímků workshopu           | [Sada snímků workshopu](../../../session-delivery-resources/foundry-toolkit-deck.pptx)                                               | Prezentační snímky pro tento workshop s poznámkami pro přednášejícího a vloženými ukázkovými videi        |
| Záznam vedení lekce    | _Dodá správce_                                               | Záznam úvodu workshopu a průchodu snímky                                              |
| Záznam kompletního průchodu workshopem | _Dodá správce_                                               | Záznam obou labů od začátku do konce z pohledu účastníka                              |
| Dokumentace workshopu        | [Repozitář](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab) | Zdrojový repozitář, soubory README labů a moduly s postupem krok za krokem                                       |
| Lab 01 – jeden agent         | [Lab 01](../workshop/lab01-single-agent/README.md)                               | Praktický lab: vytvoření, testování a nasazení hostovaného agenta *Vysvětli mi to jako vedoucímu pracovníkovi* hostovaného agenta     |
| Lab 02 – pracovní postup s více agenty | [Lab 02](../workshop/lab02-multi-agent/README.md)                                | Praktický lab: vytvoření pracovního postupu se 4 agenty *Vyhodnocovač shody životopisu s pracovní pozicí* pracovního postupu                     |
| Ukázka 1: Výkonný agent             | [agent Lab01](../../../workshop/lab01-single-agent/agent)                                              | Ukázka labu 01: převod technického žargonu na shrnutí pro vedení                          |
| Ukázka 2: Vyhodnocovač shody životopisu s pracovní pozicí | [PersonalCareerCopilot](../../../workshop/lab02-multi-agent/PersonalCareerCopilot)                     | Ukázka labu 02: pracovní postup se 4 agenty, který vyhodnotí shodu životopisu s pracovní pozicí a vytvoří doporučení     |

> **Poznámka pro školitele:** Odkazy na sadu snímků a videa budou doplněny po zveřejnění záznamů. Do té doby kontaktujte správce (viz [Kontakty](#contacts)) a získáte nejnovější materiály.

---

## Začínáme

Tento workshop naučí vývojáře vytvářet, testovat a nasazovat agenty AI do služby **Microsoft Foundry Agent Service** jako **hostované agenty** výhradně z VS Code pomocí rozšíření **Microsoft Foundry Toolkit** .

Workshop je rozdělen do několika částí, včetně snímků, **2 živých ukázek**, a **2 praktických labů**.

### Časový rozvrh

#### Plná verze (přibližně 2 hodiny)

| Čas            | Popis                                                          |
|-----------------|----------------------------------------------------------------------|
| 0:00 - 10:00    | Úvod: hostovaní agenti, Foundry Agent Service a sada nástrojů         |
| 10:00 - 20:00   | Ukázka: kompletní průchod Výkonným agentem                                     |
| 20:00 - 60:00   | Lab 01 – jeden agent (vytvoření, místní testování, nasazení, playground)     |
| 60:00 - 110:00  | Lab 02 – pracovní postup s více agenty (Vyhodnocovač shody životopisu s pracovní pozicí)         |
| 110:00 - 120:00 | Závěr, otázky a odpovědi a materiály pro další studium                       |

#### Krátká verze (přibližně 75 minut)

| Čas          | Popis                                                  |
|---------------|--------------------------------------------------------------|
| 0:00 - 10:00  | Úvod a přehled                                           |
| 10:00 - 20:00 | Ukázka: Výkonný agent                                        |
| 20:00 - 70:00 | Pouze Lab 01 (odkažte účastníky na Lab 02 jako na samostatné studium)        |
| 70:00 - 75:00 | Závěr a otázky a odpovědi                                              |

### Příprava

| Materiál                       | Odkaz                                                                                          | Popis                                       |
|--------------------------------|-----------------------------------------------------------------------------------------------|---------------------------------------------------|
| Dokumentace workshopu         | [Repozitář](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab)             | Dokumentace workshopu a zdrojový kód                 |
| Pokyny k labu 01            | [lab01-single-agent](../workshop/lab01-single-agent/README.md)                                | Praktický lab: jeden hostovaný agent                 |
| Pokyny k labu 02            | [lab02-multi-agent](../workshop/lab02-multi-agent/README.md)                                  | Praktický lab: pracovní postup s více agenty                |
| Kontrolní seznam předpokladů        | [00-prerequisites.md](../workshop/lab01-single-agent/docs/00-prerequisites.md)                | Požadované nástroje, účty a přístup k Azure        |
| Rychlý začátek s hostovanými agenty (azd) | [Přečíst](https://learn.microsoft.com/azure/foundry/agents/quickstarts/quickstart-hosted-agent?pivots=azd) | Oficiální rychlý začátek nasazení hostovaného agenta pomocí `azd` |
| Dostupnost hostovaných agentů v jednotlivých oblastech | [Přečíst](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability) | Podporované oblasti pro hostované agenty (verze Preview)     |

### Předpoklady pro školitele

Před vedením lekce se ujistěte, že máte:

- Předplatné **Azure** s oprávněním vytvářet prostředky (roli Vlastník nebo Přispěvatel ve skupině prostředků).
- Přístup k projektu **Microsoft Foundry** v [oblasti, která podporuje hostované agenty](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability).
- Kvótu pro **gpt-4.1** (nebo **gpt-4.1-mini**) ve svém projektu Foundry.
- Nainstalované následující nástroje:
  - [Visual Studio Code](https://code.visualstudio.com/)
  - [rozšíření Microsoft Foundry Toolkit](https://marketplace.visualstudio.com/items?itemName=ms-windows-ai-studio.windows-ai-studio)
  - [Azure CLI](https://learn.microsoft.com/cli/azure/install-azure-cli)
  - [Azure Developer CLI (`azd`)](https://learn.microsoft.com/azure/developer/azure-developer-cli/install-azd)
  - [Docker Desktop](https://www.docker.com/) (Volitelné)
  - Python 3.12 nebo novější

Spusťte [rychlý začátek s hostovanými agenty `azd`](https://learn.microsoft.com/azure/foundry/agents/quickstarts/quickstart-hosted-agent?pivots=azd) alespoň jednou před vedením lekce, abyste měli ověřený projekt Foundry, nasazení modelu a Azure Container Registry, na které se můžete odvolat, pokud se některý účastník zasekne.

---

## Průchod snímky

Sada snímků kopíruje stejný postup jako laby. Doporučené body k výkladu pro jednotlivé části:

| Část                     | Hlavní sdělení                                                                                                  |
|-----------------------------|--------------------------------------------------------------------------------------------------------------|
| Název a program            | Představte workshop jako cestu *z VS Code do Foundry* bez nutnosti přepínat na portál.                                |
| Proč hostovaní agenti?          | Spravované prostředí běhu, nasazení založené na ACR, kompatibilní s OpenAI `/responses` API s rozsahem omezeným na projekty Foundry.        |
| Diagram architektury        | Projděte [architekturu v souboru README](../README.md#architecture): kostru projektu, Inspector, ACR a Agent Service.   |
| Anatomie hostovaného agenta   | `agent.yaml`, `Dockerfile`, `main.py`, `requirements.txt` – k čemu slouží jednotlivé soubory.                              |
| Živá ukázka: Výkonný agent  | Přepněte do VS Code a spusťte [`workshop/lab01-single-agent/agent/`](../../../workshop/lab01-single-agent/agent) ukázku od začátku do konce (viz [Ukázka 1](#demo-1-executive-agent)). |
| Živá ukázka: Vyhodnocovač shody životopisu s pracovní pozicí | Přepněte do VS Code a spusťte [`PersonalCareerCopilot/`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot) ukázku se 4 agenty (viz [Ukázka 2](#demo-2-resume-to-job-fit-evaluator)). |
| Zadání labu 01                | Předejte práci účastníkům. Ukažte na [`workshop/lab01-single-agent/README.md`](../workshop/lab01-single-agent/README.md). |
| Vzory pro více agentů        | Sekvenční vs. souběžné vs. předání – náhled před začátkem labu 02.                                           |
| Zadání labu 02                | Předejte práci účastníkům. Ukažte na [`workshop/lab02-multi-agent/README.md`](../workshop/lab02-multi-agent/README.md). |
| Závěr a materiály       | Odkazy k dalšímu studiu v části [Další materiály](#additional-resources) .                      |

---

## Ukázky

Součástí lekce jsou dvě živé ukázky. Každé vyhraďte 10 minut.

| Ukázka | Lab | Soubory | Co předvést |
|------|-----|-------|--------------|
| Výkonný agent | Lab 01 | [`workshop/lab01-single-agent/agent/`](../../../workshop/lab01-single-agent/agent) | Jeden hostovaný agent; převod technického žargonu na shrnutí pro vedení |
| Vyhodnocovač shody životopisu s pracovní pozicí | Lab 02 | [`workshop/lab02-multi-agent/PersonalCareerCopilot/`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot) | Orchestrace se 4 agenty; vyhodnocení shody životopisu s pracovní pozicí a vytvoření doporučení |

### Ukázka 1: Výkonný agent

Samostatný agent v [`workshop/lab01-single-agent/agent/`](../../../workshop/lab01-single-agent/agent). Použijte ji jako 10minutovou ukázku před labem 01.

1. Otevřete [`workshop/lab01-single-agent/agent/main.py`](../../../workshop/lab01-single-agent/agent/main.py) a projděte definici agenta (systémovou výzvu, model, framework).
2. Stisknutím `F5` spusťte **Agent Inspector** místně.
3. Vložte ukázkovou výzvu ze souboru [README](../README.md#see-it-in-action) a předveďte odpověď se shrnutím pro vedení.
4. Ukažte [`workshop/lab01-single-agent/agent/agent.yaml`](../../../workshop/lab01-single-agent/agent/agent.yaml) a [`workshop/lab01-single-agent/agent/Dockerfile`](../../../workshop/lab01-single-agent/agent/Dockerfile) pro vysvětlení artefaktů nasazení.
5. Předveďte postup nasazení (sestavení Dockeru, nahrání do ACR, vytvoření hostovaného agenta) bez čekání na dokončení.

### Ukázka 2: Vyhodnocovač shody životopisu s pracovní pozicí

Pracovní postup se 4 agenty v [`workshop/lab02-multi-agent/PersonalCareerCopilot/`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot). Použijte jej jako 10minutovou ukázku před labem 02.

1. Otevřete [`PersonalCareerCopilot/main.py`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py) a ukažte, jak jsou čtyři agenti propojeni v sekvenční orchestraci.
2. Stisknutím `F5` spusťte **Agent Inspector** pro pracovní postup s více agenty.
3. Vložte do chatu Inspectoru krátký popis pracovní pozice a ukázkový životopis.
4. Projděte postup čtyř agentů: analyzátor životopisu, extraktor požadavků pracovního místa, vyhodnocovač shody a autor doporučení.
5. Ukažte, jak se výstup každého dílčího agenta stává kontextem pro následujícího agenta, a zdůrazněte vzor předávání.
6. Ukažte [`PersonalCareerCopilot/agent.yaml`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot/agent.yaml) pro srovnání s ekvivalentem s jedním agentem z ukázky 1.

---

## Tipy pro vedení lekce

- **Stanovte očekávání hned na začátku.** Hostovaní agenti jsou ve verzi Preview – hned na začátku upozorněte na omezení oblastí a kvóty, aby účastníky během labu nic nepřekvapilo.
- **Nejprve spusťte úlohu pro ověření předpokladů.** Oba laby obsahují úlohu `Validate prerequisites` pro VS Code – nechte účastníky ji spustit před napsáním jakéhokoli kódu.
- **Nechte Agent Inspector viditelný.** K většině momentů „aha“ dochází, když účastníci uvidí, jak se místní `/responses` obousměrná komunikace rozběhne.
- **Připravte záložní projekt.** Pokud účastník narazí na limit kvóty svého projektu Foundry, poskytněte mu předem připravený projekt pro krok nasazení, místo abyste zdržovali celou skupinu.
- **Vytvářejte dvojice účastníků.** Lab 02 (s více agenty) se zvládá výrazně snáz, když účastníci mohou o orchestraci diskutovat ve dvojici.
- **Používejte moduly dokumentace jako kontrolní body.** Složka `docs/` každého labu je rozdělena do očíslovaných modulů – využijte je jako přirozené body pro přestávku.
- **Předem stáhněte základní obraz Dockeru** na sdílené počítače pro lab, abyste předešli limitům četnosti přístupů do registru.

---

## Řešení potíží během lekce

| Příznak                                      | První krok k vyzkoušení                                                                                       |
|----------------------------------------------|----------------------------------------------------------------------------------------------------------|
| Agent Inspector se nemůže připojit               | Ověřte, zda je port `8088` volný a zda běží úloha `Run Agent HTTP Server` .               |
| Ladicí program se nepodaří připojit                     | Zkontrolujte, zda je port `5679` volný; pokud `debugpy` je již obsazený, restartujte VS Code.                           |
| `azd up` selže s chybou ověřování               | Spusťte `az login` a `azd auth login`, ujistěte se, že je vybraný správný tenant.                              |
| Nasazení se zasekne při nahrávání do ACR                 | Zkontrolujte, že Docker Desktop běží a uživatel má `AcrPush` oprávnění k registru.                              |
| Model vrací chybu 404 / deployment-not-found     | Název nasazení modelu v `agent.yaml` se musí shodovat s nasazením v projektu Foundry.              |
| Hostovaný agent se zasekl v `Provisioning`         | Ověřte, že oblast projektu [podporuje hostované agenty](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability) a že je k dispozici kvóta. |
| Playground vrací chybu 401                       | Znovu se ověřte v rozšíření Foundry na panelu aktivit VS Code.                                     |

Podrobnější pokyny najdete v samostatném `08-troubleshooting.md` dokumentu každého labu – odkažte na něj účastníky:

- Lab 01: [`workshop/lab01-single-agent/docs/08-troubleshooting.md`](../workshop/lab01-single-agent/docs/08-troubleshooting.md)
- Lab 02: [`workshop/lab02-multi-agent/docs/08-troubleshooting.md`](../workshop/lab02-multi-agent/docs/08-troubleshooting.md)

---

## Úprava této lekce

Workshop můžete přizpůsobit svému publiku. Mezi běžné úpravy patří:

- **Publikum zaměřené na backend:** věnujte více času tématům `agent.yaml`, Dockeru a ACR; zkraťte ukázku v playgroundu.
- **Publikum tvořené občanskými vývojáři:** zůstaňte v uživatelském rozhraní rozšíření Foundry pro vytvoření kostry projektu; omezte kroky CLI.
- **60minutový blok s jednou částí:** uveďte pouze úvod, ukázku a Lab 01.
- **Pouze workshopový (bez prezentací) formát:** otevřete oba soubory README k laboratořím a používejte je jako hlavní scénář.

Pokud budete laboratoře rozšiřovat, přispějte prosím změnami zpět prostřednictvím PR, aby z nich měli užitek i ostatní školitelé.

---

## Další zdroje

- [Dokumentace Microsoft Foundry](https://learn.microsoft.com/azure/ai-foundry/)
- [Přehled hostovaných agentů](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents)
- [Rychlý start: nasaďte svého prvního hostovaného agenta (`azd`)](https://learn.microsoft.com/azure/foundry/agents/quickstarts/quickstart-hosted-agent?pivots=azd)
- [Nasazení hostovaného agenta (návod)](https://learn.microsoft.com/azure/foundry/agents/how-to/deploy-hosted-agent)
- [Microsoft Agent Framework](https://learn.microsoft.com/agent-framework/)
- [Microsoft Foundry Toolkit for VS Code](https://marketplace.visualstudio.com/items?itemName=ms-windows-ai-studio.windows-ai-studio)

---

## Kontakty

Pokud máte otázky ohledně vedení této lekce, otevřete prosím issue v [repozitáři workshopu](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab/issues) a označte správce.

| Role                | Jméno           | GitHub                                                  |
|---------------------|----------------|---------------------------------------------------------|
| Správce / kontakt| Shivam Goyal   | [@ShivamGoyal03](https://github.com/ShivamGoyal03)      |

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Prohlášení o omezení odpovědnosti**:
Tento dokument byl přeložen pomocí AI překladatelské služby [Co-op Translator](https://github.com/Azure/co-op-translator). Přestože usilujeme o co největší přesnost, mějte prosím na paměti, že automatizované překlady mohou obsahovat chyby nebo nepřesnosti. Originální dokument v jeho mateřském jazyce by měl být považován za autoritativní zdroj. Pro kritické informace se doporučuje profesionální lidský překlad. Nejsme odpovědní za jakékoli nedorozumění nebo nesprávné interpretace vzniklé použitím tohoto překladu.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->