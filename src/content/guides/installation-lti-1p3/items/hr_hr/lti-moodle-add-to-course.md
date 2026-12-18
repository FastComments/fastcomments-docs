Ovaj vodič pokriva dodavanje FastComments u Moodle 4.x tečaj nakon što je administrator stranice registrirao alat i postavio ga da se prikazuje u odabirniku aktivnosti. Ako FastComments još nije registriran, prvo pogledajte vodič za Moodle registraciju.

#### Otvorite tečaj u načinu uređivanja

1. Prijavite se u Moodle kao uređivački nastavnik (Editing Teacher) ili viša uloga za taj tečaj.
2. Otvorite tečaj.
3. Uključite **Edit mode** pomoću prekidača u gornjem desnom kutu zaglavlja tečaja.

Moodle 4.x je zamijenio stari padajući izbornik "Add an activity or resource" koji je 3.x koristio dijalogom odabirnika aktivnosti preko cijelog zaslona. Moodle 4.5 zadržava isti odabirnik, ali dodaje red s označenim favoritima na vrhu, pa jednokratno prikvačivanje FastComments olakšava pronalaženje u kasnijim odjeljcima.

#### Dodajte FastComments aktivnost

1. Pomaknite se do odjeljka tečaja (tema ili tjedna) gdje rasprava pripada.
2. Kliknite **Add an activity or resource** na dnu tog odjeljka.
3. U dijalogu odabirnika odaberite **FastComments**. Ako ga ne vidite, prijeđite na odjeljak s napomenama u nastavku.

Otvara se obrazac postavki aktivnosti. Bitna polja:

- **Activity name** (obavezno). Prikazuje se na stranici tečaja i u evidenciji ocjena. Primjer: `Week 3 Discussion`.
- **Activity description**. Neobavezan uvodni tekst koji se prikazuje iznad niti komentara.
- **Show description on course page**. Označite ovo ako želite da opis bude vidljiv bez klika u aktivnost.
- **Preconfigured tool**. Postavite na `FastComments` (automatski odabrano kada se pokrene iz odabirnika). Ne mijenjajte.
- **Launch container**. Postavite na **New window**. Pogledajte odjeljak s napomenama za objašnjenje zašto "Same window" ne radi u nekim Moodle implementacijama.
- **Tool URL**, **Public key**, **Shared secret**, **Custom parameters**. Ostavite prazno. Dinamička registracija je ove postavke riješila na razini stranice.

Pomaknite se na dno i kliknite **Save and return to course** (ili **Save and display** da odmah otvorite aktivnost).

Aktivnost se pojavljuje kao redak u odjeljku s FastComments ikonom. Studenti kliknu redak da otvore nit komentara.

#### Ugradite FastComments ugrađeno s uređivačem

Za nit unutar stranice (Page), poglavlja knjige (Book), lekcije (Lesson) ili bilo kojeg drugog resursa koji koristi Atto ili TinyMCE uređivač:

1. Otvorite resurs u načinu uređivanja.
2. Postavite kursor tamo gdje nit treba biti prikazana.
3. Na alatnoj traci uređivača kliknite gumb **LTI** / **External tool**. U Atto uređivaču označen je kao "Insert LTI Advantage content". U TinyMCE (zadano u Moodle 4.3+) nalazi se pod izbornikom **More** kao **External tools**.
4. Odaberite **FastComments** s popisa alata.
5. FastComments traži stil komentiranja. Zadržite **Comments** za nit komentara, ili odaberite **Collab Chat** (ili **Collab Chat + Comments**) i zalijepite tekst za čitanje koji studenti mogu označiti i komentirati. Kliknite **Add**. Pogledajte [Stilovi komentiranja](#lti-commenting-styles).
6. Uređivač umeće LTI blok rezerviranog mjesta. Spremite resurs.

Svaka ugrađena instanca je zasebna nit vezana na ID deep-link stavke sadržaja, pa stranica s tri FastComments ugradnje dobiva tri neovisne niti.

#### Ograničenje pristupa i postavke grupa

Standardne postavke Moodle aktivnosti primjenjuju se na FastComments aktivnosti:

- **Common module settings** > **Group mode**. Postavljanje ove opcije na **Separate groups** ili **Visible groups** samo po sebi ne dijeli FastComments na niti po grupama. Moodleov grupni način filtrira samo evidenciju ocjena i popis članova. Za zasebnu nit po grupi, dodajte jednu FastComments aktivnost po grupi i koristite **Restrict access** za opseg svake od njih.
- **Restrict access** > **Add restriction**. Podržava standardne Moodle uvjete: **Date**, **Grade**, **Group**, **Grouping**, **User profile** i ugniježđene skupove ograničenja. Koristite **Group** za zaključavanje FastComments aktivnosti na jednu grupu.
- **Activity completion**. Postavite na **Students must view this activity to complete it** ako želite praćenje završenosti. FastComments trenutno ne prijavljuje događaj završenosti natrag u Moodle izvan samog pokretanja.

#### Mapiranje uloga

FastComments čita LTI `roles` claim koji Moodle šalje pri svakom pokretanju i mapira ga na sljedeći način:

- Moodle **Manager** ili **Site administrator** -> FastComments **admin**
- Moodle **Editing teacher** ili **Non-editing teacher** -> FastComments **moderator**
- Moodle **Student** -> FastComments **commenter**
- Moodle **Guest** -> samo za čitanje

Administratori mogu obrisati bilo koji komentar, zabraniti korisnike i uređivati postavke niti. Moderatori mogu brisati i odobravati komentare unutar niti u koju su pokrenuli aktivnost. Prilagođene Moodle uloge nasljeđuju mapiranje arhetipa iz kojeg su klonirane.

#### Što studenti vide

Studenti kliknu FastComments aktivnost (ili se pomaknu do ugrađenog bloka unutar stranice ili knjige). Moodle šalje njihov identitet FastComments putem LTI pokretanja:

- Nema zaslona za prijavu. FastComments ih prijavljuje pomoću Moodle računa.
- Njihovo ime za prikaz, e-pošta i avatar dolaze iz Moodla.
- Nit je opsegom vezana na `(Moodle site, course, resource link ID)`, pa ista aktivnost duplicirana u drugi tečaj dobiva novu nit.
- Razgranati odgovori, glasovanje i obavijesti rade isto kao u samostalnoj FastComments niti.

#### Zaključajte javni pristup (preporučeno)

Prema zadanim postavkama, podaci o komentarima FastComments su javno čitljivi. Svatko tko pogodi URL niti ili API krajnju točku može vidjeti komentare, čak i izvan Moodla. Za rasprave u tečajevima gotovo sigurno želite ograničiti pregledavanje samo na upisane studente.

Otvorite svoju <a href="https://fastcomments.com/auth/my-account/customize-widget" target="_blank">stranicu za prilagodu widgeta</a> i stvorite pravilo s omogućenom opcijom **Require SSO To View Comments**, a zatim postavite sigurnosnu razinu na **Secure SSO** kako bi se niti mogle učitati samo kroz potpisano LTI pokretanje.

Pogledajte [Zaštita niti komentara jedinstvenom prijavom](/guide-customizations-and-configuration.html#sso-require-to-view-comments) za potpuni vodič, uključujući kako ograničiti pravilo na jednu domenu ili stranicu.

#### Moodle napomene

**FastComments nedostaje u odabirniku aktivnosti.** Administrator stranice je registrirao alat, ali nije postavio **Tool configuration usage** na **Show in activity chooser and as a preconfigured tool**. Ispravite ovo pod **Site administration** > **Plugins** > **Activity modules** > **External tool** > **Manage tools** > ikona zupčanika na FastComments pločici.

**Pokretanje ne uspijeva ili prikazuje prazan okvir kada je postavljeno na "Same window".** Moodleovi kolačići sesije koriste `SameSite=Lax` prema zadanim postavkama, a neki preglednici ih uklanjaju pri cross-site POST zahtjevu koji LTI 1.3 koristi za povratak s FastComments. Postavite **Launch container** na **New window** za aktivnost. Ovo je obavezan zahtjev za ugrađeni FastComments unutar stranice ili knjige, jer put pokretanja ugrađen u uređivač uvijek otvara novi prozor.

**`iss` claim je URL Moodle stranice, a ne ID stanara.** FastComments koristi URL Moodle stranice (vrijednost konfiguracije `wwwroot`) kao LTI izdavatelja. Ako se vaša Moodle instanca preseli na novu domenu ili promijenite `wwwroot`, postojeće FastComments niti ostaju vezane na stari izdavatelj i neće odgovarati novim pokretanjima. Ponovno registrirajte alat na novi URL i po potrebi migrirajte nite kroz FastComments administraciju.

**Sigurnosna kopija i vraćanje aktivnosti.** Izrada sigurnosne kopije tečaja i vraćanje u novi tečaj stvara nove ID-ove poveznica resursa, pa vraćene FastComments aktivnosti počinju s praznim nitima. Izvorni tečaj zadržava izvorne nite. Ovo je namjeravano ponašanje, a ne greška.

**Moodle 4.5 TinyMCE zadano.** Moodle 4.5 dolazi s TinyMCE kao zadanim uređivačem za nove instalacije. Gumb External tool nalazi se pod izbornikom **More** (`...`) umjesto na glavnoj alatnoj traci. Starije stranice nadograđene s 4.1 zadržavaju Atto osim ako administrator nije promijenio zadano.