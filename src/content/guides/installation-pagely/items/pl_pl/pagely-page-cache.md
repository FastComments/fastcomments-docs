PressCACHE to oparty na NGINX cache stron firmy Pagely. Widżet FastComments jest renderowany w przeglądarce odwiedzającego: zbuforowany HTML zawiera element `<div id="fastcomments-widget">` oraz skrypt ładowany z `cdn.fastcomments.com` (`cdn-eu.fastcomments.com` dla kont z UE). Dla odwiedzających niezalogowanych do WordPressa konfiguracja widżetu na stronie identyfikuje tylko wpis, więc ta sama zbuforowana strona może być serwowana wszystkim z nich. Nowe komentarze pojawiają się bez konieczności czyszczenia cache.

#### Czyszczenie Cache Po Aktywacji

Strony zbuforowane przed aktywacją wtyczki nadal zawierają poprzednią sekcję komentarzy motywu. PressCACHE [automatycznie czyści odpowiednie strony](https://support.pagely.com/hc/en-us/articles/212827958-What-Is-PressCACHE-and-How-Does-It-Work) gdy wpis jest modyfikowany lub publikowany, ale aktywacja wtyczki nie modyfikuje żadnego wpisu. Wyczyść wszystkie zbuforowane strony raz po zakończeniu konfiguracji FastComments, używając jednej z metod opisanych w [instrukcjach czyszczenia](https://support.pagely.com/hc/en-us/articles/200236950-How-Do-I-Purge-All-the-Cached-Pages-Assets-for-My-Site) firmy Pagely:

- Panel administracyjny WordPress: kliknij `Pagely`, następnie `App Dashboard`, i naciśnij `Purge All Caches + CDN`.
- Panel sterowania Atomic: kliknij `Apps` w menu po lewej, wybierz aplikację, kliknij ikonę CDN pod nazwą aplikacji, i kliknij `Purge Cache`. Data `Last Purged` aktualizuje się do bieżącego czasu.
- WP-CLI przez SSH, z katalogu głównego witryny ([Clearing Your WordPress Site's Cache with WP-CLI](https://support.pagely.com/hc/en-us/articles/360030638852-Clearing-Your-WordPress-Site-s-Cache-with-WP-CLI)):

[inline-code-attrs-start title = 'Czyszczenie cache stron i CDN Pagely'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wp pagely purge-nginx '*'
wp pagely purge-cdn
[inline-code-end]

#### Zalogowani Użytkownicy i SSO

Gdy opcja SSO wtyczki jest włączona, każda strona zawiera payload SSO dla zalogowanego użytkownika WordPressa. PressCACHE nie serwuje zbuforowanych stron odwiedzającym zalogowanym do WordPressa ([What Is PressCACHE and How Does It Work](https://support.pagely.com/hc/en-us/articles/212827958-What-Is-PressCACHE-and-How-Does-It-Work)), więc strona zawierająca payload SSO jednego użytkownika nie jest serwowana innemu odwiedzającemu.

Pagely może skonfigurować [niestandardowe klucze cache](https://support.pagely.com/hc/en-us/articles/26510177053339-Does-Pagely-Allow-Custom-Caching-Rules), w tym klucz serwujący zbuforowane strony zalogowanym użytkownikom. Nie używaj reguły buforującej strony dla zalogowanych użytkowników, gdy SSO FastComments jest włączone.

#### PressCDN

[PressCDN](https://support.pagely.com/hc/en-us/articles/360006614192-PressCDN) dostarcza statyczne zasoby witryny, takie jak CSS, JavaScript, obrazy i czcionki. Skrypt FastComments i żądania API widżetu trafiają do serwerów FastComments, a nie do domeny witryny, więc PressCDN ich nie buforuje.