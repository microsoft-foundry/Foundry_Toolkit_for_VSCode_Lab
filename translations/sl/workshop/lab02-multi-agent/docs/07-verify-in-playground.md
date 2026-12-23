# Modul 7 – Preverjanje v okolju Playground

⏱️ ~10 min

V tem modulu preizkusite uvedeni potek dela z več agenti v VS Code in na portalu Foundry ter potrdite, da se agent obnaša enako kot pri lokalnem preizkušanju.

---

## Zakaj ponovno preizkusiti po uvedbi?

Gostovano okolje se od lokalnega razlikuje v nekaj pomembnih pogledih:

| | Lokalno | Gostovano |
|--|-------|--------|
| **Identiteta** | Vaša osebna prijava (`DefaultAzureCredential`) | Namenska identiteta Entra za posameznega agenta (samodejno omogočena ob uvedbi) |
| **Končna točka** | `http://localhost:8088/responses` | URL, ki ga upravlja Foundry Agent Service |
| **Omrežje** | Vaš računalnik → Azure OpenAI + MCP | hrbtenično omrežje Azure (manjša zakasnitev) |

Napačno nastavljena spremenljivka okolja, težava z RBAC ali blokiran odhodni klic MCP bi se najprej pokazal tukaj.

---

## Možnost A: Preizkus v okolju Playground v VS Code (priporočeno najprej)

### 1. korak: Poiščite gostovanega agenta

1. Kliknite ikono **Foundry Toolkit** v vrstici dejavnosti.
2. V razdelku **Moji viri**, kliknite **Agenti** pod svojim projektom izberite zavihek **Gostovani agent** in nato kliknite svojega agenta.

![Odprt Playground za gostovanega agenta na zavihku Details, kjer razdelek Deployment Details prikazuje stanje agenta kot Running](../../../../../translated_images/sl/06-foundry-sidebar-agent-status.a45994bfb5c21284.webp)

### 2. korak: Preverite stanje

1. Odpre se **Playground za gostovanega agenta** na zavihku **Details** .
2. Preverite, ali je **Deployment Details** → **Status** nastavljen na **active** (VS Code lahko prikaže »Running« ali »Started« – oboje pomeni, da je agent pripravljen).

### 3. korak: Odprite Playground

1. Kliknite zavihek **Playground** .
2. V zavihku VS Code se odpre okno za klepet.

### 4. korak: Izvedite hitre preizkuse

Izvedite spodnje tri hitre preizkuse – preizkus 1 znova uporabi poziv iz [Modula 5](05-test-locally.md). Vsako sporočilo vnesite v vnosno polje Playgrounda in pritisnite **Pošlji** (ali **Enter**).

#### Preizkus 1 – Celoten življenjepis + opis delovnega mesta (standardni potek)

Prilepite poziv za celoten življenjepis + opis delovnega mesta iz Modula 5, preizkus 1 (Jane Doe + višji inženir za oblak v podjetju Contoso Ltd).

**Pričakovano:**
- Ocena ustreznosti z izračunom razčlenitve (lestvica s 100 točkami)
- razdelek Ujemajoče se veščine
- razdelek Manjkajoče veščine
- **Ena kartica vrzeli za vsako manjkajočo veščino** z URL-ji Microsoft Learn
- Učna časovnica

#### Preizkus 2 – Kratek preizkus (minimalni vnos)

```
RESUME: 3 years Python developer, knows Django and PostgreSQL, no cloud experience.

JOB: Cloud DevOps Engineer requiring AWS, Kubernetes, Terraform, CI/CD. 5 years needed.
```

**Pričakovano:**
- Nižja ocena ustreznosti (< 40)
- Iskrena ocena z razčlenjeno učno potjo
- Več kartic vrzeli (AWS, Kubernetes, Terraform, CI/CD, vrzel v izkušnjah)

#### Preizkus 3 – Kandidat z visoko ustreznostjo

```
RESUME:
10 years Azure Cloud Architect. AZ-305 certified. Expert in AKS, Terraform, Azure DevOps, 
Azure Functions, Helm, Prometheus, Grafana, Python, Go. Led platform team of 8.

JOB:
Senior Cloud Engineer. Required: AKS, Terraform, Azure DevOps, Python. Preferred: Helm, Go.
5+ years experience. AZ-305 preferred.
```

**Pričakovano:**
- Visoka ocena ustreznosti (≥ 80)
- Osredotočenost na pripravljenost na razgovor in izpopolnjevanje
- Nekaj kartic vrzeli ali nobena
- Kratka časovnica, osredotočena na pripravo

### 5. korak: Primerjajte z lokalnimi rezultati

Odprite zapiske ali zavihek brskalnika iz Modula 5, kamor ste shranili lokalne odgovore. Pri vsakem preizkusu preverite:

- Ali ima odgovor **enako strukturo** (ocena ustreznosti, kartice vrzeli, časovnica)?
- Ali upošteva **enaka merila ocenjevanja** (razčlenitev s 100 točkami)?
- Ali so **URL-ji Microsoft Learn** še vedno prisotni na karticah vrzeli?
- Ali je na voljo **ena kartica vrzeli za vsako manjkajočo veščino** (in ni skrajšana?)?

> **Manjše razlike v besedilu so običajne** – model ni determinističen. Osredotočite se na strukturo, doslednost ocenjevanja in uporabo orodij MCP.

---

## Možnost B: Preizkus na portalu Foundry

Portal [Foundry](https://ai.azure.com) ponuja spletno okolje Playground, primerno za deljenje s sodelavci ali drugimi zainteresiranimi stranmi.

### 1. korak: Odprite portal Foundry

1. Odprite brskalnik in pojdite na [https://ai.azure.com](https://ai.azure.com).
2. Prijavite se z istim računom Azure, ki ste ga uporabljali med celotno delavnico.

### 2. korak: Poiščite svoj projekt

1. Na domači strani poiščite razdelek **Nedavni projekti** v levi stranski vrstici.
2. Kliknite ime svojega projekta (npr. `workshop-agents`).
3. Če ga ne vidite, kliknite **Vsi projekti** in ga poiščite.

### 3. korak: Poiščite uvedenega agenta

1. V levi navigaciji projekta kliknite **Build** → **Agents** (ali poiščite razdelek **Agents** .).
2. Prikazati bi se moral seznam agentov. Poiščite agenta, ki ste ga uvedli (npr. `PersonalCareerCopilot`).
3. Kliknite ime agenta, da odprete njegovo stran s podrobnostmi.

### 4. korak: Odprite Playground

1. Stran agenta se odpre na zavihku **Playground** . Če je izbran drug zavihek, kliknite **Playground**.
2. Preverite, ali izbirnik **Version** zgoraj desno prikazuje različico, ki ste jo pravkar uvedli.
3. Odpre se vmesnik za klepet.

### 5. korak: Izvedite iste hitre preizkuse

Ponovite vse 3 preizkuse iz zgornjega razdelka Playground v VS Code. Vsak odgovor primerjajte z lokalnimi rezultati iz (Modula 5) in rezultati okolja Playground v VS Code (zgoraj pri možnosti A).

---

## Preverjanje, specifično za več agentov

Poleg osnovne pravilnosti preverite še naslednje vedenje, značilno za več agentov:

### Izvajanje orodij MCP

| Preverjanje | Kako preveriti | Pogoj za uspeh |
|-------|---------------|----------------|
| Klici MCP so uspešni | Kartice vrzeli vsebujejo `learn.microsoft.com` URL-je | Prave URL-je, ne nadomestnih sporočil |
| Več klicev MCP | Vsaka vrzel z visoko/ali srednjo prioriteto ima vire | Ne le prva kartica vrzeli |
| Nadomestno delovanje MCP | Če URL-ji manjkajo, preverite, ali je prikazano nadomestno besedilo | Agent kljub temu ustvari kartice vrzeli (z URL-ji ali brez njih) |

### Usklajevanje agentov

| Preverjanje | Kako preveriti | Pogoj za uspeh |
|-------|---------------|----------------|
| Izvedeni so bili vsi 4 agenti | Izhod vsebuje oceno ustreznosti IN kartice vrzeli | Oceno zagotovi MatchingAgent, kartice pa GapAnalyzer |
| Zaporedno izvajanje | Čas odziva je primeren (< 2 min) | Če traja > 3 min, preverite napake v dnevniku terminala |
| Celovitost pretoka podatkov | Kartice vrzeli se sklicujejo na veščine iz poročila o ujemanju | Ni izmišljenih veščin, ki jih ni v opisu delovnega mesta |

---

## Merila za preverjanje

S temi merili ocenite vedenje poteka dela z več agenti v gostovanem okolju:

| # | Merila | Pogoj za uspeh | Uspešno? |
|---|----------|---------------|-------|
| 1 | **Funkcionalna pravilnost** | Agent se odzove na življenjepis + opis delovnega mesta z oceno ustreznosti in analizo vrzeli | |
| 2 | **Doslednost ocenjevanja** | Ocena ustreznosti uporablja lestvico s 100 točkami in izračun razčlenitve | |
| 3 | **Popolnost kartic vrzeli** | Ena kartica za vsako manjkajočo veščino (ni skrajšana ali združena) | |
| 4 | **Integracija orodij MCP** | Kartice vrzeli vključujejo prave URL-je Microsoft Learn | |
| 5 | **Doslednost strukture** | Struktura izhoda je enaka pri lokalnih in gostovanih zagonih | |
| 6 | **Čas odziva** | Gostovani agent odgovori v 2 minutah za celovito oceno | |
| 7 | **Brez napak** | Brez napak HTTP 500, časovnih omejitev ali praznih odgovorov | |

> »Uspešno« pomeni, da so izpolnjena vsa 7 merila pri vseh 3 hitrih preizkusih v vsaj enem okolju Playground (VS Code ali portal).

---

## Odpravljanje težav v okolju Playground

| Simptom | Verjeten vzrok | Rešitev |
|---------|-------------|-----|
| Playground se ne naloži | Vsebnik ni v stanju `active` stanje | Vrnite se na [Modul 6](06-deploy-to-foundry.md), preverite stanje uvedbe. Počakajte, če je `creating` |
| Agent vrne prazen odgovor | Ime uvedbe modela se ne ujema | Preverite, ali se `agent.yaml` → `environment_variables` → `AZURE_AI_MODEL_DEPLOYMENT_NAME` ujema z uvedenim modelom |
| Agent vrne sporočilo o napaki | [Manjka dovoljenje](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) RBAC | Dodelite vlogo **[Foundry User](https://aka.ms/foundry-ext-project-role)** (prej Azure AI User) na ravni projekta |
| Na karticah vrzeli ni URL-jev Microsoft Learn | Odhodni promet MCP je blokiran ali strežnik MCP ni na voljo | Preverite, ali lahko vsebnik dostopa do `learn.microsoft.com`. Glejte [Modul 8](08-troubleshooting.md) |
| Samo 1 kartica vrzeli (skrajšana) | V navodilih za GapAnalyzer manjka blok »CRITICAL« | Oglejte si [Modul 3, 2.4. korak](03-configure-agents.md) |
| Ocena ustreznosti se močno razlikuje od lokalne | Uveden je drug model ali druga navodila | Primerjajte `agent.yaml` spremenljivke okolja z lokalnimi `.env`. Po potrebi znova uvedite |
| Na portalu se prikaže »Agent not found« | Uvedba se še izvaja ali ni uspela | Počakajte 2 minuti in osvežite stran. Če agenta še vedno ni, ga znova uvedite iz [Modul 6](06-deploy-to-foundry.md) |

---

### Kontrolna točka

- [ ] Agent je bil preizkušen v okolju Playground v VS Code – vsi 3 hitri preizkusi so uspešni
- [ ] Agent je bil preizkušen v okolju [Playground na portalu Foundry](https://ai.azure.com) – vsi 3 hitri preizkusi so uspešni
- [ ] Odzivi so po strukturi skladni z lokalnim preizkušanjem (ocena ustreznosti, kartice vrzeli, časovnica)
- [ ] Na karticah vrzeli so prisotni URL-ji Microsoft Learn (Orodje MCP deluje v gostovanem okolju)
- [ ] Ena kartica vrzeli za vsako manjkajočo veščino (brez skrajševanja)
- [ ] Med preizkušanjem ni napak ali časovnih omejitev
- [ ] Merila za preverjanje so izpolnjena (vseh 7 meril je uspešnih)

---

**Prejšnje:** [06 – Uvedba v Foundry](06-deploy-to-foundry.md) · **Naprej:** [08 – Odpravljanje težav →](08-troubleshooting.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Omejitev odgovornosti**:
Ta dokument je bil preveden z uporabo AI prevajalske storitve [Co-op Translator](https://github.com/Azure/co-op-translator). Čeprav si prizadevamo za natančnost, vas prosimo, da upoštevate, da avtomatizirani prevodi lahko vsebujejo napake ali netočnosti. Izvirni dokument v njegovem izvirnem jeziku je treba obravnavati kot avtoritativni vir. Za kritične informacije je priporočljiv strokovni človeški prevod. Ne odgovarjamo za morebitna nesporazume ali napačne interpretacije, ki izhajajo iz uporabe tega prevoda.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->