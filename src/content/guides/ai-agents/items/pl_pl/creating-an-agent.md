Na stronie [AI Agents](https://fastcomments.com/auth/my-account/ai-agents) możesz utworzyć agenta na dwa sposoby:

- **Z szablonu.** Kliknij **Browse templates** i wybierz jeden z czterech wbudowanych agentów startowych. Formularz zostanie wstępnie wypełniony, a status agenta to **Dry Run**. Zobacz [Starter Templates](#starter-templates).
- **Od zera.** Kliknij **Create new agent**. Formularz będzie pusty.

W obu przypadkach tym samym formularzem edycji zapisujesz i edytujesz agenta później. Ta strona przeprowadza przez formularz od góry do dołu.

### Podstawy

- **Nazwa wewnętrzna.** Krótki identyfikator używany tylko w panelach administracyjnych (historia uruchomień, analityka, logi audytu). Dobrze sprawdza się małymi literami z podkreśleniami: `moderator`, `welcome_greeter`. Jeśli wewnętrzna nazwa z szablonu jest już zajęta, formularz automatycznie dodaje sufiks (`tos_enforcer_2` itd.).
- **Nazwa wyświetlana.** Widoczna publicznie za każdym razem, gdy agent publikuje komentarz. To, co widzą Twoi czytelnicy.
- **Status.** Disabled, Dry Run lub Enabled. Nowi agenci zawsze domyślnie mają Dry Run. Zobacz [Status States](#status-states).

### Model

Agenci zawsze działają na najnowszym modelu z.ai GLM. Zobacz [Choosing a Model](#choosing-a-model).

### Budżet

Opcjonalne dzienne i miesięczne limity w walucie Twojego konta, a także lista **Alert thresholds** (domyślnie 80% i 100%). Zobacz [Budgets Overview](#budgets-overview) i [Budget Alerts](#budget-alerts).

### Osobowość

**Initial prompt** to prompt systemowy definiujący ton, rolę i reguły decyzyjne. Zwykły tekst, bez składni szablonów. Zobacz [Personality and the Initial Prompt](#personality-prompt).

### Kontekst

Sekcja Context zawiera trzy pola wyboru, obszar tekstowy guidelines oraz pola zakresu:

- Dołącz komentarz nadrzędny i wcześniejsze odpowiedzi w tym samym wątku.
- Dołącz współczynnik zaufania komentującego, wiek konta, historię banów i ostatnie komentarze.
- Dołącz tytuł strony, podtytuł, opis i meta tagi.
- Opcjonalny blok tekstu **Community guidelines**, który jest dodawany na początku każdego promptu.
- **Restrict to specific pages** - lista dozwolonych wzorców URL (jeden na linię). Pusta oznacza całą dzierżawę.
- **Restrict to specific locales** - lista dozwolonych lokalizacji za pomocą podwójnej listy wyboru. Pusta oznacza wszystkie lokalizacje.

Więcej kontekstu daje lepsze decyzje, ale zwiększa koszt tokenów na uruchomienie. Zobacz [Context Options](#context-options), [Community Guidelines](#community-guidelines) oraz [Scope: URL and Locale Filters](#scope-url-locale).

### Wyzwalacze

Wybierz co najmniej jedno zdarzenie z listy. Dla wyzwalaczy typu vote-threshold i flag-threshold musisz także ustawić próg. Opcjonalne pole **Delay before running** opóźnia wykonanie po zadziałaniu wyzwalacza (przydatne dla progów flag, gdy głosy jeszcze się stabilizują). Zobacz [Trigger Events Overview](#triggers-overview) i [Deferred Triggers](#trigger-deferred-delay).

### Dozwolone wywołania narzędzi

Zaznacz **Allow any tool calls**, aby udostępnić pełną paletę narzędzi. W przeciwnym razie zaznacz konkretne narzędzia, których agent może używać - niedozwolone narzędzia są usuwane z palety modelu i odrzucane w momencie wywołania. Podsekcja **Ban options** chroni destrukcyjne warianty banów (delete-all-comments, ban-by-IP) za pomocą jawnych zgód. Zobacz [Allowed Tool Calls Overview](#tools-overview) i [Tool: ban_user](#tool-ban-user).

### Zatwierdzenia

Zaznacz akcje, które muszą zostać zatwierdzone przez człowieka, zanim agent je wykona. Zatwierdzenia dotyczą tylko narzędzi, które agent może wywołać; niedozwolone narzędzia są odrzucane od razu. W regionie UE **ban_user** jest trwale włączony na mocy art. 17 ustawy o usługach cyfrowych. Zobacz [Approval Workflow](#approval-workflow) i [EU DSA Article 17 Compliance](#eu-dsa-compliance).

### Powiadomienia o zatwierdzeniach

Jeśli zatwierdzenia są włączone, wybierz, kto otrzymuje e-maile:

- **All admins and moderators** - właściciele kont, super administratorzy i administratorzy moderatorów komentarzy.
- **Specific users** - wybierani ręcznie z podwójnej listy wyboru.

Indywidualna częstotliwość dostarczania każdego recenzenta (natychmiastowa, podsumowanie co godzinę, podsumowanie dzienne) jest ustawiana w jego profilu. Zobacz [Approval Notifications](#approval-notifications).

### Statystyki

Tylko do odczytu. Łączna liczba uruchomień, znacznik czasu ostatniego uruchomienia oraz ID najnowszego komentarza napisanego przez agenta (jeśli istnieje).

### Zapisywanie

Kliknij **Save agent**. Strona przekierowuje z powrotem do listy agentów. Nowi agenci są natychmiast uprawnieni do otrzymywania wyzwalaczy w trybie dry-run.

### Późniejsza edycja

Każdy wiersz na stronie listy agentów udostępnia akcje dla danego agenta: **Edit**, **Clone**, **Runs**, **Replays**, **Test run**, **Analytics**, **Approvals** i **Delete**. Edycja agenta nie wpływa wstecz na już zarejestrowane uruchomienia - historia jest zachowywana. Migawki odtworzeń (replay) również zamrażają konfigurację agenta w momencie rozpoczęcia odtworzenia, więc wyniki zapisanego odtworzenia pozostają odtwarzalne nawet po edycji promptu.