Widget šalje svoje zahtjeve FastComments poslužiteljima, pa aktivnost komentara ne pojavljuje se u statistikama prometa ili zapisnicima pristupa WP Engine stranice. Ona se prikazuje u vašem FastComments računu.

#### Mjerenje aktivnosti komentara

[Stranica Analytics](https://fastcomments.com/auth/my-account/analytics) prikazuje sljedeće za račun:

- `Users Online`: broj posjetitelja koji trenutno gledaju stranice koje sadrže widget. Ova vrijednost je uživo.
- `Top Pages`: stranice s najviše komentara. `Sort by users online` sortira popis po trenutnim posjetiteljima umjesto po tome.
- `Page Loads`: broj otvaranja stranice koja sadrži widget, po danu.
- `Comments Left`: svi objavljeni komentari, po danu, uključujući neodobrene komentare i spam.
- `Votes Left`: glasovi na komentarima, po danu.
- `Accounts Created`: komentatori koji su prvi put komentirali na stranici i novi SSO korisnici, po danu.

Dnevne metrike kasne do jedne minute. Pogledajte [Site Analytics](/guide-analytics.html#analytics-site).

Usporedba `Comments Left` s `Page Loads` daje udio pregleda objava koji rezultiraju komentarom.

E-pošta sa sažetkom koja se šalje administratorima i moderatorima također uključuje broj novih komentara, odobrenih komentara, spam komentara i novih korisnika za razdoblje.

#### Prikaz aktivnosti na stranici

Plugin zamjenjuje brojač WordPress komentara prikazan uz svaku objavu u popisima objava brojačem iz FastComments. Brojači se učitavaju jednim zahtjevom po stranici nakon učitavanja stranice, pa predmemorirana arhivska stranica prikazuje trenutne brojače.

Tri widgeta prikazuju aktivnost s cijele stranice. Svaki je dostupan kao shortcode i kao widget pod `Appearance > Widgets`:

- `[fastcomments_recent_comments]` prikazuje najnovije komentare. Pogledajte [Recent Comments Widget](/guide-installation-wordpress.html#wordpress-recent-comments-widget).
- `[fastcomments_recent_discussions]` prikazuje objave s najnovijom aktivnošću komentara. Pogledajte [Recent Discussions Widget](/guide-installation-wordpress.html#wordpress-recent-discussions-widget).
- `[fastcomments_top_pages]` prikazuje objave s najviše komentara. Pogledajte [Top Pages Widget](/guide-installation-wordpress.html#wordpress-top-pages-widget).

Ovi widgeti učitavaju svoj sadržaj u pregledniku, pa prikazuju trenutne podatke na stranicama posluženim iz WP Engine predmemorije stranica.

#### Vraćanje komentatora

FastComments obavještava komentatore e-poštom kada netko odgovori na njihov komentar ili ih spomene. Komentatori se također mogu pretplatiti na objavu i primati nove komentare odmah, u satnom sažetku ili u dnevnom sažetku. Prijavljeni komentatori vide obavijesti pod ikonom zvona u widgetu. Pogledajte [Notifications](/guide-notifications.html).

E-pošta s obavijestima šalje se putem FastComments i ne koristi konfiguraciju e-pošte WordPress stranice.

Novi komentari, glasovi i odgovori pojavljuju se uživo za posjetitelje koji imaju objavu otvorenu, bez ponovnog učitavanja stranice.

#### Smanjenje koraka za komentiranje

Kada je SSO opcija plugina omogućena, posjetitelji prijavljeni u WordPress mogu komentirati sa svojim WordPress računom i ne stvaraju zasebni račun. SSO se omogućuje pod `SSO Settings` na stranici FastComments plugina. Pogledajte [Membership-Only Sites (SSO)](/guide-installation-wordpress.html#wordpress-membership-sites) i napomene o prijavljenim korisnicima u odjeljku Page Cache ovog vodiča.

#### Ankete

Kada je `Enable Polls` uključen u postavkama prilagodbe widgeta, gumb za anketu dodaje se na alatnu traku komentara. Rezultati se ažuriraju uživo za sve koji gledaju objavu. Pogledajte [dokumentaciju anketa](/guide-polls.html).