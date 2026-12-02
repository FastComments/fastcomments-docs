Kinsta kešira cele stranice na nivou servera i, kada je Edge Caching omogućen, na Cloudflare mreži. FastComments radi sa oba keša bez izuzetaka ili keš pravila.

#### Anonimni posetioci

Plugin ispisuje `<div id="fastcomments-widget">` element i skriptu koja se učitava sa `cdn.fastcomments.com` i poziva `FastCommentsUI`. Komentari se učitavaju u pregledaču posetioca, a ne renderuju u HTML. Za posetioce koji nisu prijavljeni na WordPress, konfiguracija vidžeta na stranici identifikuje samo članak, tako da ista keširana stranica može biti servisirana svima. Novi komentari se pojavljuju bez čišćenja keša.

#### Prijavljeni korisnici i SSO

Kada je SSO omogućen u pluginu, HTML stranice sadrži SSO payload prijavljenog WordPress korisnika. Kinsta ne servira keširane stranice prijavljenim korisnicima:

- Kinsta-ov keš servera detektuje WordPress kolačiće prijave i zaobilazi keš za te zahteve ([Kinsta: WordPress cookies and PHP sessions](https://kinsta.com/blog/wordpress-cookies-php-sessions/)).
- Edge Caching zaobilazi keš kad god je korisnik prijavljen ([Kinsta Docs: Edge Caching](https://kinsta.com/docs/wordpress-hosting/caching/edge-caching/)).

SSO payload korisnika se stoga nikada ne čuva u keširanoj stranici niti se servira drugom posetiocu. Podešavanje SSO-a je opisano u [WordPress vodiču](/guide-installation-wordpress.html).

#### Čišćenje keša

Očistite keš nakon instalacije, konfiguracije ili uklanjanja plugina, kako bi keširane stranice preuzele izmene. Keširane stranice ističu nakon 24 sata po podrazumevanim podešavanjima.

- U MyKinsta, idite na `Sites > sitename > Caching > Server Caching` i kliknite `Clear cache`. Ako je Edge Caching omogućen, očistite ga i pod `Caching > Edge Caching`, što čisti samo edge keš.
- U WordPress kontrolnoj tabli, kliknite `Clear Caches` u admin traci, ili koristite stranicu `Kinsta Cache` u levoj navigaciji. Oba obezbeđuje Kinsta MU plugin, koji Kinsta instalira na svojim sajtovima.
- Preko WP-CLI-a preko SSH-a, pokrenite `wp kinsta cache purge --all`.

Prilagođavanja vidžeta napravljena u FastComments kontrolnoj tabli ne zahtevaju čišćenje keša, jer vidžet učitava ista u pregledaču.