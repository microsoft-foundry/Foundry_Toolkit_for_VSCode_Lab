# Jak poprowadzić tę sesję

Dziękujemy za poprowadzenie tej sesji!

Przed poprowadzeniem warsztatów:

1. Przeczytaj w całości ten dokument i wszystkie zawarte w nim materiały.
2. Obejrzyj nagranie z prowadzenia sesji oraz pełny przewodnik po warsztatach.
3. Samodzielnie przejdź oba laboratoria praktyczne od początku do końca **co najmniej raz** przed wydarzeniem.
4. Sprawdź projekt Microsoft Foundry, wdrożenia modeli i przydziały limitów.
5. Skontaktuj się z opiekunem, jeśli coś jest niejasne.

---

## Podsumowanie plików

| Zasób                      | Link                                                                             | Opis                                                                                |
|-------------------------------|----------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------|
| Prezentacja warsztatowa           | [Prezentacja warsztatowa](../../../session-delivery-resources/foundry-toolkit-deck.pptx)                                               | Slajdy do tych warsztatów z notatkami dla prowadzącego i osadzonymi filmami demonstracyjnymi        |
| Nagranie z prowadzenia sesji    | _Do udostępnienia przez opiekuna_                                               | Nagranie ze wstępu do warsztatów i omówienia slajdów                                              |
| Nagranie całych warsztatów | _Do udostępnienia przez opiekuna_                                               | Nagranie obu laboratoriów od początku do końca z perspektywy uczestnika                              |
| Dokumentacja warsztatów        | [Repozytorium](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab) | Repozytorium źródłowe, pliki README laboratoriów i moduły instruktażowe                                       |
| Laboratorium 01 — pojedynczy agent         | [Laboratorium 01](../workshop/lab01-single-agent/README.md)                               | Laboratorium praktyczne: tworzenie, testowanie i wdrażanie hostowanego agenta *Wyjaśnij to jak dyrektorowi* hostowanego agenta     |
| Laboratorium 02 — przepływ pracy z wieloma agentami | [Laboratorium 02](../workshop/lab02-multi-agent/README.md)                                | Laboratorium praktyczne: tworzenie przepływu pracy z 4 agentami *Ocena dopasowania CV do oferty pracy* przepływu pracy                     |
| Demo 1: Agent dla kadry kierowniczej             | [agent z Laboratorium 01](../../../workshop/lab01-single-agent/agent)                                              | Demo Laboratorium 01: przełóż techniczny żargon na podsumowanie dla kadry kierowniczej                          |
| Demo 2: Ocena dopasowania CV do oferty pracy | [PersonalCareerCopilot](../../../workshop/lab02-multi-agent/PersonalCareerCopilot)                     | Demo Laboratorium 02: przepływ pracy z 4 agentami oceniający dopasowanie CV do oferty pracy i generujący rekomendacje     |

> **Uwaga dla prowadzących:** Linki do prezentacji i nagrań zostaną dodane po ich opublikowaniu. Do tego czasu skontaktuj się z opiekunem (zobacz [Kontakty](#contacts)) aby uzyskać najnowsze materiały.

---

## Pierwsze kroki

Podczas tych warsztatów deweloperzy nauczą się tworzyć, testować i wdrażać agentów AI w **usłudze Microsoft Foundry Agent Service** jako **hostowane agenty** w całości z poziomu VS Code, korzystając z rozszerzenia **Microsoft Foundry Toolkit** .

Warsztaty podzielono na kilka części obejmujących slajdy, **2 pokazy na żywo**, oraz **2 laboratoria praktyczne**.

### Harmonogram

#### Pełna wersja (około 2 godzin)

| Czas            | Opis                                                          |
|-----------------|----------------------------------------------------------------------|
| 0:00 - 10:00    | Wprowadzenie: hostowane agenty, Foundry Agent Service i zestaw narzędzi         |
| 10:00 - 20:00   | Demo: Agent dla kadry kierowniczej od początku do końca                                     |
| 20:00 - 60:00   | Laboratorium 01 — pojedynczy agent (tworzenie, testowanie lokalne, wdrażanie, środowisko testowe)     |
| 60:00 - 110:00  | Laboratorium 02 — przepływ pracy z wieloma agentami (Ocena dopasowania CV do oferty pracy)         |
| 110:00 - 120:00 | Podsumowanie, pytania i odpowiedzi oraz materiały do dalszej nauki                       |

#### Krótka wersja (około 75 minut)

| Czas          | Opis                                                  |
|---------------|--------------------------------------------------------------|
| 0:00 - 10:00  | Wprowadzenie i omówienie                                           |
| 10:00 - 20:00 | Demo: Agent dla kadry kierowniczej                                        |
| 20:00 - 70:00 | Tylko Laboratorium 01 (wskaż uczestnikom Laboratorium 02 jako materiał do samodzielnej pracy)        |
| 70:00 - 75:00 | Podsumowanie i pytania i odpowiedzi                                              |

### Przygotowanie

| Zasób                       | Link                                                                                          | Opis                                       |
|--------------------------------|-----------------------------------------------------------------------------------------------|---------------------------------------------------|
| Dokumentacja warsztatów         | [Repozytorium](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab)             | Dokumentacja warsztatów i kod źródłowy                 |
| Instrukcje do Laboratorium 01            | [lab01-single-agent](../workshop/lab01-single-agent/README.md)                                | Laboratorium praktyczne: pojedynczy hostowany agent                 |
| Instrukcje do Laboratorium 02            | [lab02-multi-agent](../workshop/lab02-multi-agent/README.md)                                  | Laboratorium praktyczne: przepływ pracy z wieloma agentami                |
| Lista kontrolna wymagań wstępnych        | [00-prerequisites.md](../workshop/lab01-single-agent/docs/00-prerequisites.md)                | Wymagane narzędzia, konta i dostęp do platformy Azure        |
| Szybki start z hostowanymi agentami (azd) | [Dowiedz się więcej](https://learn.microsoft.com/azure/foundry/agents/quickstarts/quickstart-hosted-agent?pivots=azd) | Oficjalny szybki start wdrażania hostowanego agenta za pomocą `azd` |
| Dostępność hostowanych agentów w poszczególnych regionach | [Dowiedz się więcej](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability) | Regiony obsługujące hostowane agenty (wersja zapoznawcza)     |

### Wymagania wstępne dla prowadzącego

Przed poprowadzeniem warsztatów upewnij się, że masz:

- Subskrypcję **Azure** z uprawnieniami do tworzenia zasobów (rolę Właściciela lub Współautora w grupie zasobów).
- Dostęp do projektu **Microsoft Foundry** w [regionie obsługującym hostowane agenty](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability).
- Przydział limitu dla modelu **gpt-4.1** (lub **gpt-4.1-mini**) w projekcie Foundry.
- Zainstalowane następujące narzędzia:
  - [Visual Studio Code](https://code.visualstudio.com/)
  - [rozszerzenie Microsoft Foundry Toolkit](https://marketplace.visualstudio.com/items?itemName=ms-windows-ai-studio.windows-ai-studio)
  - [Azure CLI](https://learn.microsoft.com/cli/azure/install-azure-cli)
  - [Azure Developer CLI (`azd`)](https://learn.microsoft.com/azure/developer/azure-developer-cli/install-azd)
  - [Docker Desktop](https://www.docker.com/) (Opcjonalnie)
  - Python 3.12 lub nowszy

Przejdź [szybki start z hostowanymi agentami przy użyciu `azd`](https://learn.microsoft.com/azure/foundry/agents/quickstarts/quickstart-hosted-agent?pivots=azd) co najmniej raz przed warsztatami, aby mieć sprawdzony projekt Foundry, wdrożenie modelu i usługę Azure Container Registry, do których możesz się odwołać, gdy uczestnik napotka problem.

---

## Omówienie slajdów

Prezentacja przebiega w tej samej kolejności co laboratoria. Sugerowane zagadnienia do omówienia w poszczególnych częściach:

| Część                     | Najważniejszy przekaz                                                                                                  |
|-----------------------------|--------------------------------------------------------------------------------------------------------------|
| Tytuł i agenda            | Przedstaw warsztaty jako ścieżkę *od VS Code do Foundry* bez konieczności przełączania się do portalu.                                |
| Dlaczego hostowane agenty?          | Zarządzane środowisko uruchomieniowe, wdrażanie oparte na ACR, zgodność z OpenAI `/responses` API, ograniczone do projektów Foundry.        |
| Diagram architektury        | Omów [architekturę z pliku README](../README.md#architecture): szkielet projektu, Inspector, ACR, Agent Service.   |
| Budowa hostowanego agenta   | `agent.yaml`, `Dockerfile`, `main.py`, `requirements.txt` — do czego służy każdy plik.                              |
| Demo na żywo: Agent dla kadry kierowniczej  | Przejdź do VS Code i uruchom [`workshop/lab01-single-agent/agent/`](../../../workshop/lab01-single-agent/agent) demo od początku do końca (zobacz [Demo 1](#demo-1-executive-agent)). |
| Demo na żywo: Ocena dopasowania CV do oferty pracy | Przejdź do VS Code i uruchom [`PersonalCareerCopilot/`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot) demo z 4 agentami (zobacz [Demo 2](#demo-2-resume-to-job-fit-evaluator)). |
| Wprowadzenie do Laboratorium 01                | Przekaż zadanie uczestnikom. Wskaż [`workshop/lab01-single-agent/README.md`](../workshop/lab01-single-agent/README.md). |
| wzorce pracy z wieloma agentami        | Sekwencyjne, równoległe i przekazujące sterowanie — zapowiedź przed rozpoczęciem Laboratorium 02.                                           |
| Wprowadzenie do Laboratorium 02                | Przekaż zadanie uczestnikom. Wskaż [`workshop/lab02-multi-agent/README.md`](../workshop/lab02-multi-agent/README.md). |
| Podsumowanie i materiały       | Linki do dalszej nauki z sekcji [Dodatkowe materiały](#additional-resources) .                      |

---

## Dema

W ramach warsztatów zaplanowano dwa pokazy na żywo. Przeznacz na każdy 10 minut.

| Demo | Laboratorium | Pliki | Co pokazać |
|------|-----|-------|--------------|
| Agent dla kadry kierowniczej | Laboratorium 01 | [`workshop/lab01-single-agent/agent/`](../../../workshop/lab01-single-agent/agent) | Pojedynczy hostowany agent; przekładanie technicznego żargonu na podsumowanie dla kadry kierowniczej |
| Ocena dopasowania CV do oferty pracy | Laboratorium 02 | [`workshop/lab02-multi-agent/PersonalCareerCopilot/`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot) | Orkiestracja 4 agentów; ocena dopasowania CV do oferty pracy i generowanie rekomendacji |

### Demo 1: Agent dla kadry kierowniczej

Samodzielny agent w [`workshop/lab01-single-agent/agent/`](../../../workshop/lab01-single-agent/agent). Użyj tego jako 10-minutowego dema przed Laboratorium 01.

1. Otwórz [`workshop/lab01-single-agent/agent/main.py`](../../../workshop/lab01-single-agent/agent/main.py) i omów definicję agenta (prompt systemowy, model, platforma).
2. Naciśnij `F5` aby uruchomić lokalnie **Agent Inspector** .
3. Wklej przykładowy prompt z pliku [README](../README.md#see-it-in-action) i pokaż odpowiedź w formie podsumowania dla kadry kierowniczej.
4. Pokaż [`workshop/lab01-single-agent/agent/agent.yaml`](../../../workshop/lab01-single-agent/agent/agent.yaml) i [`workshop/lab01-single-agent/agent/Dockerfile`](../../../workshop/lab01-single-agent/agent/Dockerfile) aby wyjaśnić artefakty wdrożenia.
5. Zademonstruj proces wdrażania (kompilację Docker, przesłanie do ACR, utworzenie hostowanego agenta) bez czekania na zakończenie.

### Demo 2: Ocena dopasowania CV do oferty pracy

Przepływ pracy z 4 agentami w [`workshop/lab02-multi-agent/PersonalCareerCopilot/`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot). Użyj tego jako 10-minutowego dema przed Laboratorium 02.

1. Otwórz [`PersonalCareerCopilot/main.py`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot/main.py) i pokaż, jak czterech agentów połączono w sekwencyjną orkiestrację.
2. Naciśnij `F5` aby uruchomić **Agent Inspector** dla przepływu pracy z wieloma agentami.
3. Wklej krótki opis stanowiska i przykładowe CV do czatu w Inspectorze.
4. Omów potok czterech agentów: parser CV, ekstraktor wymagań stanowiska, oceniacz dopasowania i autor rekomendacji.
5. Zwróć uwagę, jak dane wyjściowe każdego agenta podrzędnego stają się kontekstem dla następnego agenta, podkreślając wzorzec przekazywania sterowania.
6. Pokaż [`PersonalCareerCopilot/agent.yaml`](../../../workshop/lab02-multi-agent/PersonalCareerCopilot/agent.yaml) aby porównać z odpowiednikiem korzystającym z jednego agenta z Demo 1.

---

## Wskazówki dotyczące prowadzenia

- **Od początku jasno określ oczekiwania.** Hostowane agenty są w wersji zapoznawczej — od razu wspomnij o ograniczeniach regionalnych i limitach, aby uczestników nie zaskoczyły problemy w trakcie laboratorium.
- **Najpierw uruchom zadanie sprawdzające wymagania wstępne.** Oba laboratoria zawierają zadanie `Validate prerequisites` VS Code — poproś uczestników, aby uruchomili je przed napisaniem kodu.
- **Pozostaw Agent Inspector widoczny.** Większość momentów olśnienia następuje, gdy uczestnicy widzą, jak lokalna `/responses` komunikacja w obie strony działa na ich oczach.
- **Przygotuj projekt zapasowy.** Jeśli w projekcie Foundry uczestnika zabraknie limitu, udostępnij wcześniej przygotowany projekt do etapu wdrażania, zamiast wstrzymywać pracę całej grupy.
- **Dobierz uczestników w pary.** Laboratorium 02 (z wieloma agentami) jest znacznie łatwiejsze, gdy uczestnicy mogą wspólnie omówić orkiestrację.
- **Wykorzystuj moduły dokumentacji jako punkty kontrolne.** Folder `docs/` każdego laboratorium jest podzielony na ponumerowane moduły — wykorzystaj je jako naturalne punkty na przerwę.
- **Pobierz wcześniej podstawowy obraz Docker** na współdzielone komputery laboratoryjne, aby uniknąć ograniczeń szybkości rejestru.

---

## Rozwiązywanie problemów podczas warsztatów

| Objaw                                      | Pierwsza rzecz do sprawdzenia                                                                                       |
|----------------------------------------------|----------------------------------------------------------------------------------------------------------|
| Agent Inspector nie może nawiązać połączenia               | Upewnij się, że port `8088` jest wolny, a `Run Agent HTTP Server` zadanie jest uruchomione.               |
| Debuger nie może się podłączyć                     | Sprawdź, czy port `5679` jest wolny; uruchom ponownie VS Code, jeśli `debugpy` jest już zajęty.                           |
| `azd up` kończy się błędem uwierzytelniania               | Uruchom `az login` oraz `azd auth login`, upewnij się, że wybrano właściwą dzierżawę.                              |
| Wdrażanie zawiesza się podczas przesyłania do ACR                 | Sprawdź, czy Docker Desktop jest uruchomiony i czy użytkownik ma uprawnienia `AcrPush` do rejestru.                              |
| Model zwraca błąd 404 / deployment-not-found     | Nazwa wdrożenia modelu w `agent.yaml` musi być zgodna z wdrożeniem w projekcie Foundry.              |
| Hostowany agent zawiesza się w stanie `Provisioning`         | Sprawdź, czy region projektu [obsługuje hostowane agenty](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability) i czy dostępny jest przydział limitu. |
| Środowisko testowe zwraca błąd 401                       | Ponownie uwierzytelnij rozszerzenie Foundry z paska aktywności VS Code.                                     |

Szczegółowe wskazówki znajdziesz w dokumentacji dołączonej do każdego laboratorium `08-troubleshooting.md` — skieruj tam uczestników:

- Laboratorium 01: [`workshop/lab01-single-agent/docs/08-troubleshooting.md`](../workshop/lab01-single-agent/docs/08-troubleshooting.md)
- Laboratorium 02: [`workshop/lab02-multi-agent/docs/08-troubleshooting.md`](../workshop/lab02-multi-agent/docs/08-troubleshooting.md)

---

## Dostosowywanie tej sesji

Możesz dostosować warsztaty do odbiorców. Typowe warianty:

- **Odbiorcy techniczni:** poświęć więcej czasu na `agent.yaml`, Docker i ACR; skróć demo środowiska testowego.
- **Odbiorcy bez doświadczenia programistycznego:** pozostań w interfejsie rozszerzenia Foundry podczas tworzenia szkieletu projektu; ogranicz liczbę kroków CLI.
- **60-minutowa sesja w jednym bloku:** przeprowadź tylko wprowadzenie, demo i Laboratorium 01.
- **Warsztatowy (bez slajdów) format:** Otwórz pliki README obu laboratoriów i używaj ich jako głównego scenariusza.

Jeśli rozszerzysz laboratoria, prześlij zmiany z powrotem jako PR, aby inni prowadzący również mogli z nich skorzystać.

---

## Dodatkowe materiały

- [Dokumentacja Microsoft Foundry](https://learn.microsoft.com/azure/ai-foundry/)
- [Omówienie agentów hostowanych](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents)
- [Szybki start: wdrażanie pierwszego hostowanego agenta (`azd`)](https://learn.microsoft.com/azure/foundry/agents/quickstarts/quickstart-hosted-agent?pivots=azd)
- [Wdrażanie hostowanego agenta (instrukcja)](https://learn.microsoft.com/azure/foundry/agents/how-to/deploy-hosted-agent)
- [Microsoft Agent Framework](https://learn.microsoft.com/agent-framework/)
- [Microsoft Foundry Toolkit for VS Code](https://marketplace.visualstudio.com/items?itemName=ms-windows-ai-studio.windows-ai-studio)

---

## Kontakty

Jeśli masz pytania dotyczące prowadzenia tej sesji, zgłoś problem w [repozytorium warsztatów](https://github.com/microsoft-foundry/Foundry_Toolkit_for_VSCode_Lab/issues) i oznacz opiekuna.

| Rola                | Imię           | GitHub                                                  |
|---------------------|----------------|---------------------------------------------------------|
| Opiekun / kontakt| Shivam Goyal   | [@ShivamGoyal03](https://github.com/ShivamGoyal03)      |

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Zastrzeżenie**:
Niniejszy dokument został przetłumaczony za pomocą usługi tłumaczenia AI [Co-op Translator](https://github.com/Azure/co-op-translator). Choć dążymy do dokładności, prosimy pamiętać, że automatyczne tłumaczenia mogą zawierać błędy lub niedokładności. Oryginalny dokument w jego języku źródłowym należy uznawać za autorytatywne źródło. W przypadku informacji krytycznych zalecane jest skorzystanie z profesjonalnego tłumaczenia wykonanego przez człowieka. Nie ponosimy odpowiedzialności za jakiekolwiek nieporozumienia lub błędne interpretacje wynikające z użycia tego tłumaczenia.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->