Widżet FastComments ładuje się tylko na domenach wymienionych na [stronie konfiguracji domen](https://fastcomments.com/auth/my-account/configure-domains) Twojego konta. Dodaj każdą domenę, na której otwierana jest witryna, w tym nazwy hostów produkcyjne, stagingowe i podglądowe.

#### Adresy URL podglądu

Aplikacja bez domeny głównej jest serwowana na subdomenie `*.pressdns.com` w trybie podglądu, a wszystkie buforowanie jest wyłączone na adresach URL podglądu ([Understanding Preview Mode](https://support.pagely.com/hc/en-us/articles/360034968292-Understanding-Preview-Mode)). Aby przetestować FastComments na adresie URL podglądu, dodaj tę nazwę hosta na stronie konfiguracji domen.

#### Witryny stagingowe

Witryna stagingowa Pagely to osobna aplikacja z własną domeną główną, zazwyczaj subdomeną taką jak `staging.example.com` ([Creating a Staging Environment](https://support.pagely.com/hc/en-us/articles/115001622571-Creating-a-Staging-Environment)). Dodaj domenę stagingową na stronie konfiguracji domen.

[Pagely Sync](https://support.pagely.com/hc/en-us/articles/203115924-Cloning-WordPress-Sites-with-Pagely-Sync) kopiuje zarówno pliki, jak i bazę danych, więc witryna stagingowa sklonowana z produkcji zachowuje ustawienia wtyczki FastComments oraz token łączący wtyczkę z Twoim kontem FastComments. Witryna stagingowa ładuje te same wątki komentarzy co produkcja, ponieważ wtyczka identyfikuje każdy wątek po identyfikatorze wpisu WordPress.

Od wersji 3.20.0 wtyczka wykrywa, że witryna działa pod innym adresem niż ten, z którym była połączona. Przestaje synchronizować komentarze i użytkowników na tej witrynie oraz wyświetla powiadomienie w panelu administracyjnym WordPress z trzema opcjami:

- `This is a copy`: synchronizacja pozostaje wyłączona, a komentarze są tylko do odczytu na tej witrynie. Użyj tej opcji dla witryny stagingowej.
- `The site moved`: połączenie przenosi się na ten adres, a synchronizacja jest tutaj wznawiana. Witryna pod starym adresem przestaje się synchronizować.
- `This is a new site`: witryna zostaje odłączona od FastComments, a konfiguracja zaczyna się od nowa. Komentarze w WordPressie są zachowywane.

Dopóki administrator nie dokona wyboru, odwiedzający witrynę stagingową mogą nadal dodawać komentarze, a te komentarze pojawiają się na stronie produkcyjnej. Wyjątkiem jest witryna, w której WordPress zgłasza typ środowiska inny niż `production`. Komentarze są tam tylko do odczytu do momentu dokonania wyboru. Wybieraj `This is a copy` po każdym klonowaniu na nowy adres stagingowy.

Aby utrzymać witrynę wstrzymaną niezależnie od jej adresu, dodaj `define('FASTCOMMENTS_SAFE_MODE', true);` do jej pliku `wp-config.php`. Synchronizacja pozostaje wyłączona, a komentarze są tylko do odczytu, dopóki ta linia nie zostanie usunięta.

#### Aliasy domen

Jeśli witryna odpowiada na dodatkowych domenach dodanych w Atomic w zakładce `Domains` aplikacji ([Adding Domain Aliases in Atomic](https://support.pagely.com/hc/en-us/articles/200237610-Adding-Domain-Aliases-in-Atomic)), takich jak `www.example.com`, dodaj każdy alias również na stronie konfiguracji domen.