WP Engine kešira stranice podrazumevano 600 sekundi (10 minuta) ([Manage Server and Browser Caching](https://wpengine.com/support/cache/)). FastComments vidžet se renderuje u pregledaču posetioca: keširani HTML sadrži element `<div id="fastcomments-widget">` i skriptu koja se učitava sa `cdn.fastcomments.com` (`cdn-eu.fastcomments.com` za EU naloge). Za posetioce koji nisu prijavljeni na WordPress, konfiguracija vidžeta na stranici identifikuje samo objavu, tako da ista keširana stranica može biti servirana svima. Novi komentari se pojavljuju bez čišćenja keša.

#### Čišćenje keša nakon aktivacije

Stranice keširane pre aktivacije dodatka i dalje sadrže prethodnu sekciju komentara teme dok im keš ne istekne. Da biste ih odmah ažurirali, očistite keš jednom nakon što se FastComments podešavanje završi, koristeći bilo koji metod iz [Manage Server and Browser Caching](https://wpengine.com/support/cache/):

- WordPress admin: kliknite na `WP Engine` tab u glavnom meniju, izaberite `Caching`, i kliknite `Clear All Caches`.
- User Portal: na stranici `Sites`, kliknite na naziv okruženja, izaberite `Cache` u levom meniju (pod `Manage`), i odaberite `Clear all caches`.

`Clear All Caches` takođe briše Edge Full Page Cache kada je omogućen.

#### Prijavljeni korisnici i SSO

Kada je SSO opcija dodatka omogućena, svaka stranica sadrži SSO payload za WordPress korisnika koji je prijavljen. Podrazumevane WP Engine isključenja iz keša uključuju svaki zahtev sa kolačićem čiji naziv sadrži `wordpress_` i ima postavljenu vrednost, što pokriva kolačić `wordpress_logged_in_`, a WP Engine navodi da [sesije prijavljenih korisnika zaobilaze keš stranica](https://wpengine.com/support/cookies-and-php-sessions/). Stranica koja sadrži SSO payload jednog korisnika se stoga ne servira drugom posetiocu.

Isto isključenje važi i za REST API zahteve dodatka sa stranice za podešavanje, koji se šalju sa kolačićem za prijavu administratora.

#### Edge Full Page Cache i CDN

Edge Full Page Cache (EFPC) kešira HTML stranica na WP Engine mreži za domene na Global Edge Security ili Advanced Network. WP Engine dokumentacija navodi da EFPC ne poštuje prilagođena isključenja kolačića, i da stranice koje generišu personalizovani sadržaj u PHP-u, poput stranica iz membership i LMS dodataka, možda ne rade ispravno s njim. Ako je EFPC omogućen za domen i FastComments SSO je uključen, proverite da se stranice za prijavljene korisnike ne dele: prijavite se na WordPress i otvorite objavu, zatim otvorite istu objavu u privatnom prozoru pregledača. Vidžet u privatnom prozoru ne sme prikazivati da ste prijavljeni.

WP Engine CDN servira statičke resurse sajta. FastComments skripta i API zahtevi vidžeta idu na FastComments servere, a ne na domen sajta, tako da ih WP Engine CDN ne kešira.