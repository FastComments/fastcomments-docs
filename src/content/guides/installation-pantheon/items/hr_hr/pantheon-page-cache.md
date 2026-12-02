Pantheonov Global CDN predmemorira cijele stranice. FastComments radi s njim bez pravila ili izuzetaka predmemorije, i na WordPressu i na Drupalu.

#### Anonimni posjetitelji

WordPress dodatak i Drupal modul ispisuju spremnik (container) element i skriptu koja se učitava s `cdn.fastcomments.com` i poziva `FastCommentsUI`. Komentari se učitavaju u pregledniku posjetitelja, a ne renderiraju u HTML. Konfiguracija widgeta na stranici ista je za svakog anonimnog posjetitelja stranice, pa su predmemorirane stranice ispravne za sve anonimne posjetitelje, a novi komentari se pojavljuju bez čišćenja predmemorije.

Drupal modul također dodaje `user` cache context i `config:fastcomments.settings` cache tag u svoj izlaz, pa Drupalov vlastiti render cache varira widget po korisniku i poništava ga prilikom spremanja postavki modula.

#### Prijavljeni korisnici i SSO

Kada je SSO omogućen, HTML stranice sadrži SSO payload prijavljenog korisnika. Global CDN ne predmemorira zahtjeve koji nose session cookie. Pantheonov popis obrazaca kolačića koji poništavaju predmemoriju uključuje ([Pantheon Docs: Working with Cookies](https://docs.pantheon.io/cookies)):

- `S+ESS[a-z0-9]+`, koji odgovara Drupalovim `SESS` i `SSESS` session kolačićima.
- `wordpress[A-Za-z0-9_]*`, koji odgovara WordPressovom `wordpress_logged_in_` kolačiću.

Zahtjevi prijavljenih korisnika zaobilaze predmemoriju, pa SSO payload nikada nije pohranjen u predmemoriranoj stranici niti poslužen drugom posjetitelju. Popis kolačića postavlja Pantheon za cijelu platformu i ne može se mijenjati po stranici.

#### Čišćenje predmemorije

Očistite predmemoriju okruženja nakon omogućavanja, konfiguriranja ili uklanjanja FastCommentsa na njemu:

- U Site Dashboardu otvorite okruženje i kliknite `Clear Caches`. Ovo čisti predmemorije okruženja i Global CDN-a.
- Putem Terminus-a:

[inline-code-attrs-start title = 'Očisti predmemoriju Live okruženja'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus env:clear-cache <site>.live
[inline-code-end]

Prilikom implementacije na Live s nadzorne ploče, opcija `Clear Caches` čisti predmemoriju kao dio implementacije. Prilagodbe widgeta napravljene u FastComments nadzornoj ploči ne zahtijevaju čišćenje predmemorije, jer widget učitava te prilagodbe u pregledniku.