Uruchom konfigurację na środowisku produkcyjnym, ponieważ jego baza danych zawiera aktualne komentarze witryny.

W panelu administracyjnym WordPress kliknij `FastComments` w menu. Konfiguracja wymaga użytkownika z uprawnieniem `manage_options`, na przykład administratora. Zapyta, czy Twoje konto znajduje się w UE, połączy witrynę z kontem FastComments i może przesłać istniejące komentarze WordPress witryny. Pozostaw stronę konfiguracji otwartą do zakończenia przesyłania. Każdy krok konfiguracji jest opisany w [przewodniku WordPress](/guide-installation-wordpress.html).

Jeśli witryna nie została jeszcze uruchomiona, ustaw jej domenę niestandardową jako domenę główną przed uruchomieniem konfiguracji. Wtyczka zapisuje adres witryny w momencie połączenia, a późniejsza zmiana adresu wstrzymuje synchronizację do czasu potwierdzenia przez administratora. Zobacz [Środowiska i synchronizacja danych](#wordpress-vip-environments).

#### Natywne komentarze WordPress

Po zakończeniu konfiguracji widżet FastComments jest wyświetlany w miejscu sekcji komentarzy motywu. Żądania do `wp-comments-post.php` oraz tworzenie komentarzy przez WordPress REST API są odrzucane odpowiedzią `403`. Komentarze są moderowane w FastComments, a pozycja `Comments` w menu administracyjnym WordPress jest zastępowana przez `FastComments`.

Wtyczki antyspamowe filtrujące natywny formularz komentarzy WordPress, takie jak Akismet, nie sprawdzają komentarzy publikowanych przez FastComments. FastComments posiada własne [wykrywanie spamu](/guide-moderation.html#spam-detection).

Wpis z wyłączoną opcją `Allow comments` w WordPress wyświetla swoje istniejące komentarze jako tylko do odczytu, jeśli motyw generuje szablon komentarzy dla tego wpisu.