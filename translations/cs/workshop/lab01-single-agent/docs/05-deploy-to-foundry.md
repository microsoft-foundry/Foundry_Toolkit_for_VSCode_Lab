# Modul 5 - Nasazení do služby Foundry Agent

⏱️ ~10 min

> ⚠️ **Uživatelé cesty B:** Tento modul vyžaduje předplatné Foundry. Pokud používáte Foundry Local, přejděte na [Modul 07 - Shrnutí](07-summary.md). Úspěšně jste dokončili lokální vývojový proces!

V tomto modulu nasadíte svého lokálně testovaného agenta do Microsoft Foundry jako **Hostovaného agenta**. Nasazení sestaví obraz kontejneru, odešle ho do Azure Container Registry a spustí agenta v spravované infrastruktuře Foundry.

### Pipeline nasazení

```mermaid
flowchart LR
    A["Dockerfile
    main.py"] -->|docker build| B["Container
    Image"]
    B -->|docker push| C["Azure Container
    Registry (ACR)"]
    C -->|register agent| D["Foundry Agent
    Service"]
    D -->|start container| E["/responses
    endpoint ready"]

    style A fill:#9B59B6,color:#fff
    style B fill:#9B59B6,color:#fff
    style C fill:#E67E22,color:#fff
    style D fill:#3498DB,color:#fff
    style E fill:#27AE60,color:#fff
```

---

## Kontrola předpokladů

Před nasazením ověřte:

- [ ] Agent projde všemi 3 lokálními scénáři z [Modulu 04](04-test-locally.md)
- [ ] Máte roli **Azure AI User** na úrovni projektu ([Modul 01, Přiřazení RBAC](01-setup.md#deploy-a-model--assign-rbac))
- [ ] Jste přihlášeni do Azure ve VS Code (ikona účtu zobrazuje vaše jméno)

---

## Krok 1: Zahájení nasazení

### Možnost A: Nasazení z Agent Inspectoru (doporučeno)

Pokud je Agent Inspector otevřený (po testování):
1. Klikněte na tlačítko **Deploy** v pravém horním rohu (ikonka mraku ↑).

### Možnost B: Nasazení z příkazové palety

1. Stiskněte `Ctrl+Shift+P` → **Foundry Toolkit: Deploy Hosted Agent**.

---

## Krok 2: Konfigurace nasazení

Průvodce vás požádá o:

![Project Config](../../../../../translated_images/cs/05-foundry-project-setup.ca6ad16a6484e054.webp)

| Výzva | Výběr |
|--------|-----------|
| **Předplatné** | Vaše Azure předplatné |
| **Cílový projekt** | Váš Foundry projekt (např. `workshop-agents`) |

Klikněte na **další** pro konfiguraci agenta.

![Basics config](../../../../../translated_images/cs/05-configure-basics.4d5f3d6b0d96f033.webp)

| Výzva | Výběr |
|--------|-----------|
| **Metoda nasazení** | Kontejner |
| **Registr kontejneru** | **Výchozí ACR** (Microsoft Foundry za vás vytvoří a spravuje) |
| **Nasadit do** | Nový agent (jméno, `executive-summary-agent`) |

Klikněte na **další** pro kontrolu a nasazení agenta.

![Review and deploy](../../../../../translated_images/cs/05-review-deploy.12b449d426bff886.webp)

| Výzva | Výběr |
|--------|-----------|
| **CPU a paměť** | **0.5 CPU jader, 1.0 Gi paměti** (výchozí – dostačující pro workshop) |

---

## Krok 3: Nasazení a monitorování

1. Klikněte na **Deploy**.
2. Sledujte panel **Výstup** (vyberte **Microsoft Foundry** z rozbalovacího seznamu).
3. Nasazení projde těmito kroky:
   - **Docker build** - sestaví kontejner z vašeho Dockerfile
   - **Docker push** - odešle obraz do ACR (1–3 min při prvním nasazení)
   - **Registrace agenta** - vytvoří hostovaného agenta ve Foundry
   - **Start kontejneru** - spustí s identitou spravovanou systémem

4. Po dokončení se zobrazí oznámení:
   > **executive-summary-agent byl úspěšně nasazen.** `View logs` `Run agent`

5. Klikněte na **Run agent** pro otevření Agent Playground.

![Úspěšné nasazení zobrazující Agent Playground se stavem Running](../../../../../translated_images/cs/05-deployed-asset.b59e6a5eef31c0b1.webp)

### Stavové hodnoty nasazení

| Stav | Význam |
|--------|---------|
| **Running** | Kontejner připraven, agent reaguje |
| **Pending** | Kontejner se spouští – počkejte 30–60 sekund |
| **Failed** | Zkontrolujte logy (viz řešení problémů níže) |

---

## Běžné chyby při nasazení

| Chyba | Hlavní příčina | Řešení |
|-------|-----------|-----|
| `agents/write` zamítnutí oprávnění | Chybí role **Azure AI User** na úrovni projektu | [Modul 01, Přiřazení RBAC](01-setup.md#deploy-a-model--assign-rbac) |
| Docker neběží | Docker Desktop není spuštěn | Spusťte Docker Desktop → ověřte `docker info` |
| Autorizace ACR | Spravovaná identita nemůže stáhnout obraz | Viz [Modul 08 - Řešení problémů](08-troubleshooting.md) |

---

### ✅ Kontrolní bod

- [ ] Nasazení dokončeno bez chyb
- [ ] Agent se zobrazuje na kartě **Hosted Agent**, když kliknete na **Agents** v postranním panelu Foundry Toolkit ve vašem projektu
- [ ] Stav kontejneru ukazuje **Running**
- [ ] Karta Agent Playground otevřená zobrazující podrobnosti o agentovi a URL koncového bodu

---

**Předchozí:** [04 - Testování lokálně](04-test-locally.md) · **Další:** [06 - Ověření v Playground →](06-verify-in-playground.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Prohlášení o omezení odpovědnosti**:
Tento dokument byl přeložen pomocí AI překladatelské služby [Co-op Translator](https://github.com/Azure/co-op-translator). Přestože usilujeme o co největší přesnost, mějte prosím na paměti, že automatizované překlady mohou obsahovat chyby nebo nepřesnosti. Originální dokument v jeho mateřském jazyce by měl být považován za autoritativní zdroj. Pro kritické informace se doporučuje profesionální lidský překlad. Nejsme odpovědní za jakékoli nedorozumění nebo nesprávné interpretace vzniklé použitím tohoto překladu.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->