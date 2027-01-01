Cache strony WordPress VIP przechowuje odpowiedzi `200` przez 30 minut domyślnie ([Default page cache responses](https://docs.wpvip.com/caching/page-cache/default-responses/)). Widżet FastComments jest renderowany w przeglądarce odwiedzającego: zbuforowany HTML zawiera element `<div id="fastcomments-widget">` oraz skrypt ładowany z `cdn.fastcomments.com` (`cdn-eu.fastcomments.com` dla kont EU). Dla odwiedzających, którzy nie są zalogowani do WordPress, konfiguracja widżetu na stronie identyfikuje tylko wpis, więc ta sama zbuforowana strona może być serwowana wszystkim z nich. Nowe komentarze pojawiają się bez czyszczenia cache.

#### Zalogowani użytkownicy i SSO

Gdy opcja SSO wtyczki jest włączona, każda strona zawiera payload SSO dla zalogowanego użytkownika WordPress. Żądania zalogowanych użytkowników WordPress omijają cache strony, więc strona zawierająca payload SSO jednego użytkownika nie jest serwowana innemu odwiedzającemu.

Ta sama zasada dotyczy strony konfiguracji wtyczki oraz jej żądań REST API, które są wysyłane z cookie logowania administratora.

#### Czyszczenie cache po konfiguracji

Strony zbuforowane przed ukończeniem konfiguracji FastComments zawierają poprzednią sekcję komentarzy motywu, dopóki ich wpis w cache nie wygaśnie. Aby zaktualizować konkretne strony natychmiast, użyj jednego z [narzędzi do czyszczenia cache strony](https://docs.wpvip.com/how-tos/flush-the-page-cache/):

- Pasek narzędzi administratora WordPress: otwórz wpis będąc zalogowanym i kliknij `Purge Page Cache`.
- Panel administratora WordPress: przejdź do `VIP > Purge Cache`, wybierz `Purge a specific URL` i wprowadź pełny adres URL.
- VIP Dashboard: wybierz środowisko, przejdź do `Performance > Cache`, wprowadź do 4 000 adresów URL, po jednym w wierszu, i wybierz `Purge`.
- VIP-CLI: przekaż adresy URL do `cache purge-url`:

[inline-code-attrs-start title = 'Czyszczenie wpisów za pomocą VIP-CLI'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
vip @<app>.<env> cache purge-url https://example.com/first-post/ https://example.com/second-post/
[inline-code-end]

`VIP > Purge Cache` ma również opcję czyszczenia cache całej witryny. WordPress VIP ostrzega, że pełne czyszczenie może spowodować tymczasową niestabilność i problemy z wydajnością. Zbuforowane strony są aktualizowane w ciągu 30 minut bez niego.