Widget šalje svoje zahteve FastComments serverima, tako da aktivnost komentara ne pojavljuje u statistikama saobraćaja ili logovima pristupa WP Engine sajta. Ona se prikazuje u vašem FastComments nalogu.

#### Merenje aktivnosti komentara

[Analytics stranica](https://fastcomments.com/auth/my-account/analytics) prikazuje sledeće za nalog:

- `Users Online`: broj posetilaca koji trenutno gledaju stranice koje sadrže widget. Ova vrednost je uživo.
- `Top Pages`: stranice sa najviše komentara. `Sort by users online` sortira listu po trenutnim posetiocima umesto toga.
- `Page Loads`: broj puta koliko je stranica koja sadrži widget otvorena, po danu.
- `Comments Left`: svi objavljeni komentari, po danu, uključujući neodobrene komentare i spam.
- `Votes Left`: glasovi na komentarima, po danu.
- `Accounts Created`: komentatori koji su prvi put komentarisali na sajtu, i novi SSO korisnici, po danu.

Dnevne metrike kasne do jedan minut. Vidite [Site Analytics](/guide-analytics.html#analytics-site).

Poređenje `Comments Left` sa `Page Loads` daje uddeo pregleda objava koji rezultira komentarom.

Digest email poslat administratorima i moderatorima takođe uključuje broj novih komentara, odobrenih komentara, spam komentara i novih korisnika za period.

#### Prikazivanje aktivnosti na sajtu

Plugin zamenjuje brojač WordPress komentara prikazan pored svake objave u listama objava brojačem iz FastComments. Brojači se učitavaju jednim zahtevom po stranici nakon učitavanja stranice, tako da keširana arhivska stranica prikazuje trenutne brojače.

Tri widgeta prikazuju aktivnost sa celog sajta. Svaki je dostupan kao shortcode i kao widget pod `Appearance > Widgets`:

- `[fastcomments_recent_comments]` prikazuje najnovije komentare. Vidite [Recent Comments Widget](/guide-installation-wordpress.html#wordpress-recent-comments-widget).
- `[fastcomments_recent_discussions]` prikazuje objave sa najnovijom aktivnošću komentara. Vidite [Recent Discussions Widget](/guide-installation-wordpress.html#wordpress-recent-discussions-widget).
- `[fastcomments_top_pages]` prikazuje objave sa najviše komentara. Vidite [Top Pages Widget](/guide-installation-wordpress.html#wordpress-top-pages-widget).

Ovi widgeti učitavaju svoj sadržaj u pregledaču, tako da prikazuju trenutne podatke na stranicama serviranim iz WP Engine page cache-a.

#### Vraćanje komentatora

FastComments obaveštava komentatore emailom kada neko odgovori na njihov komentar ili ih pomene. Komentatori takođe mogu da se pretplate na objavu i primaju nove komentare odmah, u časovnom digestu ili u dnevnom digestu. Prijavljeni komentatori vide obaveštenja pod ikonom zvona u widgetu. Vidite [Notifications](/guide-notifications.html).

Email obaveštenja šalje FastComments i ne koriste email konfiguraciju WordPress sajta.

Novi komentari, glasovi i odgovori pojavljuju se uživo za posetioce koji imaju otvorenu objavu, bez ponovnog učitavanja stranice.

#### Smanjenje koraka za komentaranje

Kada je SSO opcija plugina omogućena, posetioci koji su prijavljeni na WordPress mogu komentarisati sa svojim WordPress nalogom i ne kreiraju poseban nalog. SSO se omogućava pod `SSO Settings` na stranici FastComments plugina. Vidite [Membership-Only Sites (SSO)](/guide-installation-wordpress.html#wordpress-membership-sites) i napomene o prijavljenim korisnicima u odeljku Page Cache ovog vodiča.

#### Ankete

Kada je `Enable Polls` uključen u podešavanjima prilagođavanja widgeta, dugme za anketu se dodaje na traku sa alatkama za komentare. Rezultati se ažuriraju uživo za sve koji gledaju objavu. Vidite [Polls dokumentaciju](/guide-polls.html).