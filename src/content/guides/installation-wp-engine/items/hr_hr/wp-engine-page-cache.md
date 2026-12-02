WP Engine prema zadanim postavkama predmemorira stranice 600 sekundi (10 minuta) ([Manage Server and Browser Caching](https://wpengine.com/support/cache/)). FastComments widget se renderira u pregledniku posjetitelja: predmemorirani HTML sadrži element `<div id="fastcomments-widget">` i skriptu koja se učitava s `cdn.fastcomments.com` (`cdn-eu.fastcomments.com` za EU račune). Za posjetitelje koji nisu prijavljeni u WordPress, konfiguracija widgeta na stranici identificira samo objavu, pa se ista predmemorirana stranica može poslužiti svima. Novi komentari se pojavljuju bez čišćenja predmemorije.

#### Čišćenje predmemorije nakon aktivacije

Stranice predmemorirane prije aktivacije dodatka i dalje sadrže prethodni odjeljak komentara teme dok njihov unos u predmemoriji ne istekne. Da biste ih odmah ažurirali, očistite predmemoriju jednom nakon završetka postavljanja FastComments, koristeći bilo koju od metoda iz [Manage Server and Browser Caching](https://wpengine.com/support/cache/):

- WordPress administracija: kliknite karticu `WP Engine` u glavnom izborniku, odaberite `Caching` i kliknite `Clear All Caches`.
- User Portal: na stranici `Sites` kliknite naziv okruženja, odaberite `Cache` u lijevom izborniku (pod `Manage`) i odaberite `Clear all caches`.

`Clear All Caches` također čisti Edge Full Page Cache kada je omogućen.

#### Prijavljeni korisnici i SSO

Kada je SSO opcija dodatka omogućena, svaka stranica sadrži SSO payload za WordPress korisnika koji je prijavljen. WP Engine-ova zadana isključenja iz predmemorije uključuju svaki zahtjev s kolačićem čiji naziv sadrži `wordpress_` i ima postavljenu vrijednost, što pokriva kolačić `wordpress_logged_in_`, a WP Engine navodi da [sesije prijavljenih korisnika zaobilaze predmemoriju stranica](https://wpengine.com/support/cookies-and-php-sessions/). Stranica koja sadrži SSO payload jednog korisnika stoga se ne poslužuje drugom posjetitelju.

Isto isključenje vrijedi i za REST API zahtjeve dodatka sa stranice za postavljanje, koji se šalju s kolačićem za prijavu administratora.

#### Edge Full Page Cache i CDN

Edge Full Page Cache (EFPC) predmemorira HTML stranica na WP Engine-ovoj mreži za domene na Global Edge Security ili Advanced Network. WP Engine-ova dokumentacija navodi da EFPC ne poštuje prilagođena isključenja kolačića te da stranice koje generiraju personalizirani sadržaj u PHP-u, poput stranica iz dodataka za članstvo i LMS, možda neće ispravno raditi s njim. Ako je EFPC omogućen za domenu i FastComments SSO je uključen, provjerite da se stranice za prijavljene korisnice ne dijele: prijavite se u WordPress i otvorite objavu, a zatim otvorite istu objavu u privatnom prozoru preglednika. Widget u privatnom prozoru ne smije vas prikazivati kao prijavljenog.

WP Engine CDN poslužuje statičke resurse stranice. FastComments skripta i API zahtjevi widgeta idu na FastComments poslužitelje, a ne na domenu stranice, pa ih WP Engine CDN ne predmemorira.