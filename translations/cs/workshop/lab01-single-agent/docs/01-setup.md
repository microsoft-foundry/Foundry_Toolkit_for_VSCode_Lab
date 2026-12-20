# Nastavení: rozšíření, projekt a model

⏱️ ~15 min

V tomto modulu nainstalujete a ověříte rozšíření Foundry Toolkit, vytvoříte (nebo se připojíte k) projektu Foundry a nasadíte model, který bude váš agent používat.

## Krok 1: Instalace Foundry Toolkit

**Foundry Toolkit pro VS Code** je hlavní rozšíření pro tento workshop. Umožňuje vytvářet projekty, nasazovat modely, vytvářet základní strukturu agentů, lokálně testovat (Agent Inspector)a nasazovat do cloudu – to vše přímo z VS Code.

1. Otevřete VS Code a stisknutím `Ctrl+Shift+X` otevřete panel **Rozšíření** .
2. Vyhledejte **Foundry Toolkit**.
3. Nainstalujte **Foundry Toolkit pro VS Code** (Vydavatel: Microsoft, ID: `ms-windows-ai-studio.windows-ai-studio`).
4. Po instalaci se ikona **Foundry Toolkit** zobrazí na panelu aktivit (v levém bočním panelu).

> *Poznámka: Ve starších verzích rozšíření se na panelu aktivit může zobrazovat „AI TOOLKIT“. Funkce jsou totožné.*

![Ikona Foundry Toolkit vybraná na panelu aktivit VS Code, v bočním panelu je zobrazena položka My Resources (projekt s položkami Models, Agents, Tools, Knowledge a Evaluations) a Developer Tools](../../../../../translated_images/cs/01-foundry-sidebar-view.38c79ec78b053df4.webp)

## Krok 2: Nastavení podle vašeho přístupu

> **Vyberte svou cestu:** Rozbalte níže část odpovídající vašemu nastavení. Stačí dokončit **jednu** cestu.

<details>
<summary><strong>🅰️ Cesta A – Azure cloud (vyžaduje předplatné Azure)</strong></summary>

### Azure CLI

1. Nainstalujte z [learn.microsoft.com/cli/azure/install-azure-cli](https://learn.microsoft.com/cli/azure/install-azure-cli).
2. Ověřte: `az --version` (očekávejte verzi 2.80.0 nebo novější).
3. Přihlaste se: `az login`

### Možnosti ověřování

Microsoft Agent Framework [Microsoft Agent Framework](https://learn.microsoft.com/agent-framework/overview/) používá [`DefaultAzureCredential`](https://learn.microsoft.com/azure/developer/python/sdk/authentication/credential-chains#defaultazurecredential-overview) který postupně zkouší několik metod ověřování. Vyberte tu, která vyhovuje vašemu prostředí:

#### Možnost 1: Účty VS Code (doporučeno pro workshopy)
1. Klikněte na ikonu **Účty** ikonu (silueta osoby) v levém dolním rohu VS Code.
2. Vyberte **Přihlásit se pro používání Microsoft Foundry** (nebo **Přihlásit se pomocí Azure**).
3. Otevře se prohlížeč – přihlaste se pomocí účtu Azure, který má přístup k vašemu předplatnému.
4. Vraťte se do VS Code. V levém dolním rohu by se měl zobrazit název vašeho účtu.

#### Možnost 2: Azure CLI
```bash
az login
az account set --subscription "<your-subscription-id>"
```

#### Možnost 3: Instanční objekt (podnikové prostředí/CI)
V uzamčených prostředích nebo pro CI/CD kanály nastavte v souboru následující proměnné prostředí: `.env` souboru:
```env
AZURE_TENANT_ID=<your-tenant-id>
AZURE_CLIENT_ID=<your-client-id>
AZURE_CLIENT_SECRET=<your-client-secret>
```

> **Jak `DefaultAzureCredential` funguje:** Nejprve zkouší proměnné prostředí, poté spravovanou identitu, přihlášení přes VS Code a nakonec Azure CLI – použije první úspěšnou metodu. Viz [dokumentace k řetězci přihlašovacích údajů](https://learn.microsoft.com/azure/developer/python/sdk/authentication/credential-chains#defaultazurecredential-overview).

### Azure Developer CLI (azd)

1. Nainstalujte: `winget install microsoft.azd` (Windows) nebo se podívejte na [pokyny k instalaci](https://learn.microsoft.com/azure/developer/azure-developer-cli/install-azd).
2. Ověřte: `azd version`
3. Přihlaste se: `azd auth login`

### Docker Desktop (volitelné)

Docker potřebujete pouze v případě, že chcete vytvářet kontejnery lokálně. Rozšíření Foundry automaticky zajistí sestavení během nasazení.

1. Nainstalujte z [docs.docker.com/get-docker](https://docs.docker.com/get-docker/).
2. Ověřte: `docker info`

### Předplatné Azure a RBAC

1. Přihlaste se na [portal.azure.com](https://portal.azure.com).
2. Přejděte do části **Předplatná** a ověřte, že alespoň jedno má stav **Aktivní**.
3. Poznamenejte si své **ID předplatného** – budete ho potřebovat v modulu 01.

![Panel Předplatná na portálu Azure zobrazující aktivní předplatné s jeho ID](../../../../../translated_images/cs/00-azure-portal-subscriptions.062ae2c370326bac.webp)

#### Tabulka scénářů RBAC

[Hostovaný agent](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) nasazení vyžaduje **oprávnění k datovým akcím** která standardní role Azure `Owner` a `Contributor` role neposkytují **ne** Z níže uvedené tabulky zjistěte, které role potřebujete:

| Scénář | Požadované role | Kde je přiřadit |
|----------|---------------|----------------------|
| Vytvoření nového projektu Foundry | **Azure AI Owner** u prostředku Foundry | Prostředek Foundry na portálu Azure |
| Nasazení do existujícího projektu (nové prostředky) | **Azure AI Owner** + **Contributor** v předplatném | Předplatné + prostředek Foundry |
| Nasazení do plně nakonfigurovaného projektu | **Reader** u účtu + **Azure AI User** u projektu | Účet + projekt na portálu Azure |
| Pouze místní testování (bez nasazení) | **Azure AI User** u projektu | Projekt na portálu Azure |

> **Důležité:** Role Azure `Owner` a `Contributor` pokrývají pouze *správu* oprávnění (operace ARM). Pro [**Azure AI User**](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry#built-in-roles) (nebo vyšší) potřebujete *datové akce* jako je `agents/write` která je nutná k vytváření a nasazování agentů.

## Připojení k projektu Foundry nebo jeho vytvoření

![Příkazy Foundry Toolkit v paletě příkazů VS Code](../../../../../translated_images/cs/01-command-palette-foundry-commands.a5967a795e0fc9be.webp)

1. Stiskněte `Ctrl+Shift+P` → zadejte **Foundry Toolkit: Create Project** → vyberte příkaz.
2. Vyberte své **předplatné Azure** z rozevírací nabídky.
3. Vyberte nebo vytvořte **skupinu prostředků** (např.‌ `rg-hosted-agents-workshop`).
4. Vyberte **oblast** s podporou hostovaných agentů: `East US`, `West US 2`, nebo `Sweden Central`. Viz [dostupnost oblastí](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability).
5. Zadejte název projektu (např.‌ `workshop-agents`).
6. Počkejte 2–5 minut, než se prostředky zřídí. Ve VS Code se zobrazí oznámení o průběhu.
7. Po dokončení se projekt zobrazí v bočním panelu **Foundry Toolkit** v části **My Resources**.

![Boční panel Foundry Toolkit zobrazující projekt v části My Resources s uzly Models a Agents](../../../../../translated_images/cs/02-foundry-sidebar-new-project.eb1e27c07d876c41.webp)

## Nasazení modelu a přiřazení RBAC

Hostovaný agent potřebuje model AI pro generování odpovědí.

#### Matice výběru modelu
Podle svých potřeb si můžete vybrat z různých úrovní modelů:

| Model | Nejvhodnější pro | Cena | Poznámky |
|-------|----------|------|-------|
| `gpt-4.1` | Kvalitní a propracované odpovědi | Vyšší | Nejlepší výsledky, doporučeno pro závěrečné testování |
| `gpt-4.1-mini/gpt-5-mini` | Rychlé iterace, nižší náklady | Nižší | Vhodný pro vývoj v rámci workshopu a rychlé testování |
| `gpt-4.1-nano` | Jednoduché úlohy | Nejnižší | Nejúspornější, ale poskytuje jednodušší odpovědi |

1. Stiskněte `Ctrl+Shift+P` → **Foundry Toolkit: Open Model Catalog** (nebo klikněte na **Model Catalog** v bočním panelu v části **Developer Tools** → **Discover**).
2. Vyhledejte **gpt-4.1** v katalogu.
3. Vyhledejte **OpenAI GPT-4.1-mini** (nebo `gpt-5-mini` pro vyšší kvalitu) a klikněte na **Nasadit**.

![Katalog modelů zobrazující modely gpt-4.1 dostupné k nasazení do Microsoft Foundry](../../../../../translated_images/cs/02-model-catalog-gpt41.4a48eddc2c53e3cc.webp)

4. V konfiguraci nasazení:
   - **Název nasazení:** Ponechte výchozí název nebo zadejte vlastní. **Tento název si zapamatujte.**
   - **Cíl:** Vyberte **Nasadit do Foundry Toolkit** → zvolte svůj projekt.
5. Klikněte na **Nasadit** a počkejte 1–3 minuty.

> **Doporučení:** Pro workshop použijte `gpt-4.1-mini/gpt-5-mini` – je rychlý, cenově dostupný a poskytuje dobré výsledky.

### Poznamenejte si své hodnoty

Po nasazení si poznamenejte tyto dvě hodnoty (budete je potřebovat v modulu 03):

| Hodnota | Kde ji najít |
|-------|-----------------|
| **Koncový bod projektu** | Klikněte na projekt v bočním panelu → v podrobném zobrazení se zobrazí adresa URL (např.‌ `https://<account>.services.ai.azure.com/api/projects/<project>`) |
| **Název nasazení modelu** | Rozbalte projekt → **Models** → název vedle nasazeného modelu (např.‌ `gpt-4.1-mini/gpt-5-mini`) |

### Přiřazení role RBAC

> ⚠️ **Tento krok se nejčastěji opomíjí.** Bez správné role nasazení v modulu 05 selže.

#### Jakou roli potřebuji?
V závislosti na scénáři potřebujete následující kombinace rolí:

| Scénář | Požadované role | Kde je přiřadit |
|----------|---------------|----------------------|
| Vytvoření nového projektu Foundry | **Azure AI Owner** u prostředku Foundry | Prostředek Foundry na portálu Azure |
| Nasazení do existujícího projektu (nové prostředky) | **Azure AI Owner** + **Contributor** v předplatném | Předplatné + prostředek Foundry |
| Nasazení do plně nakonfigurovaného projektu | **Reader** u účtu + **Azure AI User** u projektu | Účet + projekt na portálu Azure |

**Důležité:** Role Azure `Owner` a `Contributor` pokrývají pouze *správu* oprávnění. Potřebujete **Azure AI User** (nebo vyšší) pro *datové akce* jako je `agents/write` vyžadováno pro vytváření a nasazování agentů.

1. Otevřete [portal.azure.com](https://portal.azure.com).
2. Vyhledejte název svého **projektu Foundry** → klikněte na výsledek typu **"Foundry Toolkit project"** (NIKOLI nadřazený účet).
3. Klikněte na **Řízení přístupu (IAM)** v levé navigaci.
4. Klikněte na **+ Přidat** → **Přidat přiřazení role**.
5. **Karta Role:** Vyhledejte **Azure AI User**, vyberte ji a klikněte na **Další**.
6. **Karta Členové:** Vyberte **Uživatel, skupina nebo instanční objekt** → klikněte na **+ Vybrat členy** → vyhledejte a vyberte sebe → klikněte na **Vybrat**.
7. Klikněte na **Zkontrolovat a přiřadit** → **Zkontrolovat a přiřadit** ještě jednou.
8. **Počkejte 1–2 minuty** na rozšíření změn.

> **Proč tato role?** Role Azure `Owner`/`Contributor` udělují pouze oprávnění ke správě. Role **Azure AI User** uděluje oprávnění k `agents/write` datové akci potřebné k vytváření a nasazování agentů. Viz [dokumentace k RBAC ve Foundry](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry#built-in-roles).

![Stránka Řízení přístupu (IAM) na portálu Azure zobrazující přiřazení role Azure AI User](../../../../../translated_images/cs/02-azure-portal-iam-add-role.70e6e2c2c80f4c3f.webp)

</details>

<details>
<summary><strong>🅱️ Cesta B – místní / bezplatná úroveň (není potřeba předplatné Azure)</strong></summary>

### Foundry Local

Foundry Local umožňuje spouštět modely AI na vlastním počítači – bez cloudového účtu. K modelům Foundry Local můžete přes Foundry Toolkit přistupovat prostřednictvím katalogu modelů takto:

1. Přejděte do rozšíření Foundry Toolkit.
2. V navigaci Foundry Toolkit přejděte do části **Developer Tools** > a vyberte **Model Catalog**
3. V novém okně vyberte **local** na navigačním panelu. 
4. Posuňte stránku dolů k položce **Phi 4 Mini,** a klikněte na tlačítko **přidat** zobrazí se vyskakovací okno s informací, že se model stahuje.
5. Po stažení modelu můžete pokračovat dalším krokem.

</details>

### ✅ Kontrolní bod


- [ ] `Ctrl+Shift+P` → „Foundry Toolkit“ zobrazuje dostupné příkazy
- [ ] Rozšíření Foundry Toolkit je nainstalované a boční panel se načítá bez chyb
- [ ] VS Code se správně otevírá a funguje
- [ ] `python --version` zobrazuje verzi 3.12 nebo novější
- [ ] Ikona Foundry Toolkit je viditelná na panelu aktivit VS Code
- [ ] **Cesta A:** `az login` proběhne úspěšně, předplatné je aktivní
- [ ] **Cesta B:** Foundry Local je spuštěné (`foundry local status`)
- [ ] **Cesta A:** Projekt Foundry je viditelný v bočním panelu, model je nasazený a role Azure AI User je přiřazená
- [ ] **Cesta B:** Foundry Local běží s modelem
- [ ] Poznamenali jste si **koncový bod** a **název nasazení modelu**



**Předchozí:** [00 – Požadavky](00-prerequisites.md) · **Další:** [02 – Vytvoření hostovaného agenta →](02-create-hosted-agent.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Prohlášení o omezení odpovědnosti**:
Tento dokument byl přeložen pomocí AI překladatelské služby [Co-op Translator](https://github.com/Azure/co-op-translator). Přestože usilujeme o co největší přesnost, mějte prosím na paměti, že automatizované překlady mohou obsahovat chyby nebo nepřesnosti. Originální dokument v jeho mateřském jazyce by měl být považován za autoritativní zdroj. Pro kritické informace se doporučuje profesionální lidský překlad. Nejsme odpovědní za jakékoli nedorozumění nebo nesprávné interpretace vzniklé použitím tohoto překladu.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->