# Moduł 6 — wdrażanie w Foundry Agent Service

⏱️ ~10 min

W tym module wdrożysz przetestowany lokalnie przepływ pracy z wieloma agentami w [Microsoft Foundry](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) jako **hostowanego agenta**. Proces wdrażania tworzy obraz kontenera Docker, przesyła go do [Azure Container Registry (ACR)](https://learn.microsoft.com/azure/container-registry/container-registry-intro)i tworzy wersję hostowanego agenta w [Foundry Agent Service](https://learn.microsoft.com/azure/foundry/agents/how-to/publish-agent).

> **Kluczowa różnica w porównaniu z laboratorium 01:** Proces wdrażania jest identyczny. Foundry traktuje przepływ pracy z wieloma agentami jako pojedynczego hostowanego agenta — złożoność znajduje się wewnątrz kontenera, ale sposób wdrażania jest taki sam `/responses` punkt końcowy.

### Potok wdrażania

```mermaid
flowchart LR
    A[VS Code: Deploy Hosted Agent] --> B[Docker build & push to ACR]
    B --> C[Foundry Agent Service: Create hosted agent version]
    C --> D[Hosted agent container starts in Foundry]
    D --> E[WorkflowBuilder runs 4 agents sequentially inside container]
    E --> F[Agent responds to /responses requests]
```

---

## Sprawdzenie wymagań wstępnych

Przed wdrożeniem sprawdź każdy z poniższych elementów:

1. **Agent przechodzi lokalne testy dymne:**
   - Ukończono oba testy dymne w [module 5](05-test-locally.md) i przepływ pracy wygenerował kompletne dane wyjściowe z kartami luk oraz adresami URL Microsoft Learn.

2. **Masz rolę [Foundry User](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) Aby wdrożyć, potrzebujesz co najmniej roli** (co najmniej **Foundry Project Manager** w zakresie projektu):

   > **Uwaga:** Nazwy ról RBAC w Foundry zostały niedawno zmienione — **Foundry User**, **Foundry Owner**, oraz **Foundry Project Manager** nosiły wcześniej nazwy Azure AI User, Azure AI Owner i Azure AI Project Manager. Identyfikatory ról i uprawnienia nie uległy zmianie.

   - Sprawdź w [Azure Portal](https://portal.azure.com) → zasób **projektu** Foundry → **Kontrola dostępu (IAM)** → **Przypisania ról** → potwierdź, że **Foundry User** (lub wyższa) jest przypisana do Twojego konta.

3. **Masz zalogowane konto Azure w VS Code:**
   - Sprawdź ikonę kont w lewym dolnym rogu VS Code. Powinna być widoczna nazwa Twojego konta.

4. **`agent.yaml` ma prawidłowe wartości:**
   - Otwórz `PersonalCareerCopilot/agent.yaml` i sprawdź:
     ```yaml
     environment_variables:
       - name: AZURE_AI_MODEL_DEPLOYMENT_NAME
         value: ${AZURE_AI_MODEL_DEPLOYMENT_NAME}
     ```
   - `FOUNDRY_PROJECT_ENDPOINT` jest **nie** wymieniony tutaj — Foundry wstrzykuje go w czasie wykonywania. Należy zadeklarować tylko `AZURE_AI_MODEL_DEPLOYMENT_NAME` .

5. **`requirements.txt` ma prawidłowe wersje:**
   ```
   agent-framework-foundry
   agent-framework-foundry-hosting
   mcp<2,>=1.24.0
   debugpy
   ```

---

## Krok 1: Rozpocznij wdrażanie

### Opcja A: Wdrażanie z Agent Inspector (zalecane)

Jeśli agent działa po naciśnięciu F5, a Agent Inspector jest otwarty:

1. Spójrz na **prawy górny róg** panelu Agent Inspector.
2. Kliknij przycisk **Deploy** ikonę chmury ze strzałką w górę ↑ (Otworzy się kreator wdrażania.).
3. Górny prawy róg Agent Inspector z widocznym przyciskiem Deploy

![Agent Inspector — górny prawy róg z widocznym przyciskiem Deploy (ikona chmury)](../../../../../translated_images/pl/06-agent-inspector-deploy-button.cc0ac20f5b1a31b8.webp)

### Opcja B: Wdrażanie z palety poleceń

1. Naciśnij `Ctrl+Shift+P` aby otworzyć **Paletę poleceń**.
2. Wpisz: **Foundry Toolkit: Deploy Hosted Agent** i wybierz tę pozycję.
3. Otworzy się kreator wdrażania.

---

## Krok 2: Skonfiguruj wdrożenie

### 2.1 Wybierz projekt docelowy

1. Z listy rozwijanej wybierz projekt Foundry.
2. Wybierz projekt używany w trakcie warsztatów (np. `workshop-agents`).

### 2.2 Wybierz plik agenta kontenera

1. Pojawi się prośba o wybranie punktu wejścia agenta.
2. Przejdź do `workshop/lab02-multi-agent/PersonalCareerCopilot/` i wybierz **`main.py`**.

### 2.3 Skonfiguruj zasoby

| Ustawienie | Zalecana wartość | Uwagi |
|---------|------------------|-------|
| **Metoda wdrażania** | **Container** (zalecane) lub **Code** | Container tworzy obraz Docker; Code przesyła kod źródłowy jako plik ZIP (wersja zapoznawcza) |
| **Rejestr kontenerów** | **Domyślna ACR** | Foundry utworzy ją i będzie nią zarządzać |
| **Procesor** | `0.5` | Wartość domyślna. Przepływy pracy z wieloma agentami nie wymagają większej mocy procesora, ponieważ wywołania modeli są ograniczone przez we/wy/związane z operacjami we/wy |
| **Pamięć** | `1.0Gi` | Wartość domyślna. Zwiększ ją, jeśli dodasz narzędzia do przetwarzania dużych ilości danych |

---

## Krok 3: Potwierdź i wdróż

1. Kreator wyświetli podsumowanie wdrożenia.
2. Sprawdź je i kliknij **Confirm and Deploy**.
3. Obserwuj postęp w VS Code.

### Co dzieje się podczas wdrażania

Obserwuj panel **Output** w VS Code (wybierz z listy rozwijanej „Microsoft Foundry”):

1. **Kompilowanie Dockera** — tworzy kontener na podstawie `Dockerfile`
   ```
   Step 1/6 : FROM python:3.12-slim
   Step 2/6 : WORKDIR /app
   ...
   Successfully built abc123def456
   ```

2. **Przesyłanie obrazu Docker** — przesyła obraz do ACR (1–3 minuty przy pierwszym wdrożeniu).

3. **Rejestracja agenta** — Foundry tworzy hostowanego agenta przy użyciu `agent.yaml` metadanych. Nazwa agenta to `PersonalCareerCopilot`.

4. **Uruchomienie kontenera** — kontener zostaje uruchomiony w zarządzanej przez Foundry infrastrukturze z tożsamością zarządzaną przez system.

> **Pierwsze wdrożenie trwa dłużej** (Docker przesyła wszystkie warstwy). Przy kolejnych wdrożeniach używane są warstwy z pamięci podręcznej, więc przebiegają szybciej.

### Uwagi dotyczące wielu agentów

- **Wszystkie cztery agenty znajdują się w jednym kontenerze.** Foundry widzi jednego hostowanego agenta. Graf WorkflowBuilder działa wewnętrznie.
- **Wywołania MCP są kierowane na zewnątrz.** Kontener musi mieć dostęp do internetu, aby łączyć się z `https://learn.microsoft.com/api/mcp`. Zarządzana infrastruktura Foundry zapewnia go domyślnie.
- **[Tożsamość zarządzana](https://learn.microsoft.com/azure/foundry/agents/concepts/agent-identity).** Foundry automatycznie tworzy **dedykowaną tożsamość Entra dla każdego agenta** dla każdego hostowanego agenta w czasie wdrażania. W środowisku hostowanym `DefaultAzureCredential` jest automatycznie mapowane na tożsamość tego agenta — nie trzeba ręcznie konfigurować tożsamości zarządzanej.

---

## Krok 4: Sprawdź stan wdrożenia

1. Otwórz **Foundry Toolkit** pasek boczny (kliknij ikonę Foundry Toolkit na pasku aktywności).
2. W obszarze projektu, w sekcji **My Resources**, kliknij **Agents**, a następnie wybierz kartę **Hosted Agent** .
3. Kliknij **PersonalCareerCopilot** (lub nazwę swojego agenta).
4. Otworzy się **środowisko testowe hostowanego agenta** na karcie **Details** . Sprawdź sekcję **Deployment Details** → **Status**:

![Środowisko testowe hostowanego agenta otwarte na karcie Details, a w sekcji Deployment Details widoczny jest stan agenta: Running](../../../../../translated_images/pl/06-foundry-sidebar-agent-status.a45994bfb5c21284.webp)

| Stan | Znaczenie |
|--------|---------|
| **active** | Agent działa i jest gotowy do przyjmowania żądań |
| **creating** | Kontener jest uruchamiany (poczekaj 30–60 sekund) |
| **failed** | Nie udało się uruchomić kontenera (sprawdź dzienniki — patrz niżej) |

> **Uwaga:** Karta **Details** może wyświetlać etykiety takie jak „Running” lub „Started”, podczas gdy w bazowym stanie interfejsu API widnieje `active`/`creating`. Oba wskazania oznaczają ten sam stan.

> **Uruchamianie wielu agentów trwa dłużej** niż uruchamianie pojedynczego agenta, ponieważ podczas startu kontenera tworzone są 4 instancje agentów. `creating` przez maksymalnie 2 minuty jest normalne.

---

## Typowe błędy wdrażania i ich rozwiązania

### Błąd 1: Odmowa dostępu — `agents/write`

```
Error: lacks the required data action 
Microsoft.CognitiveServices/accounts/AIServices/agents/write
```

**Rozwiązanie:** Przypisz rolę **[Foundry User](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry)** na (wcześniej **Azure AI User**) poziomie **projektu** . Zobacz [Moduł 8 — rozwiązywanie problemów](08-troubleshooting.md) , gdzie znajdziesz instrukcje krok po kroku.

### Błąd 2: Docker nie działa

```
Error: Docker build failed / Cannot connect to Docker daemon
```

**Rozwiązanie:**
1. Uruchom Docker Desktop.
2. Poczekaj na komunikat „Docker Desktop is running”.
3. Sprawdź: `docker info`
4. **Windows:** Upewnij się, że w ustawieniach Docker Desktop włączono zaplecze WSL 2.
5. Ponów próbę.

### Błąd 3: pip install kończy się niepowodzeniem podczas kompilowania Dockera

```
Error: Could not find a version that satisfies the requirement agent-framework-foundry
```

**Rozwiązanie:** Sprawdź, czy `requirements.txt` jest zgodne:
```
agent-framework-foundry
agent-framework-foundry-hosting
mcp<2,>=1.24.0
debugpy
```

Jeśli kompilacja nadal się nie powiedzie, sieć Docker może blokować dostęp do PyPI. Sprawdź ustawienia `docker info` serwera proxy.

### Błąd 4: Narzędzie MCP nie działa w hostowanym agencie

Jeśli po wdrożeniu Gap Analyzer przestanie generować adresy URL Microsoft Learn:

**Przyczyna:** Zasady sieciowe mogą blokować wychodzące połączenia HTTPS z kontenera.

**Rozwiązanie:**
1. Zazwyczaj nie jest to problem z domyślną konfiguracją Foundry.
2. Jeśli problem wystąpi, sprawdź, czy sieć wirtualna projektu Foundry nie ma skonfigurowanej sieciowej grupy zabezpieczeń NSG blokującej wychodzące połączenia HTTPS.
3. Narzędzie MCP ma wbudowane zapasowe adresy URL, więc agent nadal wygeneruje dane wyjściowe (bez działających adresów URL).

---

### Punkt kontrolny

- [ ] Polecenie wdrażania zostało wykonane bez błędów w VS Code
- [ ] Agent jest widoczny na karcie **Hosted Agent** po kliknięciu **Agents** w obszarze projektu na pasku bocznym Foundry Toolkit
- [ ] Nazwa agenta to `PersonalCareerCopilot` (lub wybrana przez Ciebie nazwa)
- [ ] Stan kontenera to **Started** lub **Running**
- [ ] (W przypadku błędów) Zidentyfikowano błąd, zastosowano poprawkę i pomyślnie ponownie wdrożono agenta

---

**Poprzedni:** [05 — testowanie lokalne](05-test-locally.md) · **Następny:** [07 — weryfikacja w środowisku testowym →](07-verify-in-playground.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Zastrzeżenie**:
Niniejszy dokument został przetłumaczony za pomocą usługi tłumaczenia AI [Co-op Translator](https://github.com/Azure/co-op-translator). Choć dążymy do dokładności, prosimy pamiętać, że automatyczne tłumaczenia mogą zawierać błędy lub niedokładności. Oryginalny dokument w jego języku źródłowym należy uznawać za autorytatywne źródło. W przypadku informacji krytycznych zalecane jest skorzystanie z profesjonalnego tłumaczenia wykonanego przez człowieka. Nie ponosimy odpowiedzialności za jakiekolwiek nieporozumienia lub błędne interpretacje wynikające z użycia tego tłumaczenia.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->