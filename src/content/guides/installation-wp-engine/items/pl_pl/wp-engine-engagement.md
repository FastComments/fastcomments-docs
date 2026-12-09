Widżet wysyła swoje żądania do serwerów FastComments, więc aktywność komentowania nie pojawia się w statystykach ruchu ani w logach dostępu witryny WP Engine. Jest ona raportowana na Twoim koncie FastComments.

#### Mierzenie aktywności komentowania

[Strona analityki](https://fastcomments.com/auth/my-account/analytics) raportuje dla konta następujące dane:

- `Users Online`: liczba odwiedzających aktualnie przeglądających strony zawierające widżet. Ta wartość jest na żywo.
- `Top Pages`: strony z największą liczbą komentarzy. Opcja `Sort by users online` porządkuje listę według aktualnych odwiedzających.
- `Page Loads`: liczba otwarć strony zawierającej widżet, według dni.
- `Comments Left`: wszystkie opublikowane komentarze, według dni, w tym komentarze niezatwierdzone i spam.
- `Votes Left`: głosy na komentarze, według dni.
- `Accounts Created`: komentujący, którzy skomentowali witrynę po raz pierwszy, oraz nowi użytkownicy SSO, według dni.

Metryki dzienne są opóźnione o maksymalnie jedną minutę. Zobacz [Analityka witryny](/guide-analytics.html#analytics-site).

Porównanie `Comments Left` z `Page Loads` daje udział wyświetleń posta, które skutkują komentarzem.

E-mail podsumowujący wysyłany do administratorów i moderatorów zawiera również liczbę nowych komentarzy, zatwierdzonych komentarzy, komentarzy ze spamem oraz nowych użytkowników w danym okresie.

#### Wyświetlanie aktywności na witrynie

Wtyczka zastępuje liczbę komentarzy WordPress wyświetlaną obok każdego posta na listach postów liczbą z FastComments. Liczby są ładowane jednym żądaniem na stronę po załadowaniu strony, więc zarchiwizowana strona z pamięci podręcznej pokazuje aktualne liczby.

Trzy widżety wyświetlają aktywność z całej witryny. Każdy z nich jest dostępny jako shortcode oraz jako widżet w sekcji `Appearance > Widgets`:

- `[fastcomments_recent_comments]` wyświetla najnowsze komentarze. Zobacz [Widżet najnowszych komentarzy](/guide-installation-wordpress.html#wordpress-recent-comments-widget).
- `[fastcomments_recent_discussions]` wyświetla posty z najnowszą aktywnością komentowania. Zobacz [Widżet najnowszych dyskusji](/guide-installation-wordpress.html#wordpress-recent-discussions-widget).
- `[fastcomments_top_pages]` wyświetla posty z największą liczbą komentarzy. Zobacz [Widżet najpopularniejszych stron](/guide-installation-wordpress.html#wordpress-top-pages-widget).

Te widżety ładują swoją zawartość w przeglądarce, więc pokazują aktualne dane na stronach serwowanych z pamięci podręcznej stron WP Engine.

#### Przyciąganie komentujących z powrotem

FastComments powiadamia komentujących e-mailem, gdy ktoś odpowie na ich komentarz lub ich wzmiankuje. Komentujący mogą również zasubskrybować post i otrzymywać nowe komentarze natychmiast, w podsumowaniu godzinowym lub w podsumowaniu dziennym. Zalogowani komentujący widzą powiadomienia pod ikoną dzwonka w widżecie. Zobacz [Powiadomienia](/guide-notifications.html).

E-maile z powiadomieniami są wysyłane przez FastComments i nie korzystają z konfiguracji e-mail witryny WordPress.

Nowe komentarze, głosy i odpowiedzi pojawiają się na żywo dla odwiedzających, którzy mają otwarty post, bez przeładowywania strony.

#### Zmniejszenie liczby kroków do skomentowania

Gdy opcja SSO wtyczki jest włączona, odwiedzający zalogowani do WordPress mogą komentować przy użyciu swojego konta WordPress i nie tworzą osobnego konta. SSO włącza się w sekcji `SSO Settings` na stronie wtyczki FastComments. Zobacz [Witryny tylko dla członków (SSO)](/guide-installation-wordpress.html#wordpress-membership-sites) oraz uwagi dotyczące zalogowanych użytkowników w sekcji Page Cache tego przewodnika.

#### Ankiety

Po włączeniu opcji `Enable Polls` w ustawieniach dostosowywania widżetu do paska narzędzi komentarzy dodawany jest przycisk ankiety. Wyniki aktualizują się na żywo dla wszystkich oglądających post. Zobacz [dokumentację ankiet](/guide-polls.html).