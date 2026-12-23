# Moduł 7 — podsumowanie i dalsze kroki

⏱️ ~5 min

**Gratulacje!** Zbudowano, przetestowano i (jeśli korzystasz ze ścieżki A) wdrożono hostowanego agenta AI przy użyciu Microsoft Foundry i Foundry Toolkit dla VS Code.

---

## Co zostało zbudowane

Agenta **"Wyjaśnij jak członkowi zarządu"** który:
- Odbiera przez HTTP techniczne raporty o incydentach lub aktualizacje operacyjne (`POST /responses`)
- Przekształca je w zrozumiałe dla wszystkich podsumowania dla kadry kierowniczej
- Korzysta z ustrukturyzowanego formatu odpowiedzi (Co się wydarzyło / Wpływ na działalność / Następny krok)
- Odrzuca prośby niezwiązane z tematem i próby wstrzyknięcia promptu
- Działa jako skonteneryzowany hostowany agent w Microsoft Foundry Agent Service

---

## Poznane kluczowe zagadnienia

| Zagadnienie | Co przećwiczono |
|---------|-------------------|
| **Architektura Agent Framework** | `FoundryChatClient` → `Agent` → `ResponsesHostServer` potok |
| **Cykl życia hostowanego agenta** | Szkielet → Konfiguracja → Testy lokalne → Wdrożenie → Weryfikacja w chmurze |
| **Projektowanie promptów systemowych** | Rola, odbiorcy, format odpowiedzi, reguły, ograniczenia bezpieczeństwa i przykłady |
| **Różnice między środowiskiem lokalnym a hostowanym** | Tożsamość (poświadczenie osobiste a tożsamość zarządzana), punkt końcowy, ścieżka sieciowa |
| **Granice bezpieczeństwa** | Ochrona przed wstrzyknięciem promptu, przestrzeganie przypisanej roli, prawidłowa obsługa sytuacji brzegowych |
| **Przepływ pracy w Foundry Toolkit** | Tworzenie projektu, wdrażanie modelu, tworzenie szkieletu agenta, Agent Inspector, wdrażanie jednym kliknięciem |

---

## Co zostało wykonane

### Ścieżka A (Subskrypcja Foundry)

- [x] Skonfigurowano Foundry Toolkit i utworzono projekt Foundry z wdrożonym modelem
- [x] Utworzono szkielet hostowanego agenta z automatycznie wygenerowaną strukturą projektu
- [x] Napisano ustrukturyzowane instrukcje dla agenta z regułami bezpieczeństwa
- [x] Przetestowano lokalnie 3 scenariusze funkcjonalne (Agent Inspector)
- [x] Wdrożono w Foundry Agent Service (w postaci kontenera)
- [x] Zweryfikowano w chmurowym środowisku testowym za pomocą 4 testów/bezpieczeństwa dla sytuacji brzegowych

### Ścieżka B (Foundry Local)

- [x] Skonfigurowano Foundry Toolkit z lokalnym punktem końcowym modelu
- [x] Utworzono szkielet projektu hostowanego agenta
- [x] Napisano ustrukturyzowane instrukcje dla agenta z regułami bezpieczeństwa
- [x] Przetestowano lokalnie 3 scenariusze funkcjonalne
- [x] Zweryfikowano działanie agenta bez potrzeby korzystania z zasobów chmurowych

---

## Dalsze kroki

### Kontynuuj naukę

| Zasób | Opis |
|----------|-------------|
| **[Laboratorium 02 — Orkiestracja wielu agentów](../../lab02-multi-agent/docs/README.md)** | Zbuduj przepływ pracy z 4 agentami (Ocena dopasowania CV do oferty pracy) z wykorzystaniem wzorców orkiestracji |
| **[Dodaj narzędzia do agenta](https://learn.microsoft.com/azure/foundry/agents/concepts/tool-catalog)** | Połącz interfejsy API, bazy danych lub niestandardowe funkcje za pomocą katalogu narzędzi |
| **[Dodaj wiedzę (RAG)](https://learn.microsoft.com/azure/foundry/agents/concepts/what-is-foundry-iq)** | Oprzyj działanie agenta na dokumentach, bazach wektorowych lub wyszukiwarce Bing |
| **[Dokumentacja Microsoft Foundry](https://learn.microsoft.com/azure/foundry/)** | Pełna dokumentacja platformy |
| **[Dokumentacja SDK Agent Framework](https://learn.microsoft.com/agent-framework/)** | Dokumentacja API dla pakietu `agent-framework` pakietu |
| **[Foundry Toolkit — co nowego](https://marketplace.visualstudio.com/items?itemName=ms-windows-ai-studio.windows-ai-studio&ssr=false#version-history)** | Informacje o wydaniach rozszerzenia i dziennik zmian |

### Pomysły na rozwinięcie agenta

- **Dodaj narzędzie do obsługi daty** — pozwól agentowi uwzględniać w podsumowaniach kontekst „na dziś”
- **Połącz z bazą danych incydentów** — pobieraj rzeczywiste szczegóły incydentów za pomocą funkcji narzędzia
- **Dodaj narzędzie wyszukiwania Bing** — pozwól agentowi wyszukiwać najnowsze wiadomości, aby uzyskać dodatkowy kontekst
- **Wypróbuj różne modele** — porównaj `gpt-4.1` z `gpt-4.1-mini` jakość odpowiedzi
- **Przeprowadź ewaluację za pomocą Foundry** — użyj funkcji ewaluacji, aby mierzyć jakość agenta na dużą skalę

### Dla użytkowników ścieżki B: przejście na wdrożenie w chmurze

Gdy będziesz gotowy do wdrożenia w chmurze:
1. Uzyskaj subskrypcję Azure ([azure.microsoft.com/bezpłatna](https://azure.microsoft.com/free/))
2. Ukończ [Moduł 01 — Konfiguracja](01-setup.md#step-2-set-up-based-on-your-access) (utwórz projekt, wdróż model, przypisz role RBAC)
3. Zaktualizuj swój `.env` przy użyciu punktu końcowego projektu Foundry i nazwy wdrożenia modelu
4. Kontynuuj od [Moduł 05 — Wdrażanie w Foundry](05-deploy-to-foundry.md)

---

## Usuwanie zasobów (opcjonalne)

Aby usunąć zasoby Azure utworzone podczas tych warsztatów:

### Opcja 1: Usuń grupę zasobów (usuwa wszystko)

```bash
az group delete --name rg-hosted-agents-workshop --yes --no-wait
```

### Opcja 2: Usuń tylko hostowanego agenta

1. Otwórz [ai.azure.com](https://ai.azure.com) → swój projekt → **Kompiluj** → **Agenci**.
2. Kliknij swojego agenta → kliknij **Usuń**.

### Opcja 3: Usuń wdrożenie modelu

1. Na pasku bocznym Foundry rozwiń swój projekt → **Modele**.
2. Kliknij prawym przyciskiem wdrożenie modelu → **Usuń**.

> **Informacja o kosztach:** Hostowane agenty generują koszty tylko wtedy, gdy działają. Po zatrzymaniu lub usunięciu agenta nie są naliczane dalsze opłaty. Wdrożenie modelu może generować niewielkie koszty za zarezerwowaną pojemność — usuń je, jeśli nie jest już potrzebne.

---

**Poprzednia:** [06 — Weryfikacja w środowisku testowym](06-verify-in-playground.md) · **Następna:** [08 — Rozwiązywanie problemów (Materiały źródłowe) →](08-troubleshooting.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Zastrzeżenie**:
Niniejszy dokument został przetłumaczony za pomocą usługi tłumaczenia AI [Co-op Translator](https://github.com/Azure/co-op-translator). Choć dążymy do dokładności, prosimy pamiętać, że automatyczne tłumaczenia mogą zawierać błędy lub niedokładności. Oryginalny dokument w jego języku źródłowym należy uznawać za autorytatywne źródło. W przypadku informacji krytycznych zalecane jest skorzystanie z profesjonalnego tłumaczenia wykonanego przez człowieka. Nie ponosimy odpowiedzialności za jakiekolwiek nieporozumienia lub błędne interpretacje wynikające z użycia tego tłumaczenia.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->