Wszyscy agenci działają na najnowszym modelu z.ai GLM, wyświetlanym jako **z.ai GLM (latest)** w sekcji **Model** formularza edycji. Nie ma nic do wyboru ani do aktualizowania.

### Jak wybierane są nowe modele

FastComments sprawdza codziennie, czy pojawiła się nowa wersja GLM. Nowa wersja jest najpierw testowana, w tym w decyzjach dotyczących spamu i wywołaniach narzędzi, a agenci przechodzą na nią dopiero po pomyślnym przejściu testów. Twoje prompty, narzędzia i budżety pozostają bez zmian.

Jeśli najnowszy model jest przeciążony, wykonanie może wrócić do poprzedniej wersji GLM zamiast zakończyć się błędem.

### Koszt

Stawka za token zależy od Twojego planu, a nie od wersji modelu. [Limity budżetu](#budgets-overview) agenta są wyrażone w walucie Twojego konta, a strona [Run History](#run-history) pokazuje koszt pojedynczego wykonania po jego zakończeniu.

### Tokeny na wykonanie

Zużycie tokenów odpowiedzi modelu jest rejestrowane przy każdym wyzwalaczu jako **tokensUsed**. Jest ono zawarte w danych webhook `trigger.succeeded` i `trigger.failed` (zobacz [Webhook Payloads](#webhook-payloads)) oraz wyświetlane w [Run Detail View](#run-detail-view). Ilość zależy od:

- Ile [Kontekstu](#context-options) uwzględniasz - kontekst wątku, historia użytkownika i metadane strony wszystkie dodają tokeny.
- Jak długie są Twój [Prompt początkowy](#personality-prompt) i [Zasady społeczności](#community-guidelines).
- Ilu narzędzi agent używa w pojedynczym wykonaniu (każde wywołanie narzędzia i jego wynik przechodzą przez model w obie strony).

**Max Tokens Per Trigger** (domyślnie 20 000) to górna granica na jedno wykonanie, ustawiana per agent.

Historia wykonan i analityka zachowują wartości tokenów i kosztów zarejestrowane w momencie wykonania, więc nie zmieniają się one po przejściu na nowy model.