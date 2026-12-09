Widżet FastComments ładuje się tylko na domenach wymienionych na [stronie konfiguracji domen](https://fastcomments.com/auth/my-account/configure-domains) Twojego konta. Dodaj każdą domenę, na której otwierana jest witryna.

#### Domeny środowisk

Witryna WP Engine może mieć środowiska Production, Staging i Development. Każde środowisko ma domyślną domenę w formacie `environmentname.wpenginepowered.com` ([Zarządzanie witrynami i środowiskami](https://wpengine.com/support/environments/)). Dodaj następujące elementy na stronie konfiguracji domen:

- Domeny niestandardowe środowiska produkcyjnego, takie jak `example.com` i `www.example.com`.
- Domenę `environmentname.wpenginepowered.com` każdego środowiska staging lub development, w którym wtyczka jest aktywna.
- Domenę `environmentname.wpenginepowered.com` środowiska produkcyjnego, jeśli witryna jest otwierana pod tą domeną przed skierowaniem do niej domeny niestandardowej.

#### Kopiowanie środowisk

Kopia utworzona za pomocą `Push to` lub `Pull from` w User Portal zawiera bazę danych, gdy wybierzesz `Full` lub `Custom` z zaznaczonymi tabelami bazy danych ([Kopiowanie środowiska](https://wpengine.com/support/copy-site/)). Baza danych zawiera ustawienia wtyczki FastComments oraz token łączący wtyczkę z Twoim kontem FastComments. Środowisko staging skopiowane z produkcji ładuje te same wątki komentarzy co produkcja, ponieważ wtyczka identyfikuje każdy wątek po identyfikatorze wpisu WordPress.

Od wersji 3.20.0 wtyczka wykrywa, że witryna działa pod innym adresem niż ten, z którym była połączona. Przestaje synchronizować komentarze i użytkowników w tym środowisku i wyświetla powiadomienie w panelu administracyjnym WordPress z trzema opcjami:

- `This is a copy`: synchronizacja pozostaje wyłączona, a komentarze są tylko do odczytu w tym środowisku. Użyj tego dla środowisk staging i development.
- `The site moved`: połączenie przenosi się na ten adres, a synchronizacja jest tutaj wznawiana. Witryna pod starym adresem przestaje się synchronizować.
- `This is a new site`: witryna jest odłączana od FastComments, a konfiguracja zaczyna się od nowa. Komentarze w WordPressie są zachowywane.

Dopóki administrator nie dokona wyboru, odwiedzający kopię mogą nadal publikować komentarze, a te komentarze pojawiają się na stronie produkcyjnej. Wyjątkiem jest środowisko, w którym WordPress zgłasza typ środowiska inny niż `production`. Komentarze są tam tylko do odczytu przed dokonaniem wyboru. Wybierz `This is a copy` po pierwszym skopiowaniu produkcji do środowiska.

Zmiana adresu WordPress środowiska produkcyjnego z domeny `environmentname.wpenginepowered.com` na domenę niestandardową po połączeniu wtyczki również jest zmianą adresu. Komentarze działają nadal na środowisku produkcyjnym w międzyczasie. Wybierz `The site moved`, aby wznowić synchronizację.

Aby utrzymać środowisko wstrzymane niezależnie od jego adresu, dodaj `define('FASTCOMMENTS_SAFE_MODE', true);` do jego `wp-config.php`. Synchronizacja pozostaje wyłączona, a komentarze są tylko do odczytu, dopóki ta linia nie zostanie usunięta.

Konfiguracje WP Engine, takie jak wykluczenia z pamięci podręcznej, nie są kopiowane między środowiskami. Sprawdź przełącznik `Alternate cron` w każdym środowisku osobno.