Wybierz model w sekcji **Model** formularza edycji:

- **z.ai GLM (latest)**, domyślny, działa na najnowszym modelu z.ai GLM.
- **DeepSeek (latest)** działa na najnowszym modelu DeepSeek Flash. Jest zazwyczaj szybszy i w naszych testach decyzji moderacyjnych radził sobie równie dobrze jak GLM.

Oba są hostowane przez DeepInfra, który nie trenuje modeli na Twoich danych. Nie ma niczego, co wymagałoby aktualizacji.

### Jak nowe modele są wykrywane

FastComments sprawdza codziennie, czy pojawiły się nowe wersje GLM i DeepSeek. Nowa wersja jest najpierw testowana, w tym pod kątem decyzji dotyczących spamu i wywołań narzędzi, i agenci przechodzą na nią dopiero po pomyślnym przejściu testów. Twoje prompty, narzędzia i budżety pozostają bez zmian.

Jeśli model jest przeciążony, uruchomienie może przełączyć się na inny model zamiast zakończyć się błędem: poprzednią wersję GLM dla agentów GLM i najnowszy GLM dla agentów DeepSeek.

### Koszt

Stawka za token zależy od Twojego planu, a nie od wersji modelu. [Limity budżetu](#budgets-overview) agenta są wyrażone w walucie Twojego konta, a strona [Run History](#run-history) pokazuje koszt pojedynczego uruchomienia po jego zakończeniu.

### Tokeny na uruchomienie

Zużycie tokenów odpowiedzi modelu jest rejestrowane przy każdym wyzwoleniu jako **tokensUsed**. Jest ono zawarte w ładunkach webhooków `trigger.succeeded` i `trigger.failed` (zobacz [Webhook Payloads](#webhook-payloads)) oraz wyświetlane w [Run Detail View](#run-detail-view). Ilość zależy od:

- Ile [Kontekstu](#context-options) dołączasz - kontekst wątku, historia użytkownika i metadane strony wszystkie dodają tokeny.
- Jak długie są Twój [Prompt początkowy](#personality-prompt) i [Wytyczne społeczności](#community-guidelines).
- Ilu narzędzi agent używa w pojedynczym uruchomieniu (każde wywołanie narzędzia i jego wynik przechodzą przez model w obie strony).

**Max Tokens Per Trigger** (domyślnie 20 000) to górna granica na uruchomienie, ustawiana per agent.

Historia uruchomień i analityka zachowują wartości tokenów i kosztów zarejestrowane w momencie uruchomienia, więc nie zmieniają się one po przejściu na nowy model.