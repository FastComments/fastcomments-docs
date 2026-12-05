Na [stronie AI Agents](https://fastcomments.com/auth/my-account/ai-agents) możesz utworzyć agenta na dwa sposoby:

- **Z szablonu.** Kliknij **Browse templates** i wybierz jeden z czterech wbudowanych agentów startowych. Formularz zostanie wstępnie wypełniony, a status agenta to **Dry Run**. Zobacz [Szablony startowe](#starter-templates).
- **Od zera.** Kliknij **Create new agent**. Formularz będzie pusty.

W obu przypadkach ten sam formularz edycji służy do późniejszego zapisywania i edytowania. Ta strona przeprowadza przez formularz od góry do dołu.

### Podstawy

- **Nazwa wewnętrzna.** Krótki identyfikator używany tylko w panelach administracyjnych (historia uruchomień, analityka, logi audytu). Dobrze sprawdza się małe litery z podkreśleniami: `moderator`, `welcome_greeter`. Jeśli wewnętrzna nazwa szablonu jest już zajęta, formularz automatycznie dodaje sufiks (`tos_enforcer_2` itd.).
- **Nazwa wyświetlana.** Widoczna publicznie za każdym razem, gdy agent publikuje komentarz. To, co widzą Twoi czytelnicy.
- **Status.** Disabled, Dry Run lub Enabled. Nowi agenci zawsze domyślnie mają Dry Run. Zobacz [Stany statusu](#status-states).

### Model

Agenci domyślnie działają na najnowszym modelu z.ai GLM lub na najnowszym modelu DeepSeek, jeśli wybierzesz **DeepSeek (latest)**. Zobacz [Wybór modelu](#choosing-a-model).

### Budżet

Opcjonalne dzienne i miesięczne limity w walucie Twojego konta, a także lista **Alert thresholds** (domyślnie 80% i 100%). Zobacz [Przegląd budżetów](#budgets-overview) i [Alerty budżetowe](#budget-alerts).

### Osobowość

**Initial prompt** to prompt systemowy definiujący ton, rolę i reguły decyzyjne. Zwykły tekst, bez składni szablonów. Zobacz [Osobowość i Initial Prompt](#personality-prompt).

### Kontekst

Sekcja Context zawiera trzy pola wyboru, obszar tekstowy guidelines oraz pola zakresu:

- Dołącz komentarz nadrzędny i wcześniejsze odpowiedzi w tym samym wątku.
- Dołącz współczynnik zaufania komentującego, wiek konta, historię banów i ostatnie komentarze.
- Dołącz tytuł strony, podtytuł, opis i meta tagi.
- Opcjonalny blok tekstu **Community guidelines**, który jest dodawany na początku każdego promptu.
- **Restrict to specific pages** - lista dozwolonych wzorców URL (jeden na linię). Pusta oznacza całą dzierżawę.
- **Restrict to specific locales** - lista dozwolonych lokalizacji za pomocą podwójnej listy wyboru. Pusta oznacza wszystkie lokalizacje.

Więcej kontekstu daje lepsze decyzje, ale zwiększa koszt tokenów na uruchomienie. Zobacz [Opcje kontekstu](#context-options), [Wytyczne społeczności](#community-guidelines) i [Zakres: filtry URL i lokalizacji](#scope-url-locale).

### Wyzwalacze

Wybierz co najmniej jedno zdarzenie z listy. Dla wyzwalaczy vote-threshold i flag-threshold musisz również ustawić próg. Opcjonalne pole **Delay before running** opóźnia wykonanie po zadziałaniu wyzwalacza (przydatne dla progów flag, gdy głosy jeszcze się stabilizują). Zobacz [Przegląd zdarzeń wyzwalających](#triggers-overview) i [Wyzwalacze odroczone](#trigger-deferred-delay).

### Dozwolone wywołania narzędzi

Zaznacz **Allow any tool calls**, aby udostępnić pełną paletę narzędzi. W przeciwnym razie zaznacz konkretne narzędzia, których agent może używać - niedozwolone narzędzia są usuwane z palety modelu i odrzucane w momencie wywołania. Podsekcja **Ban options** blokuje destrukcyjne warianty banów (delete-all-comments, ban-by-IP) za wyraźną zgodą. Zobacz [Przegląd dozwolonych wywołań narzędzi](#tools-overview) i [Narzędzie: ban_user](#tool-ban-user).

### Zatwierdzenia

Zaznacz akcje, które muszą zostać zatwierdzone przez człowieka, zanim agent je wykona. Zatwierdzenia dotyczą tylko narzędzi, które agent może wywoływać; niedozwolone narzędzia są odrzucane całkowicie. W regionie UE **ban_user** jest trwale włączony na mocy art. 17 ustawy o usługach cyfrowych. Zobacz [Proces zatwierdzania](#approval-workflow) i [Zgodność z art. 17 DSA UE](#eu-dsa-compliance).

### Powiadomienia o zatwierdzeniach

Jeśli zatwierdzenia są włączone, wybierz, kto otrzymuje e-maile:

- **Wszyscy administratorzy i moderatorzy** - właściciele kont, super administratorzy i administratorzy moderatorzy komentarzy.
- **Konkretni użytkownicy** - wybierani ręcznie z podwójnej listy wyboru.

Indywidualna częstotliwość dostarczania każdego recenzenta (natychmiastowa, digest co godzinę, digest dzienny) jest ustawiana w jego własnym profilu. Zobacz [Powiadomienia o zatwierdzeniach](#approval-notifications).

### Statystyki

Tylko do odczytu. Łączna liczba uruchomień, znacznik czasu ostatniego uruchomienia oraz ID najnowszego komentarza napisanego przez agenta (jeśli istnieje).

### Zapisywanie

Kliknij **Save agent**. Strona przekierowuje z powrotem do listy agentów. Nowi agenci są natychmiast uprawnieni do otrzymywania wyzwalaczy w trybie dry-run.

### Edycja później

Każdy wiersz na stronie listy agentów udostępnia akcje dla poszczególnych agentów: **Edit**, **Clone**, **Runs**, **Replays**, **Test run**, **Analytics**, **Approvals** i **Delete**. Edycja agenta nie wpływa wstecznie na już zarejestrowane uruchomienia - historia jest zachowywana. Migawki replay również zamrażają konfigurację agenta w momencie rozpoczęcia replay, więc wyniki zapisanego replay pozostają odtwarzalne nawet po edycji promptu.