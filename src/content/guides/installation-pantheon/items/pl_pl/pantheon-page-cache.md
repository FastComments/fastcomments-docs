Globalny CDN Pantheon buforuje całe strony. FastComments działa z nim bez reguł buforowania ani wykluczeń, zarówno na WordPressie, jak i Drupalu.

#### Anonimowi odwiedzający

Wtyczka WordPress i moduł Drupal wyświetlają element kontenera oraz skrypt ładowany z `cdn.fastcomments.com`, który wywołuje `FastCommentsUI`. Komentarze są ładowane w przeglądarce odwiedzającego, a nie renderowane do HTML. Konfiguracja widżetu na stronie jest taka sama dla każdego anonimowego odwiedzającego danej strony, więc zbuforowane strony są poprawne dla wszystkich anonimowych odwiedzających, a nowe komentarze pojawiają się bez czyszczenia pamięci podręcznej.

Moduł Drupal dodaje również kontekst pamięci podręcznej `user` oraz tag pamięci podręcznej `config:fastcomments.settings` do swojego wyjścia, dzięki czemu własny render cache Drupala różnicuje widżet per użytkownik i unieważnia go przy zapisie ustawień modułu.

#### Zalogowani użytkownicy i SSO

Po włączeniu SSO kod HTML strony zawiera payload SSO zalogowanego użytkownika. Globalny CDN nie buforuje żądań z plikiem cookie sesji. Lista wzorców cookie omijających cache w Pantheon obejmuje ([Dokumentacja Pantheon: Working with Cookies](https://docs.pantheon.io/cookies)):

- `S+ESS[a-z0-9]+`, co pasuje do cookie sesji `SESS` i `SSESS` Drupala.
- `wordpress[A-Za-z0-9_]*`, co pasuje do cookie `wordpress_logged_in_` WordPressa.

Żądania od zalogowanych użytkowników omijają pamięć podręczną, więc payload SSO nigdy nie jest zapisywany w zbuforowanej stronie ani serwowany innemu odwiedzającemu. Lista cookie jest ustawiana przez Pantheon dla całej platformy i nie można jej zmieniać per strona.

#### Czyszczenie pamięci podręcznej

Wyczyść pamięć podręczną środowiska po włączeniu, skonfigurowaniu lub usunięciu FastComments na nim:

- W Panelu Witryny otwórz środowisko i kliknij `Clear Caches`. To czyści pamięć podręczną środowiska oraz Globalny CDN.
- Za pomocą Terminus:

[inline-code-attrs-start title = 'Wyczyść pamięć podręczną środowiska Live'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus env:clear-cache <site>.live
[inline-code-end]

Podczas wdrażania na Live z panelu opcja `Clear Caches` czyści pamięć podręczną w ramach wdrożenia. Dostosowania widżetu wykonane w panelu FastComments nie wymagają czyszczenia pamięci podręcznej, ponieważ widżet ładuje je w przeglądarce.