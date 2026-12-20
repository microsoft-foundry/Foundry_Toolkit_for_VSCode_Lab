# Konfiguracja: rozszerzenie, projekt i model

⏱️ ~15 min

W tym module zainstalujesz i zweryfikujesz rozszerzenie Foundry Toolkit, utworzysz (lub połączysz się z) projektem Foundry i wdrożysz model, którego będzie używać agent.

## Krok 1: Zainstaluj Foundry Toolkit

**Foundry Toolkit for VS Code** to podstawowe rozszerzenie na potrzeby tego warsztatu. Umożliwia tworzenie projektów, wdrażanie modeli, tworzenie szkieletów agentów, testowanie lokalne (Agent Inspector), a także wdrażanie w chmurze — wszystko z poziomu VS Code.

1. Otwórz VS Code, a następnie naciśnij `Ctrl+Shift+X` aby otworzyć panel **Rozszerzenia** .
2. Wyszukaj **Foundry Toolkit**.
3. Zainstaluj **Foundry Toolkit for VS Code** (Wydawca: Microsoft, identyfikator: `ms-windows-ai-studio.windows-ai-studio`).
4. Po instalacji ikona **Foundry Toolkit** pojawi się na pasku aktywności (na lewym pasku bocznym).

> *Uwaga: w starszych wersjach rozszerzenia na pasku aktywności może być wyświetlany napis „AI TOOLKIT”. Funkcjonalność jest identyczna.*

![Ikona Foundry Toolkit zaznaczona na pasku aktywności VS Code, a na pasku bocznym widoczna sekcja My Resources (projektu z sekcjami Models, Agents, Tools, Knowledge i Evaluations) oraz Developer Tools](../../../../../translated_images/pl/01-foundry-sidebar-view.38c79ec78b053df4.webp)

## Krok 2: Konfiguracja zależnie od uprawnień

> **Wybierz ścieżkę:** Rozwiń sekcję odpowiadającą Twojej konfiguracji. Wystarczy wykonać **jedną** ścieżkę.

<details>
<summary><strong>🅰️ Ścieżka A — chmura Azure (wymaga subskrypcji Azure)</strong></summary>

### Azure CLI

1. Zainstaluj z witryny [learn.microsoft.com/cli/azure/install-azure-cli](https://learn.microsoft.com/cli/azure/install-azure-cli).
2. Sprawdź: `az --version` (oczekuj wersji 2.80.0 lub nowszej).
3. Zaloguj się: `az login`

### Opcje uwierzytelniania

Rozwiązanie [Microsoft Agent Framework](https://learn.microsoft.com/agent-framework/overview/) korzysta z [`DefaultAzureCredential`](https://learn.microsoft.com/azure/developer/python/sdk/authentication/credential-chains#defaultazurecredential-overview) które kolejno wypróbowuje różne metody uwierzytelniania. Wybierz tę, która pasuje do Twojego środowiska:

#### Opcja 1: Konta VS Code (zalecana podczas warsztatów)
1. Kliknij ikonę **Konta** ikonę (sylwetkę osoby) w lewym dolnym rogu VS Code.
2. Wybierz **Zaloguj się, aby korzystać z Microsoft Foundry** (lub **Zaloguj się za pomocą platformy Azure**).
3. Otworzy się przeglądarka — zaloguj się na konto Azure, które ma dostęp do Twojej subskrypcji.
4. Wróć do VS Code. W lewym dolnym rogu powinna być widoczna nazwa Twojego konta.

#### Opcja 2: Azure CLI
```bash
az login
az account set --subscription "<your-subscription-id>"
```

#### Opcja 3: jednostka usługi (przedsiębiorstwo/CI)
W środowiskach z ograniczeniami lub w potokach CI/CD ustaw następujące zmienne środowiskowe w pliku `.env` :
```env
AZURE_TENANT_ID=<your-tenant-id>
AZURE_CLIENT_ID=<your-client-id>
AZURE_CLIENT_SECRET=<your-client-secret>
```

> **Jak `DefaultAzureCredential` to działa:** Najpierw sprawdzane są zmienne środowiskowe, następnie tożsamość zarządzana, logowanie do VS Code, a na końcu Azure CLI — użyta zostanie pierwsza metoda, która zadziała. Zobacz [dokumentację łańcucha poświadczeń](https://learn.microsoft.com/azure/developer/python/sdk/authentication/credential-chains#defaultazurecredential-overview).

### Azure Developer CLI (azd)

1. Zainstaluj: `winget install microsoft.azd` (Windows) lub zobacz [dokumentację instalacji](https://learn.microsoft.com/azure/developer/azure-developer-cli/install-azd).
2. Sprawdź: `azd version`
3. Zaloguj się: `azd auth login`

### Docker Desktop (opcjonalnie)

Docker jest potrzebny tylko wtedy, gdy chcesz lokalnie tworzyć kontenery. Rozszerzenie Foundry automatycznie obsługuje kompilowanie podczas wdrażania.

1. Zainstaluj z witryny [docs.docker.com/get-docker](https://docs.docker.com/get-docker/).
2. Sprawdź: `docker info`

### Subskrypcja Azure i RBAC

1. Zaloguj się w witrynie [portal.azure.com](https://portal.azure.com).
2. Przejdź do **Subskrypcje** i potwierdź, że co najmniej jedna ma stan **Aktywna**.
3. Zapisz **identyfikator subskrypcji** — będzie potrzebny w module 01.

![Panel Subskrypcje w witrynie Azure Portal z aktywną subskrypcją i identyfikatorem subskrypcji](../../../../../translated_images/pl/00-azure-portal-subscriptions.062ae2c370326bac.webp)

#### Tabela scenariuszy RBAC

[Wdrożenie agenta hostowanego](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents) wymaga uprawnień **do operacji na danych** których nie obejmują standardowe role platformy Azure `Owner` i `Contributor` role **nie** zawierają. Skorzystaj z poniższej tabeli, aby ustalić potrzebne role:

| Scenariusz | Wymagane role | Miejsce przypisania |
|----------|---------------|----------------------|
| Utworzenie nowego projektu Foundry | **Azure AI Owner** do zasobu Foundry | Zasób Foundry w witrynie Azure Portal |
| Wdrożenie w istniejącym projekcie (nowe zasoby) | **Azure AI Owner** + **Contributor** do subskrypcji | Subskrypcja i zasób Foundry |
| Wdrożenie w pełni skonfigurowanym projekcie | **Reader** do konta oraz **Azure AI User** do projektu | Konto i projekt w witrynie Azure Portal |
| Tylko testowanie lokalne (bez wdrażania) | **Azure AI User** do projektu | Projekt w witrynie Azure Portal |

> **Najważniejsze:** Role platformy Azure `Owner` i `Contributor` obejmują jedynie *zarządzanie* uprawnienia (do operacji ARM). Potrzebujesz [**Azure AI User**](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry#built-in-roles) (lub wyższej) do *operacji na danych* takich jak `agents/write` , które są wymagane do tworzenia i wdrażania agentów.

## Połącz się z projektem Foundry lub utwórz go

![Polecenia Foundry Toolkit w palecie poleceń VS Code](../../../../../translated_images/pl/01-command-palette-foundry-commands.a5967a795e0fc9be.webp)

1. Naciśnij `Ctrl+Shift+P` → wpisz **Foundry Toolkit: Create Project** → wybierz to polecenie.
2. Wybierz swoją **subskrypcję Azure** z listy rozwijanej.
3. Wybierz lub utwórz **grupę zasobów** (np. `rg-hosted-agents-workshop`).
4. Wybierz **region** obsługujący agentów hostowanych: `East US`, `West US 2`, lub `Sweden Central`. Zobacz [dostępność regionów](https://learn.microsoft.com/azure/foundry/agents/concepts/hosted-agents#region-availability).
5. Wpisz nazwę projektu (np. `workshop-agents`).
6. Poczekaj 2–5 minut na aprowizację. W VS Code pojawi się powiadomienie o postępie.
7. Po zakończeniu projekt pojawi się na pasku bocznym **Foundry Toolkit** w sekcji **My Resources**.

![Pasek boczny Foundry Toolkit pokazujący projekt w sekcji My Resources wraz z węzłami Models i Agents](../../../../../translated_images/pl/02-foundry-sidebar-new-project.eb1e27c07d876c41.webp)

## Wdróż model i przypisz rolę RBAC

Agent hostowany potrzebuje modelu AI do generowania odpowiedzi.

#### Tabela wyboru modelu
W zależności od potrzeb możesz wybrać jedną z różnych klas modeli:

| Model | Najlepsze zastosowanie | Koszt | Uwagi |
|-------|----------|------|-------|
| `gpt-4.1` | Wysokiej jakości, niuansowane odpowiedzi | Wyższy | Najlepsze wyniki, zalecany do testów końcowych |
| `gpt-4.1-mini/gpt-5-mini` | Szybkie iteracje, niższy koszt | Niższy | Dobry do pracy nad warsztatem i szybkich testów |
| `gpt-4.1-nano` | Proste zadania | Najniższy | Najbardziej ekonomiczny, ale zapewnia prostsze odpowiedzi |

1. Naciśnij `Ctrl+Shift+P` → **Foundry Toolkit: Open Model Catalog** (lub kliknij **Model Catalog** na pasku bocznym w sekcji **Developer Tools** → **Discover**).
2. Wyszukaj **gpt-4.1** w katalogu.
3. Znajdź **OpenAI GPT-4.1-mini** (lub `gpt-5-mini` aby uzyskać lepszą jakość) i kliknij **Wdróż**.

![Katalog modeli pokazujący dostępne modele gpt-4.1, które można wdrożyć w Microsoft Foundry](../../../../../translated_images/pl/02-model-catalog-gpt41.4a48eddc2c53e3cc.webp)

4. W konfiguracji wdrożenia:
   - **Nazwa wdrożenia:** Pozostaw wartość domyślną lub wpisz własną nazwę. **Zapamiętaj tę nazwę.**
   - **Element docelowy:** Wybierz **Deploy to Foundry Toolkit** → wybierz swój projekt.
5. Kliknij **Wdróż** i poczekaj 1–3 minuty.

> **Zalecenie:** Użyj `gpt-4.1-mini/gpt-5-mini` na potrzeby warsztatu — jest szybki, niedrogi i zapewnia dobre wyniki.

### Zapisz swoje wartości

Po wdrożeniu zapisz te dwie wartości (będą potrzebne w module 03):

| Wartość | Gdzie ją znaleźć |
|-------|-----------------|
| **Punkt końcowy projektu** | Kliknij projekt na pasku bocznym → widok szczegółów pokazuje adres URL (np. `https://<account>.services.ai.azure.com/api/projects/<project>`) |
| **Nazwa wdrożenia modelu** | Rozwiń projekt → **Models** → nazwa obok wdrożonego modelu (np. `gpt-4.1-mini/gpt-5-mini`) |

### Przypisz rolę RBAC

> ⚠️ **Ten krok jest najczęściej pomijany.** Bez prawidłowej roli wdrożenie w module 05 zakończy się niepowodzeniem.

#### Jakiej roli potrzebuję?
W zależności od scenariusza potrzebne są następujące kombinacje ról:

| Scenariusz | Wymagane role | Miejsce przypisania |
|----------|---------------|----------------------|
| Utworzenie nowego projektu Foundry | **Azure AI Owner** do zasobu Foundry | Zasób Foundry w witrynie Azure Portal |
| Wdrożenie w istniejącym projekcie (nowe zasoby) | **Azure AI Owner** + **Contributor** do subskrypcji | Subskrypcja i zasób Foundry |
| Wdrożenie w pełni skonfigurowanym projekcie | **Reader** do konta oraz **Azure AI User** do projektu | Konto i projekt w witrynie Azure Portal |

**Najważniejsze:** Role platformy Azure `Owner` i `Contributor` obejmują jedynie *zarządzanie* uprawnienia. Potrzebujesz **Azure AI User** (lub wyższej) do *operacji na danych* takich jak `agents/write` wymagane do tworzenia i wdrażania agentów.

1. Otwórz [portal.azure.com](https://portal.azure.com).
2. Wyszukaj swój **projekt Foundry** i kliknij wynik typu **"projekt Foundry Toolkit"** (NIE konto nadrzędne).
3. Kliknij **Kontrola dostępu (IAM)** w lewym menu nawigacyjnym.
4. Kliknij **+ Dodaj** → **Dodaj przypisanie roli**.
5. **karta Rola:** Wyszukaj **Azure AI User**, wybierz tę rolę i kliknij **Dalej**.
6. **karta Członkowie:** Wybierz **Użytkownik, grupa lub jednostka usługi** → kliknij **+ Wybierz członków** → znajdź i wybierz siebie → kliknij **Wybierz**.
7. Kliknij **Przejrzyj i przypisz** → **Przejrzyj i przypisz** ponownie.
8. **Poczekaj 1–2 minuty** na propagację zmian.

> **Dlaczego ta rola?** Role platformy Azure `Owner`/`Contributor` przyznają jedynie uprawnienia do zarządzania. Rola **Azure AI User** przyznaje uprawnienia `agents/write` do operacji na danych potrzebne do tworzenia i wdrażania agentów. Zobacz [dokumentację RBAC Foundry](https://learn.microsoft.com/azure/foundry/concepts/rbac-foundry#built-in-roles).

![Strona Kontrola dostępu (IAM) w witrynie Azure Portal, pokazująca przypisanie roli Azure AI User](../../../../../translated_images/pl/02-azure-portal-iam-add-role.70e6e2c2c80f4c3f.webp)

</details>

<details>
<summary><strong>🅱️ Ścieżka B — lokalnie / bezpłatny poziom (nie jest wymagana subskrypcja Azure)</strong></summary>

### Foundry Local

Foundry Local pozwala uruchamiać modele AI na własnym komputerze — konto w chmurze nie jest potrzebne. Z modeli Foundry Local można korzystać za pomocą Foundry Toolkit, wykonując następujące czynności w katalogu modeli:

1. Przejdź do rozszerzenia Foundry Toolkit.
2. W nawigacji Foundry Toolkit przejdź do **Developer Tools** > i wybierz **Model Catalog**
3. W nowym oknie wybierz **local** na pasku nawigacyjnym. 
4. Przewiń w dół do **Phi 4 Mini,** i kliknij **przycisk dodawania** pojawi się wyskakujące okno z informacją, że model jest pobierany.
5. Po pobraniu modelu możesz przejść do następnego kroku.

</details>

### ✅ Punkt kontrolny


- [ ] `Ctrl+Shift+P` → polecenia „Foundry Toolkit” są dostępne
- [ ] Rozszerzenie Foundry Toolkit jest zainstalowane, a pasek boczny ładuje się bez błędów
- [ ] VS Code otwiera się i działa poprawnie
- [ ] `python --version` pokazuje wersję 3.12 lub nowszą
- [ ] Ikona Foundry Toolkit jest widoczna na pasku aktywności VS Code
- [ ] **Ścieżka A:** `az login` działa, subskrypcja ma stan Aktywna
- [ ] **Ścieżka B:** Foundry Local jest uruchomione (`foundry local status`)
- [ ] **Ścieżka A:** Projekt Foundry widoczny na pasku bocznym, model wdrożony, przypisana rola Azure AI User
- [ ] **Ścieżka B:** Foundry Local działa z modelem
- [ ] Zapisz **punkt końcowy** i **nazwę wdrożenia modelu**



**Poprzednie:** [00 — Wymagania wstępne](00-prerequisites.md) · **Dalej:** [02 — Tworzenie agenta hostowanego →](02-create-hosted-agent.md)

---

<!-- CO-OP TRANSLATOR DISCLAIMER START -->
**Zastrzeżenie**:
Niniejszy dokument został przetłumaczony za pomocą usługi tłumaczenia AI [Co-op Translator](https://github.com/Azure/co-op-translator). Choć dążymy do dokładności, prosimy pamiętać, że automatyczne tłumaczenia mogą zawierać błędy lub niedokładności. Oryginalny dokument w jego języku źródłowym należy uznawać za autorytatywne źródło. W przypadku informacji krytycznych zalecane jest skorzystanie z profesjonalnego tłumaczenia wykonanego przez człowieka. Nie ponosimy odpowiedzialności za jakiekolwiek nieporozumienia lub błędne interpretacje wynikające z użycia tego tłumaczenia.
<!-- CO-OP TRANSLATOR DISCLAIMER END -->