Widżet wysyła swoje żądania do serwerów FastComments, więc aktywność komentarzy nie pojawia się w statystykach ruchu ani dziennikach dostępu witryny Pagely. Jest raportowana na Twoim koncie FastComments.

#### Pomiar aktywności komentarzy

[Strona Analytics](https://fastcomments.com/auth/my-account/analytics) raportuje dla konta następujące dane:

- `Users Online`: liczba odwiedzających aktualnie przeglądających strony zawierające widżet. Ta wartość jest na żywo.
- `Top Pages`: strony z największą liczbą komentarzy. `Sort by users online` porządkuje listę według aktualnych odwiedzających zamiast tego.
- `Page Loads`: liczba otwarć strony zawierającej widżet, według dnia.
- `Comments Left`: wszystkie opublikowane komentarze, według dnia, w tym komentarze niezatwierdzone i spam.
- `Votes Left`: głosy na komentarze, według dnia.
- `Accounts Created`: komentujący, którzy skomentowali witrynę po raz pierwszy, oraz nowi użytkownicy SSO, według dnia.

Dzienne metryki są opóźnione o maksymalnie jedną minutę. Zobacz [Site Analytics](/guide-analytics.html#analytics-site).

Porównanie `Comments Left` z `Page Loads` daje udział wyświetleń wpisu, które skutkują komentarzem.

Wiadomość e-mail z podsumowaniem wysyłana do administratorów i moderatorów zawiera również liczbę nowych komentarzy, zatwierdzonych komentarzy, komentarzy ze spamem i nowych użytkowników w danym okresie.

#### Wyświetlanie aktywności na stronie

Wtyczka zastępuje liczbę komentarzy WordPress wyświetlaną obok każdego wpisu na listach wpisów liczbą z FastComments. Liczby są ładowane jednym żądaniem na stronę po załadowaniu strony, więc zarchiwizowana strona z pamięci podręcznej pokazuje aktualne liczby.

Trzy widżety wyświetlają aktywność z całej witryny. Każdy z nich jest dostępny jako shortcode oraz jako widżet w `Appearance > Widgets`:

- `[fastcomments_recent_comments]` wyświetla najnowsze komentarze. Zobacz [Recent Comments Widget](/guide-installation-wordpress.html#wordpress-recent-comments-widget).
- `[fastcomments_recent_discussions]` wyświetla wpisy z najnowszą aktywnością komentarzy. Zobacz [Recent Discussions Widget](/guide-installation-wordpress.html#wordpress-recent-discussions-widget).
- `[fastcomments_top_pages]` wyświetla wpisy z największą liczbą komentarzy. Zobacz [Top Pages Widget](/guide-installation-wordpress.html#wordpress-top-pages-widget).

Te widżety ładują swoją zawartość w przeglądarce, więc pokazują aktualne dane na stronach serwowanych z pamięci podręcznej stron Pagely.

#### Przyciąganie komentujących z powrotem

FastComments powiadamia komentujących e-mailem, gdy ktoś odpowiada na ich komentarz lub ich wzmiankuje. Komentujący mogą również zasubskrybować wpis i otrzymywać nowe komentarze natychmiast, w podsumowaniu co godzinę lub w podsumowaniu dziennym. Zalogowani komentujący widzą powiadomienia pod ikoną dzwonka w widżecie. Zobacz [Notifications](/guide-notifications.html).

E-maile z powiadomieniami są wysyłane przez FastComments i nie korzystają z konfiguracji poczty e-mail witryny WordPress.

Nowe komentarze, głosy i odpowiedzi pojawiają się na żywo dla odwiedzających, którzy mają otwarty wpis, bez przeładowania strony.

#### Skracanie procesu komentowania

Gdy opcja SSO wtyczki jest włączona, odwiedzający zalogowani do WordPress mogą komentować za pomocą swojego konta WordPress i nie tworzą osobnego konta. SSO jest włączane w `SSO Settings` na stronie wtyczki FastComments. Zobacz [Membership-Only Sites (SSO)](/guide-installation-wordpress.html#wordpress-membership-sites) oraz uwagi dotyczące zalogowanych użytkowników w sekcji Page Cache tego przewodnika.

#### Ankiety

Po włączeniu `Enable Polls` w ustawieniach dostosowywania widżetu przycisk ankiety jest dodawany do paska narzędzi komentarzy. Wyniki aktualizują się na żywo dla wszystkich oglądających wpis. Zobacz [dokumentację ankiet](/guide-polls.html).