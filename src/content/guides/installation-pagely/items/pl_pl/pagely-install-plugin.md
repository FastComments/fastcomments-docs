W panelu administracyjnym WordPress przejdź do `Plugins > Add Plugin`, wyszukaj `FastComments`, kliknij `Install Now`, a następnie `Activate`. Wtyczkę można również pobrać z [wordpress.org](https://wordpress.org/plugins/fastcomments/) i wgrać przez `Plugins > Add Plugin > Upload Plugin`.

Po aktywacji kliknij `FastComments` w menu administracyjnym. Konfiguracja pyta, czy Twoje konto znajduje się w UE, łączy witrynę z kontem FastComments i może przesłać istniejące komentarze WordPress z witryny. Pozostaw stronę konfiguracji otwartą do zakończenia przesyłania. Każdy krok konfiguracji, a także moderacja, powiadomienia i SSO, są opisane w [przewodniku WordPress](/guide-installation-wordpress.html).

#### Zasady dotyczące wtyczek Pagely

FastComments nie znajduje się na [liście niedozwolonych wtyczek](https://support.pagely.com/hc/en-us/articles/201255990-Which-Plugins-and-Themes-Are-Allowed) Pagely.

Pagely [automatycznie aktualizuje wtyczki WordPress](https://support.pagely.com/hc/en-us/articles/200237360-How-Does-Pagely-Handle-WordPress-Core-Plugin-Updates), więc nowe wersje wtyczki FastComments są instalowane bez ręcznych aktualizacji.

#### Wymagania sieciowe

Cała komunikacja między wtyczką a FastComments to wychodzące połączenia HTTPS z serwera WordPress do `fastcomments.com` lub `eu.fastcomments.com` w przypadku kont w UE. Komentarze są synchronizowane z powrotem do WordPress poprzez odpytywanie FastComments przez serwer WordPress, więc FastComments nie otwiera połączeń przychodzących do witryny. Pagely wymaga zgłoszenia do wsparcia i wpisu na liście dozwolonych adresów IP w swoim WAF tylko w przypadku [połączeń przychodzących z zewnętrznych systemów](https://support.pagely.com/hc/en-us/articles/25637195445019-Does-Pagely-Support-Custom-Scripts-Using-API-Connections-to-Connect-to-Our-External-CRM), więc w przypadku FastComments nie jest potrzebne żadne zgłoszenie do wsparcia Pagely.