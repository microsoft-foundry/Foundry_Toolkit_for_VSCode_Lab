# Modul 7 – Shrnutí a další kroky

⏱️ ~5 min

**Gratulujeme!** Vytvořili jste, otestovali a (pokud jste postupovali podle cesty A) nasadili hostovaného agenta AI pomocí Microsoft Foundry a Foundry Toolkit pro VS Code.

---

## Co jste vytvořili

Agenta typu **"Vysvětli mi to jako vedoucímu pracovníkovi"** který:
- Přijímá hlášení o technických incidentech nebo provozní aktualizace přes HTTP (`POST /responses`)
- Převádí je do stručných shrnutí srozumitelných pro vedení
- Dodržuje strukturovaný formát výstupu (Co se stalo / Dopad na podnikání / Další krok)
- Odmítá požadavky mimo téma a pokusy o vložení pokynu
- Běží jako kontejnerizovaný hostovaný agent ve službě Microsoft Foundry Agent Service

---

## Klíčové osvojené koncepty

| Koncept | Co jste si vyzkoušeli |
|---------|-------------------|
| **Architektura Agent Framework** | `FoundryChatClient` → `Agent` → `ResponsesHostServer` pipeline |
| **Životní cyklus hostovaného agenta** | Vytvoření kostry → Konfigurace → Místní testování → Nasazení → Ověření v cloudu |
| **Tvorba systémového pokynu** | Role, cílová skupina, formát výstupu, pravidla, bezpečnostní omezení a příklady |
| **Rozdíly mezi místním a hostovaným prostředím** | Identita (osobní přihlašovací údaje vs. spravovaná identita), koncový bod, síťová cesta |
| **Bezpečnostní hranice** | Ochrana před vložením pokynu, dodržování role, vhodné řešení okrajových případů |
| **Pracovní postup Foundry Toolkit** | Vytvoření projektu, nasazení modelu, vytvoření kostry agenta, Agent Inspector, nasazení jedním kliknutím |

---

## Co jste dokončili

### Cesta A (předplatné Foundry)

- [x] Nastavili jste Foundry Toolkit a vytvořili projekt Foundry s nasazeným modelem
- [x] Vytvořili jste kostru hostovaného agenta s automaticky generovanou strukturou projektu
- [x] Napsali jste strukturované pokyny pro agenta s bezpečnostními pravidly
- [x] Místně jste otestovali 3 funkční scénáře (Agent Inspector)
- [x] Nasadili jste agenta do Foundry Agent Service (kontejnerizovaného)
- [x] Ověřili jste agenta v cloudovém hřišti pomocí 4 okrajových případů a/bezpečnostních testů

### Cesta B (Foundry Local)

- [x] Nastavili jste Foundry Toolkit s místním koncovým bodem modelu
- [x] Vytvořili jste kostru projektu hostovaného agenta
- [x] Napsali jste strukturované pokyny pro agenta s bezpečnostními pravidly
- [x] Místně jste otestovali 3 funkční scénáře
- [x] Ověřili jste chování agenta bez nutnosti využívat cloudové prostředky

---

## Další kroky

### Pokračujte v učení

| Zdroj | Popis |
|----------|-------------|
| **[Praktické cvičení 02 – Orchestrace více agentů](../../lab02-multi-agent/docs/README.md)** | Vytvořte pracovní postup se 4 agenty (Vyhodnocení shody životopisu s pracovním místem →) pomocí vzorů orchestrace |
| **[Přidejte agentovi nástroje](https://learn.microsoft.com/azure/foundry/agents/concepts/tool-catalog)** | Propojte API, databáze nebo vlastní funkce prostřednictvím katalogu nástrojů |
| **[Přidejte znalosti (RAG)](https://learn.microsoft.com/azure/foundry/agents/concepts/what-is-foundry-iq)** | Podložte odpovědi agenta dokumenty, vektorovými úložišti nebo vyhledáváním Bing |
| **[Dokumentace Microsoft Foundry](https://learn.microsoft.com/azure/foundry/)** | Úplná referenční dokumentace platformy |
| **[Referenční příručka SDK Agent Framework](https://learn.microsoft.com/agent-framework/)** | Dokumentace API pro `agent-framework` balíček |
| **[Foundry Toolkit – Co je nového](https://marketplace.visualstudio.com/items?itemName=ms-windows-ai-studio.windows-ai-studio&ssr=false#version-history)** | Poznámky k vydáním rozšíření a seznam změn |

### Nápady na rozšíření agenta

- **Přidejte nástroj pro práci s datem** – Agent může do shrnutí zahrnout kontext „k dnešnímu dni“
- **Připojte databázi incidentů** – Načítejte skutečné podrobnosti o incidentech pomocí funkce nástroje
- **Přidejte nástroj pro vyhledávání Bing** – Agent může vyhledat aktuální zprávy a získat další kontext
- **Vyzkoušejte různé modely** – Porovnejte `gpt-4.1` s `gpt-4.1-mini` kvalitu výstupu
- **Vyhodnocujte pomocí Foundry** – Pomocí funkce Vyhodnocení změřte kvalitu agenta ve velkém měřítku

### Pro uživatele cesty B: přechod k nasazení v cloudu

Až budete připraveni nasadit agenta do cloudu:
1. Získejte předplatné Azure ([azure.microsoft.com/zdarma](https://azure.microsoft.com/free/))
2. Dokončete [Modul 01, Nastavení](01-setup.md#step-2-set-up-based-on-your-access) (vytvořte projekt, nasaďte model, přiřaďte RBAC)
3. Aktualizujte svůj `.env` koncovým bodem projektu Foundry a názvem nasazení modelu
4. Pokračujte od [Modul 05 – Nasazení do Foundry](05-deploy-to-foundry.md)

---

## Vyčištění prostředků (volitelné)

Pokud chcete odstranit prostředky Azure vytvořené během tohoto workshopu:

### Možnost 1: Odstraňte skupinu prostředků (odstraní vše)

```bash
az group delete --name rg-hosted-agents-workshop --yes --no-wait
```

### Možnost 2: Odstraňte pouze hostovaného agenta

1. Otevřete [ai.azure.com](https://ai.azure.com) → svůj projekt → **Vytvořit** → **Agenti**.
2. Klikněte na svého agenta → klikněte na **Odstranit**.

### Možnost 3: Odstraňte nasazení modelu

1. Na bočním panelu Foundry rozbalte svůj projekt → **Modely**.
2. Klikněte pravým tlačítkem na nasazení modelu → **Odstranit**.

> **Poznámka k nákladům:** Hostovaní agenti generují náklady pouze během provozu. Pokud agenta zastavíte nebo odstraníte, nebudou vám dále účtovány žádné poplatky. Nasazení modelu může být zpoplatněno malou částkou za rezervovanou kapacitu – pokud ho už nepotřebujete, odstraňte ho.

---

**Předchozí:** [06 – Ověření v Playground](06-verify-in-playground.md) · **Další:** [08 – Řešení potíží (Referenční příručka) →](08-troubleshooting.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Prohlášení o omezení odpovědnosti**:
Tento dokument byl přeložen pomocí AI překladatelské služby [Co-op Translator](https://github.com/Azure/co-op-translator). Přestože usilujeme o co největší přesnost, mějte prosím na paměti, že automatizované překlady mohou obsahovat chyby nebo nepřesnosti. Originální dokument v jeho mateřském jazyce by měl být považován za autoritativní zdroj. Pro kritické informace se doporučuje profesionální lidský překlad. Nejsme odpovědní za jakékoli nedorozumění nebo nesprávné interpretace vzniklé použitím tohoto překladu.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->