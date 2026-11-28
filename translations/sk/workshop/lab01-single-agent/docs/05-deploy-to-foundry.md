# Modul 5 - Nasadenie do služby Foundry Agent

⏱️ ~10 min

> ⚠️ **Používatelia cesty B:** Tento modul vyžaduje predplatné Foundry. Ak používate Foundry Local, preskočte na [Modul 07 - Zhrnutie](07-summary.md). Úspešne ste dokončili lokálny vývojový pracovný postup!

V tomto module nasadíte svoj lokálne otestovaný agent do Microsoft Foundry ako **Hosťovaný agent**. Nasadenie vytvorí obraz kontajnera, odošle ho do Azure Container Registry a spustí agenta na spravovanej infraštruktúre Foundry.

### Pipeline nasadenia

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

## Kontrola predpokladov

Pred nasadením si overte:

- [ ] Agent úspešne prejde všetkými 3 lokálnymi scenármi z [Modulu 04](04-test-locally.md)
- [ ] Máte rolu **Azure AI User** na úrovni projektu ([Modul 01, Priradenie RBAC](01-setup.md#deploy-a-model--assign-rbac))
- [ ] Ste prihlásený do Azure vo VS Code (ikona účtu zobrazuje vaše meno)

---

## Krok 1: Spustenie nasadenia

### Možnosť A: Nasadiť z Agent Inspector (odporúčané)

Ak je Agent Inspector otvorený (z testovania):
1. Kliknite na tlačidlo **Nasadiť** v pravom hornom rohu (ikona cloudu ↑).

### Možnosť B: Nasadiť z Command Palette

1. Stlačte `Ctrl+Shift+P` → **Foundry Toolkit: Deploy Hosted Agent**.

---

## Krok 2: Konfigurácia nasadenia

Sprievodca vás vyzve na:

![Project Config](../../../../../translated_images/sk/05-foundry-project-setup.ca6ad16a6484e054.webp)

| Výzva | Výber |
|--------|-----------|
| **Predplatné** | Vaše Azure predplatné |
| **Cieľový projekt** | Váš projekt Foundry (napr. `workshop-agents`) |

Kliknite **ďalej** pre konfiguráciu agenta.

![Basics config](../../../../../translated_images/sk/05-configure-basics.4d5f3d6b0d96f033.webp)

| Výzva | Výber |
|--------|-----------|
| **Metóda nasadenia** | Kontajner |
| **Register kontajnerov** | **Predvolený ACR** (Microsoft Foundry ho vytvorí a spravuje za vás) |
| **Nasadiť do** | Nový agent (meno, `executive-summary-agent`) |

Kliknite **ďalej** pre kontrolu a nasadenie agenta.

![Review and deploy](../../../../../translated_images/sk/05-review-deploy.12b449d426bff886.webp)

| Výzva | Výber |
|--------|-----------|
| **CPU a pamäť** | **0.5 CPU jadra, 1.0 Gi pamäti** (predvolené - postačujúce pre workshop) |

---

## Krok 3: Nasadenie a monitorovanie

1. Kliknite na **Nasadiť**.
2. Sledujte panel **Výstup** (zo zoznamu vyberte **Microsoft Foundry**).
3. Nasadenie prebieha týmito krokmi:
   - **Docker build** - zostaví kontajner z vášho Dockerfile
   - **Docker push** - odosiela image do ACR (1–3 min pri prvom nasadení)
   - **Registrácia agenta** - vytvorí hosťovaného agenta vo Foundry
   - **Štart kontajnera** - spustí sa so spravovanou identitou systému

4. Po dokončení sa zobrazí oznámenie:
   > **executive-summary-agent bol úspešne nasadený.** `View logs` `Run agent`

5. Kliknite na **Spustiť agenta** pre otvorenie Agent Playground.

![Nasadenie úspešné, zobrazuje Agent Playground so stavom Beží](../../../../../translated_images/sk/05-deployed-asset.b59e6a5eef31c0b1.webp)

### Hodnoty stavu nasadenia

| Stav | Význam |
|--------|---------|
| **Beží** | Kontajner pripravený, agent odpovedá |
| **Čaká** | Kontajner sa štartuje - počkajte 30–60 sekúnd |
| **Zlyhalo** | Skontrolujte logy (pozri riešenie problémov nižšie) |

---

## Bežné chyby pri nasadení

| Chyba | Hlavná príčina | Riešenie |
|-------|-----------|-----|
| `agents/write` odmietnutý prístup | Chýba rola **Azure AI User** na úrovni projektu | [Modul 01, Priradiť RBAC](01-setup.md#deploy-a-model--assign-rbac) |
| Docker beží | Docker Desktop nie je spustený | Spustite Docker Desktop → overte `docker info` |
| Autorizácia ACR | Spravovaná identita nemôže stiahnuť image | Pozri [Modul 08 - Riešenie problémov](08-troubleshooting.md) |

---

### ✅ Kontrolný bod

- [ ] Nasadenie dokončené bez chýb
- [ ] Agent sa zobrazuje na karte **Hosted Agent** po kliknutí na **Agents** v bočnom paneli Foundry Toolkit pod vaším projektom
- [ ] Stav kontajnera ukazuje **Running**
- [ ] Otvorená karta Agent Playground zobrazuje detaily agenta a URL koncového bodu

---

**Predchádzajúce:** [04 - Testovanie lokálne](04-test-locally.md) · **Ďalšie:** [06 - Overiť v Playground →](06-verify-in-playground.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Vyhlásenie o zodpovednosti**:
Tento dokument bol preložený pomocou AI prekladateľskej služby [Co-op Translator](https://github.com/Azure/co-op-translator). Hoci sa snažíme o presnosť, vezmite prosím na vedomie, že automatické preklady môžu obsahovať chyby alebo nepresnosti. Pôvodný dokument v jeho natívnom jazyku by mal byť považovaný za autoritatívny zdroj. Pre kritické informácie sa odporúča profesionálny ľudský preklad. Nie sme zodpovední za žiadne nedorozumenia alebo nesprávne interpretácie vyplývajúce z použitia tohto prekladu.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->