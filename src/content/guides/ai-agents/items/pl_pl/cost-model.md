Koszt agenta jest **oparty na tokenach**. Każde wywołanie LLM zwraca liczbę tokenów, platforma przelicza ją na centy USD według stawki za token danego modelu, a centy są rozliczane przeciwko budżetom agenta i dzierżawy.

### Co jest rozliczane

- **Wszystkie wywołania LLM**, w tym wywołanie, które nie generuje żadnych akcji narzędzi („agent zdecydował, że nie robi nic"). Inferencja jest płatna nawet wtedy, gdy nie powstaje żadna akcja.
- **Wywołania w trybie dry-run**. Dry-run oznacza „nie działaj, ale nadal wywołaj LLM" - wywołanie LLM kosztuje tyle samo. Zobacz [Tryb Dry-Run](#dry-run-mode).
- **Wywołania replay**. Replays to uruchomienia dry-run na historycznych komentarzach. Kosztują tokeny. Zobacz [Uruchomienia testowe (Replays)](#test-runs-replays).

### Co nie jest rozliczane

- **Wyzwalacze, które nigdy nie generują wywołania LLM.** Przypadki odrzucone przed LLM (przekroczony budżet, limit szybkości, niezgodność zakresu, nieprawidłowe rozliczenia, zapobieganie pętlom) kosztują zero tokenów. Zobacz [Powody odrzucenia](#drop-reasons).
- **Wywoływanie narzędzi.** Wywołanie `pin_comment` lub innego narzędzia samo w sobie nie kosztuje tokenów - kosztuje tylko pełna wymiana z LLM.
- **`search_memory`.** Jest tylko do odczytu i nie generuje własnej wymiany z LLM.

### Koszt na uruchomienie

Pojedyncze uruchomienie agenta może wywołać LLM wielokrotnie - wynik każdego wywołania narzędzia jest przekazywany z powrotem do modelu, aby mógł on wywołać kolejne narzędzie lub zakończyć działanie. Dlatego `tokensUsed` w uruchomieniu to suma wszystkich wymian z LLM w ramach tego uruchomienia.

Największe czynniki zwiększające koszt tokenów na uruchomienie:

- **Długie [prompty początkowe](#personality-prompt) i [wytyczne społeczności](#community-guidelines)** - trafiają do każdego uruchomienia.
- **[Opcje kontekstu](#context-options)** - kontekst wątku, historia użytkownika, metadane strony. Każdy z nich dodaje tokeny.
- **Sam tekst komentarza** - długie komentarze kosztują więcej.
- **Wiele wywołań narzędzi w jednym uruchomieniu** - wynik każdego narzędzia jest wysyłany z powrotem do modelu.
- **Odczyty pamięci** - `search_memory` zwraca do 25 rekordów (ograniczone do łącznie 8000 znaków treści). Większość tych bajtów trafia do kolejnego promptu.

**Max Tokens Per Trigger** (domyślnie 20 000) ogranicza rozmiar **odpowiedzi** na wywołanie LLM. Nie ogranicza rozmiaru wejścia.

### Przeliczanie tokenów na centy

Platforma stosuje jedną stawkę na pakiet dzierżawy (`flexLLMCostCents` za `flexLLMUnit` tokenów). Koszt za token jest na poziomie pakietu, więc nie zmienia się, gdy agenci przechodzą na [nowszy model](#choosing-a-model). [Widok szczegółów uruchomienia](#run-detail-view) pokazuje koszt uruchomienia w Twojej walucie po jego zakończeniu.

### Gdzie rejestrowany jest koszt

Każde uruchomienie rejestruje surową liczbę tokenów i koszt uruchomienia. Sumy dzienne i miesięczne są agregowane na [stronie Analytics](#analytics-page).

### Jak odczytać koszt

- **Koszt na uruchomienie**: [Widok szczegółów uruchomienia](#run-detail-view) -> pole `Cost`.
- **Agregaty dzienne / miesięczne**: [strona Analytics](#analytics-page) -> wykresy Budget usage i Daily cost.
- **Koszt na akcję**: również w Widoku szczegółów uruchomienia, przydatny do strojenia, gdy pętla narzędzi agenta jest wyjątkowo długa.

### Zobacz także

- [Wybór modelu](#choosing-a-model) - na jakim modelu działają agenci.
- [Opcje kontekstu](#context-options) - skąd pochodzi dodatkowy koszt.
- [Przegląd budżetów](#budgets-overview) - twarde limity zapobiegające niekontrolowanym kosztom.