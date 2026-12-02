Kinsta kešira cijele stranice na razini poslužitelja, a kada je Edge Caching omogućen, i na Cloudflare-ovoj mreži. FastComments radi s oba keša bez izuzetaka ili pravila keširanja.

#### Anonimni posjetitelji

Plugin ispisuje element `<div id="fastcomments-widget">` i skriptu koja se učitava s `cdn.fastcomments.com` i poziva `FastCommentsUI`. Komentari se učitavaju u pregledniku posjetitelja, a ne renderiraju u HTML. Za posjetitelje koji nisu prijavljeni u WordPress, konfiguracija widgeta na stranici identificira samo objavu, tako da se ista keširana stranica može poslužiti svima. Novi komentari se pojavljuju bez čišćenja keša.

#### Prijavljeni korisnici i SSO

Kada je SSO omogućen u pluginu, HTML stranice sadrži SSO payload prijavljenog WordPress korisnika. Kinsta ne poslužuje keširane stranice prijavljenim korisnicima:

- Kinsta-ov keš poslužitelja prepoznaje WordPress kolačiće prijave i zaobilazi keš za te zahtjeve ([Kinsta: WordPress kolačići i PHP sesije](https://kinsta.com/blog/wordpress-cookies-php-sessions/)).
- Edge Caching zaobilazi keš gdje god je korisnik prijavljen ([Kinsta Docs: Edge Caching](https://kinsta.com/docs/wordpress-hosting/caching/edge-caching/)).

SSO payload korisnika se stoga nikada ne pohranjuje u keširanu stranicu niti poslužuje drugom posjetitelju. Postavljanje SSO-a opisano je u [WordPress vodiču](/guide-installation-wordpress.html).

#### Čišćenje keša

Očistite keš nakon instalacije, konfiguracije ili uklanjanja plugina, kako bi keširane stranice preuzele promjenu. Keširane stranice istječu nakon 24 sata prema zadanim postavkama.

- U MyKinsta, idite na `Sites > sitename > Caching > Server Caching` i kliknite `Clear cache`. Ako je Edge Caching omogućen, očistite ga i pod `Caching > Edge Caching`, što čisti samo edge keš.
- U WordPress nadzornoj ploči kliknite `Clear Caches` u administracijskoj alatnoj traci ili koristite stranicu `Kinsta Cache` u lijevoj navigaciji. Oboje pruža Kinsta MU plugin, koji Kinsta instalira na svojim stranicama.
- Putem WP-CLI-a preko SSH-a, pokrenite `wp kinsta cache purge --all`.

Prilagodbe widgeta napravljene u FastComments nadzornoj ploči ne zahtijevaju čišćenje keša, jer widget učitava te prilagodbe u pregledniku.