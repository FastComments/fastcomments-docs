Globalni CDN platforme Pantheon kešira cele stranice. FastComments radi s njim bez keš pravila ili izuzetaka, i na WordPressu i na Drupalu.

#### Anonimni posetioci

WordPress dodatak i Drupal modul ispisuju kontejner element i skriptu koja se učitava sa `cdn.fastcomments.com` i poziva `FastCommentsUI`. Komentari se učitavaju u pregledaču posetioca, a ne renderuju u HTML. Konfiguracija vidžeta na stranici je ista za sve anonimne posetioce stranice, tako da su keširane stranice ispravne za sve anonimne posetioce, a novi komentari se pojavljuju bez čišćenja keša.

Drupal modul takođe dodaje `user` keš kontekst i `config:fastcomments.settings` keš tag u svoj izlaz, tako da Drupalov sopstveni render keš varira vidžet po korisniku i poništava ga kada se podešavanja modula sačuvaju.

#### Prijavljeni korisnici i SSO

Kada je SSO omogućen, HTML stranice sadrži SSO payload prijavljenog korisnika. Globalni CDN ne kešira zahteve koji nose session cookie. Pantheonova lista keš-raskidajućih cookie šablona uključuje ([Pantheon Docs: Working with Cookies](https://docs.pantheon.io/cookies)):

- `S+ESS[a-z0-9]+`, koji odgovara Drupalovim `SESS` i `SSESS` session cookie-ima.
- `wordpress[A-Za-z0-9_]*`, koji odgovara WordPressovom `wordpress_logged_in_` cookie-u.

Zahtevi prijavljenih korisnika zaobilaze keš, tako da SSO payload nikada nije sačuvan u keširanoj stranici niti poslužen drugom posetiocu. Lista cookie-ja postavlja Pantheon za celu platformu i ne može se menjati po sajtu.

#### Čišćenje keša

Očistite keš okruženja nakon omogućavanja, konfigurisanja ili uklanjanja FastComments-a na njemu:

- U Site Dashboard-u, otvorite okruženje i kliknite `Clear Caches`. Ovo čisti keševe okruženja i Globalni CDN.
- Pomoću Terminus-a:

[inline-code-attrs-start title = 'Očistite keš Live okruženja'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus env:clear-cache <site>.live
[inline-code-end]

Prilikom deploy-a na Live sa dashboard-a, opcija `Clear Caches` čisti keš kao deo deploy-a. Prilagođavanja vidžeta napravljena u FastComments dashboard-u ne zahtevaju čišćenje keša, jer vidžet učitava te izmene u pregledaču.