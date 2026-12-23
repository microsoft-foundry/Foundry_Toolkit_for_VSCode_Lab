# Kako izvesti to srečanje

Hvala, ker izvajate to srečanje!

Pred izvedbo delavnice:

1. V celoti preberite ta dokument in vse priložene vire.
2. Oglejte si posnetek izvedbe srečanja in celoten pregled delavnice od začetka do konca.
3. Sami od začetka do konca izvedite obe praktični vaji na svojem računalniku **vsaj enkrat** pred dogodkom.
4. Preverite projekt Microsoft Foundry, uvedbe modelov in kvote.
5. Če karkoli ni jasno, se obrnite na vzdrževalca.

---

## Pregled datotek

| Vir                      | Povezava                                                                             | Opis                                                                                |
|-------------------------------|----------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------|
| Diapozitivi delavnice           | [Diapozitivi delavnice](../../../session-delivery-resources/foundry-toolkit-deck.pptx)                                               | Predstavitveni diapozitivi za to delavnico z opombami za predavatelja in vdelanimi predstavitvenimi videoposnetki        |
| Posnetek izvedbe srečanja    | _Priskrbi ga vzdrževalec_                                               | Posnetek uvoda v delavnico in pregleda diapozitivov                                              |
| Posnetek celotne delavnice od začetka do konca | _Priskrbi ga vzdrževalec_                                               | Posnetek obeh vaj od začetka do konca z vidika udeleženca                              |
| Dokumentacija delavnice        | [Skladišče](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab) | Izvorno skladišče, datoteke README za vaje, moduli z navodili po korakih                                       |
| Vaja 01 – en agent         | [Vaja 01](../workshop/lab01-single-agent/README.md)                               | Praktična vaja: izdelajte, preizkusite in uvedite agenta *Razloži, kot da govorim z vodstvenim delavcem* v gostovanju     |
| Vaja 02 – potek dela z več agenti | [Vaja 02](../workshop/lab02-multi-agent/README.md)                                | Praktična vaja: izdelajte potek dela s štirimi agenti *Ocenjevalnik ujemanja življenjepisa z delovnim mestom* poteka dela                     |
| Predstavitev 1: agent za vodstvene delavce             | [Agent iz Lab01](../../../workshop/lab01-single-agent/agent)                                              | Predstavitev vaje 01: prevedite tehnični žargon v povzetek za vodstvene delavce                          |
| Predstavitev 2: ocenjevalnik ujemanja življenjepisa z delovnim mestom | [PersonalCareerCopilot](../../../workshop/lab02-multi-agent/PersonalCareerCopilot)                     | Predstavitev vaje 02: potek dela s štirimi agenti, ki ocenjuje ujemanje življenjepisa z delovnim mestom in oblikuje priporočila     |

> **Opomba za izvajalce:** Povezave do diapozitivov in videoposnetkov bodo dodane, ko bodo posnetki objavljeni. Do takrat pišite vzdrževalcu (glejte [Stiki](#contacts)) za najnovejše gradivo.

---

## Začnite

Na tej delavnici se bodo razvijalci naučili izdelovati, preizkušati in uvajati agente umetne inteligence v storitev **Microsoft Foundry Agent Service** kot **agente v gostovanju** v celoti iz okolja VS Code z uporabo razširitve **Microsoft Foundry Toolkit** .

Delavnica je razdeljena na več sklopov, vključno z diapozitivi, **dvema predstavitvama v živo**, in **dvema praktičnima vajama**.

### Časovni razpored

#### Celotna izvedba (približno 2 uri)

| Čas            | Opis                                                          |
|-----------------|----------------------------------------------------------------------|
| 0:00 - 10:00    | Uvod: agenti v gostovanju, Foundry Agent Service in nabor orodij         |
| 10:00 - 20:00   | Predstavitev: agent za vodstvene delavce od začetka do konca                                     |
| 20:00 - 60:00   | Vaja 01 – en agent (izdelava, lokalno preizkušanje, uvedba, igrišče)     |
| 60:00 - 110:00  | Vaja 02 – potek dela z več agenti (Ocenjevalnik ujemanja življenjepisa z delovnim mestom)         |
| 110:00 - 120:00 | Zaključek, vprašanja in odgovori ter viri za nadaljnje učenje                       |

#### Krajša izvedba (približno 75 minut)

| Čas          | Opis                                                  |
|---------------|--------------------------------------------------------------|
| 0:00 - 10:00  | Uvod in pregled                                           |
| 10:00 - 20:00 | Predstavitev: agent za vodstvene delavce                                        |
| 20:00 - 70:00 | Samo vaja 01 (udeležence usmerite k vaji 02 za samostojno delo)        |
| 70:00 - 75:00 | Zaključek ter vprašanja in odgovori                                              |

### Priprava

| Vir                       | Povezava                                                                                          | Opis                                       |
|--------------------------------|-----------------------------------------------------------------------------------------------|---------------------------------------------------|
| Dokumentacija delavnice         | [Skladišče](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab)             | Dokumentacija delavnice in izvorna koda                 |
| Navodila za vajo 01            | [lab01-single-agent](../workshop/lab01-single-agent/README.md)                                | Praktična vaja: en gostujoči agent                 |
| Navodila za vajo 02            | [lab02-multi-agent](../workshop/lab02-multi-agent/README.md)                                  | Praktična vaja: potek dela z več agenti                |
| Kontrolni seznam predpogojev        | [00-prerequisites.md](../workshop/lab01-single-agent/docs/00-prerequisites.md)                | Potrebna orodja, računi in dostop do Azure        |
| Hitri začetek za agente v gostovanju (azd) | [Več informacij](https://learn.microsoft.com/azure/foundry/agents/quickstarts/quickstart-hosted-agent?pivots=azd) | Uradni hitri začetek za uvedbo agenta v gostovanju z orodjem `azd` |
| Razpoložljivost regij za agente v gostovanju | [Več informacij](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability) | Podprte regije za agente v gostovanju (predogledna različica)     |

### Predpogoji za izvajalca

Pred izvedbo poskrbite, da imate:

- Naročnino na **Azure** z dovoljenjem za ustvarjanje virov (vlogo lastnika ali sodelavca v skupini virov).
- Dostop do projekta **Microsoft Foundry** v [regiji, ki podpira agente v gostovanju](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability).
- Kvote za **gpt-4.1** (ali **gpt-4.1-mini**) v projektu Foundry.
- Nameščena naslednja orodja:
  - [Visual Studio Code](https://code.visualstudio.com/)
  - [razširitev Microsoft Foundry Toolkit](https://marketplace.visualstudio.com/items?itemName=ms-windows-ai-studio.windows-ai-studio)
  - [Azure CLI](https://learn.microsoft.com/cli/azure/install-azure-cli)
  - [Azure Developer CLI (`azd`)](https://learn.microsoft.com/azure/developer/azure-developer-cli/install-azd)
  - [Docker Desktop](https://www.docker.com/) (Izbirno)
  - Python 3.12 ali novejši

Vsaj enkrat zaženite [hitri začetek za agente v gostovanju `azd`](https://learn.microsoft.com/azure/foundry/agents/quickstarts/quickstart-hosted-agent?pivots=azd) pred izvedbo, da boste imeli preverjen projekt Foundry, uvedbo modela in Azure Container Registry, na katere se lahko sklicujete, če se udeleženec zatakne.

---

## Pregled diapozitivov

Diapozitivi sledijo enakemu poteku kot vaje. Predlagane točke za razpravo za vsak sklop:

| Sklop                     | Ključno sporočilo                                                                                                  |
|-----------------------------|--------------------------------------------------------------------------------------------------------------|
| Naslov in dnevni red            | Predstavite delavnico kot pot od *VS Code do Foundryja* brez preklapljanja na portal.                                |
| Zakaj agenti v gostovanju?          | Upravljano izvajalno okolje, uvedba na osnovi ACR, združljivost z OpenAI `/responses` API, omejen na projekte Foundry.        |
| Arhitekturni diagram        | Predstavite arhitekturo v datoteki [README](../README.md#architecture): ogrodje, Inspector, ACR, Agent Service.   |
| Zgradba agenta v gostovanju   | `agent.yaml`, `Dockerfile`, `main.py`, `requirements.txt` – kaj počne posamezna datoteka.                              |
| Predstavitev v živo: agent za vodstvene delavce  | Preklopite v VS Code in izvedite [`workshop/lab01-single-agent/agent/`](../../../workshop/lab01-single-agent/agent) predstavitev od začetka do konca (glejte [Predstavitev 1](#demo-1-executive-agent)). |
| Predstavitev v živo: ocenjevalnik ujemanja življenjepisa z delovnim mestom | Preklopite v VS Code in izvedite [`PersonalCareerCopilot/`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot) predstavitev s štirimi agenti (glejte [Predstavitev 2](#demo-2-resume-to-job-fit-evaluator)). |
| Kratek pregled vaje 01                | Predajte delo udeležencem. Usmerite jih k [`workshop/lab01-single-agent/README.md`](../workshop/lab01-single-agent/README.md). |
| vzorcem za več agentov        | Zaporedno izvajanje, sočasno izvajanje in predaja – kratek pregled pred začetkom vaje 02.                                           |
| Kratek pregled vaje 02                | Predajte delo udeležencem. Usmerite jih k [`workshop/lab02-multi-agent/README.md`](../workshop/lab02-multi-agent/README.md). |
| Zaključek in viri       | Povezave za nadaljnje učenje v razdelku [Dodatni viri](#additional-resources) .                      |

---

## Predstavitve

V izvedbo sta vključeni dve predstavitvi v živo. Za vsako namenite 10 minut.

| Predstavitev | Vaja | Datoteke | Kaj prikazati |
|------|-----|-------|--------------|
| Agent za vodstvene delavce | Vaja 01 | [`workshop/lab01-single-agent/agent/`](../../../workshop/lab01-single-agent/agent) | En gostujoči agent; prevede tehnični žargon v povzetek za vodstvene delavce |
| Ocenjevalnik ujemanja življenjepisa z delovnim mestom | Vaja 02 | [`workshop/lab02-multi-agent/PersonalCareerCopilot/`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot) | Orkestracija s štirimi agenti; oceni ujemanje življenjepisa z delovnim mestom in pripravi priporočilo |

### Predstavitev 1: agent za vodstvene delavce

Samostojni agent v [`workshop/lab01-single-agent/agent/`](../../../workshop/lab01-single-agent/agent). Uporabite ga za 10-minutno predstavitev pred vajo 01.

1. Odprite [`workshop/lab01-single-agent/agent/main.py`](../../../workshop/lab01-single-agent/agent/main.py) in predstavite definicijo agenta (sistemski poziv, model, ogrodje).
2. Pritisnite `F5` za zagon orodja **Agent Inspector** lokalno.
3. Prilepite vzorčni poziv iz datoteke [README](../README.md#see-it-in-action) in prikažite odgovor v obliki povzetka za vodstvene delavce.
4. Prikažite [`workshop/lab01-single-agent/agent/agent.yaml`](../../../workshop/lab01-single-agent/agent/agent.yaml) in [`workshop/lab01-single-agent/agent/Dockerfile`](../../../workshop/lab01-single-agent/agent/Dockerfile) ter razložite artefakte za uvedbo.
5. Predstavite potek uvedbe (izdelava slike Docker, potisk v ACR, ustvarjanje gostujočega agenta) ne da bi čakali na dokončanje.

### Predstavitev 2: ocenjevalnik ujemanja življenjepisa z delovnim mestom

Potek dela s štirimi agenti v [`workshop/lab02-multi-agent/PersonalCareerCopilot/`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot). Uporabite ga za 10-minutno predstavitev pred vajo 02.

1. Odprite [`PersonalCareerCopilot/main.py`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py) in pokažite, kako so štirje agenti povezani v zaporedno orkestracijo.
2. Pritisnite `F5` za zagon orodja **Agent Inspector** za potek dela z več agenti.
3. V klepetu orodja Inspector prilepite kratek opis delovnega mesta in vzorčni življenjepis.
4. Predstavite cevovod s štirimi agenti: razčlenjevalnik življenjepisa, orodje za pridobivanje zahtev delovnega mesta, ocenjevalnik ujemanja in pripravljalnik priporočil.
5. Poudarite, kako izhod vsakega podagenta postane kontekst naslednjega agenta, in izpostavite vzorec predaje.
6. Pokažite [`PersonalCareerCopilot/agent.yaml`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot/agent.yaml) za primerjavo z enakovredno različico z enim agentom iz predstavitve 1.

---

## Nasveti za izvedbo

- **Pričakovanja določite že na začetku.** Agenti v gostovanju so v predogledni različici – vnaprej opozorite na omejitve regij in kvot, da udeleženci med vajo ne bodo presenečeni.
- **Najprej zaženite opravilo za preverjanje predpogojev.** Obe vaji vključujeta opravilo `Validate prerequisites` za VS Code – poskrbite, da ga udeleženci zaženejo, preden napišejo kodo.
- **Orodje Agent Inspector naj bo vidno.** Večina trenutkov »aha« nastopi, ko udeleženci vidijo, kako lokalno deluje `/responses` povratna izmenjava.
- **Imejte pripravljen rezervni projekt.** Če udeleženčev projekt Foundry naleti na omejitev kvote, mu za korak uvedbe ponudite vnaprej pripravljen projekt, namesto da bi zaustavili delo celotne skupine.
- **Udeležence razporedite v pare.** Vaja 02 z (več agenti) je občutno lažja, če se lahko udeleženci o orkestraciji pogovorijo s partnerjem.
- **Module dokumentacije uporabite kot kontrolne točke.** Mapa vsake vaje `docs/` je razdeljena na oštevilčene module – uporabite jih kot naravne točke za premor.
- **Vnaprej prenesite osnovno sliko Docker** na računalnike, ki jih uporablja več udeležencev, da se izognete omejitvam hitrosti registra.

---

## Odpravljanje težav med izvedbo

| Simptom                                      | Najprej poskusite                                                                                       |
|----------------------------------------------|----------------------------------------------------------------------------------------------------------|
| Orodje Agent Inspector se ne more povezati               | Preverite, ali so vrata `8088` prosta in ali se opravilo `Run Agent HTTP Server` izvaja.               |
| Razhroščevalnika ni mogoče priključiti                     | Preverite, ali so vrata `5679` prosta; če so vrata `debugpy` že zasedena, znova zaženite VS Code.                           |
| `azd up` vrne napako pri preverjanju pristnosti               | Zaženite `az login` in `azd auth login`, nato preverite, ali je izbran pravi najemnik.                              |
| Uvedba obstane pri potiskanju v ACR                 | Preverite, ali se Docker Desktop izvaja in ali ima uporabnik `AcrPush` dovoljenje v registru.                              |
| Model vrne 404 / uvedba-ni-najdena     | Ime uvedbe modela v `agent.yaml` se mora ujemati z uvedbo v projektu Foundry.              |
| Gostujoči agent obtiči v stanju `Provisioning`         | Preverite, ali regija projekta [podpira agente v gostovanju](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability) in ali je na voljo kvota. |
| Igrišče vrne 401                       | Znova se avtenticirajte z razširitvijo Foundry v vrstici dejavnosti VS Code.                                     |

Za podrobnejša navodila ima vsaka vaja svojo `08-troubleshooting.md` datoteko z dokumentacijo – udeležence usmerite tja:

- Vaja 01: [`workshop/lab01-single-agent/docs/08-troubleshooting.md`](../workshop/lab01-single-agent/docs/08-troubleshooting.md)
- Vaja 02: [`workshop/lab02-multi-agent/docs/08-troubleshooting.md`](../workshop/lab02-multi-agent/docs/08-troubleshooting.md)

---

## Prilagajanje tega srečanja

Delavnico lahko prilagodite svojemu občinstvu. Pogoste različice:

- **Za občinstvo zalednih razvijalcev:** namenite več časa `agent.yaml`, Dockerju in ACR; skrajšajte predstavitev igrišča.
- **Za občinstvo razvijalcev brez programerskega znanja:** ostanite v uporabniškem vmesniku razširitve Foundry za pripravo ogrodja; zmanjšajte število korakov CLI.
- **Enourni termin za eno skupino:** izvedite samo uvod, predstavitev in vajo 01.
- **Samo delavniški (brez diapozitivov) format:** odprite oba README-ja laboratorijskih vaj in ju uporabite kot glavni scenarij.

Če razširite laboratorijske vaje, prosimo, prispevajte spremembe nazaj prek PR-ja, da bodo koristile tudi drugim izvajalcem.

---

## Dodatni viri

- [Dokumentacija za Microsoft Foundry](https://learn.microsoft.com/azure/ai-foundry/)
- [Pregled gostovanih agentov](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents)
- [Hitri začetek: uvedite svojega prvega gostovanega agenta (`azd`)](https://learn.microsoft.com/azure/foundry/agents/quickstarts/quickstart-hosted-agent?pivots=azd)
- [Uvedba gostovanega agenta (navodila)](https://learn.microsoft.com/azure/foundry/agents/how-to/deploy-hosted-agent)
- [Microsoft Agent Framework](https://learn.microsoft.com/agent-framework/)
- [Microsoft Foundry Toolkit za VS Code](https://marketplace.visualstudio.com/items?itemName=ms-windows-ai-studio.windows-ai-studio)

---

## Stiki

Če imate vprašanja o izvedbi te seje, odprite prijavo v [repozitoriju delavnice](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab/issues) in označite vzdrževalca.

| Vloga                | Ime           | GitHub                                                  |
|---------------------|----------------|---------------------------------------------------------|
| Vzdrževalec / kontakt| Shivam Goyal   | [@ShivamGoyal03](https://github.com/ShivamGoyal03)      |

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Omejitev odgovornosti**:
Ta dokument je bil preveden z uporabo AI prevajalske storitve [Co-op Translator](https://github.com/Azure/co-op-translator). Čeprav si prizadevamo za natančnost, vas prosimo, da upoštevate, da avtomatizirani prevodi lahko vsebujejo napake ali netočnosti. Izvirni dokument v njegovem izvirnem jeziku je treba obravnavati kot avtoritativni vir. Za kritične informacije je priporočljiv strokovni človeški prevod. Ne odgovarjamo za morebitna nesporazume ali napačne interpretacije, ki izhajajo iz uporabe tega prevoda.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->