PressCACHE je Pagely-jev keš stranica zasnovan na NGINX-u. FastComments vidžet se renderuje u pregledaču posetioca: keširani HTML sadrži element `<div id="fastcomments-widget">` i skriptu koja se učitava sa `cdn.fastcomments.com` (`cdn-eu.fastcomments.com` za EU naloge). Za posetioce koji nisu prijavljeni na WordPress, konfiguracija vidžeta na stranici identifikuje samo objavu, tako da se ista keširana stranica može servisirati svima. Novi komentari se pojavljuju bez čišćenja keša.

#### Čišćenje keša nakon aktivacije

Stranice keširane pre aktivacije dodatka i dalje sadrže prethodnu sekciju za komentare teme. PressCACHE [automatski čisti relevantne stranice](https://support.pagely.com/hc/en-us/articles/212827958-What-Is-PressCACHE-and-How-Does-It-Work) kada se objava izmeni ili objavi, ali aktivacija dodatka ne menja nijednu objavu. Očistite sve keširane stranice jednom nakon što se FastComments podešavanje završi, koristeći jedan od metoda iz Pagely-jevih [uputstava za čišćenje](https://support.pagely.com/hc/en-us/articles/200236950-How-Do-I-Purge-All-the-Cached-Pages-Assets-for-My-Site):

- WordPress admin: kliknite `Pagely`, zatim `App Dashboard`, i pritisnite `Purge All Caches + CDN`.
- Atomic kontrolna tabla: kliknite `Apps` u levom meniju, izaberite aplikaciju, kliknite na CDN ikonu ispod naziva aplikacije, i kliknite `Purge Cache`. Datum `Last Purged` se ažurira na trenutno vreme.
- WP-CLI preko SSH, iz početnog direktorijuma sajta ([Clearing Your WordPress Site's Cache with WP-CLI](https://support.pagely.com/hc/en-us/articles/360030638852-Clearing-Your-WordPress-Site-s-Cache-with-WP-CLI)):

[inline-code-attrs-start title = 'Očisti Pagely keš stranica i CDN'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wp pagely purge-nginx '*'
wp pagely purge-cdn
[inline-code-end]

#### Prijavljeni korisnici i SSO

Kada je SSO opcija dodatka omogućena, svaka stranica sadrži SSO payload za WordPress korisnika koji je prijavljen. PressCACHE ne servira keširane stranice posetiocima koji su prijavljeni na WordPress ([What Is PressCACHE and How Does It Work](https://support.pagely.com/hc/en-us/articles/212827958-What-Is-PressCACHE-and-How-Does-It-Work)), tako da stranica koja sadrži SSO payload jednog korisnika neće biti serviran drugom posetiocu.

Pagely može podesiti [prilagođene keš ključeve](https://support.pagely.com/hc/en-us/articles/26510177053339-Does-Pagely-Allow-Custom-Caching-Rules), uključujući ključ koji servira keširane stranice prijavljenim korisnicima. Ne koristite pravilo koje kešira stranice za prijavljene korisnike dok je FastComments SSO omogućen.

#### PressCDN

[PressCDN](https://support.pagely.com/hc/en-us/articles/360006614192-PressCDN) isporučuje statičke resurse sajta, kao što su CSS, JavaScript, slike i fontovi. FastComments skripta i API zahtevi vidžeta idu na FastComments servere, a ne na domen sajta, tako da PressCDN ne kešira te zahteve.