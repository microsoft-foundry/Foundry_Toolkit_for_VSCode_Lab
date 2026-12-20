# Moduuli 7 – Vahvista toiminta Playgroundissa

⏱️ ~10 min

Tässä moduulissa testaat käyttöön otettua monen agentin työnkulkua VS Codessa ja Foundry-portaalissa ja varmistat, että agentti toimii samalla tavalla kuin paikallisessa testauksessa.

---

## Miksi testata uudelleen käyttöönoton jälkeen?

Isännöity ympäristö eroaa paikallisesta ympäristöstä muutamalla tärkeällä tavalla:

| | Paikallinen | Isännöity |
|--|-------|--------|
| **Tunnistetiedot** | Oma henkilökohtainen kirjautuminen (`DefaultAzureCredential`) | Agenttikohtainen Entra-tunniste (luodaan automaattisesti käyttöönoton yhteydessä) |
| **Päätepiste** | `http://localhost:8088/responses` | Foundry Agent Servicen hallinnoima URL-osoite |
| **Verkko** | Oma kone → Azure OpenAI + MCP | Azuren runkoverkko (pienempi viive) |

Väärin määritetty ympäristömuuttuja, RBAC-ongelma tai estetty MCP:n lähtevä kutsu havaittaisiin ensin täällä.

---

## Vaihtoehto A: Testaa VS Code Playgroundissa (suositellaan ensimmäiseksi)

### Vaihe 1: Siirry isännöityyn agenttiisi

1. Napsauta **Foundry Toolkit** -kuvaketta toimintopalkissa.
2. Valitse kohdasta **Omat resurssit**, napsauta **Agentit** projektisi alta ja valitse **Isännöity agentti** -välilehti. Napsauta sitten agenttiasi.

![Isännöidyn agentin Playground avoinna Tiedot-välilehdellä. Käyttöönoton tiedot -osiossa agentin tilana näkyy Käynnissä](../../../../../translated_images/fi/06-foundry-sidebar-agent-status.a45994bfb5c21284.webp)

### Vaihe 2: Tarkista tila

1. Isännöidyn agentin **Playground** avautuu **Tiedot** -välilehdellä.
2. Varmista, että **Käyttöönoton tiedot -osion** → **tila** on **aktiivinen** (VS Code saattaa näyttää tilana ”Running” tai ”Started” – molemmat tarkoittavat, että agentti on valmis).

### Vaihe 3: Avaa Playground

1. Napsauta **Playground** -välilehteä.
2. Keskusteluikkuna avautuu VS Coden välilehdelle.

### Vaihe 4: Suorita savutestit

Suorita alla olevat kolme savutestiä – testissä 1 käytetään uudelleen kehotetta, joka on peräisin [Moduulista 5](05-test-locally.md). Kirjoita kukin viesti Playgroundin syöttökenttään ja paina **Lähetä** (tai **Enter**).

#### Testi 1 – Koko ansioluettelo + työpaikkakuvaus (vakiotyönkulku)

Liitä koko ansioluettelo + työpaikkakuvaus -kehote moduulin 5 testistä 1 (Jane Doe + vanhempi pilvipalveluinsinööri Contoso Ltd:ssä).

**Odotettu tulos:**
- Sopivuuspisteet erittelylaskelmineen (100 pisteen asteikko)
- Täsmäävät taidot -osio
- Puuttuvat taidot -osio
- **Yksi puutekortti kutakin puuttuvaa taitoa kohti** ja Microsoft Learn -URL-osoitteet
- Oppimispolku aikatauluineen

#### Testi 2 – Nopea lyhyt testi (minimaalinen syöte)

```
RESUME: 3 years Python developer, knows Django and PostgreSQL, no cloud experience.

JOB: Cloud DevOps Engineer requiring AWS, Kubernetes, Terraform, CI/CD. 5 years needed.
```

**Odotettu tulos:**
- Matalammat sopivuuspisteet (< 40)
- Rehellinen arvio ja vaiheistettu oppimispolku
- Useita puutekortteja (AWS, Kubernetes, Terraform, CI/CD, kokemusvaje)

#### Testi 3 – Erittäin sopiva ehdokas

```
RESUME:
10 years Azure Cloud Architect. AZ-305 certified. Expert in AKS, Terraform, Azure DevOps, 
Azure Functions, Helm, Prometheus, Grafana, Python, Go. Led platform team of 8.

JOB:
Senior Cloud Engineer. Required: AKS, Terraform, Azure DevOps, Python. Preferred: Helm, Go.
5+ years experience. AZ-305 preferred.
```

**Odotettu tulos:**
- Korkeat sopivuuspisteet (≥ 80)
- Keskity haastatteluun valmistautumiseen ja viimeistelyyn
- Vähän puutekortteja tai ei lainkaan puutekortteja
- Lyhyt, valmistautumiseen keskittyvä aikataulu

### Vaihe 5: Vertaa paikallisiin tuloksiin

Avaa muistiinpanosi tai selaimen välilehti moduulista 5, johon tallensit paikalliset vastaukset. Tarkista jokaisen testin kohdalla:

- Onko vastauksessa **sama rakenne** (sopivuuspisteet, puutekortit, oppimispolku)?
- Noudattaako se **samaa pisteytysrubriikkia** (100 pisteen erittely)?
- Ovatko **Microsoft Learn -URL-osoitteet** edelleen puutekorteissa?
- Onko **jokaiselle puuttuvalle taidolle yksi puutekortti** (eikä niitä ole katkaistu?)?

> **Pienet sanamuotoerot ovat normaaleja** – malli ei ole deterministinen. Keskity rakenteeseen, pisteytyksen johdonmukaisuuteen ja MCP-työkalujen käyttöön.

---

## Vaihtoehto B: Testaa Foundry-portaalissa

-pohjainen [Foundry-portaali](https://ai.azure.com) tarjoaa verkkopohjaisen Playgroundin, jota on kätevä käyttää tiimin jäsenten tai sidosryhmien kanssa.

### Vaihe 1: Avaa Foundry-portaali

1. Avaa selain ja siirry osoitteeseen [https://ai.azure.com](https://ai.azure.com).
2. Kirjaudu sisään samalla Azure-tilillä, jota olet käyttänyt koko työpajan ajan.

### Vaihe 2: Siirry projektiisi

1. Etsi etusivulta kohta **Viimeisimmät projektit** vasemmasta sivupalkista.
2. Napsauta projektisi nimeä (esim. `workshop-agents`).
3. Jos et näe projektia, napsauta **Kaikki projektit** ja hae sitä.

### Vaihe 3: Etsi käyttöönotettu agenttisi

1. Napsauta projektin vasemman reunan siirtymisvalikossa **Koosta** → **Agentit** (tai etsi **Agentit** -osio).
2. Näet luettelon agenteista. Etsi käyttöönotettu agenttisi (esim. `PersonalCareerCopilot`).
3. Avaa agentin tietosivu napsauttamalla sen nimeä.

### Vaihe 4: Avaa Playground

1. Agenttisivu avautuu **Playground** -välilehdelle. Jos jokin toinen välilehti on valittuna, napsauta **Playground**.
2. Tarkista, että oikean yläkulman **Versio** -valitsimessa näkyy juuri käyttöön ottamasi versio.
3. Keskustelukäyttöliittymä avautuu.

### Vaihe 5: Suorita samat savutestit

Toista kaikki kolme testiä yllä olevassa VS Code Playground -osiossa. Vertaa kutakin vastausta sekä paikallisiin tuloksiin (moduulissa 5) että VS Code Playgroundin tuloksiin (yllä olevassa vaihtoehdossa A).

---

## Monen agentin toiminnan erityisvarmennus

Perustoimivuuden lisäksi varmista seuraavat monen agentin toiminnalle ominaiset asiat:

### MCP-työkalun suoritus

| Tarkistettava asia | Varmennusmenetelmä | Hyväksymisehto |
|-------|---------------|----------------|
| MCP-kutsut onnistuvat | Puutekorteissa on `learn.microsoft.com` URL-osoitteet | Oikeat URL-osoitteet, ei varaviestejä |
| Useita MCP-kutsuja | Jokaisessa korkean/tai keskitason prioriteetin puutteessa on resursseja | Ei vain ensimmäisessä puutekortissa |
| MCP-varatoiminto toimii | Jos URL-osoitteita puuttuu, tarkista varateksti | Agentti tuottaa silti puutekortteja (URL-osoitteiden kanssa tai ilman niitä) |

### Agenttien koordinointi

| Tarkistettava asia | Varmennusmenetelmä | Hyväksymisehto |
|-------|---------------|----------------|
| Kaikki 4 agenttia suoritettiin | Tuloste sisältää sopivuuspisteet JA puutekortit | Pisteet tulevat MatchingAgentilta, kortit GapAnalyzerilta |
| Peräkkäinen suoritus | Vastausaika on kohtuullinen (< 2 min) | Jos > 3 min, tarkista virheet päätelokista |
| Tietovirran eheys | Puutekortit viittaavat täsmäytysraportissa mainittuihin taitoihin | Ei kuvitteellisia taitoja, joita ei mainita työpaikkakuvauksessa |

---

## Validointirubriikki

Arvioi tämän rubriikin avulla isännöidyn monen agentin työnkulkusi toimintaa:

| # | Kriteeri | Hyväksymisehto | Hyväksytty? |
|---|----------|---------------|-------|
| 1 | **Toiminnallinen oikeellisuus** | Agentti vastaa ansioluetteloon + työpaikkakuvaukseen sopivuuspisteillä ja puuteanalyysilla | |
| 2 | **Pisteytyksen johdonmukaisuus** | Sopivuuspisteet perustuvat 100 pisteen asteikkoon, ja mukana on erittelylaskelma | |
| 3 | **Puutekorttien kattavuus** | Yksi kortti kutakin puuttuvaa taitoa kohti (niitä ei ole katkaistu tai yhdistetty) | |
| 4 | **MCP-työkalujen integrointi** | Puutekorteissa on oikeita Microsoft Learn -URL-osoitteita | |
| 5 | **Rakenteen johdonmukaisuus** | Tulosteen rakenne on sama paikallisessa ja isännöidyssä suorituksessa | |
| 6 | **Vastausaika** | Isännöity agentti vastaa koko arviointiin 2 minuutissa | |
| 7 | **Ei virheitä** | Ei HTTP 500 -virheitä, aikakatkaisuja tai tyhjiä vastauksia | |

> ”Hyväksytty” tarkoittaa, että kaikki 7 kriteeriä täyttyvät kaikissa kolmessa savutestissä vähintään yhdessä Playgroundissa (VS Codessa tai portaalissa).

---

## Playground-ongelmien vianmääritys

| Oire | Todennäköinen syy | Korjaus |
|---------|-------------|-----|
| Playground ei lataudu | Säilö ei ole tilassa `active` state | Palaa kohteeseen [Moduuli 6](06-deploy-to-foundry.md), tarkista käyttöönoton tila. Odota, jos `creating` |
| Agentti palauttaa tyhjän vastauksen | Mallin käyttöönottonimen ristiriita | Tarkista, että `agent.yaml` → `environment_variables` → `AZURE_AI_MODEL_DEPLOYMENT_NAME` vastaa käyttöön ottamaasi mallia |
| Agentti palauttaa virheilmoituksen | [RBAC](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) käyttöoikeus puuttuu | Määritä rooli **[Foundry User](https://aka.ms/foundry-ext-project-role)** (aiemmin Azure AI User) projektin laajuudessa |
| Puutekorteissa ei ole Microsoft Learn -URL-osoitteita | MCP:n lähtevä liikenne estetty tai MCP-palvelin ei ole käytettävissä | Tarkista, pystyykö säilö muodostamaan yhteyden osoitteeseen `learn.microsoft.com`. Katso [Moduuli 8](08-troubleshooting.md) |
| Vain 1 puutekortti (katkaistu) | GapAnalyzer-ohjeista puuttuu ”CRITICAL”-lohko | Tarkista [Moduuli 3, vaihe 2.4](03-configure-agents.md) |
| Sopivuuspisteet eroavat huomattavasti paikallisista | Käyttöön otettu malli tai ohjeet ovat erilaiset | Vertaa `agent.yaml` ympäristömuuttujia paikallisiin `.env`. Ota tarvittaessa uudelleen käyttöön |
| Portaalissa näkyy ”Agent not found” | Käyttöönoton leviäminen on vielä kesken tai se epäonnistui | Odota 2 minuuttia ja päivitä sivu. Jos agentti puuttuu yhä, ota se uudelleen käyttöön kohteesta [Moduuli 6](06-deploy-to-foundry.md) |

---

### Tarkistuspiste

- [ ] Testasin agentin VS Code Playgroundissa – kaikki 3 savutestiä läpäistiin
- [ ] Testasin agentin [Foundry-portaalin](https://ai.azure.com) Playgroundissa – kaikki 3 savutestiä läpäistiin
- [ ] Vastaukset ovat rakenteeltaan johdonmukaisia paikallisen testauksen kanssa (sopivuuspisteet, puutekortit, oppimispolku)
- [ ] Puutekorteissa on Microsoft Learn -URL-osoitteet (MCP-työkalu toimii isännöidyssä ympäristössä)
- [ ] Yksi puutekortti kutakin puuttuvaa taitoa kohti (ei katkaisuja)
- [ ] Testauksen aikana ei esiintynyt virheitä tai aikakatkaisuja
- [ ] Validointirubriikki suoritettu (kaikki 7 kriteeriä hyväksytty)

---

**Edellinen:** [06 – Ota käyttöön Foundryssa](06-deploy-to-foundry.md) · **Seuraava:** [08 – Vianmääritys →](08-troubleshooting.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Vastuuvapauslauseke**:
Tämä asiakirja on käännetty käyttämällä tekoälypohjaista käännöspalvelua [Co-op Translator](https://github.com/Azure/co-op-translator). Vaikka pyrimme tarkkuuteen, otathan huomioon, että automaattiset käännökset saattavat sisältää virheitä tai epätarkkuuksia. Alkuperäinen asiakirja sen alkuperäiskielellä on virallinen lähde. Tärkeissä asioissa suositellaan ammattimaista ihmiskäännöstä. Emme ole vastuussa tämän käännöksen käytöstä aiheutuvista väärinymmärryksistä tai tulkinnoista.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->