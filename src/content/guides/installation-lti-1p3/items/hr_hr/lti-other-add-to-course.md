Nakon što je FastComments registriran na platformi, instruktori ga dodaju u sadržaj tečaja koristeći standardne tokove vanjskih alata platforme. Ova stranica pokriva Sakai 23.x i Schoology Enterprise.

#### Ograničite javni pristup (preporučeno)

Prema zadanim postavkama, podaci komentara FastComments javno su čitljivi na obje platforme. Svatko tko pogodi URL niti ili API endpoint može vidjeti komentare, čak i izvan Sakai ili Schoology. Za diskusije na tečaju gotovo sigurno želite ograničiti pregled samo na upisane studente.

Otvorite svoju <a href="https://fastcomments.com/auth/my-account/customize-widget" target="_blank">stranicu za prilagodbu widgeta</a> i stvorite pravilo s omogućenom opcijom **Require SSO To View Comments**, a zatim postavite sigurnosnu razinu na **Secure SSO** kako bi niti mogle biti učitane samo putem potpisanog LTI pokretanja.

Pogledajte [Zaštita niti komentara jedinstvenom prijavom (Single-Sign-On)](/guide-customizations-and-configuration.html#sso-require-to-view-comments) za potpuni vodič, uključujući kako ograničiti pravilo na jednu domenu ili stranicu.

#### Sakai

**1. Dodavanje FastComments na stranicu**

Održavatelj stranice omogućuje alat na razini pojedinačne stranice:

1. Otvorite stranicu i kliknite **Site Info** u lijevoj navigaciji.
2. Kliknite **Manage Tools**.
3. Pomaknite se do popisa **External Tools** i uključite **FastComments**.
4. Kliknite **Continue**, pregledajte popis alata, a zatim kliknite **Finish**.

FastComments se sada pojavljuje kao stavka u lijevoj navigaciji stranice.

**2. Promjena redoslijeda stavke u lijevoj navigaciji**

Idite na **Site Info** > **Tool Order**. Povucite **FastComments** na željenu poziciju i kliknite **Save**. Na istom zaslonu možete preimenovati oznaku navigacije i sakriti je od studenata.

**3. Ugrađivanje unutar stranice Lessons**

Da biste smjestili FastComments izravno unutar stranice Lessons, a ne kao zasebni alat u lijevoj navigaciji:

1. Otvorite alat **Lessons** na stranici.
2. Kliknite **Add Content** > **Add External Tool**.
3. Odaberite **FastComments** s popisa.
4. Ako je FastComments tijekom registracije najavio Deep Linking, Sakai otvara FastComments odabirnik stila komentiranja: zadržite **Comments** ili odaberite **Collab Chat** (ili **Collab Chat + Comments**) i zalijepite tekst za čitanje, a zatim kliknite **Add**. Ako Deep Linking nije bio najavljen, Sakai umeće zadanu poveznicu za pokretanje s komentarima.
5. Spremite stavku Lessons.

Svaka ugrađena instanca dobiva vlastitu nit, ograničenu na tu poveznicu resursa.

**4. Prilagodbe dozvola za pristup studenata**

Sakai kontrolira pokretanja vanjskih alata putem Realms. Da biste potvrdili da studenti mogu pokrenuti FastComments:

1. Prijavite se kao Sakai administrator i otvorite **Administration Workspace** > **Realms**.
2. Otvorite odgovarajući realm (na primjer, `!site.template.course` ili realm konkretne stranice).
3. Potvrdite da uloga `access` ima omogućeno `lti.launch` i da su dozvole uloge u grupi **external.tools** odobrene.
4. Spremite realm.

Za nadjačavanja na razini stranice, održavatelj može prilagoditi vidljivost alata po ulozi iz **Site Info** > **Tool Order** skrivanjem ili prikazivanjem FastComments po ulozi.

**5. Što studenti vide**

Studenti kliknu stavku FastComments u lijevoj navigaciji (ili se pomaknu do ugrađenog bloka Lessons) i izravno dolaze u pregled komentara u nitima. SSO je automatski: Sakai šalje identitet korisnika u LTI pokretanju i FastComments ih prijavljuje pod njihovim Sakai računom.

Mapiranje uloga:

- Sakai `Instructor` -> FastComments moderator
- Sakai `Admin` (administrator u Administration Workspace) -> FastComments administrator
- Sakai `Student` / `access` -> FastComments komentator

**6. Sakai zamke**

- **Alat nije vidljiv u Manage Tools.** Ako se FastComments ne pojavljuje na popisu External Tools, Sakai administrator treba otvoriti registar alata (**Administration Workspace** > **External Tools** > **FastComments**) i postaviti **Stealthed** na `false`. Stealthed alati su skriveni u odabirniku Manage Tools na razini stranice.
- **Pokretanja koja ne rade u preglednicima s dijeljenom sesijom.** Sakai CSRF token portala vezan je na sesiju preglednika. Ako je student prijavljen na dvije Sakai stranice u različitim karticama ili ima zastarjelu sesiju, pokretanje vraća 403. Rješenje: zatvorite ostale Sakai kartice, odjavite se, ponovno se prijavite i ponovno pokrenite. Administratori također mogu povećati `sakai.csrf.token.cache.ttl` ako se to događa na razini cijelog klastera.
- **Ugrađivanje u okvir.** Potvrdite da je `lti.frameheight` u `sakai.properties` dovoljno velik (600 ili više) kako nit komentara ne bi bila odrezana unutar stranice Lessons.

#### Schoology

Schoology Enterprise ima dva scenarija instalacije. Potvrdite koji se odnosi na vas prije dodavanja alata u tečaj.

**1. Dva scenarija instalacije**

- **(a) Instalacija na razini Enterprise.** Schoology sistemski administrator instalirao je FastComments na razini organizacije i dodijelio ga svim tečajevima ili određenim predlošcima tečaja. Instruktori preskaču instalaciju i idu izravno na "Add Materials".
- **(b) Samostalna instalacija instruktora.** Instruktor instalira alat u pojedinačni tečaj iz **Course Options** > **External Tools** > **Install LTI Apps**. Samostalna instalacija zahtijeva da je sistemski administrator prethodno odobrio aplikaciju FastComments na razini organizacije.

**2. Dodavanje FastComments kao materijala tečaja**

Unutar tečaja:

1. Otvorite tečaj i idite na **Materials**.
2. Kliknite **Add Materials** > **Add File/Link/External Tool**.
3. Odaberite **External Tool**.
4. Odaberite **FastComments** s popisa registriranih alata.
5. Postavite **Name** (to je ono što studenti vide na popisu materijala) i neobavezni **Description**.
6. Ostavite **Enable Grading** (prijenos ocjena) **ISKLJUČEN**. FastComments ne šalje ocjene natrag u Schoology, pa omogućavanje prijenosa ocjena stvara prazan stupac u evidenciji ocjena.
7. Kliknite **Submit**.

Materijal se sada pojavljuje na popisu materijala tečaja i otvara nit FastComments kada se klikne.

**3. Ugrađivanje putem Rich Text uređivača**

Ako je sistemski administrator omogućio Deep Linking smještaj za FastComments tijekom registracije, instruktori mogu ugraditi nit komentara unutar bilo kojeg Rich Text polja (upute za zadaće, tijela stranica, upite za diskusije):

1. Otvorite Rich Text uređivač na ciljnoj stranici.
2. Kliknite ikonu **External Tool** (slagalice) na alatnoj traci.
3. Odaberite **FastComments**.
4. U FastComments odabirniku stila komentiranja zadržite **Comments** ili odaberite stil Collab Chat i zalijepite tekst za čitanje, a zatim kliknite **Add**. Pogledajte [Stilovi komentiranja](#lti-commenting-styles).
5. Spremite stranicu.

Ako se gumb External Tool ne pojavljuje u Rich Text uređivaču, Deep Linking je onemogućen za ovaj alat na ovom najmničkom prostoru (tenant). Pogledajte zamke u nastavku.

**4. Vidljivost i dodjele po sekcijama**

Schoology ograničava dostupnost alata po sekciji kroz Course Options:

1. Iz tečaja kliknite **Course Options** > **External Tools**.
2. Za svaku instaliranu LTI aplikaciju kontrolirate je li dostupna svim sekcijama tečaja ili samo određenim sekcijama.
3. Da biste ograničili FastComments na određene sekcije, poništite oznaku sekcija koje ne bi trebale vidjeti alat.
4. Pristup na razini sekcije također određuje koje sekcije vide stavku **Add Materials** > **External Tool** za FastComments.

**5. Što studenti vide**

Studenti kliknu materijal FastComments (ili se pomaknu do ugrađenog sadržaja) i dolaze u diskusiju u nitima. SSO je automatski putem Schoology LTI pokretanja pod njihovim Schoology računom.

Mapiranje uloga:

- Schoology `Administrator` -> FastComments administrator
- Schoology `Instructor` -> FastComments moderator
- Schoology `Student` -> FastComments komentator

**6. Schoology zamke**

- **Samo Enterprise.** Osobni i besplatni Schoology računi ne mogu instalirati LTI 1.3 alate. Ako je vaš najmnički prostor (tenant) na besplatnoj razini, opcija **External Tools** nedostaje u Course Options. Nadogradite na Schoology Enterprise da biste koristili FastComments.
- **Deep Linking onemogućen po zadanom na razini tenanta.** Neki Schoology najmnički prostori ograničavaju Deep Linking smještaj na razini organizacije. Kada je to slučaj, instruktori vide samo tok **Add Materials** > **External Tool**, a ne gumb External Tool u Rich Text uređivaču. Da biste omogućili ugrađivanje, sistemski administrator ide na **System Settings** > **Integration** > **LTI 1.3** > **FastComments** i omogućuje smještaj **Content Item / Deep Linking**, a zatim sprema.
- **Nadjačavanje dodjele po sekciji.** Ako je FastComments dodijeljen na razini enterprise, ali ga instruktor ne vidi u **Add Materials**, sekcija tečaja je isključena iz dodjele na razini organizacije. Zatražite od sistemskog administratora da doda sekciju u dodjelu aplikacije FastComments.
- **Naziv materijala vs. identitet niti.** Preimenovanje materijala u Schoology ne premješta nit komentara. Niti su vezane na LTI resource link ID, pa preimenovanje zadržava istu nit; brisanje i ponovno stvaranje materijala stvara novu, praznu nit.