# Modul 5 – lokalno testiranje

⏱️ ~15 min

V tem modulu boste lokalno zagnali potek dela z več agenti, ga preizkusili z orodjem Agent Inspector ter preverili, ali vsi štirje agenti in orodje MCP delujejo pravilno, preden ga uvedete.

---

## 1. korak: Zaženite strežnik agentov

### Možnost A: Uporaba opravila VS Code (priporočeno)

1. Odprite `workshop/lab02-multi-agent/PersonalCareerCopilot/` kot mapo v VS Code.
2. Pritisnite `Ctrl+Shift+P` → vnesite **Tasks: Run Task** → izberite **Run Agent HTTP Server**.
3. Opravilo zažene strežnik z nameščenim razhroščevalnikom debugpy na vratih `5679` in agenta na vratih `8088`.
4. Počakajte, da se v izpisu prikaže zagonsko sporočilo, ki mu sledi sporočilo strežnika, da je pripravljen (vmes se lahko pojavijo druge vrstice dnevnika):

```
INFO:resume-job-fit:Starting Resume -> Job Fit Evaluator HTTP server...
...
INFO:hypercorn.error:Running on http://0.0.0.0:8088 (CTRL + C to quit)
```

### Možnost B: Uporaba tipke F5 (način razhroščevanja)

1. Pritisnite `F5` → izberite **Debug Local Agent HTTP Server**.
2. Strežnik se zažene s polno podporo za prekinitvene točke – uporabno za pregledovanje odgovorov MCP ali izhodov agentov.

---

## 2. korak: Odprite Agent Inspector

1. Pritisnite `Ctrl+Shift+P` → vnesite **Foundry Toolkit: Open Agent Inspector**.
2. Agent Inspector se odpre kot podokno VS Code, povezano z `http://localhost:8088`.
3. Prikazati bi se moral vmesnik agenta, pripravljen za sprejemanje sporočil.

![Agent Inspector je odprt in pripravljen – Playground prikazuje pozdravno sporočilo](../../../../../translated_images/sl/04-debug-console-matching-input.ed5c06395e25aec0.webp)

> **Če se Agent Inspector ne odpre:** Prepričajte se, da se je strežnik v celoti zagnal (da vidite `Running on http://0.0.0.0:8088` dnevnika). Če so vrata 5679 zasedena, glejte [Modul 8 – Odpravljanje težav](08-troubleshooting.md).

---

## 2.b korak: (izbirno) Odprite vizualizator poteka dela

Foundry Toolkit vključuje vizualizator poteka dela v realnem času, **Workflow Visualizer,** ki prikazuje interakcije med agenti med izvajanjem grafa. To je še posebej uporabno pri razhroščevanju potekov dela z več agenti.

1. Pritisnite `Ctrl+Shift+P` → vnesite **Foundry Toolkit: Open Visualizer for Hosted Agents**.
2. Odpre se nov zavihek VS Code s prikazom grafa izvajanja v živo.
3. Ko v orodju Agent Inspector pošiljate sporočila, se vizualizator samodejno posodablja – zelena vozlišča označujejo dokončane agente, animirani robovi pa prikazujejo pretok podatkov med njimi.

> **Spor z vrati:** Če so vrata vizualizatorja že v uporabi, jih spremenite v nastavitvah VS Code → **Razširitve** → **Microsoft Foundry Configuration** → **Gostovani agenti: vrata vizualizatorja**.

---

## 3. korak: Zaženite osnovne preizkuse

Ta dva preizkusa zaženite po vrsti. Vsak preizkusi postopoma večji del poteka dela.

### Preizkus 1: Osnovni življenjepis in opis delovnega mesta

V orodje Agent Inspector prilepite naslednje:

```
Resume:
Jane Doe
Senior Software Engineer with 5 years of experience in Python, Django, and AWS.
Built microservices handling 10K+ requests/second. Led a team of 4 developers.
Certifications: AWS Solutions Architect Associate.
Education: B.S. Computer Science, State University.

Job Description:
Senior Cloud Engineer at Contoso Ltd.
Required: Python, Azure, Kubernetes, Terraform, CI/CD pipelines.
Preferred: Go, monitoring (Prometheus/Grafana), cost optimization.
Experience: 5+ years in cloud infrastructure.
Certifications: Azure Solutions Architect Expert preferred.
```

**Pričakovana struktura izhoda:**

Odgovor mora vsebovati izhod vseh štirih agentov v naslednjem vrstnem redu:

1. **Izhod razčlenjevalnika življenjepisa** – Dva označena razdelka: `[PARSED RESUME]` (profil kandidata z združenimi veščinami) in `[JOB DESCRIPTION PASS-THROUGH]` (dobesedno besedilo opisa delovnega mesta, ki se posreduje agentu JD)
2. **Izhod agenta JD** – Strukturirane zahteve z ločenimi zahtevanimi in zaželenimi veščinami
3. **Izhod agenta za ujemanje** – Ocena ustreznosti (0-100) z razčlenitvijo, ujemajočimi se veščinami, manjkajočimi veščinami in vrzelmi
4. **Izhod analizatorja vrzeli** – Posamezne kartice vrzeli za vsako manjkajočo veščino, vsaka z naslovi URL Microsoft Learn

![Agent Inspector prikazuje celoten odgovor z oceno ustreznosti, karticami vrzeli in naslovi URL Microsoft Learn](../../../../../translated_images/sl/05-inspector-test1-complete-response.8c63a52995899333.webp)

![Podokno z odgovorom v Agent Inspector prikazuje učne vire s povezavami Microsoft Learn](../../../../../translated_images/sl/04-inspector-streaming-output.df2781aaa02df6bc.webp)

### Kaj preveriti pri preizkusu 1

| Preverjanje | Pričakovano | Uspešno? |
|-------|----------|-------|
| Odgovor vsebuje oceno ustreznosti | Število med 0 in 100 z razčlenitvijo | |
| Navedene so ujemajoče se veščine | Python, CI/CD (delno), itd. | |
| Navedene so manjkajoče veščine | Azure, Kubernetes, Terraform itd. | |
| Za vsako manjkajočo veščino obstaja kartica vrzeli | Ena kartica za vsako veščino | |
| Prisotni so naslovi URL Microsoft Learn | Delujoče `learn.microsoft.com` povezave | |
| V odgovoru ni sporočil o napakah | Čist, strukturiran izhod | |

### Preizkus 2: Robni primer – zelo ustrezen kandidat

Prilepite življenjepis, ki se tesno ujema z opisom delovnega mesta, da preverite, kako GapAnalyzer obravnava primere z visoko ustreznostjo:

```
Resume:
Alex Chen
Senior Cloud Engineer with 7 years of experience.
Skills: Python, Azure (AKS, Functions, DevOps), Kubernetes, Terraform, CI/CD (GitHub Actions, Azure Pipelines), Go, Prometheus, Grafana, cost optimization.
Certifications: Azure Solutions Architect Expert, Azure DevOps Engineer Expert.
Led infrastructure migration to Azure for 3 enterprise clients.
Education: M.S. Computer Science, Tech University.

Job Description:
Senior Cloud Engineer at Contoso Ltd.
Required: Python, Azure, Kubernetes, Terraform, CI/CD pipelines.
Preferred: Go, monitoring (Prometheus/Grafana), cost optimization.
Experience: 5+ years in cloud infrastructure.
Certifications: Azure Solutions Architect Expert preferred.
```

**Pričakovano delovanje:**
- Ocena ustreznosti mora biti **80+** (večina veščin se ujema)
- Kartice vrzeli naj se osredotočajo na izpopolnjevanje/in pripravljenost na razgovor, ne pa na učenje osnov
- Navodila za GapAnalyzer pravijo: »Če je ocena ustreznosti >= 80, se osredotočite na izpopolnjevanje/in pripravljenost na razgovor«

---

## 4. korak: Preizkusite z lastnimi podatki (izbirno)

Poskusite prilepiti svoj življenjepis in pravi opis delovnega mesta. Tako boste preverili:

- Ali agenti obravnavajo različne oblike življenjepisov (kronološko, funkcionalno, kombinirano)
- Ali agent JD obravnava različne sloge opisov delovnih mest (alineje, odstavki, strukturirano besedilo)
- Ali orodje MCP vrača ustrezne vire za resnične veščine
- Ali so kartice vrzeli prilagojene vašim posebnim izkušnjam

> **Zasebnost – pot A (oblak Foundry):** Besedilo življenjepisa in opisa delovnega mesta se pošlje vaši uvedbi Azure OpenAI za sklepanje. Infrastruktura delavnice ga ne beleži ali shranjuje. Uporabite nadomestna imena, (npr. »Jane Doe«,) če želite.
>
> **Zasebnost – pot B (Foundry Local):** Sklepanje vseh štirih agentov poteka v celoti v vaši napravi. Besedilo vašega življenjepisa in opisa delovnega mesta **nikoli ne zapusti vaše naprave**. Edini klic navzven je klic orodja MCP za pridobivanje virov iz `https://learn.microsoft.com/api/mcp`; poizvedba vsebuje samo ime veščine, ne pa vaših osebnih podatkov.

---

### Kontrolna točka

- [ ] Strežnik se je uspešno zagnal na vratih `8088` (dnevnik prikazuje `Running on http://0.0.0.0:8088`)
- [ ] Agent Inspector se je odprl in povezal z agentom
- [ ] Preizkus 1: Celoten odgovor z oceno ustreznosti, ujemajočimi se/in manjkajočimi veščinami, karticami vrzeli ter naslovi URL Microsoft Learn
- [ ] Preizkus 2: Zelo ustrezen kandidat dobi oceno 80+ in priporočila, osredotočena na izpopolnjevanje
- [ ] Prisotne so vse kartice vrzeli (ena za vsako manjkajočo veščino, brez krajšanja)
- [ ] V terminalu strežnika ni napak ali izpisov sklada

---

**Prejšnje:** [04 – Vzorci orkestracije](04-orchestration-patterns.md) · **Naprej:** [06 – Uvedba v Foundry →](06-deploy-to-foundry.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Omejitev odgovornosti**:
Ta dokument je bil preveden z uporabo AI prevajalske storitve [Co-op Translator](https://github.com/Azure/co-op-translator). Čeprav si prizadevamo za natančnost, vas prosimo, da upoštevate, da avtomatizirani prevodi lahko vsebujejo napake ali netočnosti. Izvirni dokument v njegovem izvirnem jeziku je treba obravnavati kot avtoritativni vir. Za kritične informacije je priporočljiv strokovni človeški prevod. Ne odgovarjamo za morebitna nesporazume ali napačne interpretacije, ki izhajajo iz uporabe tega prevoda.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->