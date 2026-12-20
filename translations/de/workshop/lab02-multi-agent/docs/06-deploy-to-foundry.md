# Modul 6 – Bereitstellung für Foundry Agent Service

⏱️ ~10 Min.

In diesem Modul stellen Sie Ihren lokal getesteten Multi-Agent-Workflow bereit für [Microsoft Foundry](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) als **gehosteten Agenten**. Beim Bereitstellungsprozess wird ein Docker-Containerimage erstellt, in [Azure Container Registry (ACR)](https://learn.microsoft.com/azure/container-registry/container-registry-intro)hochgeladen und eine Version des gehosteten Agenten in [Foundry Agent Service](https://learn.microsoft.com/azure/foundry/agents/how-to/publish-agent).

> **Wichtiger Unterschied zu Lab 01:** Der Bereitstellungsprozess ist identisch. Foundry behandelt Ihren Multi-Agent-Workflow als einen einzelnen gehosteten Agenten – die Komplexität steckt im Container, aber die Bereitstellung erfolgt auf dieselbe Weise über denselben `/responses` Endpunkt.

### Bereitstellungspipeline

```mermaid
flowchart LR
    A[VS Code: Deploy Hosted Agent] --> B[Docker build & push to ACR]
    B --> C[Foundry Agent Service: Create hosted agent version]
    C --> D[Hosted agent container starts in Foundry]
    D --> E[WorkflowBuilder runs 4 agents sequentially inside container]
    E --> F[Agent responds to /responses requests]
```

---

## Voraussetzungen prüfen

Prüfen Sie vor der Bereitstellung alle folgenden Punkte:

1. **Der Agent besteht lokale Rauchtests:**
   - Sie haben beide Rauchtests in [Modul 5](05-test-locally.md) abgeschlossen, und der Workflow hat eine vollständige Ausgabe mit Gap-Karten und Microsoft Learn-URLs erzeugt.

2. **Sie haben die Rolle [Foundry User](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) Zum Bereitstellen benötigen Sie mindestens die Rolle** (mindestens **Foundry Project Manager** auf Projektebene):

   > **Hinweis:** Die Foundry-RBAC-Rollen wurden kürzlich umbenannt: **Foundry User**, **Foundry Owner**, und **Foundry Project Manager** hießen zuvor Azure AI User, Azure AI Owner und Azure AI Project Manager. Rollen-IDs und Berechtigungen sind unverändert.

   - Überprüfen Sie im [Azure-Portal](https://portal.azure.com) Ihre Foundry- **Projekt** Ressource → **Zugriffssteuerung (IAM)** → **Rollenzuweisungen** → prüfen Sie, ob **Foundry User** (oder höher) für Ihr Konto aufgeführt ist.

3. **Sie sind in VS Code bei Azure angemeldet:**
   - Prüfen Sie das Kontosymbol unten links in VS Code. Ihr Kontoname sollte sichtbar sein.

4. **`agent.yaml` hat die richtigen Werte:**
   - Öffnen Sie `PersonalCareerCopilot/agent.yaml` und überprüfen Sie:
     ```yaml
     environment_variables:
       - name: AZURE_AI_MODEL_DEPLOYMENT_NAME
         value: ${AZURE_AI_MODEL_DEPLOYMENT_NAME}
     ```
   - `FOUNDRY_PROJECT_ENDPOINT` ist **nicht** hier aufgeführt – Foundry fügt es zur Laufzeit ein. Nur `AZURE_AI_MODEL_DEPLOYMENT_NAME` muss deklariert werden.

5. **`requirements.txt` hat die richtigen Versionen:**
   ```
   agent-framework-foundry
   agent-framework-foundry-hosting
   mcp<2,>=1.24.0
   debugpy
   ```

---

## Schritt 1: Bereitstellung starten

### Option A: Bereitstellung über den Agent Inspector (empfohlen)

Wenn der Agent über F5 ausgeführt wird und der Agent Inspector geöffnet ist:

1. Sehen Sie in die **obere rechte Ecke** des Agent-Inspector-Bereichs.
2. Klicken Sie auf die Schaltfläche **Bereitstellen** Wolkensymbol mit einem nach oben zeigenden Pfeil ↑ (Der Bereitstellungsassistent wird geöffnet.).
3. Obere rechte Ecke des Agent Inspector mit der Schaltfläche „Bereitstellen“

![Wolkensymbol (Option B: Bereitstellung über die Befehlspalette)](../../../../../translated_images/de/06-agent-inspector-deploy-button.cc0ac20f5b1a31b8.webp)

### Drücken Sie

1. um die `Ctrl+Shift+P` Befehlspalette **zu öffnen.**.
2. Geben Sie Folgendes ein: **Foundry Toolkit: Deploy Hosted Agent** und wählen Sie den Eintrag aus.
3. Der Bereitstellungsassistent wird geöffnet.

---

## Schritt 2: Bereitstellung konfigurieren

### 2.1 Zielprojekt auswählen

1. Eine Dropdownliste zeigt Ihre Foundry-Projekte an.
2. Wählen Sie das Projekt aus, das Sie während des gesamten Workshops verwendet haben (z. B. `workshop-agents`).

### 2.2 Container-Agentdatei auswählen

1. Sie werden aufgefordert, den Einstiegspunkt des Agents auszuwählen.
2. Navigieren Sie zu `workshop/lab02-multi-agent/PersonalCareerCopilot/` und wählen Sie **`main.py`**.

### 2.3 Ressourcen konfigurieren

| Einstellung | Empfohlener Wert | Hinweise |
|---------|------------------|-------|
| **Bereitstellungsmethode** | **Container** (empfohlen) oder **Code** | Bei „Container“ wird ein Docker-Image erstellt; bei „Code“ wird der Quellcode als ZIP-Datei hochgeladen (Vorschau) |
| **Containerregistrierung** | **Standard-ACR** | Foundry erstellt und verwaltet eine Registrierung für Sie |
| **CPU** | `0.5` | Standard. Multi-Agent-Workflows benötigen keine zusätzliche CPU, da Modellaufrufe/E/A-gebunden sind |
| **Arbeitsspeicher** | `1.0Gi` | Standard. Erhöhen Sie den Wert, wenn Sie Tools zur Verarbeitung großer Datenmengen hinzufügen |

---

## Schritt 3: Bestätigen und bereitstellen

1. Der Assistent zeigt eine Zusammenfassung der Bereitstellung an.
2. Überprüfen Sie die Angaben und klicken Sie auf **Bestätigen und bereitstellen**.
3. Verfolgen Sie den Fortschritt in VS Code.

### Was während der Bereitstellung geschieht

Beobachten Sie den Bereich **Ausgabe** in VS Code (wählen Sie im Dropdownmenü „Microsoft Foundry“ aus):

1. **Docker-Build** – Erstellt den Container aus Ihrer `Dockerfile`
   ```
   Step 1/6 : FROM python:3.12-slim
   Step 2/6 : WORKDIR /app
   ...
   Successfully built abc123def456
   ```

2. **Docker-Push** – Lädt das Image in die ACR hoch (Beim ersten Bereitstellungsvorgang dauert dies 1–3 Minuten).

3. **Agentregistrierung** – Foundry erstellt mithilfe der `agent.yaml` Metadaten einen gehosteten Agenten. Der Agentname lautet `PersonalCareerCopilot`.

4. **Containerstart** – Der Container wird in der von Foundry verwalteten Infrastruktur mit einer systemverwalteten Identität gestartet.

> **Die erste Bereitstellung dauert länger** (Docker lädt alle Ebenen hoch). Bei späteren Bereitstellungen werden zwischengespeicherte Ebenen wiederverwendet, wodurch sie schneller sind.

### Besonderheiten bei Multi-Agent-Workflows

- **Alle vier Agents befinden sich in einem Container.** Foundry sieht einen einzelnen gehosteten Agenten. Der WorkflowBuilder-Graph wird intern ausgeführt.
- **MCP-Aufrufe erfolgen nach außen.** Der Container benötigt Internetzugriff, um `https://learn.microsoft.com/api/mcp`zu erreichen. Die von Foundry verwaltete Infrastruktur stellt diesen standardmäßig bereit.
- **[Verwaltete Identität](https://learn.microsoft.com/azure/foundry/agents/concepts/agent-identity).** Foundry erstellt automatisch zum Bereitstellungszeitpunkt eine **dedizierte Entra-Identität pro Agent** für jeden gehosteten Agenten. In der gehosteten Umgebung wird `DefaultAzureCredential` automatisch in diese Agentidentität aufgelöst – eine manuelle Konfiguration der verwalteten Identität ist nicht erforderlich.

---

## Schritt 4: Bereitstellungsstatus überprüfen

1. Öffnen Sie die **Foundry Toolkit** Seitenleiste (Klicken Sie in der Aktivitätsleiste auf das Foundry-Toolkit-Symbol).
2. Klicken Sie unter Ihrem Projekt in **Meine Ressourcen**, auf **Agents**, und wählen Sie anschließend die Registerkarte **Gehosteter Agent** aus.
3. Klicken Sie auf **PersonalCareerCopilot** (oder auf den Namen Ihres Agents).
4. Der **Playground für gehostete Agents** wird auf der Registerkarte **Details** geöffnet. Prüfen Sie den **Bereitstellungsdetails** → **Status:**:

![Playground des gehosteten Agents auf der Registerkarte „Details“ geöffnet; unter „Bereitstellungsdetails“ wird der Agentstatus „Wird ausgeführt“ angezeigt](../../../../../translated_images/de/06-foundry-sidebar-agent-status.a45994bfb5c21284.webp)

| Status | Bedeutung |
|--------|---------|
| **aktiv** | Der Agent wird ausgeführt und ist bereit, Anforderungen anzunehmen |
| **wird erstellt** | Der Container wird gestartet (Warten Sie 30–60 Sekunden) |
| **fehlgeschlagen** | Der Container konnte nicht gestartet werden (Prüfen Sie die Protokolle – siehe unten) |

> **Hinweis:** Auf der Registerkarte **Details** werden möglicherweise Bezeichnungen wie „Running“ oder „Started“ angezeigt, während der zugrunde liegende API-Status `active`/`creating`lautet. Beide Anzeigen stehen für denselben Status.

> **Der Start eines Multi-Agent-Workflows dauert länger** als der eines einzelnen Agents, da der Container beim Start vier Agentinstanzen erstellt. `creating` Ein Zeitraum von bis zu 2 Minuten ist normal.

---

## Häufige Bereitstellungsfehler und deren Behebung

### Fehler 1: Berechtigung verweigert – `agents/write`

```
Error: lacks the required data action 
Microsoft.CognitiveServices/accounts/AIServices/agents/write
```

**Behebung:** Weisen Sie die Rolle **[Foundry User](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry)** zu (zuvor **Azure AI User**) auf **Projekt-** ebene zu. Siehe [Modul 8 – Fehlerbehebung](08-troubleshooting.md) für eine schrittweise Anleitung.

### Fehler 2: Docker wird nicht ausgeführt

```
Error: Docker build failed / Cannot connect to Docker daemon
```

**Behebung:**
1. Starten Sie Docker Desktop.
2. Warten Sie, bis „Docker Desktop wird ausgeführt“ angezeigt wird.
3. Überprüfen Sie Folgendes: `docker info`
4. **Windows:** Stellen Sie sicher, dass das WSL-2-Backend in den Docker-Desktop-Einstellungen aktiviert ist.
5. Wiederholen Sie den Vorgang.

### Fehler 3: pip install schlägt während des Docker-Builds fehl

```
Error: Could not find a version that satisfies the requirement agent-framework-foundry
```

**Behebung:** Überprüfen Sie, ob `requirements.txt` übereinstimmt:
```
agent-framework-foundry
agent-framework-foundry-hosting
mcp<2,>=1.24.0
debugpy
```

Falls der Build weiterhin fehlschlägt, blockiert möglicherweise Ihr Docker-Netzwerk PyPI. Prüfen Sie `docker info` die Proxy-Einstellungen.

### Fehler 4: MCP-Tool schlägt im gehosteten Agenten fehl

Wenn der Gap Analyzer nach der Bereitstellung keine Microsoft Learn-URLs mehr ausgibt:

**Ursache:** Eine Netzwerkrichtlinie blockiert möglicherweise ausgehendes HTTPS aus dem Container.

**Behebung:**
1. Bei der Standardkonfiguration von Foundry tritt dieses Problem in der Regel nicht auf.
2. Falls es auftritt, prüfen Sie, ob das virtuelle Netzwerk des Foundry-Projekts über eine NSG verfügt, die ausgehendes HTTPS blockiert.
3. Das MCP-Tool verfügt über integrierte Fallback-URLs, sodass der Agent weiterhin eine Ausgabe erzeugt (ohne Live-URLs).

---

### Kontrollpunkt

- [ ] Der Bereitstellungsbefehl wurde in VS Code ohne Fehler abgeschlossen
- [ ] Der Agent wird auf der Registerkarte **Gehosteter Agent** angezeigt, wenn Sie auf **Agents** unter Ihrem Projekt in der Foundry-Toolkit-Seitenleiste klicken
- [ ] Der Agentname lautet `PersonalCareerCopilot` (oder entspricht dem von Ihnen gewählten Namen)
- [ ] Der Containerstatus lautet **Gestartet** oder **Wird ausgeführt**
- [ ] (Bei Fehlern) Sie haben den Fehler ermittelt, behoben und die Bereitstellung erfolgreich wiederholt

---

**Zurück:** [05 – Lokal testen](05-test-locally.md) · **Weiter:** [07 – Im Playground überprüfen →](07-verify-in-playground.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Haftungsausschluss**:
Dieses Dokument wurde mit dem KI-Übersetzungsdienst [Co-op Translator](https://github.com/Azure/co-op-translator) übersetzt. Obwohl wir uns um Genauigkeit bemühen, beachten Sie bitte, dass automatisierte Übersetzungen Fehler oder Ungenauigkeiten enthalten können. Das Originaldokument in seiner Ursprungssprache gilt als maßgebliche Quelle. Bei kritischen Informationen wird eine professionelle menschliche Übersetzung empfohlen. Wir übernehmen keine Haftung für Missverständnisse oder Fehlinterpretationen, die aus der Verwendung dieser Übersetzung entstehen.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->