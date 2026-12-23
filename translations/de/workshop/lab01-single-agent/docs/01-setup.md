# Einrichtung: Erweiterung, Projekt und Modell

⏱️ ~15 Min.

In diesem Modul installieren und überprüfen Sie die Foundry Toolkit-Erweiterung, erstellen (oder stellen eine Verbindung zu) einem Foundry-Projekt her und stellen ein Modell bereit, das Ihr Agent verwenden wird.

## Schritt 1: Foundry Toolkit installieren

**Foundry Toolkit für VS Code** ist die primäre Erweiterung für diesen Workshop. Sie ermöglicht das Erstellen von Projekten, die Bereitstellung von Modellen, das Erstellen von Agent-Grundgerüsten und lokale Tests (Agent Inspector), sowie die Bereitstellung in der Cloud – alles direkt in VS Code.

1. Öffnen Sie VS Code und drücken Sie anschließend `Ctrl+Shift+X` um den Bereich **Erweiterungen** zu öffnen.
2. Suchen Sie nach **Foundry Toolkit**.
3. Installieren Sie **Foundry Toolkit für VS Code** (Herausgeber: Microsoft, ID: `ms-windows-ai-studio.windows-ai-studio`).
4. Nach der Installation wird das Symbol von **Foundry Toolkit** in der Aktivitätsleiste angezeigt (linken Seitenleiste).

> *Hinweis: In älteren Versionen der Erweiterung wird in der Aktivitätsleiste möglicherweise „AI TOOLKIT“ angezeigt. Die Funktionalität ist identisch.*

![Foundry Toolkit-Symbol in der Aktivitätsleiste von VS Code ausgewählt; in der Seitenleiste wird „Meine Ressourcen“ angezeigt (Projekt mit Modellen, Agents, Tools, Wissen und Evaluierungen) und Entwicklertools](../../../../../translated_images/de/01-foundry-sidebar-view.38c79ec78b053df4.webp)

## Schritt 2: Einrichtung entsprechend Ihrem Zugriff

> **Wählen Sie Ihren Pfad:** Klappen Sie den Abschnitt auf, der Ihrer Einrichtung entspricht. Sie müssen nur **einen** Pfad abschließen.

<details>
<summary><strong>🅰️ Pfad A – Azure-Cloud (erfordert ein Azure-Abonnement)</strong></summary>

### Azure CLI

1. Installieren Sie es von [learn.microsoft.com/cli/azure/install-azure-cli](https://learn.microsoft.com/cli/azure/install-azure-cli).
2. Überprüfen: `az --version` (es wird 2.80.0+ erwartet).
3. Anmelden: `az login`

### Authentifizierungsoptionen

Das [Microsoft Agent Framework](https://learn.microsoft.com/agent-framework/overview/) verwendet [`DefaultAzureCredential`](https://learn.microsoft.com/azure/developer/python/sdk/authentication/credential-chains#defaultazurecredential-overview) und probiert mehrere Authentifizierungsmethoden der Reihe nach aus. Wählen Sie die Methode, die zu Ihrer Umgebung passt:

#### Option 1: VS Code-Konten (für Workshops empfohlen)
1. Klicken Sie auf das **Konten** Symbol (Personensilhouette) in der unteren linken Ecke von VS Code.
2. Wählen Sie **Bei Microsoft Foundry anmelden** (oder **Mit Azure anmelden**).
3. Ein Browserfenster wird geöffnet – melden Sie sich mit dem Azure-Konto an, das Zugriff auf Ihr Abonnement hat.
4. Kehren Sie zu VS Code zurück. Unten links sollte Ihr Kontoname angezeigt werden.

#### Option 2: Azure CLI
```bash
az login
az account set --subscription "<your-subscription-id>"
```

#### Option 3: Dienstprinzipal (Unternehmen/CI)
Legen Sie für gesperrte Umgebungen oder CI/CD-Pipelines/CD-Pipelines diese Umgebungsvariablen in Ihrer `.env` Datei fest:
```env
AZURE_TENANT_ID=<your-tenant-id>
AZURE_CLIENT_ID=<your-client-id>
AZURE_CLIENT_SECRET=<your-client-secret>
```

> **Funktionsweise von `DefaultAzureCredential` How:** Zuerst werden Umgebungsvariablen geprüft, dann die verwaltete Identität, anschließend die VS Code-Anmeldung und zuletzt Azure CLI. Verwendet wird die erste erfolgreiche Methode. Siehe [Dokumentation zur Anmeldeinformationskette](https://learn.microsoft.com/azure/developer/python/sdk/authentication/credential-chains#defaultazurecredential-overview).

### Azure Developer CLI (azd)

1. Installieren: `winget install microsoft.azd` (Windows) oder siehe [Installationsanleitung](https://learn.microsoft.com/azure/developer/azure-developer-cli/install-azd).
2. Überprüfen: `azd version`
3. Anmelden: `azd auth login`

### Docker Desktop (optional)

Docker wird nur benötigt, wenn Sie Container lokal erstellen möchten. Die Foundry-Erweiterung übernimmt die Erstellung während der Bereitstellung automatisch.

1. Installieren Sie es von [docs.docker.com/get-docker](https://docs.docker.com/get-docker/).
2. Überprüfen: `docker info`

### Azure-Abonnement und RBAC

1. Melden Sie sich unter [portal.azure.com](https://portal.azure.com).
2. an. Navigieren Sie zu **Abonnements** und vergewissern Sie sich, dass mindestens eines den Status **Aktiv**.
3. hat. Notieren Sie sich Ihre **Abonnement-ID** – Sie benötigen sie in Modul 01.

![Azure-Portal-Ansicht „Abonnements“ mit einem aktiven Abonnement und dessen Abonnement-ID](../../../../../translated_images/de/00-azure-portal-subscriptions.062ae2c370326bac.webp)

#### RBAC-Szenariotabelle

[Die Bereitstellung gehosteter Agents](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) erfordert **Datenaktions-** Berechtigungen, die in den standardmäßigen Azure- `Owner` und `Contributor` Rollen nicht **enthalten** sind. Ermitteln Sie anhand der folgenden Tabelle, welche Rollen Sie benötigen:

| Szenario | Erforderliche Rollen | Zuweisungsort |
|----------|---------------|----------------------|
| Neues Foundry-Projekt erstellen | **Azure AI Owner** für die Foundry-Ressource | Foundry-Ressource im Azure-Portal |
| In vorhandenem Projekt bereitstellen (neue Ressourcen) | **Azure AI Owner** + **Contributor** für das Abonnement | Abonnement + Foundry-Ressource |
| In vollständig konfiguriertem Projekt bereitstellen | **Reader** für das Konto + **Azure AI User** für das Projekt | Konto + Projekt im Azure-Portal |
| Nur lokale Tests (keine Bereitstellung) | **Azure AI User** für das Projekt | Projekt im Azure-Portal |

> **Wichtig:** Azure- `Owner` und `Contributor` Rollen decken nur *Verwaltungs-* Berechtigungen ((ARM-Vorgänge))ab. Sie benötigen [**Azure AI User**](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry#built-in-roles) (oder höher) für *Datenaktionen* wie `agents/write` , was zum Erstellen und Bereitstellen von Agents erforderlich ist.

## Mit einem Foundry-Projekt verbinden oder ein Projekt erstellen

![Foundry Toolkit-Befehle in der Befehlspalette von VS Code](../../../../../translated_images/de/01-command-palette-foundry-commands.a5967a795e0fc9be.webp)

1. Drücken Sie `Ctrl+Shift+P` → geben Sie **Foundry Toolkit: Create Project** ein → wählen Sie den Befehl aus.
2. Wählen Sie Ihr **Azure-Abonnement** aus der Dropdownliste aus.
3. Wählen oder erstellen Sie eine **Ressourcengruppe** (z. B. `rg-hosted-agents-workshop`).
4. Wählen Sie eine **Region** aus, die gehostete Agents unterstützt: `East US`, `West US 2`, oder `Sweden Central`. Siehe [Regionenverfügbarkeit](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability).
5. Geben Sie einen Projektnamen ein (z. B. `workshop-agents`).
6. Warten Sie 2–5 Minuten, bis die Bereitstellung abgeschlossen ist. In VS Code wird eine Fortschrittsmeldung angezeigt.
7. Nach Abschluss wird Ihr Projekt in der Seitenleiste von **Foundry Toolkit** unter **Meine Ressourcen**.

![Seitenleiste von Foundry Toolkit mit dem Projekt unter „Meine Ressourcen“ und den zugehörigen Knoten „Modelle“ und „Agents“](../../../../../translated_images/de/02-foundry-sidebar-new-project.eb1e27c07d876c41.webp)

## Modell bereitstellen und RBAC zuweisen

Ihr gehosteter Agent benötigt ein KI-Modell, um Antworten zu generieren.

#### Modellauswahlmatrix
Je nach Bedarf können Sie zwischen verschiedenen Modellklassen wählen:

| Modell | Am besten geeignet für | Kosten | Hinweise |
|-------|----------|------|-------|
| `gpt-4.1` | Hochwertige, nuancierte Antworten | Höher | Beste Ergebnisse, für abschließende Tests empfohlen |
| `gpt-4.1-mini/gpt-5-mini` | Schnelle Iterationen, geringere Kosten | Niedriger | Gut geeignet für die Workshop-Entwicklung und schnelle Tests |
| `gpt-4.1-nano` | Einfache Aufgaben | Am niedrigsten | Am kostengünstigsten, aber mit einfacheren Antworten |

1. Drücken Sie `Ctrl+Shift+P` → **Foundry Toolkit: Open Model Catalog** (oder klicken Sie in der Seitenleiste unter **Modellkatalog** auf **Entwicklertools** → **Erkunden**).
2. Sie den Katalog nach **gpt-4.1** durchsuchen
3. Suchen Sie nach **OpenAI GPT-4.1-mini** (oder `gpt-5-mini` für bessere Qualität) und klicken Sie auf **Bereitstellen**.

![Modellkatalog mit für die Bereitstellung in Microsoft Foundry verfügbaren gpt-4.1-Modellen](../../../../../translated_images/de/02-model-catalog-gpt41.4a48eddc2c53e3cc.webp)

4. In der Bereitstellungskonfiguration:
   - **Bereitstellungsname:** Behalten Sie den Standardnamen bei oder geben Sie einen benutzerdefinierten Namen ein. **Merken Sie sich diesen Namen.**
   - **Ziel:** Wählen Sie **In Foundry Toolkit bereitstellen** → wählen Sie Ihr Projekt aus.
5. Klicken Sie auf **Bereitstellen** und warten Sie 1–3 Minuten.

> **Empfehlung:** Verwenden Sie `gpt-4.1-mini/gpt-5-mini` für den Workshop – schnell, preiswert und mit guten Ergebnissen.

### Notieren Sie sich Ihre Werte

Notieren Sie sich nach der Bereitstellung die folgenden beiden Werte (Sie benötigen sie in Modul 03):

| Wert | Wo Sie ihn finden |
|-------|-----------------|
| **Projektendpunkt** | Klicken Sie in der Seitenleiste auf Ihr Projekt → die Detailansicht zeigt die URL (z. B. `https://<account>.services.ai.azure.com/api/projects/<project>`) |
| **Modellbereitstellungsname** | Klappen Sie das Projekt auf → **Modelle** → der Name neben Ihrem bereitgestellten Modell (z. B. `gpt-4.1-mini/gpt-5-mini`) |

### RBAC-Rolle zuweisen

> ⚠️ **Dieser Schritt wird am häufigsten übersehen.** Ohne die richtige Rolle schlägt die Bereitstellung in Modul 05 fehl.

#### Welche Rolle benötige ich?
Je nach Szenario benötigen Sie die folgenden Rollenkombinationen:

| Szenario | Erforderliche Rollen | Zuweisungsort |
|----------|---------------|----------------------|
| Neues Foundry-Projekt erstellen | **Azure AI Owner** für die Foundry-Ressource | Foundry-Ressource im Azure-Portal |
| In vorhandenem Projekt bereitstellen (neue Ressourcen) | **Azure AI Owner** + **Contributor** für das Abonnement | Abonnement + Foundry-Ressource |
| In vollständig konfiguriertem Projekt bereitstellen | **Reader** für das Konto + **Azure AI User** für das Projekt | Konto + Projekt im Azure-Portal |

**Wichtig:** Azure- `Owner` und `Contributor` Rollen decken nur *Verwaltungs-* Berechtigungen ab. Sie benötigen **Azure AI User** (oder höher) für *Datenaktionen* wie `agents/write` , die zum Erstellen und Bereitstellen von Agents erforderlich sind.

1. Öffnen Sie [portal.azure.com](https://portal.azure.com).
2. Suchen Sie nach dem Namen Ihres **Foundry-Projekts** → klicken Sie auf das Ergebnis vom Typ **"Foundry Toolkit project"** (NICHT auf das übergeordnete Konto).
3. Klicken Sie links im Navigationsbereich auf **Zugriffssteuerung (IAM)** .
4. Klicken Sie auf **+ Hinzufügen** → **Rollenzuweisung hinzufügen**.
5. **Registerkarte „Rolle“:** Suchen Sie nach **Azure AI User**, Wählen Sie die Rolle aus und klicken Sie auf **Weiter**.
6. **Registerkarte „Mitglieder“:** Wählen Sie **Benutzer, Gruppe oder Dienstprinzipal** → klicken Sie auf **+ Mitglieder auswählen** → suchen Sie nach sich selbst, wählen Sie sich aus und klicken Sie auf **Auswählen**.
7. Klicken Sie auf **Überprüfen + zuweisen** → **Überprüfen + zuweisen** erneut.
8. **Warten Sie 1–2 Minuten** auf die Übernahme der Änderungen.

> **Warum diese Rolle??** Azure- `Owner`/`Contributor` Rollen gewähren nur Verwaltungsberechtigungen. Die Rolle **Azure AI User** gewährt die erforderliche `agents/write` Datenaktion zum Erstellen und Bereitstellen von Agents. Siehe [Foundry-RBAC-Dokumentation](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry#built-in-roles).

![Azure-Portal-Seite „Zugriffssteuerung (IAM)“ mit der Rollenzuweisung „Azure AI User“](../../../../../translated_images/de/02-azure-portal-iam-add-role.70e6e2c2c80f4c3f.webp)

</details>

<details>
<summary><strong>🅱️ Pfad B – Lokal / kostenlose Stufe (kein Azure-Abonnement erforderlich)</strong></summary>

### Foundry Local

Mit Foundry Local können Sie KI-Modelle auf Ihrem eigenen Computer ausführen – ohne Cloudkonto. Über den Modellkatalog können Sie mit Foundry Toolkit auf Foundry Local-Modelle zugreifen:

1. Wechseln Sie zur Foundry Toolkit-Erweiterung.
2. Navigieren Sie in der Foundry Toolkit-Navigation zu **Entwicklertools** > und wählen Sie **Modellkatalog**
3. Wählen Sie im neuen Fenster **local** in der Navigationsleiste aus. 
4. Scrollen Sie nach unten zu **Phi 4 Mini,** und klicken Sie auf die **Schaltfläche „Hinzufügen“** Es erscheint ein Pop-up, das anzeigt, dass das Modell heruntergeladen wird.
5. Sobald das Modell heruntergeladen wurde, können Sie mit dem nächsten Schritt fortfahren.

</details>

### ✅ Kontrollpunkt


- [ ] `Ctrl+Shift+P` → „Foundry Toolkit“ zeigt verfügbare Befehle an
- [ ] Die Foundry Toolkit-Erweiterung ist installiert und die Seitenleiste wird fehlerfrei geladen
- [ ] VS Code lässt sich öffnen und läuft ordnungsgemäß
- [ ] `python --version` zeigt 3.12+ an
- [ ] Das Foundry Toolkit-Symbol ist in der Aktivitätsleiste von VS Code sichtbar
- [ ] **Pfad A:** `az login` ist erfolgreich; das Abonnement ist aktiv
- [ ] **Pfad B:** Foundry Local läuft (`foundry local status`)
- [ ] **Pfad A:** Foundry-Projekt in der Seitenleiste sichtbar, Modell bereitgestellt, Azure AI User-Rolle zugewiesen
- [ ] **Pfad B:** Foundry Local läuft mit einem Modell
- [ ] Sie haben sich Ihren **Endpunkt** und den **Modellbereitstellungsnamen**



**Zurück:** [00 – Voraussetzungen](00-prerequisites.md) · **Weiter:** [02 – Gehosteten Agent erstellen →](02-create-hosted-agent.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Haftungsausschluss**:
Dieses Dokument wurde mit dem KI-Übersetzungsdienst [Co-op Translator](https://github.com/Azure/co-op-translator) übersetzt. Obwohl wir uns um Genauigkeit bemühen, beachten Sie bitte, dass automatisierte Übersetzungen Fehler oder Ungenauigkeiten enthalten können. Das Originaldokument in seiner Ursprungssprache gilt als maßgebliche Quelle. Bei kritischen Informationen wird eine professionelle menschliche Übersetzung empfohlen. Wir übernehmen keine Haftung für Missverständnisse oder Fehlinterpretationen, die aus der Verwendung dieser Übersetzung entstehen.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->