PressCACHE je Pagelyjeva predmemorija stranica temeljena na NGINX-u. FastComments widget se renderira u pregledniku posjetitelja: predmemorirani HTML sadrži element `<div id="fastcomments-widget">` i skriptu koja se učitava s `cdn.fastcomments.com` (`cdn-eu.fastcomments.com` za EU račune). Za posjetitelje koji nisu prijavljeni u WordPress, konfiguracija widgeta na stranici identificira samo objavu, pa se ista predmemorirana stranica može poslužiti svima njima. Novi komentari se pojavljuju bez čišćenja predmemorije.

#### Čišćenje predmemorije nakon aktivacije

Stranice predmemorirane prije aktivacije dodatka još uvijek sadrže prethodnu sekciju komentara teme. PressCACHE [automatski čisti relevantne stranice](https://support.pagely.com/hc/en-us/articles/212827958-What-Is-PressCACHE-and-How-Does-It-Work) kada se objava izmijeni ili objavi, ali aktivacija dodatka ne mijenja nijednu objavu. Očistite sve predmemorirane stranice jednom nakon završetka postavljanja FastComments, koristeći jednu od metoda u Pagelyjevim [uputama za čišćenje](https://support.pagely.com/hc/en-us/articles/200236950-How-Do-I-Purge-All-the-Cached-Pages-Assets-for-My-Site):

- WordPress admin: kliknite `Pagely`, zatim `App Dashboard`, i pritisnite `Purge All Caches + CDN`.
- Atomic upravljačka ploča: kliknite `Apps` u lijevom izborniku, odaberite aplikaciju, kliknite CDN ikonu ispod naziva aplikacije, i kliknite `Purge Cache`. Datum `Last Purged` ažurira se na trenutno vrijeme.
- WP-CLI preko SSH-a, iz početnog direktorija stranice ([Clearing Your WordPress Site's Cache with WP-CLI](https://support.pagely.com/hc/en-us/articles/360030638852-Clearing-Your-WordPress-Site-s-Cache-with-WP-CLI)):

[inline-code-attrs-start title = 'Očisti Pagely predmemoriju stranica i CDN'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wp pagely purge-nginx '*'
wp pagely purge-cdn
[inline-code-end]

#### Prijavljeni korisnici i SSO

Kada je SSO opcija dodatka omogućena, svaka stranica uključuje SSO payload za WordPress korisnika koji je prijavljen. PressCACHE ne poslužuje predmemorirane stranice posjetiteljima koji su prijavljeni u WordPress ([What Is PressCACHE and How Does It Work](https://support.pagely.com/hc/en-us/articles/212827958-What-Is-PressCACHE-and-How-Does-It-Work)), pa stranica koja sadrži SSO payload jednog korisnika neće biti poslužena drugom posjetitelju.

Pagely može postaviti [prilagođene ključeve predmemorije](https://support.pagely.com/hc/en-us/articles/26510177053339-Does-Pagely-Allow-Custom-Caching-Rules), uključujući ključ koji poslužuje predmemorirane stranice prijavljenim korisnicima. Ne koristite pravilo koje predmemorira stranice za prijavljene korisnike dok je FastComments SSO omogućen.

#### PressCDN

[PressCDN](https://support.pagely.com/hc/en-us/articles/360006614192-PressCDN) isporučuje statičke resurse stranice, kao što su CSS, JavaScript, slike i fontovi. FastComments skripta i API zahtjevi widgeta idu na FastComments poslužitelje, a ne na domenu stranice, pa PressCDN ne predmemorira te resurse.