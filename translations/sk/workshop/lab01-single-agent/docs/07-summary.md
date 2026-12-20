# Modul 7 – Zhrnutie a ďalšie kroky

⏱️ ~5 min

**Gratulujeme!** Vytvorili ste, otestovali a (ak ste postupovali podľa Cesty A) nasadili ste hosťovaného agenta s umelou inteligenciou pomocou Microsoft Foundry a Foundry Toolkit pre VS Code.

---

## Čo ste vytvorili

Agenta **"Vysvetli mi to ako vedúcemu"** ktorý:
- prijíma technické hlásenia o incidentoch alebo prevádzkové aktualizácie cez HTTP (`POST /responses`)
- prekladá ich do zrozumiteľných zhrnutí pre vedenie
- dodržiava štruktúrovaný formát výstupu (Čo sa stalo / Vplyv na podnikanie / Ďalší krok)
- odmieta požiadavky mimo témy a pokusy o vloženie škodlivých pokynov
- funguje ako kontajnerizovaný hosťovaný agent v službe Microsoft Foundry Agent Service

---

## Kľúčové osvojené koncepty

| Koncept | Čo ste si vyskúšali |
|---------|-------------------|
| **Architektúra Agent Framework** | `FoundryChatClient` → `Agent` → `ResponsesHostServer` postupnosť |
| **Životný cyklus hosťovaného agenta** | Vytvorenie kostry → Konfigurácia → Lokálne testovanie → Nasadenie → Overenie v cloude |
| **Tvorba systémových pokynov** | Rola, publikum, formát výstupu, pravidlá, bezpečnostné obmedzenia a príklady |
| **Rozdiely medzi lokálnym a hosťovaným prostredím** | Identita (osobné poverenia verzus spravovaná identita), koncový bod, sieťová cesta |
| **Bezpečnostné hranice** | Ochrana pred vložením škodlivých pokynov, dodržiavanie roly, správne spracovanie okrajových prípadov |
| **Pracovný postup Foundry Toolkit** | Vytvorenie projektu, nasadenie modelu, vytvorenie kostry agenta, Agent Inspector, nasadenie jedným kliknutím |

---

## Čo ste dokončili

### Cesta A (predplatné Foundry)

- [x] Nastavili ste Foundry Toolkit a vytvorili projekt Foundry s nasadeným modelom
- [x] Vytvorili ste kostru hosťovaného agenta s automaticky vygenerovanou štruktúrou projektu
- [x] Napísali ste štruktúrované pokyny pre agenta vrátane bezpečnostných pravidiel
- [x] Otestovali ste ho lokálne v 3 funkčných scenároch (Agent Inspector)
- [x] Nasadili ste ho do Foundry Agent Service (kontajnerizovaného)
- [x] Overili ste ho v cloudovom testovacom prostredí pomocou 4 testov okrajových prípadov/bezpečnosti

### Cesta B (Foundry Local)

- [x] Nastavili ste Foundry Toolkit s lokálnym koncovým bodom modelu
- [x] Vytvorili ste kostru projektu hosťovaného agenta
- [x] Napísali ste štruktúrované pokyny pre agenta vrátane bezpečnostných pravidiel
- [x] Otestovali ste ho lokálne v 3 funkčných scenároch
- [x] Overili ste správanie agenta bez potreby cloudových prostriedkov

---

## Ďalšie kroky

### Pokračujte v učení

| Zdroj | Opis |
|----------|-------------|
| **[Laboratórium 02 – Orchestrácia viacerých agentov](../../lab02-multi-agent/docs/README.md)** | Vytvorte pracovný postup so 4 agentmi (Životopis → hodnotiteľ zhody s pracovnou pozíciou) pomocou vzorov orchestrácie |
| **[Pridajte do agenta nástroje](https://learn.microsoft.com/azure/foundry/agents/concepts/tool-catalog)** | Pripojte rozhrania API, databázy alebo vlastné funkcie prostredníctvom katalógu nástrojov |
| **[Pridajte znalosti (RAG)](https://learn.microsoft.com/azure/foundry/agents/concepts/what-is-foundry-iq)** | Podložte odpovede agenta dokumentmi, vektorovými úložiskami alebo vyhľadávaním Bing |
| **[Dokumentácia Microsoft Foundry](https://learn.microsoft.com/azure/foundry/)** | Úplná referencia platformy |
| **[Referencia k súprave SDK Agent Framework](https://learn.microsoft.com/agent-framework/)** | Dokumentácia API pre `agent-framework` balík |
| **[Foundry Toolkit – novinky](https://marketplace.visualstudio.com/items?itemName=ms-windows-ai-studio.windows-ai-studio&ssr=false#version-history)** | Poznámky k vydaniam rozšírenia a zoznam zmien |

### Nápady na rozšírenie agenta

- **Pridajte nástroj na určovanie dátumu** – Umožnite agentovi uvádzať v zhrnutiach kontext „k dnešnému dňu“
- **Pripojte databázu incidentov** – Načítavajte skutočné podrobnosti o incidentoch pomocou funkcie nástroja
- **Pridajte nástroj na vyhľadávanie v Bingu** – Umožnite agentovi vyhľadávať najnovšie správy a získavať tak ďalší kontext
- **Vyskúšajte rôzne modely** – Porovnajte kvalitu výstupu modelov `gpt-4.1` oproti `gpt-4.1-mini` kvalitu výstupu
- **Vyhodnocujte pomocou Foundry** – Pomocou funkcie Evaluations merajte kvalitu agenta vo veľkom rozsahu

### Pre používateľov Cesty B: prejdite na cloudové nasadenie

Keď budete pripravení nasadiť do cloudu:
1. Získajte predplatné Azure ([azure.microsoft.com/bezplatné](https://azure.microsoft.com/free/))
2. Dokončite [Modul 01, Nastavenie](01-setup.md#step-2-set-up-based-on-your-access) (vytvorte projekt, nasaďte model a priraďte RBAC)
3. Aktualizujte svoj `.env` pomocou koncového bodu projektu Foundry a názvu nasadeného modelu
4. Pokračujte od [Modul 05 – Nasadenie do Foundry](05-deploy-to-foundry.md)

---

## Vyčistenie prostriedkov (voliteľné)

Ak chcete odstrániť prostriedky Azure vytvorené počas tohto workshopu:

### Možnosť 1: Odstráňte skupinu prostriedkov (odstráni všetko)

```bash
az group delete --name rg-hosted-agents-workshop --yes --no-wait
```

### Možnosť 2: Odstráňte iba hosťovaného agenta

1. Otvorte [ai.azure.com](https://ai.azure.com) → svoj projekt → **Zostaviť** → **Agenti**.
2. Kliknite na svojho agenta → kliknite na **Odstrániť**.

### Možnosť 3: Odstráňte nasadenie modelu

1. Na bočnom paneli Foundry rozbaľte svoj projekt → **Modely**.
2. Kliknite pravým tlačidlom na nasadenie modelu → **Odstrániť**.

> **Poznámka k nákladom:** Hosťovaným agentom vznikajú náklady iba počas prevádzky. Ak agenta zastavíte alebo odstránite, nebudú vám ďalej účtované žiadne poplatky. Nasadenie modelu môže prinášať malé náklady za rezervovanú kapacitu – ak ho už nepotrebujete, odstráňte ho.

---

**Predchádzajúce:** [06 – Overenie v testovacom prostredí](06-verify-in-playground.md) · **Ďalšie:** [08 – Riešenie problémov (Referencia) →](08-troubleshooting.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Vyhlásenie o zodpovednosti**:
Tento dokument bol preložený pomocou AI prekladateľskej služby [Co-op Translator](https://github.com/Azure/co-op-translator). Hoci sa snažíme o presnosť, vezmite prosím na vedomie, že automatické preklady môžu obsahovať chyby alebo nepresnosti. Pôvodný dokument v jeho natívnom jazyku by mal byť považovaný za autoritatívny zdroj. Pre kritické informácie sa odporúča profesionálny ľudský preklad. Nie sme zodpovední za žiadne nedorozumenia alebo nesprávne interpretácie vyplývajúce z použitia tohto prekladu.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->