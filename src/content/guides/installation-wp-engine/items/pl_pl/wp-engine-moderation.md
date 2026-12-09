Komentarze są moderowane na stronie FastComments [Moderate Comments](https://fastcomments.com/auth/my-account/moderate-comments) zamiast na ekranie `Comments` w panelu administracyjnym WordPress. Strona wtyczki FastComments w panelu administracyjnym WordPress zawiera do niej link. Pełne opracowanie znajduje się w [przewodniku moderacji](/guide-moderation.html).

#### Wybór zakresu weryfikacji

Liczba komentarzy wymagających weryfikacji zależy od ustawień zatwierdzania na stronie [Comment Moderation Settings](https://fastcomments.com/auth/my-account/moderate-comments/settings):

- `Automatically Approve Comments` wyświetla komentarze od razu po ich opublikowaniu, chyba że zostaną wykryte jako spam. Przy wyłączonym tym ustawieniu każdy komentarz jest ukryty do czasu zatwierdzenia przez moderatora.
- `Only Auto Approve For Approved Users` wymaga zatwierdzenia tylko pierwszego komentarza komentującego. Po zatwierdzeniu jednego z jego komentarzy kolejne są wyświetlane bez weryfikacji.
- `Only Auto Approve Verified Comments` wymaga zatwierdzenia tylko komentarzy osób, które nie zweryfikowały adresu e-mail.
- `Automatically Un-Approve Flagged Comments` ukrywa komentarz po jego oflagowaniu przez liczbę czytelników, którą ustawisz, dzięki czemu czytelnicy mogą usunąć komentarz, zanim moderator go zobaczy.

Te ustawienia są opisane w sekcjach [How Approvals Work](/guide-moderation.html#moderation-approvals) i [Flagging](/guide-moderation.html#flagging).

#### Praca z kolejką

- Akcje zbiorcze pozwalają zatwierdzać, usuwać, oznaczać jako spam lub oznaczać jako przejrzane wszystkie zaznaczone komentarze. `Select All` można rozszerzyć na wszystkie komentarze pasujące do bieżącego filtra, a nie tylko na komentarze z bieżącej strony. Zobacz [Bulk Actions](/guide-moderation.html#bulk-actions).
- Komentującego można zablokować z poziomu dowolnego z jego komentarzy, według adresu e-mail lub adresu IP, trwale lub za pomocą shadow bana. Zobacz [Banning Users](/guide-moderation.html#banning-users).
- Strona moderacji ma [skróty klawiszowe](/guide-moderation.html#keyboard-shortcuts), [filtry](/guide-moderation.html#filters) i [wyszukiwanie](/guide-moderation.html#search).
- Wulgaryzmy są automatycznie maskowane za pomocą listy zakazanych słów, którą można edytować. Zobacz [Masking Profanity](/guide-moderation.html#profanity-mask).

Akcje moderacji są stosowane natychmiast u odwiedzających, którzy mają otwartą stronę. Pamięć podręczna WP Engine nie wymaga czyszczenia, ponieważ komentarze nie są częścią buforowanego HTML.

#### Moderacja przez e-mail

Administratorzy i moderatorzy mogą otrzymywać e-mail podsumowujący codziennie, co tydzień lub co miesiąc. Podsumowanie zawiera trzy najnowsze komentarze wymagające weryfikacji. Każdy z nich ma linki pozwalające go zatwierdzić, oznaczyć jako spam lub otworzyć w celu odpowiedzi — bez wcześniejszego logowania. Częstotliwość ustawia się na stronie [Edit Notifications](https://fastcomments.com/auth/my-account/edit-notifications). Zobacz [Moderation Via Email](/guide-moderation.html#moderation-via-email).

Te e-maile są wysyłane przez FastComments i nie korzystają z konfiguracji poczty witryny WordPress.

#### Moderacja z poziomu wpisu

Zalogowany moderator może działać na komentarz bezpośrednio z wątku komentarzy na wpisie: przypiąć, edytować, usunąć, usunąć i zablokować komentującego, zatwierdzić lub ukryć, a także oznaczyć jako spam lub nie spam. Opcja `Close Thread` w menu na górze obszaru komentarzy zatrzymuje nowe komentarze na tym wpisie. Zobacz [Moderation Actions From Comment Widget](/guide-moderation.html#comment-actions-from-comment-widget).

Wpis z wyłączoną opcją `Allow comments` w edytorze WordPress wyświetla istniejące komentarze w trybie tylko do odczytu.

#### Dzielenie się pracą

- Moderatorów dodaje się z imieniem i adresem e-mail na stronie [Comment Moderators](https://fastcomments.com/auth/my-account/moderate-comments/moderators). Nie potrzebują oni konta WordPress na stronie WP Engine. Zobacz [Adding Moderators](/guide-moderation.html#moderators-adding).
- Gdy włączona jest opcja SSO wtyczki, użytkownicy WordPress są logowani do widżetu komentarzy za pomocą swojego konta WordPress. Dodaj swoich administratorów WordPress do [Users & Administrators](https://fastcomments.com/auth/my-account/users), a moderatorów do Comment Moderators, używając tych samych adresów e-mail.
- Strona moderatorów pokazuje, dla każdego moderatora, liczbę zatwierdzonych, przejrzanych, usuniętych, edytowanych i oznaczonych jako spam komentarzy oraz liczbę zablokowanych użytkowników. Zobacz [Moderator Stats](/guide-moderation.html#moderator-stats).
- [Moderation Groups](/guide-moderation.html#moderation-groups) ograniczają, które komentarze widzi dany moderator.

#### Moderacja automatyczna i zarządzana

[AI Agents](/guide-ai-agents.html) reagują na zdarzenia, takie jak nowy komentarz czy przekroczenie progu oflagowania, i mogą oznaczać spam, blokować użytkowników oraz pisać odpowiedzi. Każdy agent startuje w trybie dry run, w którym rejestruje działania, które podjąłby, nie wykonując ich.

[Human Moderation Services](/guide-moderation.html#human-moderation-services) to moderacja Twojej kolejki przez moderatorów FastComments zgodnie z Twoimi wytycznymi.