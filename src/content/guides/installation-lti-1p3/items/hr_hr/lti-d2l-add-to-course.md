Ova stranica pokriva dodavanje FastComments u Brightspace tečaj nakon što je administrator registrirao alat i stvorio deployment. Ako alat još nije registriran, prvo pogledajte D2L vodič za registraciju.

<div class="screenshot white-bg">
    <div class="title">FastComments ugrađen kao tema jedinice u Brightspaceu</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-d2l-comments-in-unit.png" alt="FastComments unutar Brightspace jedinice, s prikazom nitkastih komentara i odabira @-spominjanja" />
</div>

Brightspace nudi dva iskustva autoriranja sadržaja: **Classic Content** i **New Content Experience** (također nazvano **Lessons**). Oba izlažu FastComments, ali se putanje izbornika razlikuju. Svaki odjeljak u nastavku pokriva oba gdje se razlikuju.

#### Pronalaženje FastComments alata

FastComments alat pojavljuje se na dva mjesta unutar uređivača sadržaja tečaja:

1. Odabirnik aktivnosti, do kojeg se dolazi putem gumba **Add Existing** modula/jedinice (označen **Add Existing Activities** u starijim verzijama Brightspacea). FastComments se prikazuje izravno u odabirniku u trenutnim verzijama Brightspacea; starije verzije ugnježđuju ga pod podizbornik **External Learning Tools**. Bilo koja putanja dodaje FastComments kao samostalnu temu.
2. Dijalog **Insert Stuff** unutar HTML uređivača, pod **LTI Advantage**. Ovo ugrađuje FastComments u retku unutar HTML teme putem LTI deep linking toka.

Ako se FastComments ne pojavljuje ni u jednom odabirniku, deployment nije omogućen za org jedinicu koja sadrži tečaj. Zatražite od svog Brightspace administratora da otvori **Admin Tools** > **Manage Extensibility** > **LTI Advantage** > FastComments alat > **View Deployments**, otvori deployment i doda org jedinicu tečaja (ili nadređenu org jedinicu) pod **Org Units**.

#### Dodavanje FastComments kao teme u modul

Classic Content:

1. Otvorite tečaj i kliknite **Content** u navigacijskoj traci.
2. Odaberite modul koji bi trebao sadržavati raspravu (ili stvorite novi putem **Add a module**).
3. Kliknite **Add Existing** (stariji Brightspace: **Add Existing Activities** > **External Learning Tools**).
4. U odabirniku kliknite **FastComments**. Brightspace stvara temu u modulu i vraća vas na prikaz sadržaja.
5. Kliknite novu temu. Preimenujte je u nešto opisno poput `FastComments Discussion` pomoću uređivača naslova u retku.

New Content Experience (Lessons):

1. Otvorite tečaj i kliknite **Content**.
2. Otvorite jedinicu i lekciju koje bi trebale sadržavati raspravu.
3. Kliknite **Add** > **Existing Activity** i odaberite **FastComments** (stariji Brightspace: ugnježđeno pod **External Learning Tools**).
4. Aktivnost se dodaje u lekciju.
5. Kliknite naslov aktivnosti da biste je preimenovali.

Kada bilo koji korisnik (nastavnik ili student) prvi put otvori temu, FastComments inicijalizira nit za taj resource link. Nit je vezana uz ID resource linka, pa preimenovanje ili premještanje teme ne mijenja koja se nit učitava.

#### Ugrađivanje FastComments u retku unutar HTML teme

Koristite ovaj tok kada želite da se komentari pojave ispod teksta, videa ili drugog sadržaja unutar iste stranice teme, a ne kao zasebna tema.

1. Otvorite ili stvorite HTML temu u modulu/lekciji.
2. Kliknite **Edit HTML** da biste otvorili Brightspace HTML uređivač.
3. Postavite kursor na mjesto gdje bi se nit komentara trebala pojaviti.
4. Kliknite gumb **Insert Stuff** (ikona puzzle komada u alatnoj traci uređivača).
5. U dijalogu Insert Stuff pomaknite se do **LTI Advantage** i kliknite **FastComments**.
6. FastComments traži stil komentiranja. Zadržite **Comments** za nit komentara ili odaberite **Collab Chat** (ili **Collab Chat + Comments**) i zalijepite tekst za čitanje koji studenti mogu istaknuti i komentirati u retku. Kliknite **Add**. Pogledajte [Stilovi komentiranja](#lti-commenting-styles).
7. Brightspace se vraća u HTML uređivač s blokom rezerviranog mjesta koji predstavlja LTI pokretanje. Kliknite **Save and Close** na temi.

Kada se tema učita, Brightspace zamjenjuje rezervirano mjesto iframeom koji automatski pokreće FastComments putem LTI. Studenti vide nit rasprave u retku.

Jedna HTML tema može sadržavati više deep-linked FastComments ugrađenih elemenata. Svaki ugrađeni element dobiva vlastitu nit jer svaki deep link proizvodi zaseban ID resource linka.

#### Tema modula vs. ugrađeni quicklink

Odaberite pristup **teme modula** kada:

- Je rasprava primarna aktivnost za taj korak u modulu.
- Želite da se tema pojavi u Brightspaceovom sadržaju, praćenju završenosti i Class Progress.

Odaberite pristup **ugrađenog elementa** kada:

- Komentari trebaju biti ispod drugog sadržaja na istoj stranici.
- Ne želite zasebnu stavku koja se prati za završenost u sadržaju.

#### Vidljivost, skica i uvjeti objave

Nova FastComments tema vidljiva je studentima prema zadanim postavkama. Da biste je sakrili dok je postavljate:

1. U uređivaču sadržaja kliknite naslov teme (Classic) ili izbornik s tri točke na aktivnosti (New Content Experience).
2. Postavite status na **Draft** (Classic) ili isključite **Visibility** (New Content Experience).

Teme u skici nevidljive su studentima. Nastavnici i asistenti i dalje ih vide s oznakom "Draft".

Da biste temu ograničili na određenu grupu ili sekciju:

1. Otvorite temu.
2. Kliknite izbornik naslova teme > **Edit Properties In-place** (Classic) ili **Edit** > **Restrictions** (New Content Experience).
3. Pod **Release Conditions** kliknite **Create**.
4. Odaberite **Group enrollment** ili **Section enrollment**, odaberite grupu/sekciju i spremite.

Uvjeti objave slažu se s vlastitim FastComments mapiranjem uloga. Studenti koji ne mogu vidjeti temu ne dobivaju LTI pokretanje.

#### Što studenti vide pri prvom pokretanju

Kada student klikne temu (ili učita HTML temu s ugrađenim elementom):

1. Brightspace izvodi LTI 1.3 pokretanje u pozadini.
2. FastComments prima ime, e-poštu, URL avatara i LMS ulogu studenta te ih automatski prijavljuje. Nema FastComments upita za prijavu.
3. Nit komentara za taj resource link prikazuje se unutar Brightspace iframea.

Mapiranje uloga pri pokretanju:

- Brightspace `Administrator` postaje FastComments **admin** za nit (potpuna moderacija, brisanje, ban i pristup konfiguraciji).
- Brightspace `Instructor` postaje FastComments **moderator** (prikvači, sakrij, izbriši, ban).
- Sve ostale uloge (`Learner`, `TeachingAssistant` itd.) postaju standardni komentatori.

Komentari se pripisuju Brightspace računu studenta. Ako student promijeni svoje ime ili avatar u Brightspaceu, sljedeće LTI pokretanje sinkronizira promjenu.

#### Ograničavanje javnog pristupa (preporučeno)

Prema zadanim postavkama, podaci o komentarima FastComments javno su čitljivi. Svatko tko može pogoditi URL niti ili API endpoint može vidjeti njene komentare, čak i izvan Brightspacea. Za rasprave u tečajevima gotovo sigurno želite ograničiti gledanje samo na upisane studente.

Otvorite svoju <a href="https://fastcomments.com/auth/my-account/customize-widget" target="_blank">stranicu za prilagodbu widgeta</a> i stvorite pravilo s omogućenim **Require SSO To View Comments**, a zatim postavite sigurnosnu razinu na **Secure SSO** kako bi se niti mogle učitati samo putem potpisanog LTI pokretanja.

Pogledajte [Zaštita niti komentara jedinstvenom prijavom](/guide-customizations-and-configuration.html#sso-require-to-view-comments) za potpuni vodič, uključujući kako ograničiti pravilo na jednu domenu ili stranicu.

#### Visina iframea i promjena veličine

FastComments emitira `org.imsglobal.lti.frameResize` postMessage pri svakom prikazu niti i pri promjenama sadržaja (novi komentar, proširenje odgovora). Brightspace sluša ovu poruku i prilagođava visinu iframea kako nit ne bi bila odrezana i ne bi prikazivala internu klizačnu traku.

Ako iframe ostaje fiksne kratke visine:

- Potvrdite da se tečaj učitava preko HTTPS-a. Brightspaceov postMessage slušatelj odbija sadržaj miješanih protokola.
- Potvrdite da nijedno proširenje preglednika ne blokira postMessage kanal.
- Za ugrađene elemente u retku unutar HTML teme, okolni HTML ne smije zamotati iframe u spremnik fiksne visine. Uklonite svaki inline `style="height: ..."` s nadređenog elementa.

#### Brightspace specifične zamke

**Alat se ne prikazuje u odabirniku Add Existing.** Deployment nije omogućen za org jedinicu ovog tečaja. Administrator treba dodati org jedinicu (ili nadređenu) na popis **Org Units** deploymenta. Sama registracija alata nije dovoljna; deployment određuje koji tečajevi vide alat.

**`deployment_id` neusklađenost pri pokretanju.** FastComments TOFU-prikvači prvi `deployment_id` koji vidi za registraciju. Ako administrator izbriše izvorni deployment i stvori novi, pokretanja iz novog deploymenta odbijaju se s pogreškom neusklađenosti deploymenta. Rješenje je ponovno registrirati FastComments (generirajte novi URL registracije (<a href="https://fastcomments.com/auth/my-account/lti-config" target="_blank">nabavite ga ovdje</a>) i ponovno pokrenite Dynamic Registration); stari zapis konfiguracije se zamjenjuje.

**Alat se pokreće, ali prikazuje "Invalid LTI launch".** Tečaj je u drugoj strukturi tenant/orga nego što deployment pokriva, ili je deployment onemogućen nakon registracije. Ponovno provjerite **Admin Tools** > **Manage Extensibility** > **LTI Advantage** > FastComments > **Enabled** prekidač i popis org jedinica deploymenta.

**Imena i uloge nedostaju unutar FastComments.** Brightspace šalje LTI pokretanja s Names and Role Provisioning Services (NRPS) tvrdnjama. Ako je tečaj nadograđen sa starijeg LTI 1.1 linka, pokretanje nema `name` i `email` tvrdnje. Ponovno dodajte FastComments temu putem **Add Existing** (ne migrirajte stari link) kako bi pokretanje koristilo LTI 1.3.

**Ugrađeni element prikazuje zaslon za prijavu umjesto automatskog SSO-a.** HTML tema je umetnuta kao običan `<iframe>` koji pokazuje na FastComments umjesto putem **Insert Stuff** > **LTI Advantage**. Obični iframes preskaču LTI pokretanje i vode korisnike na javno dostupnu FastComments stranicu. Izbrišite iframe i ponovno ga umetnite putem Insert Stuff toka.