# Modul 7 – Overenie v Playground

⏱️ ~10 min

V tomto module otestujete nasadený pracovný postup s viacerými agentmi vo VS Code a Foundry Portal a overíte, že sa agent správa rovnako ako pri lokálnom testovaní.

---

## Prečo testovať znova po nasadení?

Hostované prostredie sa v niekoľkých dôležitých ohľadoch líši od lokálneho:

| | Lokálne | Hostované |
|--|-------|--------|
| **Identita** | Vaše osobné prihlásenie (`DefaultAzureCredential`) | Vyhradená identita Entra pre každého agenta (automaticky zriadená pri nasadení) |
| **Koncový bod** | `http://localhost:8088/responses` | Spravovaná URL Foundry Agent Service |
| **Sieť** | Váš počítač → Azure OpenAI + MCP | Chrbticová sieť Azure (nižšia latencia) |

Nesprávne nakonfigurovaná premenná prostredia, problém s RBAC alebo zablokované odchádzajúce volanie MCP sa prejaví práve tu.

---

## Možnosť A: Testovanie vo VS Code Playground (najprv odporúčané)

### Krok 1: Prejdite na hostovaného agenta

1. Kliknite na ikonu **Foundry Toolkit** na paneli aktivít.
2. V časti **My Resources**, kliknite na **Agents** v rámci svojho projektu vyberte kartu **Hosted Agent** a potom kliknite na svojho agenta.

![Playground hostovaného agenta je otvorený na karte Details; v časti Deployment Details je stav agenta Running](../../../../../translated_images/sk/06-foundry-sidebar-agent-status.a45994bfb5c21284.webp)

### Krok 2: Skontrolujte stav

1. Otvorí sa **Playground hostovaného agenta** na karte **Details** .
2. Overte, že **Deployment Details** → **Status** je **aktívny** (VS Code môže zobrazovať „Running“ alebo „Started“ – oboje označuje rovnaký stav pripravenosti).

### Krok 3: Otvorte Playground

1. Kliknite na kartu **Playground** .
2. V karte VS Code sa otvorí okno chatu.

### Krok 4: Spustite dymové testy

Spustite tri nižšie uvedené dymové testy – test 1 opätovne použije výzvu z [Modulu 5](05-test-locally.md). Každú správu zadajte do vstupného poľa Playground a stlačte **Send** (alebo **Enter**).

#### Test 1 – Úplný životopis + JD (štandardný postup)

Vložte výzvu s úplným životopisom + JD z Modulu 5, test 1 (Jane Doe + Senior Cloud Engineer v Contoso Ltd).

**Očakávané:**
- Skóre zhody s výpočtom rozpisu (stobodová škála)
- Sekcia zhodných zručností
- Sekcia chýbajúcich zručností
- **Jedna karta medzery pre každú chýbajúcu zručnosť** s URL adresami Microsoft Learn
- Plán vzdelávania s časovým harmonogramom

#### Test 2 – Rýchly krátky test (minimálny vstup)

```
RESUME: 3 years Python developer, knows Django and PostgreSQL, no cloud experience.

JOB: Cloud DevOps Engineer requiring AWS, Kubernetes, Terraform, CI/CD. 5 years needed.
```

**Očakávané:**
- Nižšie skóre zhody (< 40)
- Úprimné hodnotenie s postupnou vzdelávacou cestou
- Viacero kariet medzier (AWS, Kubernetes, Terraform, CI/CD, nedostatok skúseností)

#### Test 3 – Kandidát s vysokou zhodou

```
RESUME:
10 years Azure Cloud Architect. AZ-305 certified. Expert in AKS, Terraform, Azure DevOps, 
Azure Functions, Helm, Prometheus, Grafana, Python, Go. Led platform team of 8.

JOB:
Senior Cloud Engineer. Required: AKS, Terraform, Azure DevOps, Python. Preferred: Helm, Go.
5+ years experience. AZ-305 preferred.
```

**Očakávané:**
- Vysoké skóre zhody (≥ 80)
- Zameranie na pripravenosť na pohovor a zdokonalenie
- Málo kariet medzier alebo žiadne
- Krátky časový harmonogram zameraný na prípravu

### Krok 5: Porovnajte s lokálnymi výsledkami

Otvorte poznámky alebo kartu prehliadača z Modulu 5, kam ste si uložili lokálne odpovede. Pri každom teste skontrolujte:

- Má odpoveď **rovnakú štruktúru** (skóre zhody, karty medzier, plán)?
- Dodržiava **rovnaké kritériá hodnotenia** (rozpis na 100 bodov)?
- Sú v kartách medzier stále uvedené **URL adresy Microsoft Learn** ?
- Je uvedená **jedna karta medzery pre každú chýbajúcu zručnosť** (bez skrátenia)?

> **Menšie rozdiely vo formuláciách sú normálne** – model nie je deterministický. Zamerajte sa na štruktúru, konzistentnosť hodnotenia a používanie nástrojov MCP.

---

## Možnosť B: Testovanie v Foundry Portal

Portál [Foundry Portal](https://ai.azure.com) ponúka webový Playground, ktorý sa hodí na zdieľanie so spoluhráčmi alebo zainteresovanými stranami.

### Krok 1: Otvorte Foundry Portal

1. Otvorte prehliadač a prejdite na [https://ai.azure.com](https://ai.azure.com).
2. Prihláste sa pomocou rovnakého konta Azure, ktoré ste používali počas celého workshopu.

### Krok 2: Prejdite na svoj projekt

1. Na domovskej stránke vyhľadajte **Recent projects** na ľavom bočnom paneli.
2. Kliknite na názov svojho projektu (napr. `workshop-agents`).
3. Ak ho nevidíte, kliknite na **All projects** a vyhľadajte ho.

### Krok 3: Nájdite nasadeného agenta

1. V ľavom navigačnom paneli projektu kliknite na **Build** → **Agents** (alebo vyhľadajte sekciu **Agents** .).
2. Mal by sa zobraziť zoznam agentov. Nájdite svojho nasadeného agenta (napr. `PersonalCareerCopilot`).
3. Kliknutím na názov agenta otvorte jeho stránku s podrobnosťami.

### Krok 4: Otvorte Playground

1. Stránka agenta sa otvorí na karte **Playground** . Ak je vybratá iná karta, kliknite na **Playground**.
2. Skontrolujte, či selektor **Version** vpravo hore zobrazuje verziu, ktorú ste práve nasadili.
3. Otvorí sa rozhranie chatu.

### Krok 5: Spustite rovnaké dymové testy

Zopakujte všetky 3 testy z vyššie uvedenej časti VS Code Playground. Porovnajte každú odpoveď s lokálnymi výsledkami (Modulu 5) aj s výsledkami z VS Code Playground (vyššie uvedená možnosť A).

---

## Overenie špecifické pre viacerých agentov

Okrem základnej správnosti overte aj toto správanie špecifické pre viacerých agentov:

### Spúšťanie nástrojov MCP

| Kontrola | Ako overiť | Podmienka úspešného výsledku |
|-------|---------------|----------------|
| Volania MCP sú úspešné | Karty medzier obsahujú `learn.microsoft.com` URL adresy | Skutočné URL adresy, nie záložné správy |
| Viacero volaní MCP | Každá medzera s prioritou High/alebo Medium má zdroje | Nie iba prvá karta medzery |
| Záložný mechanizmus MCP funguje | Ak URL adresy chýbajú, skontrolujte záložný text | Agent stále vytvára karty medzier (s URL adresami alebo bez nich) |

### Koordinácia agentov

| Kontrola | Ako overiť | Podmienka úspešného výsledku |
|-------|---------------|----------------|
| Spustili sa všetci 4 agenti | Výstup obsahuje skóre zhody AJ karty medzier | Skóre pochádza z MatchingAgent, karty z GapAnalyzer |
| Postupné vykonávanie | Čas odozvy je primeraný (< 2 min) | Ak > 3 min, skontrolujte chyby v zázname terminálu |
| Integrita toku údajov | Karty medzier odkazujú na zručnosti zo správy o zhode | Žiadne vymyslené zručnosti, ktoré nie sú v JD |

---

## Kritériá overenia

Pomocou týchto kritérií vyhodnoťte správanie svojho pracovného postupu s viacerými agentmi v hostovanom prostredí:

| # | Kritérium | Podmienka úspešného výsledku | Splnené? |
|---|----------|---------------|-------|
| 1 | **Funkčná správnosť** | Agent odpovie na životopis + JD skóre zhody a analýzou nedostatkov | |
| 2 | **Konzistentnosť hodnotenia** | Skóre zhody používa stobodovú škálu s výpočtom rozpisu | |
| 3 | **Úplnosť kariet medzier** | Jedna karta pre každú chýbajúcu zručnosť (neskrátená ani zlúčená) | |
| 4 | **Integrácia nástrojov MCP** | Karty medzier obsahujú skutočné URL adresy Microsoft Learn | |
| 5 | **Konzistentnosť štruktúry** | Štruktúra výstupu je pri lokálnom aj hostovanom spustení rovnaká | |
| 6 | **Čas odozvy** | Hostovaný agent odpovie na úplné hodnotenie do 2 minút | |
| 7 | **Bez chýb** | Žiadne chyby HTTP 500, časové limity ani prázdne odpovede | |

> Výsledok „splnené“ znamená, že všetkých 7 kritérií je splnených pri všetkých 3 dymových testoch aspoň v jednom Playgrounds (VS Code alebo Portal).

---

## Riešenie problémov s Playground

| Príznak | Pravdepodobná príčina | Riešenie |
|---------|-------------|-----|
| Playground sa nenačíta | Kontajner nie je v stave `active` state | Vráťte sa do [Modulu 6](06-deploy-to-foundry.md), overte stav nasadenia. Ak `creating` |
| Agent vráti prázdnu odpoveď | Názov nasadenia modelu sa nezhoduje | Skontrolujte, či `agent.yaml` → `environment_variables` → `AZURE_AI_MODEL_DEPLOYMENT_NAME` sa zhoduje s nasadeným modelom |
| Agent vráti chybové hlásenie | [Chýba oprávnenie](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) RBAC | Priraďte rolu **[Foundry User](https://aka.ms/foundry-ext-project-role)** (predtým Azure AI User) v rozsahu projektu |
| V kartách medzier nie sú URL adresy Microsoft Learn | Odchádzajúce pripojenie MCP je zablokované alebo server MCP nie je dostupný | Skontrolujte, či sa kontajner dokáže pripojiť k `learn.microsoft.com`. Pozrite si [Modul 8](08-troubleshooting.md) |
| Iba 1 karta medzery (skrátená) | V pokynoch pre GapAnalyzer chýba blok „CRITICAL“ | Pozrite si [Modul 3, krok 2.4](03-configure-agents.md) |
| Skóre zhody sa výrazne líši od lokálneho | Nasadil sa iný model alebo iné pokyny | Porovnajte `agent.yaml` premenné prostredia s lokálnymi `.env`. V prípade potreby nasaďte znova |
| V Portali sa zobrazuje „Agent not found“ | Nasadenie sa ešte šíri alebo zlyhalo | Počkajte 2 minúty a obnovte stránku. Ak sa stále nezobrazuje, znova nasaďte z [Modulu 6](06-deploy-to-foundry.md) |

---

### Kontrolný bod

- [ ] Otestovaný agent vo VS Code Playground – všetky 3 dymové testy prešli
- [ ] Otestovaný agent v [Foundry Portal](https://ai.azure.com) Playground – všetky 3 dymové testy prešli
- [ ] Odpovede sú štrukturálne konzistentné s lokálnym testovaním (skóre zhody, karty medzier, plán)
- [ ] V kartách medzier sú uvedené URL adresy Microsoft Learn (Nástroj MCP funguje v hostovanom prostredí)
- [ ] Jedna karta medzery pre každú chýbajúcu zručnosť (bez skracovania)
- [ ] Počas testovania sa nevyskytli chyby ani časové limity
- [ ] Dokončené overenie podľa kritérií (všetkých 7 kritérií je splnených)

---

**Predchádzajúce:** [06 – Nasadenie do Foundry](06-deploy-to-foundry.md) · **Ďalej:** [08 – Riešenie problémov →](08-troubleshooting.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Vyhlásenie o zodpovednosti**:
Tento dokument bol preložený pomocou AI prekladateľskej služby [Co-op Translator](https://github.com/Azure/co-op-translator). Hoci sa snažíme o presnosť, vezmite prosím na vedomie, že automatické preklady môžu obsahovať chyby alebo nepresnosti. Pôvodný dokument v jeho natívnom jazyku by mal byť považovaný za autoritatívny zdroj. Pre kritické informácie sa odporúča profesionálny ľudský preklad. Nie sme zodpovední za žiadne nedorozumenia alebo nesprávne interpretácie vyplývajúce z použitia tohto prekladu.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->