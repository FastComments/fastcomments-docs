Aplikacja WordPress VIP ma jedno środowisko produkcyjne i może mieć środowiska nieprodukcyjne. Każde nowe środowisko ma domenę pomocniczą, subdomenę `go-vip.net` lub `go-vip.co`. Środowisko nieprodukcyjne może zachować swoją domenę pomocniczą lub użyć domeny niestandardowej. Środowisko produkcyjne musi mieć domenę niestandardową, aby zostało uruchomione ([Convenience domain](https://docs.wpvip.com/domains/convenience-domains/)).

#### Synchronizacja danych

Synchronizacja danych kopiuje pełną bazę danych jednego środowiska do drugiego i zastępuje domeny środowiska źródłowego domenami środowiska docelowego ([Data sync between environments](https://docs.wpvip.com/databases/data-sync-between-environments/)). Baza danych zawiera ustawienia wtyczki FastComments oraz token łączący wtyczkę z Twoim kontem FastComments. Środowisko zsynchronizowane z produkcji ładuje te same wątki komentarzy co produkcja, ponieważ wtyczka identyfikuje każdy wątek po identyfikatorze wpisu WordPress.

Od wersji 3.20.0 wtyczka wykrywa, że witryna działa pod innym adresem niż ten, z którym była połączona. To wykrywanie nie jest zależne od zamiany domen. Wtyczka zatrzymuje synchronizację komentarzy i użytkowników w tym środowisku oraz wyświetla powiadomienie w panelu administracyjnym WordPress z trzema opcjami:

- `This is a copy`: synchronizacja pozostaje wyłączona, a komentarze są tylko do odczytu w tym środowisku. Użyj tej opcji dla środowisk nieprodukcyjnych.
- `The site moved`: połączenie przenosi się na ten adres i synchronizacja jest tutaj wznawiana. Witryna pod starym adresem przestaje się synchronizować.
- `This is a new site`: witryna jest odłączana od FastComments i konfiguracja zaczyna się od nowa. Komentarze w WordPressie są zachowywane.

Zanim zostanie dokonany wybór, komentarze są tylko do odczytu w środowiskach nieprodukcyjnych. `wp_get_environment_type()` zwraca tam `development`, `staging` lub `local`, a wtyczka ustawia komentarze jako tylko do odczytu przy zmienionym adresie w każdym typie środowiska innym niż `production`.

Wybór jest zapisywany w bazie danych środowiska. Kolejna synchronizacja danych z produkcji go nadpisze, a powiadomienie pojawi się ponownie.

#### Utrzymywanie środowisk nieprodukcyjnych w trybie tylko do odczytu

Aby wstrzymać FastComments we wszystkich środowiskach nieprodukcyjnych bez dokonywania wyboru po każdej synchronizacji danych, zdefiniuj `FASTCOMMENTS_SAFE_MODE` w `/vip-config/vip-config.php`:

[inline-code-attrs-start title = '/vip-config/vip-config.php'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
if ( defined( 'VIP_GO_APP_ENVIRONMENT' ) && 'production' !== VIP_GO_APP_ENVIRONMENT ) {
    define( 'FASTCOMMENTS_SAFE_MODE', true );
}
[inline-code-end]

Przy tej stałej ustawionej na `true` synchronizacja jest wyłączona, istniejące komentarze są wyświetlane jako tylko do odczytu, a powiadomienie nie jest potrzebne. Konfiguracji FastComments nie można ukończyć w środowisku, w którym stała ma wartość `true`.

#### Testowanie publikowania w środowisku nieprodukcyjnym

Aby testować publikowanie komentarzy, pozostaw `FASTCOMMENTS_SAFE_MODE` niezdefiniowane w tym środowisku. Jeśli jego baza danych została skopiowana z połączonego środowiska produkcyjnego, wybierz `This is a new site`. Następnie uruchom konfigurację i połącz środowisko z osobnym kontem FastComments, aby komentarze testowe nie trafiały do produkcyjnych wątków komentarzy.

#### Uruchamianie witryny

Ustawienie domeny niestandardowej jako domeny głównej w VIP Dashboard zastępuje domenę pomocniczą w bazie danych. Jeśli wtyczka była połączona, gdy środowisko produkcyjne używało swojej domeny pomocniczej, jest to zmiana adresu. Odwiedzający mogą nadal publikować komentarze w środowisku produkcyjnym, ale synchronizacja jest wstrzymana. Wybierz `The site moved` w panelu administracyjnym WordPress, aby ją wznowić.