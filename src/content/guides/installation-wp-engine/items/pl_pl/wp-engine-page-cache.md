WP Engine domyślnie przechowuje strony w pamięci podręcznej przez 600 sekund (10 minut) ([Manage Server and Browser Caching](https://wpengine.com/support/cache/)). Widżet FastComments jest renderowany w przeglądarce odwiedzającego: zbuforowany HTML zawiera element `<div id="fastcomments-widget">` oraz skrypt ładowany z `cdn.fastcomments.com` (`cdn-eu.fastcomments.com` dla kont z UE). Dla odwiedzających niezalogowanych do WordPressa konfiguracja widżetu na stronie identyfikuje tylko wpis, więc ta sama zbuforowana strona może być serwowana wszystkim z nich. Nowe komentarze pojawiają się bez czyszczenia pamięci podręcznej.

#### Czyszczenie pamięci podręcznej po aktywacji

Strony zbuforowane przed aktywacją wtyczki nadal zawierają poprzednią sekcję komentarzy motywu, dopóki ich wpis w pamięci podręcznej nie wygaśnie. Aby zaktualizować je natychmiast, wyczyść pamięć podręczną raz po zakończeniu konfiguracji FastComments, korzystając z jednej z metod opisanych w [Manage Server and Browser Caching](https://wpengine.com/support/cache/):

- Panel administracyjny WordPressa: kliknij zakładkę `WP Engine` w menu głównym, wybierz `Caching`, a następnie kliknij `Clear All Caches`.
- User Portal: na stronie `Sites` kliknij nazwę środowiska, wybierz `Cache` w menu po lewej (w sekcji `Manage`) i wybierz `Clear all caches`.

`Clear All Caches` czyści również Edge Full Page Cache, gdy jest włączony.

#### Zalogowani użytkownicy i SSO

Gdy opcja SSO wtyczki jest włączona, każda strona zawiera ładunek SSO dla zalogowanego użytkownika WordPressa. Domyślne wykluczenia pamięci podręcznej WP Engine obejmują każde żądanie z plikiem cookie, którego nazwa zawiera `wordpress_` i ma ustawioną wartość, co obejmuje plik cookie `wordpress_logged_in_`, a WP Engine deklaruje, że [sesje zalogowanych użytkowników omijają pamięć podręczną stron](https://wpengine.com/support/cookies-and-php-sessions/). Strona zawierająca ładunek SSO jednego użytkownika nie jest więc serwowana innemu odwiedzającemu.

To samo wykluczenie dotyczy żądań REST API wtyczki ze strony konfiguracji, które są wysyłane z plikiem cookie logowania administratora.

#### Edge Full Page Cache i CDN

Edge Full Page Cache (EFPC) przechowuje HTML stron w sieci WP Engine dla domen korzystających z Global Edge Security lub Advanced Network. Dokumentacja WP Engine stwierdza, że EFPC nie respektuje niestandardowych wykluczeń plików cookie oraz że strony generujące spersonalizowaną zawartość w PHP, takie jak strony z wtyczek membership i LMS, mogą z nim działać niepoprawnie. Jeśli EFPC jest włączony dla domeny, a SSO FastComments jest aktywne, sprawdź, czy strony zalogowanych użytkowników nie są współdzielone: zaloguj się do WordPressa i otwórz wpis, a następnie otwórz ten sam wpis w prywatnym oknie przeglądarki. Widżet w prywatnym oknie nie może pokazywać Cię jako zalogowanego.

CDN WP Engine serwuje statyczne zasoby witryny. Skrypt FastComments i żądania API widżetu trafiają do serwerów FastComments, a nie do domeny witryny, więc CDN WP Engine ich nie buforuje.