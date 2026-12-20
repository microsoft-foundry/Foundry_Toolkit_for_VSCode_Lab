# Moduł 7 — weryfikacja w Playground

⏱️ ~10 min

W tym module przetestujesz wdrożony przepływ pracy z wieloma agentami w VS Code i Foundry Portal, aby potwierdzić, że agent zachowuje się tak samo jak podczas testów lokalnych.

---

## Dlaczego testować ponownie po wdrożeniu?

Środowisko hostowane różni się od lokalnego pod kilkoma istotnymi względami:

| | Lokalnie | Hostowane |
|--|-------|--------|
| **Tożsamość** | Twoje osobiste konto (`DefaultAzureCredential`) | Dedykowana tożsamość Entra dla każdego agenta (automatycznie tworzona podczas wdrażania) |
| **Punkt końcowy** | `http://localhost:8088/responses` | Zarządzany adres URL Foundry Agent Service |
| **Sieć** | Twój komputer → Azure OpenAI + MCP | Szkielet sieci Azure (mniejsze opóźnienie) |

Nieprawidłowo skonfigurowana zmienna środowiskowa, problem z RBAC lub zablokowane połączenie wychodzące MCP ujawnią się w pierwszej kolejności właśnie tutaj.

---

## Opcja A: testowanie w VS Code Playground (zalecane na początek)

### Krok 1: przejdź do hostowanego agenta

1. Kliknij ikonę **Foundry Toolkit** na pasku aktywności.
2. W sekcji **My Resources**, kliknij **Agents** w swoim projekcie, wybierz kartę **Hosted Agent** a następnie kliknij swojego agenta.

![Playground hostowanego agenta otwarty na karcie Details; sekcja Deployment Details pokazuje, że stan agenta to Running](../../../../../translated_images/pl/06-foundry-sidebar-agent-status.a45994bfb5c21284.webp)

### Krok 2: sprawdź stan

1. Otworzy się **Playground hostowanego agenta** na karcie **Details** .
2. Sprawdź, czy **Deployment Details** → **Status** ma wartość **active** (W VS Code może być wyświetlany stan „Running” lub „Started” — oba oznaczają, że agent jest gotowy).

### Krok 3: otwórz Playground

1. Kliknij kartę **Playground** .
2. W karcie VS Code otworzy się okno czatu.

### Krok 4: przeprowadź testy dymne

Przeprowadź poniższe trzy testy dymne — w teście 1 ponownie użyj polecenia z [Modułu 5](05-test-locally.md). Wpisz każdą wiadomość w polu wejściowym Playground i naciśnij **Send** (lub **Enter**).

#### Test 1 — pełne CV + opis stanowiska (standardowy przepływ)

Wklej polecenie z pełnym CV + opisem stanowiska z Modułu 5, test 1 (Jane Doe + starszy inżynier ds. chmury w Contoso Ltd).

**Oczekiwane:**
- Ocena dopasowania wraz z obliczeniami (skala 100-punktowa)
- Sekcja dopasowanych umiejętności
- Sekcja brakujących umiejętności
- **Jedna karta luki na każdą brakującą umiejętność** z adresami URL Microsoft Learn
- Plan nauki z harmonogramem

#### Test 2 — krótki test (minimalne dane wejściowe)

```
RESUME: 3 years Python developer, knows Django and PostgreSQL, no cloud experience.

JOB: Cloud DevOps Engineer requiring AWS, Kubernetes, Terraform, CI/CD. 5 years needed.
```

**Oczekiwane:**
- Niższa ocena dopasowania (< 40)
- Uczciwa ocena ze stopniową ścieżką nauki
- Wiele kart luk (AWS, Kubernetes, Terraform, CI/CD, luka w doświadczeniu)

#### Test 3 — kandydat o wysokim dopasowaniu

```
RESUME:
10 years Azure Cloud Architect. AZ-305 certified. Expert in AKS, Terraform, Azure DevOps, 
Azure Functions, Helm, Prometheus, Grafana, Python, Go. Led platform team of 8.

JOB:
Senior Cloud Engineer. Required: AKS, Terraform, Azure DevOps, Python. Preferred: Helm, Go.
5+ years experience. AZ-305 preferred.
```

**Oczekiwane:**
- Wysoka ocena dopasowania (≥ 80)
- Skupienie na przygotowaniu do rozmowy kwalifikacyjnej i dopracowaniu szczegółów
- Niewiele kart luk lub brak kart
- Krótki harmonogram skupiony na przygotowaniach

### Krok 5: porównaj z wynikami lokalnymi

Otwórz notatki lub kartę przeglądarki z Modułu 5, w której zapisano odpowiedzi lokalne. W przypadku każdego testu sprawdź:

- Czy odpowiedź ma **taką samą strukturę** (ocena dopasowania, karty luk, plan nauki)?
- Czy stosuje **te same kryteria oceniania** (podział na 100 punktów)?
- Czy **adresy URL Microsoft Learn** nadal są widoczne na kartach luk?
- Czy istnieje **jedna karta luki na każdą brakującą umiejętność** (bez skracania?)?

> **Niewielkie różnice w sformułowaniach są normalne** — model nie jest deterministyczny. Skup się na strukturze, spójności oceniania i użyciu narzędzi MCP.

---

## Opcja B: testowanie w Foundry Portal

Usługa [Foundry Portal](https://ai.azure.com) udostępnia internetowy Playground, przydatny do udostępniania go współpracownikom lub interesariuszom.

### Krok 1: otwórz Foundry Portal

1. Otwórz przeglądarkę i przejdź do [https://ai.azure.com](https://ai.azure.com).
2. Zaloguj się na to samo konto Azure, którego używasz podczas warsztatów.

### Krok 2: przejdź do projektu

1. Na stronie głównej znajdź sekcję **Recent projects** na lewym pasku bocznym.
2. Kliknij nazwę projektu (np. `workshop-agents`).
3. Jeśli go nie widzisz, kliknij **All projects** i wyszukaj projekt.

### Krok 3: znajdź wdrożonego agenta

1. W lewej nawigacji projektu kliknij **Build** → **Agents** (lub znajdź sekcję **Agents** .).
2. Powinna wyświetlić się lista agentów. Znajdź wdrożonego agenta (np. `PersonalCareerCopilot`).
3. Kliknij nazwę agenta, aby otworzyć stronę szczegółów.

### Krok 4: otwórz Playground

1. Strona agenta otworzy się na karcie **Playground** . Jeśli wybrana jest inna karta, kliknij **Playground**.
2. Sprawdź, czy selektor **Version** w prawym górnym rogu pokazuje właśnie wdrożoną wersję.
3. Otworzy się interfejs czatu.

### Krok 5: przeprowadź te same testy dymne

Powtórz wszystkie 3 testy z sekcji VS Code Playground powyżej. Porównaj każdą odpowiedź zarówno z wynikami lokalnymi (Modułu 5) jak i wynikami z VS Code Playground (powyżej w opcji A).

---

## Weryfikacja specyficzna dla wielu agentów

Oprócz podstawowej poprawności sprawdź następujące zachowania specyficzne dla wielu agentów:

### Wykonywanie narzędzi MCP

| Kontrola | Sposób weryfikacji | Warunek zaliczenia |
|-------|---------------|----------------|
| Wywołania MCP kończą się powodzeniem | Karty luk zawierają `learn.microsoft.com` adresy URL | Rzeczywiste adresy URL, a nie komunikaty zastępcze |
| Wiele wywołań MCP | Każda luka o priorytecie Wysokim/lub Średnim ma przypisane zasoby | Nie tylko pierwsza karta luki |
| Działa mechanizm awaryjny MCP | Jeśli brakuje adresów URL, sprawdź, czy pojawia się tekst zastępczy | Agent nadal tworzy karty luk (zarówno z adresami URL, jak i bez nich) |

### Koordynacja agentów

| Kontrola | Sposób weryfikacji | Warunek zaliczenia |
|-------|---------------|----------------|
| Uruchomiło się wszystkich 4 agentów | Dane wyjściowe zawierają ocenę dopasowania ORAZ karty luk | Ocena pochodzi z MatchingAgent, a karty z GapAnalyzer |
| Wykonywanie sekwencyjne | Czas odpowiedzi jest rozsądny (< 2 min) | Jeśli > 3 min, sprawdź błędy w dzienniku terminala |
| Integralność przepływu danych | Karty luk odwołują się do umiejętności z raportu dopasowania | Brak zmyślonych umiejętności, których nie ma w opisie stanowiska |

---

## Kryteria walidacji

Użyj tych kryteriów, aby ocenić zachowanie wdrożonego przepływu pracy z wieloma agentami:

| # | Kryterium | Warunek zaliczenia | Zaliczone? |
|---|----------|---------------|-------|
| 1 | **Poprawność działania** | Agent odpowiada na CV + opis stanowiska, podając ocenę dopasowania i analizę luk | |
| 2 | **Spójność oceniania** | Ocena dopasowania wykorzystuje skalę 100-punktową wraz z obliczeniami | |
| 3 | **Kompletność kart luk** | Jedna karta na każdą brakującą umiejętność (bez skracania ani łączenia) | |
| 4 | **Integracja narzędzi MCP** | Karty luk zawierają rzeczywiste adresy URL Microsoft Learn | |
| 5 | **Spójność strukturalna** | Struktura danych wyjściowych jest taka sama w przebiegach lokalnych i hostowanych | |
| 6 | **Czas odpowiedzi** | Hostowany agent odpowiada w ciągu 2 minut w przypadku pełnej oceny | |
| 7 | **Brak błędów** | Brak błędów HTTP 500, przekroczeń limitu czasu ani pustych odpowiedzi | |

> „Zaliczone” oznacza, że spełniono wszystkie 7 kryteriów dla wszystkich 3 testów dymnych w co najmniej jednym Playground (VS Code lub Portal).

---

## Rozwiązywanie problemów z Playground

| Objaw | Prawdopodobna przyczyna | Rozwiązanie |
|---------|-------------|-----|
| Playground się nie ładuje | Kontener nie jest w stanie `active` state | Wróć do [Modułu 6](06-deploy-to-foundry.md), sprawdź stan wdrożenia. Poczekaj, jeśli `creating` |
| Agent zwraca pustą odpowiedź | Niezgodna nazwa wdrożenia modelu | Sprawdź, czy `agent.yaml` → `environment_variables` → `AZURE_AI_MODEL_DEPLOYMENT_NAME` odpowiada wdrożonemu modelowi |
| Agent zwraca komunikat o błędzie | [Brakuje uprawnień](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry) RBAC | Przypisz rolę **[Foundry User](https://aka.ms/foundry-ext-project-role)** (wcześniej Azure AI User) w zakresie projektu |
| Brak adresów URL Microsoft Learn na kartach luk | Zablokowane połączenie wychodzące MCP lub niedostępny serwer MCP | Sprawdź, czy kontener może uzyskać dostęp do `learn.microsoft.com`. Zobacz [Moduł 8](08-troubleshooting.md) |
| Tylko 1 karta luki (skrócona) | W instrukcjach GapAnalyzer brakuje bloku „CRITICAL” | Zobacz [Moduł 3, krok 2.4](03-configure-agents.md) |
| Ocena dopasowania znacznie różni się od lokalnej | Wdrożono inny model lub inne instrukcje | Porównaj `agent.yaml` zmienne środowiskowe z lokalnymi `.env`. W razie potrzeby wdróż ponownie |
| W Portalu pojawia się komunikat „Agent not found” | Wdrożenie jest nadal propagowane lub zakończyło się niepowodzeniem | Odczekaj 2 minuty i odśwież stronę. Jeśli agent nadal się nie pojawia, wdróż go ponownie z [Modułu 6](06-deploy-to-foundry.md) |

---

### Punkt kontrolny

- [ ] Przetestowano agenta w VS Code Playground — wszystkie 3 testy dymne zakończone powodzeniem
- [ ] Przetestowano agenta w [Foundry Portal](https://ai.azure.com) Playground — wszystkie 3 testy dymne zakończone powodzeniem
- [ ] Odpowiedzi są strukturalnie spójne z wynikami testów lokalnych (ocena dopasowania, karty luk, plan nauki)
- [ ] Na kartach luk znajdują się adresy URL Microsoft Learn (Narzędzie MCP działa w środowisku hostowanym)
- [ ] Jedna karta luki na każdą brakującą umiejętność (bez skracania)
- [ ] Podczas testowania nie wystąpiły błędy ani przekroczenia limitu czasu
- [ ] Ukończono ocenę według kryteriów walidacji (wszystkie 7 kryteriów zaliczonych)

---

**Poprzedni:** [06 — Wdrażanie w Foundry](06-deploy-to-foundry.md) · **Dalej:** [08 — Rozwiązywanie problemów →](08-troubleshooting.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Zastrzeżenie**:
Niniejszy dokument został przetłumaczony za pomocą usługi tłumaczenia AI [Co-op Translator](https://github.com/Azure/co-op-translator). Choć dążymy do dokładności, prosimy pamiętać, że automatyczne tłumaczenia mogą zawierać błędy lub niedokładności. Oryginalny dokument w jego języku źródłowym należy uznawać za autorytatywne źródło. W przypadku informacji krytycznych zalecane jest skorzystanie z profesjonalnego tłumaczenia wykonanego przez człowieka. Nie ponosimy odpowiedzialności za jakiekolwiek nieporozumienia lub błędne interpretacje wynikające z użycia tego tłumaczenia.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->