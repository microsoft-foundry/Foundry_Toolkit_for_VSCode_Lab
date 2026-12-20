# Nastavenie: rozšírenie, projekt a model

⏱️ ~15 min

V tomto module nainštalujete a overíte rozšírenie Foundry Toolkit, vytvoríte (alebo sa pripojíte k) projektu Foundry a nasadíte model, ktorý bude váš agent používať.

## Krok 1: Inštalácia Foundry Toolkit

**Foundry Toolkit for VS Code** je hlavné rozšírenie pre tento workshop. Umožňuje vytváranie projektov, nasadzovanie modelov, prípravu šablón agentov, lokálne testovanie (Agent Inspector)a nasadenie do cloudu – všetko priamo z VS Code.

1. Otvorte VS Code a stlačením `Ctrl+Shift+X` otvorte panel **Rozšírenia** .
2. Vyhľadajte **Foundry Toolkit**.
3. Nainštalujte **Foundry Toolkit for VS Code** (Vydavateľ: Microsoft, ID: `ms-windows-ai-studio.windows-ai-studio`).
4. Po inštalácii sa ikona **Foundry Toolkit** zobrazí na paneli aktivít (na ľavom bočnom paneli).

> *Poznámka: V starších verziách rozšírenia sa na paneli aktivít môže zobrazovať text „AI TOOLKIT“. Funkčnosť je rovnaká.*

![Ikona Foundry Toolkit je vybratá na paneli aktivít VS Code a bočný panel zobrazuje položku My Resources (projekt s položkami Models, Agents, Tools, Knowledge a Evaluations) a Developer Tools](../../../../../translated_images/sk/01-foundry-sidebar-view.38c79ec78b053df4.webp)

## Krok 2: Nastavenie podľa vášho prístupu

> **Vyberte si postup:** Rozbaľte sekciu zodpovedajúcu vášmu nastaveniu. Stačí dokončiť **jeden** postup.

<details>
<summary><strong>🅰️ Postup A – Azure cloud (vyžaduje predplatné Azure)</strong></summary>

### Azure CLI

1. Nainštalujte z [learn.microsoft.com/cli/azure/install-azure-cli](https://learn.microsoft.com/cli/azure/install-azure-cli).
2. Overte: `az --version` (očakáva sa verzia 2.80.0 alebo novšia).
3. Prihláste sa: `az login`

### Možnosti overenia

Rozhranie [Microsoft Agent Framework](https://learn.microsoft.com/agent-framework/overview/) používa [`DefaultAzureCredential`](https://learn.microsoft.com/azure/developer/python/sdk/authentication/credential-chains#defaultazurecredential-overview) ktoré postupne skúša viacero spôsobov overenia. Vyberte si ten, ktorý vyhovuje vášmu prostrediu:

#### Možnosť 1: Účty VS Code (odporúčané pre workshopy)
1. Kliknite na ikonu **Accounts** (Účty) (siluetu osoby) v ľavom dolnom rohu VS Code.
2. Vyberte **Sign in to use Microsoft Foundry** (alebo **Sign in with Azure**).
3. Otvorí sa prehliadač – prihláste sa pomocou účtu Azure, ktorý má prístup k vášmu predplatnému.
4. Vráťte sa do VS Code. V ľavom dolnom rohu by ste mali vidieť názov svojho účtu.

#### Možnosť 2: Azure CLI
```bash
az login
az account set --subscription "<your-subscription-id>"
```

#### Možnosť 3: Principal služby (Podnikové prostredie/CI)
V uzamknutých prostrediach alebo pri CI/a CD kanáloch nastavte v súbore tieto premenné prostredia: `.env` súbor:
```env
AZURE_TENANT_ID=<your-tenant-id>
AZURE_CLIENT_ID=<your-client-id>
AZURE_CLIENT_SECRET=<your-client-secret>
```

> **Ako `DefaultAzureCredential` funguje:** Najprv skúsi premenné prostredia, potom spravovanú identitu, následne prihlásenie cez VS Code a napokon Azure CLI – použije prvý úspešný spôsob. Pozrite si [dokumentáciu k reťazcu poverení](https://learn.microsoft.com/azure/developer/python/sdk/authentication/credential-chains#defaultazurecredential-overview).

### Azure Developer CLI (azd)

1. Nainštalujte: `winget install microsoft.azd` (Windows) alebo si pozrite [pokyny na inštaláciu](https://learn.microsoft.com/azure/developer/azure-developer-cli/install-azd).
2. Overte: `azd version`
3. Prihláste sa: `azd auth login`

### Docker Desktop (voliteľné)

Docker je potrebný iba vtedy, ak chcete vytvárať kontajnery lokálne. Rozšírenie Foundry automaticky zabezpečí zostavenie počas nasadzovania.

1. Nainštalujte z [docs.docker.com/get-docker](https://docs.docker.com/get-docker/).
2. Overte: `docker info`

### Predplatné Azure a RBAC

1. Prihláste sa na stránke [portal.azure.com](https://portal.azure.com).
2. Prejdite na **Subscriptions** a skontrolujte, či je aspoň jedno predplatné v stave **Active**.
3. Poznačte si svoje **ID predplatného** – budete ho potrebovať v module 01.

![Panel Subscriptions na Azure Portali so zobrazeným aktívnym predplatným a jeho ID](../../../../../translated_images/sk/00-azure-portal-subscriptions.062ae2c370326bac.webp)

#### Tabuľka scenárov RBAC

[Nasadenie agenta hostovaného v cloude](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) vyžaduje oprávnenia **na dátové operácie** ktoré štandardné roly Azure `Owner` a `Contributor` neposkytujú. Pomocou tabuľky nižšie určite, ktoré roly potrebujete: **neobsahujú. Pomocou tabuľky nižšie určite, ktoré roly potrebujete:** potrebujete:

| Scenár | Požadované roly | Kam ich priradiť |
|----------|---------------|----------------------|
| Vytvorenie nového projektu Foundry | **Azure AI Owner** pre prostriedok Foundry | Prostriedok Foundry na Azure Portali |
| Nasadenie do existujúceho projektu (nové prostriedky) | **Azure AI Owner** + **Contributor** pre predplatné | Predplatné a prostriedok Foundry |
| Nasadenie do plne nakonfigurovaného projektu | **Reader** pre účet a **Azure AI User** pre projekt | Účet a projekt na Azure Portali |
| Iba lokálne testovanie (bez nasadenia) | **Azure AI User** pre projekt | Projekt na Azure Portali |

> **Dôležité:** Azure `Owner` a `Contributor` roly pokrývajú iba *správcovské* oprávnenia (operácií ARM). Potrebujete [**Azure AI User**](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry#built-in-roles) (alebo vyššiu rolu) na *dátové operácie* ako napríklad `agents/write` ktoré sú potrebné na vytváranie a nasadzovanie agentov.

## Pripojenie k projektu Foundry alebo jeho vytvorenie

![Príkazy Foundry Toolkit v palete príkazov VS Code](../../../../../translated_images/sk/01-command-palette-foundry-commands.a5967a795e0fc9be.webp)

1. Stlačte `Ctrl+Shift+P` → zadajte **Foundry Toolkit: Create Project** → vyberte túto možnosť.
2. Vyberte svoje **predplatné Azure** v rozbaľovacej ponuke.
3. Vyberte alebo vytvorte **skupinu prostriedkov** (napr. `rg-hosted-agents-workshop`).
4. Vyberte **oblasť** s podporou hostovaných agentov: `East US`, `West US 2`, alebo `Sweden Central`. Pozrite si [dostupnosť oblastí](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability).
5. Zadajte názov projektu (napr. `workshop-agents`).
6. Počkajte 2 až 5 minút, kým sa dokončí zriaďovanie. Vo VS Code sa zobrazí oznámenie o priebehu.
7. Po dokončení sa váš projekt zobrazí v bočnom paneli **Foundry Toolkit** v časti **My Resources**.

![Bočný panel Foundry Toolkit so zobrazeným projektom v časti My Resources a jeho uzlami Models a Agents](../../../../../translated_images/sk/02-foundry-sidebar-new-project.eb1e27c07d876c41.webp)

## Nasadenie modelu a priradenie RBAC

Váš hostovaný agent potrebuje model umelej inteligencie na generovanie odpovedí.

#### Matica výberu modelu
Podľa svojich potrieb si môžete vybrať z rôznych úrovní modelov:

| Model | Najvhodnejší na | Cena | Poznámky |
|-------|----------|------|-------|
| `gpt-4.1` | Kvalitné a dobre vystihnuté odpovede | Vyššia | Najlepšie výsledky, odporúča sa na záverečné testovanie |
| `gpt-4.1-mini/gpt-5-mini` | Rýchle iterácie za nižšiu cenu | Nižšia | Vhodný na vývoj v rámci workshopu a rýchle testovanie |
| `gpt-4.1-nano` | Jednoduché úlohy | Najnižšia | Najvýhodnejší, ale odpovede sú jednoduchšie |

1. Stlačte `Ctrl+Shift+P` → **Foundry Toolkit: Open Model Catalog** (alebo kliknite na **Model Catalog** v bočnom paneli v časti **Developer Tools** → **Discover**).
2. Vyhľadajte **gpt-4.1** v katalógu.
3. Nájdite **OpenAI GPT-4.1-mini** (alebo `gpt-5-mini` pre vyššiu kvalitu) a kliknite na **Deploy**.

![Katalóg modelov zobrazujúci modely gpt-4.1 dostupné na nasadenie do Microsoft Foundry](../../../../../translated_images/sk/02-model-catalog-gpt41.4a48eddc2c53e3cc.webp)

4. V konfigurácii nasadenia:
   - **Názov nasadenia:** Ponechajte predvolený názov alebo zadajte vlastný. **Zapamätajte si tento názov.**
   - **Cieľ:** Vyberte **Deploy to Foundry Toolkit** → vyberte svoj projekt.
5. Kliknite na **Deploy** a počkajte 1 až 3 minúty.

> **Odporúčanie:** Použite `gpt-4.1-mini/gpt-5-mini` pre tento workshop – je rýchly, cenovo dostupný a poskytuje dobré výsledky.

### Poznačte si svoje hodnoty

Po nasadení si poznačte tieto dve hodnoty (budete ich potrebovať v module 03):

| Hodnota | Kde ju nájdete |
|-------|-----------------|
| **Koncový bod projektu** | Kliknite na svoj projekt v bočnom paneli → v podrobnom zobrazení sa zobrazí URL (napr. `https://<account>.services.ai.azure.com/api/projects/<project>`) |
| **Názov nasadenia modelu** | Rozbaľte projekt → **Models** → názov vedľa nasadeného modelu (napr. `gpt-4.1-mini/gpt-5-mini`) |

### Priradenie roly RBAC

> ⚠️ **Toto je krok, na ktorý sa najčastejšie zabúda.** Bez správnej roly zlyhá nasadenie v module 05.

#### Ktorú rolu potrebujem?
V závislosti od vášho scenára potrebujete tieto kombinácie rolí:

| Scenár | Požadované roly | Kam ich priradiť |
|----------|---------------|----------------------|
| Vytvorenie nového projektu Foundry | **Azure AI Owner** pre prostriedok Foundry | Prostriedok Foundry na Azure Portali |
| Nasadenie do existujúceho projektu (nové prostriedky) | **Azure AI Owner** + **Contributor** pre predplatné | Predplatné a prostriedok Foundry |
| Nasadenie do plne nakonfigurovaného projektu | **Reader** pre účet a **Azure AI User** pre projekt | Účet a projekt na Azure Portali |

**Dôležité:** Azure `Owner` a `Contributor` roly pokrývajú iba *správcovské* oprávnenia. Potrebujete **Azure AI User** (alebo vyššiu rolu) na *dátové operácie* ako napríklad `agents/write` potrebné na vytváranie a nasadzovanie agentov.

1. Otvorte [portal.azure.com](https://portal.azure.com).
2. Vyhľadajte svoj **projekt Foundry** názov → kliknite na výsledok typu **"Foundry Toolkit project"** (NIE na nadradený účet).
3. Kliknite na **Riadenie prístupu (IAM)** v ľavom navigačnom paneli.
4. Kliknite na **+ Add** → **Add role assignment**.
5. **kartu Role:** Vyhľadajte **Azure AI User**, vyberte ho a kliknite na **Next**.
6. **kartu Members:** Vyberte **Používateľ, skupina alebo principal služby** → kliknite na **+ Select members** → nájdite a vyberte seba → kliknite na **Select**.
7. Kliknite na **Review + assign** → **Review + assign** ešte raz.
8. **Počkajte 1 až 2 minúty** na rozšírenie zmeny.

> **Prečo táto rola?** Azure `Owner`/`Contributor` udeľuje iba správcovské oprávnenia. Rola **Azure AI User** udeľuje `agents/write` oprávnenie na dátové operácie potrebné na vytváranie a nasadzovanie agentov. Pozrite si [dokumentáciu k RBAC vo Foundry](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry#built-in-roles).

![Stránka Access Control IAM na Azure Portali zobrazujúca priradenie roly Azure AI User](../../../../../translated_images/sk/02-azure-portal-iam-add-role.70e6e2c2c80f4c3f.webp)

</details>

<details>
<summary><strong>🅱️ Postup B – lokálny / bezplatná úroveň (nevyžaduje predplatné Azure)</strong></summary>

### Foundry Local

Foundry Local umožňuje spúšťať modely umelej inteligencie na vlastnom počítači – bez potreby cloudového účtu. K modelom Foundry Local môžete pristupovať cez Foundry Toolkit z katalógu modelov takto:

1. Prejdite do rozšírenia Foundry Toolkit.
2. V navigácii Foundry Toolkit prejdite do časti **Developer Tools** > a vyberte **Model Catalog**
3. V novom okne vyberte **local** na navigačnom paneli. 
4. Posuňte sa nadol k položke **Phi 4 Mini,** a kliknite na tlačidlo **pridať** zobrazí sa kontextové okno s informáciou o preberaní modelu.
5. Po stiahnutí modelu môžete pokračovať ďalším krokom.

</details>

### ✅ Kontrolný bod


- [ ] `Ctrl+Shift+P` → „Foundry Toolkit“ zobrazuje dostupné príkazy
- [ ] Rozšírenie Foundry Toolkit je nainštalované a bočný panel sa načíta bez chýb
- [ ] VS Code sa otvorí a funguje správne
- [ ] `python --version` zobrazuje verziu 3.12 alebo novšiu
- [ ] Ikona Foundry Toolkit je viditeľná na paneli aktivít VS Code
- [ ] **Postup A:** `az login` je úspešný, predplatné je v stave Active
- [ ] **Postup B:** Foundry Local je spustený (`foundry local status`)
- [ ] **Postup A:** Projekt Foundry je viditeľný v bočnom paneli, model je nasadený a rola Azure AI User je priradená
- [ ] **Postup B:** Foundry Local je spustený s modelom
- [ ] Poznačili ste si svoj **koncový bod** a **názov nasadenia modelu**



**Predchádzajúce:** [00 – Predpoklady](00-prerequisites.md) · **Ďalej:** [02 – Vytvorenie hostovaného agenta →](02-create-hosted-agent.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Vyhlásenie o zodpovednosti**:
Tento dokument bol preložený pomocou AI prekladateľskej služby [Co-op Translator](https://github.com/Azure/co-op-translator). Hoci sa snažíme o presnosť, vezmite prosím na vedomie, že automatické preklady môžu obsahovať chyby alebo nepresnosti. Pôvodný dokument v jeho natívnom jazyku by mal byť považovaný za autoritatívny zdroj. Pre kritické informácie sa odporúča profesionálny ľudský preklad. Nie sme zodpovední za žiadne nedorozumenia alebo nesprávne interpretácie vyplývajúce z použitia tohto prekladu.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->