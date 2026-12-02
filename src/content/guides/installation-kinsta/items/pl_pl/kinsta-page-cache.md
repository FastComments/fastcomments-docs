Kinsta cache'uje całe strony na poziomie serwera, a przy włączonym Edge Caching również w sieci Cloudflare. FastComments współpracuje z oboma cache'ami bez wykluczeń ani reguł cache.

#### Anonimowi odwiedzający

Wtyczka generuje element `<div id="fastcomments-widget">` oraz skrypt ładowany z `cdn.fastcomments.com`, który wywołuje `FastCommentsUI`. Komentarze są ładowane w przeglądarce odwiedzającego, a nie renderowane w HTML. Dla odwiedzających niezalogowanych do WordPressa konfiguracja widżetu na stronie identyfikuje tylko wpis, więc ta sama zcache'owana strona może być serwowana wszystkim z nich. Nowe komentarze pojawiają się bez czyszczenia cache.

#### Zalogowani użytkownicy i SSO

Gdy SSO jest włączone we wtyczce, HTML strony zawiera payload SSO zalogowanego użytkownika WordPressa. Kinsta nie serwuje zcache'owanych stron zalogowanym użytkownikom:

- Cache serwera Kinsta wykrywa ciasteczka zalogowania WordPressa i omija cache dla tych żądań ([Kinsta: WordPress cookies and PHP sessions](https://kinsta.com/blog/wordpress-cookies-php-sessions/)).
- Edge Caching omija cache wszędzie tam, gdzie użytkownik jest zalogowany ([Kinsta Docs: Edge Caching](https://kinsta.com/docs/wordpress-hosting/caching/edge-caching/)).

Payload SSO użytkownika nie jest więc nigdy przechowywany w zcache'owanej stronie ani serwowany innemu odwiedzającemu. Konfiguracja SSO jest opisana w [przewodniku WordPress](/guide-installation-wordpress.html).

#### Czyszczenie cache

Wyczyść cache po zainstalowaniu, skonfigurowaniu lub usunięciu wtyczki, aby zcache'owane strony odzwierciedliły zmianę. Zcache'owane strony wygasają domyślnie po 24 godzinach.

- W MyKinsta przejdź do `Sites > sitename > Caching > Server Caching` i kliknij `Clear cache`. Jeśli Edge Caching jest włączony, wyczyść go również w sekcji `Caching > Edge Caching`, co czyści tylko cache na krawędzi sieci.
- W panelu WordPressa kliknij `Clear Caches` na pasku narzędzi administratora lub użyj strony `Kinsta Cache` w lewej nawigacji. Oba są dostarczane przez wtyczkę MU Kinsta, którą Kinsta instaluje na swoich stronach.
- Za pomocą WP-CLI przez SSH uruchom `wp kinsta cache purge --all`.

Dostosowania widżetu wykonane w panelu FastComments nie wymagają czyszczenia cache, ponieważ widżet ładuje je w przeglądarce.