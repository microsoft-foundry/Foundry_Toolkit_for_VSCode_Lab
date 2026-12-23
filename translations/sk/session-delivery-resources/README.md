# Ako viesť túto reláciu

Ďakujeme, že vediete túto reláciu!

Pred vedením workshopu, prosím:

1. Prečítajte si tento dokument a všetky zahrnuté zdroje v celom rozsahu.
2. Pozrite si nahrávku vedenia relácie a prechod celým workshopom.
3. Prejdite si obe praktické laboratórne cvičenia na svojom počítači **minimálne raz** pred udalosťou.
4. Overte si svoj projekt Microsoft Foundry, nasadenia modelov a kvóty.
5. Ak niečo nie je jasné, kontaktujte správcu.

---

## Zhrnutie súborov

| Zdroj                         | Odkaz                                                                            | Popis                                                                                      |
|-------------------------------|----------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------|
| Prezentácia workshopu         | [Workshop Deck](../../../session-delivery-resources/foundry-toolkit-deck.pptx)                                               | Prezentačné slajdy pre tento workshop s poznámkami pre prezentujúceho a vloženými demo videami |
| Nahrávka vedenia relácie      | _Poskytne správca_                                                                | Nahrávka úvodu a prechodu slajdami workshopu                                              |
| Nahrávka celého workshopu     | _Poskytne správca_                                                                | Nahrávka celého priebehu oboch laboratórnych cvičení z pohľadu účastníka                   |
| Dokumentácia workshopu        | [Repository](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab) | Zdrojové úložisko, README k laboratórnym cvičeniam, moduly krok za krokom                   |
| Laboratórium 01 - jeden agent | [Laboratórium 01](../workshop/lab01-single-agent/README.md)                     | Praktické laboratórium: vytvorte, otestujte a nasadzujte *Vysvetli ako pre manažéra* hostovaného agenta |
| Laboratórium 02 - pracovný tok s viacerými agentmi | [Laboratórium 02](../workshop/lab02-multi-agent/README.md)                                | Praktické laboratórium: vytvorte pracovný tok *Hodnotič Prispôsobenia Života na Prácu* so 4 agentmi                     |
| Demo 1: Výkonný agent             | [Agent Laboratória 01](../../../workshop/lab01-single-agent/agent)                                              | Demo Laboratória 01: prekladajte technický žargón do výkonného zhrnutia                          |
| Demo 2: Hodnotiť zhody životopisu a pracovnej pozície | [PersonalCareerCopilot](../../../workshop/lab02-multi-agent/PersonalCareerCopilot)                     | Demo Lab 02: pracovný tok so 4 agentmi, ktorý hodnotí zhodu životopisu s prácou a generuje odporúčania     |

> **Poznámka pre školiteľov:** Prezentácia a odkazy na video budú pridané po zverejnení nahrávok. Dovtedy kontaktujte správcu (pozri [Kontakty](#contacts)) pre najnovšie materiály.

---

## Začať

Tento workshop učí vývojárov, ako vytvárať, testovať a nasadzovať AI agentov do **Microsoft Foundry Agent Service** ako **Hostovaných agentov** úplne z VS Code, pomocou rozšírenia **Microsoft Foundry Toolkit**.

Workshop je rozdelený do viacerých sekcií vrátane prezentácií, **2 živých demonštrácií** a **2 praktických laboratórií**.

### Časový rozvrh

#### Plná realizácia (asi 2 hodiny)

| Čas            | Popis                                                               |
|-----------------|----------------------------------------------------------------------|
| 0:00 - 10:00    | Úvod: hostovaní agenti, Foundry Agent Service a toolkit              |
| 10:00 - 20:00   | Demo: Executive Agent end-to-end                                    |
| 20:00 - 60:00   | Lab 01 - jeden agent (vytvoriť, testovať lokálne, nasadiť, playground)     |
| 60:00 - 110:00  | Lab 02 - multi-agent workflow (Životopis do hodnotiteľa pracovných fit)         |
| 110:00 - 120:00 | Zhrnutie, otázky a odpovede, a zdroje na pokračovanie v učení                       |

#### Krátke dodanie (asi 75 minút)

| Čas           | Popis                                                       |
|---------------|--------------------------------------------------------------|
| 0:00 - 10:00  | Úvod a prehľad                                              |
| 10:00 - 20:00 | Demo: Výkonný agent                                        |
| 20:00 - 70:00 | Iba Lab 01 (nasmerovať účastníkov na Lab 02 ako samostatné tempo)        |
| 70:00 - 75:00 | Zhrnutie a otázky a odpovede                                 |

### Príprava

| Zdroj                         | Odkaz                                                                                          | Popis                                              |
|--------------------------------|-----------------------------------------------------------------------------------------------|---------------------------------------------------|
| Dokumentácia workshopu         | [Repository](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab)             | Dokumentácia workshopu a zdrojový kód              |
| Inštrukcie Lab 01             | [lab01-single-agent](../workshop/lab01-single-agent/README.md)                                | Praktický lab: jeden hosťovaný agent               |
| Inštrukcie Lab 02             | [lab02-multi-agent](../workshop/lab02-multi-agent/README.md)                                  | Praktický lab: multi-agent workflow                 |
| Kontrolný zoznam predpokladov | [00-prerequisites.md](../workshop/lab01-single-agent/docs/00-prerequisites.md)                | Nástroje, účty a potrebný prístup k Azuru            |
| Hostované agenti rýchly štart (azd) | [Naučiť sa](https://learn.microsoft.com/azure/foundry/agents/quickstarts/quickstart-hosted-agent?pivots=azd) | Oficiálny rýchly štart nasadenia hostovaného agenta s `azd` |
| Dostupnosť regiónov hostovaných agentov | [Naučiť sa](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability) | Podporované regióny pre hostovaných agentov (náhľad)     |

### Požiadavky pre školiteľa

Pred odovzdaním sa uistite, že máte:

- **Azure predplatné** s oprávnením vytvárať zdroje (vlastník alebo spoluautor v skupine zdrojov).
- Prístup k **Microsoft Foundry projektu** v [regióne, ktorý podporuje hostovaných agentov](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability).
- Kvótu na **gpt-4.1** (alebo **gpt-4.1-mini**) vo vašom Foundry projekte.
- Nainštalované nasledujúce nástroje:
  - [Visual Studio Code](https://code.visualstudio.com/)
  - [Rozšírenie Microsoft Foundry Toolkit](https://marketplace.visualstudio.com/items?itemName=ms-windows-ai-studio.windows-ai-studio)
  - [Azure CLI](https://learn.microsoft.com/cli/azure/install-azure-cli)
  - [Azure Developer CLI (`azd`)](https://learn.microsoft.com/azure/developer/azure-developer-cli/install-azd)
  - [Docker Desktop](https://www.docker.com/) (nepovinné)
  - Python 3.12 alebo novší

Spustite [Rýchly štart hostovaných agentov s `azd`](https://learn.microsoft.com/azure/foundry/agents/quickstarts/quickstart-hosted-agent?pivots=azd) aspoň raz pred odovzdaním, aby ste mali overený Foundry projekt, nasadenie modelu a Azure Container Registry na odkazy, ak by sa u študenta vyskytli problémy.

---

## Prechádzka prezentáciou

Prezentácia nasleduje rovnaký postup ako laboratórne cvičenia. Navrhované témy na diskusiu pre každú časť:

| Časť                      | Kľúčové posolstvo                                                                                               |
|-----------------------------|--------------------------------------------------------------------------------------------------------------|
| Názov a program             | Predstavte workshop ako *VS Code do Foundry* bez potreby prechádzať medzi portálmi.                          |
| Prečo hostované agenty?     | Spravované runtime, nasadenie založené na ACR, OpenAI-kompatibilné `/responses` API, ohraničené na projekty Foundry. |
| Architektonický diagram     | Prejdite si [README architecture](../README.md#architecture): scaffold, Inspector, ACR, Agent Service.          |
| Anatómia hostovaného agenta | `agent.yaml`, `Dockerfile`, `main.py`, `requirements.txt` - čo každý súbor robí.                              |
| Živá ukážka: Executive Agent| Prepnite do VS Code a spustite [`workshop/lab01-single-agent/agent/`](../../../workshop/lab01-single-agent/agent) demo od začiatku do konca (pozri [Demo 1](#demo-1-executive-agent)). |
| Živá ukážka: Resume to Job Fit Evaluator | Prepnite do VS Code a spustite [`PersonalCareerCopilot/`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot) demo so 4 agentmi (pozri [Demo 2](#demo-2-resume-to-job-fit-evaluator)). |
| Stručný úvod do Lab 01      | Odovzdajte úlohu účastníkom. Ukážte na [`workshop/lab01-single-agent/README.md`](../workshop/lab01-single-agent/README.md).                          |
| Vzory viacerých agentov     | Sekvenčné vs súbežné vs odovzdávanie - náhľad pred začiatkom Lab 02.                                         |
| Stručný úvod do Lab 02      | Odovzdajte úlohu účastníkom. Ukážte na [`workshop/lab02-multi-agent/README.md`](../workshop/lab02-multi-agent/README.md).                          |
| Zhrnutie a zdroje       | Odkazy na pokračovanie v učení z časti [Ďalšie zdroje](#additional-resources).                      |

---

## Ukážky

V dodávke sú zahrnuté dve živé ukážky. Vyčleňte si na každú 10 minút.

| Ukážka | Laboratórium | Súbory | Čo ukázať |
|------|-----|-------|--------------|
| Výkonný agent | Laboratórium 01 | [`workshop/lab01-single-agent/agent/`](../../../workshop/lab01-single-agent/agent) | Jediný hostený agent; prekladajte technický žargón do výkonného zhrnutia |
| Hodnotiteľ zhody životopisu s pracovnou ponukou | Laboratórium 02 | [`workshop/lab02-multi-agent/PersonalCareerCopilot/`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot) | Orchestrácia štyroch agentov; hodnotenie zhody životopisu s pracovnou ponukou a generovanie odporúčania |

### Ukážka 1: Výkonný agent

Samostatný agent v [`workshop/lab01-single-agent/agent/`](../../../workshop/lab01-single-agent/agent). Použite to ako 10-minútovú ukážku pred Laboratóriom 01.

1. Otvorte [`workshop/lab01-single-agent/agent/main.py`](../../../workshop/lab01-single-agent/agent/main.py) a prejdite cez definíciu agenta (systémová výzva, model, rámec).
2. Stlačte `F5` na spustenie **Inšpektora agenta** lokálne.
3. Vložte vzorovú výzvu z [README](../README.md#see-it-in-action) a ukážte odpoveď výkonného zhrnutia.
4. Ukážte [`workshop/lab01-single-agent/agent/agent.yaml`](../../../workshop/lab01-single-agent/agent/agent.yaml) a [`workshop/lab01-single-agent/agent/Dockerfile`](../../../workshop/lab01-single-agent/agent/Dockerfile) na vysvetlenie nasadzovacích artefaktov.
5. Predveďte tok nasadenia (Docker build, ACR push, vytvorenie hosteného agenta) bez čakania na dokončenie.

### Demo 2: Vyhodnotenie zhody životopisu s pracovnou pozíciou

4-agentný pracovný tok v [`workshop/lab02-multi-agent/PersonalCareerCopilot/`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot). Použite to ako 10-minútové demo pred Laboratóriom 02.

1. Otvorte [`PersonalCareerCopilot/main.py`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py) a ukážte, ako sú štyria agenti prepojení v sekvenčnej orkestračnej schéme.
2. Stlačte `F5` na spustenie **Agent Inspector** pre viacagentný pracovný tok.
3. Vložte krátky popis pracovnej pozície a vzorový životopis do chatu Inspektora.
4. Prejdite cez pipeline so štyrmi agentmi: parser životopisu, extraktor požiadaviek práce, hodnotiaci agent zhody a písateľ odporúčaní.
5. Ukažte, ako výstup každého pod-agenta sa stáva kontextom pre ďalšieho agenta, zvýrazňujúc vzor predania.
6. Ukážte [`PersonalCareerCopilot/agent.yaml`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot/agent.yaml) na porovnanie s ekvivalentom s jedným agentom z Dema 1.

---

## Tipy na prezentáciu

- **Nastavte očakávania vopred.** Hostované agenti sú v náhľadovej fáze – hneď na začiatku spomeňte regionálne obmedzenia a kvóty, aby účastníci neboli počas laboratória prekvapení.
- **Najskôr spustite úlohu predpokladov.** Obe laboratóriá obsahujú úlohu `Validate prerequisites` pre VS Code – nechajte účastníkov ju spustiť pred napísaním akéhokoľvek kódu.
- **Majte Agent Inspector stále viditeľný.** Väčšina „aha“ momentov nastáva, keď sa účastníci pozrú na presvietenie lokálnej `/responses` spätnej väzby.
- **Majte záložný projekt.** Ak projekt účastníka vo Foundry narazí na kvótové obmedzenie, zdieľajte predpripravený projekt na krok nasadenia, aby ste nezablokovali miestnosť.
- **Zúčastnite sa v pároch.** Lab 02 (multi-agent) je výrazne jednoduchší, keď si účastníci môžu prejsť orchestráciu s partnerom.
- **Použite dokumentačné moduly ako kontrolné body.** Každý lab má `docs/` priečinok rozdelený na číslované moduly - použite ich ako prirodzené body na zastavenie.
- **Predstiahnite základný Docker image** na zdieľaných laboratórnych počítačoch, aby ste sa vyhli obmedzeniam rýchlosti registry.

---

## Riešenie problémov počas dodania

| Príznak                                     | Prvá vec na vyskúšanie                                                                                        |
|----------------------------------------------|----------------------------------------------------------------------------------------------------------|
| Agent Inspector sa nemôže pripojiť           | Overte, či je port `8088` voľný a či beží úloha `Run Agent HTTP Server`.               |
| Debugger sa nepripája                         | Skontrolujte, či je port `5679` voľný; reštartujte VS Code, ak je `debugpy` už zablokovaný.                           |
| `azd up` zlyháva s chybou autentifikácie   | Spustite `az login` a `azd auth login`, uistite sa, že je vybraný správny tenant.                              |
| Deployment sa zasekáva pri push na ACR      | Skontrolujte, či beží Docker Desktop a používateľ má `AcrPush` na registry.                              |
| Model vracia 404 / deployment-not-found     | Názov nasadenia modelu v `agent.yaml` musí zodpovedať nasadeniu v projekte Foundry.              |
| Hostovaný agent uviazol v `Provisioning`         | Overte, či oblasť projektu [podporuje hostované agenty](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability) a či je k dispozícii kvóta. |
| Playground vracia 401                        | Znovu autentifikujte rozšírenie Foundry z aktívneho panela VS Code.                                     |

Pre podrobnejšie usmernenie má každý laboratórny cvičenie vlastnú dokumentáciu `08-troubleshooting.md` - nasmerujte študentov tam:

- Laboratórium 01: [`workshop/lab01-single-agent/docs/08-troubleshooting.md`](../workshop/lab01-single-agent/docs/08-troubleshooting.md)
- Laboratórium 02: [`workshop/lab02-multi-agent/docs/08-troubleshooting.md`](../workshop/lab02-multi-agent/docs/08-troubleshooting.md)

---

## Prispôsobenie tejto relácie

Ste vítaní prispôsobiť workshop pre vaše publikum. Bežné varianty:

- **Publikum zamerané na backend:** venujte viac času `agent.yaml`, Dockeru a ACR; skráťte demonštráciu na ihrisku.
- **Publikum občianskych vývojárov:** zostaňte v rozhraní Foundry extension UI pre scaffolding; zredukujte kroky v CLI.
- **Jednosmerný 60-minútový blok:** realizujte iba úvod, demo a Laboratórium 01.
- **Iba pre workshop (bez snímok):** otvorte oba README laboratórií a používajte ich ako primárny skript.

Ak rozširujete laboratóriá, prosím, prispejte zmenami späť cez PR, aby z nich mali úžitok aj iní školitelia.

---

## Dodatočné zdroje

- [Dokumentácia Microsoft Foundry](https://learn.microsoft.com/azure/ai-foundry/)
- [Prehľad hostovaných agentov](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents)
- [Rýchly štart: nasadenie vášho prvého hostovaného agenta (`azd`)](https://learn.microsoft.com/azure/foundry/agents/quickstarts/quickstart-hosted-agent?pivots=azd)
- [Nasadenie hostovaného agenta (návod)](https://learn.microsoft.com/azure/foundry/agents/how-to/deploy-hosted-agent)
- [Microsoft Agent Framework](https://learn.microsoft.com/agent-framework/)
- [Microsoft Foundry Toolkit pre VS Code](https://marketplace.visualstudio.com/items?itemName=ms-windows-ai-studio.windows-ai-studio)

---

## Kontakty

Ak máte otázky ohľadom realizácie tejto relácie, prosím, otvorte problém v [workshop repozitári](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab/issues) a označte správcu.

| Rola               | Meno           | GitHub                                                  |
|---------------------|----------------|---------------------------------------------------------|
| Správca / kontakt   | Shivam Goyal   | [@ShivamGoyal03](https://github.com/ShivamGoyal03)      |

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Vyhlásenie o zodpovednosti**:
Tento dokument bol preložený pomocou AI prekladateľskej služby [Co-op Translator](https://github.com/Azure/co-op-translator). Hoci sa snažíme o presnosť, vezmite prosím na vedomie, že automatické preklady môžu obsahovať chyby alebo nepresnosti. Pôvodný dokument v jeho natívnom jazyku by mal byť považovaný za autoritatívny zdroj. Pre kritické informácie sa odporúča profesionálny ľudský preklad. Nie sme zodpovední za žiadne nedorozumenia alebo nesprávne interpretácie vyplývajúce z použitia tohto prekladu.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->