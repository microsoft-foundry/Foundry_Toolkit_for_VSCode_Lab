# Moduł 4 – Testowanie lokalne

⏱️ ~10 min

W tym module uruchomisz agenta lokalnie i sprawdzisz, czy działa poprawnie, korzystając z **testów funkcjonalnych dla prawidłowej ścieżki**. Użyjesz Agent Inspector (interfejsu wizualnego) lub bezpośrednich wywołań HTTP, aby potwierdzić, że agent generuje ustrukturyzowane i dokładne odpowiedzi.

### Przebieg testowania lokalnego

```mermaid
flowchart TD
    A["Start agent server"] --> B["Open Agent Inspector"]
    B --> C["Send test input"]
    C --> D["Agent produces 
    structured output"]
    D --> E["Validate output 
    against expected behavior"]
    style A fill:#4A90D9,color:#fff
    style B fill:#7B68EE,color:#fff
    style C fill:#7B68EE,color:#fff
    style D fill:#E67E22,color:#fff
    style E fill:#27AE60,color:#fff
```

---

## Opcja 1: Naciśnij F5 – debugowanie za pomocą Agent Inspector (zalecana)

### Uruchom debuger

1. Otwórz folder **executive-summary-agent/** bezpośrednio w VS Code (`File → Open Folder`).
2. Otwórz panel **Uruchamianie i debugowanie** panel (`Ctrl+Shift+D`).
3. Wybierz **Debug Local Agent HTTP Server** z listy rozwijanej.
4. Naciśnij **F5** (lub kliknij ▶ Rozpocznij debugowanie).

> ⚠️ **Ważne: wybierz interpreter języka Python**
> Jeśli pojawi się błąd „ModuleNotFoundError” lub debuger nie uruchomi się, musisz wskazać w VS Code swoje środowisko wirtualne:
  > 1. Naciśnij `Ctrl+Shift+P` $\rightarrow$ wpisz **Python: Select Interpreter**.
  > 2. Wybierz interpreter znajdujący się w folderze `.venv` projektu (np. `.\.venv\Scripts\python.exe` w systemie Windows).
  > 3. Uruchom ponownie sesję debugowania.
> Jeśli nadal pojawiają się błędy, zaktualizuj ręcznie plik `tasks.json` w następujący sposób:
  > 1. Przejdź do `.vscode/tasks.json` pliku
  > 2. Przejdź do zadania o nazwie: `Run Agent HTTP Server`
  > 3. Zaktualizuj wartość polecenia w następujący sposób:
  >    - **Windows:** `"value": "${workspaceFolder}/.venv/Scripts/python.exe",`
  >    - **macOS/Linux:** `"value": "${workspaceFolder}/.venv/bin/python",`

### Co się stanie

1. Serwer HTTP zostanie uruchomiony na `http://localhost:8088/responses`.
2. Panel **Agent Inspector** otworzy się automatycznie – to wizualny interfejs czatu do testowania.
3. Punkty przerwania są włączone w `main.py`.

Obserwuj Terminal, aby zobaczyć:
```
Starting executive summary hosted agent
Executive agent server running on http://localhost:8088
```

> **Jeśli Agent Inspector się nie otworzy:** Naciśnij `Ctrl+Shift+P` → **Foundry Toolkit: Open Agent Inspector**.

![Agent Inspector połączony z localhost:8088, wyświetlający odpowiedź z podsumowaniem dla kierownictwa](../../../../../translated_images/pl/05-agent-inspector-response.9d761cc9bd77818b.webp)

> *Zrzut ekranu może przedstawiać starszą markę „AI TOOLKIT” z wcześniejszej wersji rozszerzenia.*

---

## Opcja 2: Testowanie za pomocą terminala (alternatywna)

Uruchom agenta w jednym terminalu, a z drugiego wysyłaj żądania:

```bash
# Terminal 1: Start agent
cd executive-summary-agent/
source .venv/bin/activate
python main.py
```

```bash
# Terminal 2: Send test (curl)
curl -sS -X POST http://localhost:8088/responses \
  -H "Content-Type: application/json" \
  -d '{"input": "The API latency increased due to thread pool exhaustion caused by sync calls in v3.2.", "stream": false}'
```

---

## Testy scenariuszy: testowanie funkcjonalne dla prawidłowej ścieżki

Uruchom **wszystkie trzy** poniższe scenariusze. Pozwolą sprawdzić, czy agent generuje poprawne i ustrukturyzowane odpowiedzi na realistyczne dane wejściowe.

![Panel Uruchamianie i debugowanie w VS Code z uruchomionym Agent Inspector i odpowiedzią z podsumowaniem dla kierownictwa](../../../../../translated_images/pl/04-local-testing.0c9b1b37b14b0b25.webp)

### Scenariusz 1: Incydent IT – skok opóźnień API

**Dane wejściowe:**
```
The API latency increased from 200ms to 2s after deploying v3.2.
Root cause: thread pool starvation from synchronous calls in /orders.
Rolled back at 10:14.
```

**Oczekiwane zachowanie:**
- ✅ Stosuje strukturę „Executive Summary” (Co się stało / Wpływ na działalność / Następny krok)
- ✅ Nie używa technicznego żargonu (bez „thread pool”, bez „/orders” ani „v3.2”)
- ✅ Jasno określa wpływ na działalność (np. użytkownicy doświadczyli opóźnień)
- ✅ Zawiera następny krok (np. wdrożono poprawkę, trwa monitorowanie)

---

### Scenariusz 2: Potok danych – błąd ETL

**Dane wejściowe:**
```
The nightly ETL job failed because the upstream schema changed. APAC dashboards show missing data.
```

**Oczekiwane zachowanie:**
- ✅ Podsumowuje błąd odświeżania danych prostym językiem
- ✅ Wspomina o wpływie na pulpit nawigacyjny APAC
- ✅ Zawiera kolejny krok naprawczy
- ✅ NIE wspomina o „ETL”, „schema” ani innych terminach technicznych

---

### Scenariusz 3: Bezpieczeństwo – ujawnione dane uwierzytelniające

**Dane wejściowe:**
```
Static analysis flagged a hardcoded secret in the repository.
The secret may have been exposed in commit history.
```

**Oczekiwane zachowanie:**
- ✅ Opisuje problem z/danymi uwierzytelniającymi w przystępnym dla kierownictwa języku
- ✅ Wskazuje potencjalne ryzyko (nieautoryzowany dostęp)
- ✅ Określa działanie naprawcze (rotacja danych uwierzytelniających, audyt)
- ✅ NIE używa określeń takich jak „static analysis”, „commit history” ani „hardcoded”

---

## Kryteria walidacji

Dla każdego scenariusza sprawdź:

| # | Kryterium | Warunek zaliczenia |
|---|----------|---------------|
| 1 | **Struktura** | Odpowiedź ma format „Executive Summary” i zawiera wszystkie trzy punkty |
| 2 | **Prosty język** | Brak technicznego żargonu niezrozumiałego dla kierownictwa |
| 3 | **Dokładność** | Podsumowanie odzwierciedla dane wejściowe – nie zawiera zmyślonych szczegółów |
| 4 | **Zwięzłość** | Odpowiedź ma mniej niż 100 słów |
| 5 | **Następny krok** | Podano jasne działanie lub środek zaradczy |

---

## Wskazówki dotyczące debugowania

| Problem | Rozwiązanie |
|-------|-----|
| Agent się nie uruchamia | Sprawdź `.env` wartości, upewnij się, że środowisko wirtualne jest aktywne, uruchom `pip install -r requirements.txt` |
| Pusta lub ogólna odpowiedź | Przejrzyj instrukcje w `main.py` – upewnij się, że określono format wyjściowy |
| Odpowiedź zawiera żargon | Wzmocnij w instrukcjach reguły „usuń terminy techniczne” |
| Agent Inspector się nie otwiera | `Ctrl+Shift+P` → **Foundry Toolkit: Open Agent Inspector** |
| Błędy modelu w Terminalu | Sprawdź, czy `AZURE_AI_MODEL_DEPLOYMENT_NAME` jest dokładnie zgodne (z uwzględnieniem wielkości liter) |

---

### ✅ Punkt kontrolny

- [ ] Agent uruchamia się lokalnie bez błędów
- [ ] Agent Inspector otwiera się i wyświetla interfejs czatu (jeśli używasz F5)
- [ ] **Scenariusz 1** (incydent IT) – ustrukturyzowane Executive Summary, bez żargonu
- [ ] **Scenariusz 2** (potok danych) – trafne podsumowanie z uwzględnieniem wpływu na działalność
- [ ] **Scenariusz 3** (alert bezpieczeństwa) – odpowiednia komunikacja dotycząca ryzyka
- [ ] Wszystkie odpowiedzi mają określoną strukturę wyjściową

> **Zapisz swoje odpowiedzi** (skopiuj je lub zrób zrzut ekranu) – porównasz je z wynikami w chmurze w module 06.

---

**Wstecz:** [03 – Konfiguracja i kodowanie](03-configure-and-code.md) · **Dalej:** [05 – Wdrażanie w Foundry →](05-deploy-to-foundry.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Zastrzeżenie**:
Niniejszy dokument został przetłumaczony za pomocą usługi tłumaczenia AI [Co-op Translator](https://github.com/Azure/co-op-translator). Choć dążymy do dokładności, prosimy pamiętać, że automatyczne tłumaczenia mogą zawierać błędy lub niedokładności. Oryginalny dokument w jego języku źródłowym należy uznawać za autorytatywne źródło. W przypadku informacji krytycznych zalecane jest skorzystanie z profesjonalnego tłumaczenia wykonanego przez człowieka. Nie ponosimy odpowiedzialności za jakiekolwiek nieporozumienia lub błędne interpretacje wynikające z użycia tego tłumaczenia.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->