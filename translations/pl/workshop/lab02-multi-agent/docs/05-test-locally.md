# Moduł 5 — Testowanie lokalne

⏱️ ~15 min

W tym module uruchomisz lokalnie przepływ pracy z wieloma agentami, przetestujesz go za pomocą Agent Inspector i sprawdzisz, czy wszyscy czterej agenci oraz narzędzie MCP działają poprawnie przed wdrożeniem.

---

## Krok 1: Uruchom serwer agentów

### Opcja A: Za pomocą zadania w VS Code (zalecane)

1. Otwórz `workshop/lab02-multi-agent/PersonalCareerCopilot/` jako folder w VS Code.
2. Naciśnij `Ctrl+Shift+P` → wpisz **Tasks: Run Task** → wybierz **Run Agent HTTP Server**.
3. To zadanie uruchomi serwer z dołączonym debugpy na porcie `5679` a agenta na porcie `8088`.
4. Poczekaj, aż w danych wyjściowych pojawi się komunikat o uruchomieniu, a następnie komunikat serwera o gotowości (pomiędzy nimi mogą pojawić się inne wiersze dziennika):

```
INFO:resume-job-fit:Starting Resume -> Job Fit Evaluator HTTP server...
...
INFO:hypercorn.error:Running on http://0.0.0.0:8088 (CTRL + C to quit)
```

### Opcja B: Za pomocą F5 (tryb debugowania)

1. Naciśnij `F5` → wybierz **Debug Local Agent HTTP Server**.
2. Serwer uruchomi się z pełną obsługą punktów przerwania — przydatną podczas sprawdzania odpowiedzi MCP lub wyników agentów.

---

## Krok 2: Otwórz Agent Inspector

1. Naciśnij `Ctrl+Shift+P` → wpisz **Foundry Toolkit: Open Agent Inspector**.
2. Agent Inspector otworzy się jako panel VS Code połączony z `http://localhost:8088`.
3. Powinien być widoczny interfejs agenta gotowy do przyjmowania wiadomości.

![Agent Inspector otwarty i gotowy — w Playground wyświetla się powitalny komunikat](../../../../../translated_images/pl/04-debug-console-matching-input.ed5c06395e25aec0.webp)

> **Jeśli Agent Inspector się nie otworzy:** Upewnij się, że serwer został w pełni uruchomiony (widać `Running on http://0.0.0.0:8088` w dzienniku). Jeśli port 5679 jest zajęty, zobacz [Moduł 8 — Rozwiązywanie problemów](08-troubleshooting.md).

---

## Krok 2b: (Opcjonalnie) Otwórz wizualizator przepływu pracy

Foundry Toolkit zawiera działający w czasie rzeczywistym **Workflow Visualizer** który pokazuje interakcje między agentami podczas wykonywania grafu. Jest to szczególnie przydatne przy debugowaniu przepływów pracy z wieloma agentami.

1. Naciśnij `Ctrl+Shift+P` → wpisz **Foundry Toolkit: Open Visualizer for Hosted Agents**.
2. Otworzy się nowa karta VS Code z grafem wykonywania aktualizowanym na żywo.
3. Gdy wysyłasz wiadomości w Agent Inspector, wizualizator aktualizuje się automatycznie — zielone węzły oznaczają ukończone zadania agentów, a animowane krawędzie pokazują przepływ danych między nimi.

> **Konflikt portów:** Jeśli port wizualizatora jest już używany, zmień go w ustawieniach VS Code → **Rozszerzenia** → **Microsoft Foundry Configuration** → **Hosted Agents: Visualizer Port**.

---

## Krok 3: Uruchom testy dymne

Uruchom te dwa testy po kolei. Każdy z nich sprawdza coraz większą część przepływu pracy.

### Test 1: Podstawowe CV + opis stanowiska

Wklej poniższy tekst do Agent Inspector:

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

**Oczekiwana struktura danych wyjściowych:**

Odpowiedź powinna zawierać kolejno wyniki wszystkich czterech agentów:

1. **Wynik Resume Parser** - Dwie oznaczone sekcje: `[PARSED RESUME]` (profil kandydata z umiejętnościami pogrupowanymi według kategorii) oraz `[JOB DESCRIPTION PASS-THROUGH]` (tekst JD w niezmienionej postaci, który przekazywany jest do JD Agent)
2. **Wynik JD Agent** - Ustrukturyzowane wymagania z oddzielonymi umiejętnościami wymaganymi i preferowanymi
3. **Wynik Matching Agent** - Wynik dopasowania (0-100) z podziałem na składowe, dopasowanymi i brakującymi umiejętnościami oraz lukami
4. **Wynik Gap Analyzer** - Osobne karty luk dla każdej brakującej umiejętności, każda z adresami URL Microsoft Learn

![Agent Inspector z pełną odpowiedzią zawierającą wynik dopasowania, karty luk i adresy URL Microsoft Learn](../../../../../translated_images/pl/05-inspector-test1-complete-response.8c63a52995899333.webp)

![Panel odpowiedzi Agent Inspector z zasobami edukacyjnymi i odnośnikami do Microsoft Learn](../../../../../translated_images/pl/04-inspector-streaming-output.df2781aaa02df6bc.webp)

### Co sprawdzić w teście 1

| Kontrola | Oczekiwany wynik | Zaliczone? |
|-------|----------|-------|
| Odpowiedź zawiera wynik dopasowania | Liczba z zakresu 0–100 wraz z podziałem na składowe | |
| Wymieniono dopasowane umiejętności | Python, CI/CD (częściowo), itp. | |
| Wymieniono brakujące umiejętności | Azure, Kubernetes, Terraform itp. | |
| Dla każdej brakującej umiejętności istnieje karta luki | Jedna karta na umiejętność | |
| Podano adresy URL Microsoft Learn | Rzeczywiste `learn.microsoft.com` odnośniki | |
| Brak komunikatów o błędach w odpowiedzi | Czytelne, ustrukturyzowane dane wyjściowe | |

### Test 2: Przypadek brzegowy — kandydat o wysokim dopasowaniu

Wklej CV, które dobrze pasuje do JD, aby sprawdzić, jak GapAnalyzer radzi sobie w scenariuszach wysokiego dopasowania:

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

**Oczekiwane zachowanie:**
- Wynik dopasowania powinien wynosić **80+** (większość umiejętności jest dopasowana)
- Karty luk powinny koncentrować się na dopracowaniu umiejętności/i przygotowaniu do rozmowy kwalifikacyjnej, a nie na nauce podstaw
- Instrukcje GapAnalyzer mówią: „Jeśli wynik dopasowania >= 80, skup się na dopracowaniu umiejętności/i przygotowaniu do rozmowy kwalifikacyjnej”

---

## Krok 4: Przetestuj własne dane (opcjonalnie)

Spróbuj wkleić własne CV i prawdziwy opis stanowiska. Dzięki temu sprawdzisz, czy:

- Agenci radzą sobie z różnymi formatami CV (chronologicznym, funkcjonalnym i mieszanym)
- JD Agent radzi sobie z różnymi stylami JD (punktami, akapitami i ustrukturyzowanym tekstem)
- Narzędzie MCP zwraca odpowiednie zasoby dla rzeczywistych umiejętności
- Karty luk są dostosowane do Twojego konkretnego doświadczenia

> **Prywatność — ścieżka A (Foundry w chmurze):** Tekst CV i JD jest wysyłany do wdrożenia Azure OpenAI w celu uzyskania odpowiedzi. Infrastruktura warsztatu nie zapisuje go w dziennikach ani nie przechowuje. Jeśli wolisz, użyj nazw zastępczych (np. „Jan Kowalski”) .
>
> **Prywatność — ścieżka B (Foundry Local):** Wszystkie cztery procesy wnioskowania agentów odbywają się w całości na Twoim urządzeniu. Tekst CV i opisu stanowiska **nigdy nie opuszcza Twojego komputera**. Jedynym połączeniem wychodzącym jest pobieranie zasobów przez narzędzie MCP z `https://learn.microsoft.com/api/mcp`; zapytanie zawiera wyłącznie nazwę umiejętności, a nie Twoje dane osobowe.

---

### Punkt kontrolny

- [ ] Serwer został pomyślnie uruchomiony na porcie `8088` (w dzienniku widać `Running on http://0.0.0.0:8088`)
- [ ] Agent Inspector został otwarty i połączony z agentem
- [ ] Test 1: Pełna odpowiedź z wynikiem dopasowania, dopasowanymi/i brakującymi umiejętnościami, kartami luk oraz adresami URL Microsoft Learn
- [ ] Test 2: Kandydat o wysokim dopasowaniu uzyskuje wynik 80+ i rekomendacje skupione na dopracowaniu umiejętności
- [ ] Wszystkie karty luk są obecne (po jednej na każdą brakującą umiejętność, bez ucinania treści)
- [ ] Brak błędów i śladów stosu w terminalu serwera

---

**Poprzedni:** [04 — Wzorce orkiestracji](04-orchestration-patterns.md) · **Następny:** [06 — Wdrażanie w Foundry →](06-deploy-to-foundry.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Zastrzeżenie**:
Niniejszy dokument został przetłumaczony za pomocą usługi tłumaczenia AI [Co-op Translator](https://github.com/Azure/co-op-translator). Choć dążymy do dokładności, prosimy pamiętać, że automatyczne tłumaczenia mogą zawierać błędy lub niedokładności. Oryginalny dokument w jego języku źródłowym należy uznawać za autorytatywne źródło. W przypadku informacji krytycznych zalecane jest skorzystanie z profesjonalnego tłumaczenia wykonanego przez człowieka. Nie ponosimy odpowiedzialności za jakiekolwiek nieporozumienia lub błędne interpretacje wynikające z użycia tego tłumaczenia.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->