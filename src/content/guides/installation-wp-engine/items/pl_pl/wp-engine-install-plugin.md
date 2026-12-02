W panelu administracyjnym WordPress przejdź do `Plugins > Add Plugin`, wyszukaj `FastComments`, kliknij `Install Now`, a następnie `Activate`. Wtyczkę można również pobrać z [wordpress.org](https://wordpress.org/plugins/fastcomments/) i wgrać przez `Plugins > Add Plugin > Upload Plugin`.

Po aktywacji kliknij `FastComments` w menu administracyjnym. Konfiguracja pyta, czy Twoje konto znajduje się w UE, łączy witrynę z kontem FastComments i może przesłać istniejące komentarze WordPress z witryny. Pozostaw stronę konfiguracji otwartą do zakończenia przesyłania. Każdy krok konfiguracji, a także moderacja, powiadomienia i SSO, są opisane w [przewodniku WordPress](/guide-installation-wordpress.html).

#### Zasady dotyczące wtyczek WP Engine

FastComments nie znajduje się na [liście niedozwolonych wtyczek](https://wpengine.com/support/disallowed-plugins/) WP Engine. WP Engine stwierdza, że lista ta jest jedynym źródłem prawdy dotyczącym niedozwolonych wtyczek.

#### Wymagania sieciowe

Cała komunikacja między wtyczką a FastComments to wychodzące połączenia HTTPS z serwera WordPress do `fastcomments.com` lub `eu.fastcomments.com` w przypadku kont w UE. Komentarze są synchronizowane z powrotem do WordPressa poprzez odpytywanie FastComments przez serwer WordPress, więc FastComments nie otwiera połączeń przychodzących do witryny.

Strona konfiguracji wtyczki wywołuje trasy REST API dostępne tylko dla administratorów w witrynie pod `/wp-json/fastcomments/v1/api/`, żądane jako `/index.php?rest_route=/fastcomments/v1/api/...`. Trasy te akceptują wyłącznie żądania od zalogowanych administratorów.