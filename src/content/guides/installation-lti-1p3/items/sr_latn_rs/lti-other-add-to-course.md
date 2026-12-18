Kada se FastComments registruje na platformi, instruktori ga dodaju u sadržaj kursa koristeći standardne tokove platforme za eksterne alate. Ova stranica pokriva Sakai 23.x i Schoology Enterprise.

#### Ograničite javni pristup (preporučeno)

Podrazumevano, podaci o komentarima FastComments su javno čitljivi na obe platforme. Svako ko pogodi URL niti ili API endpoint može videti komentare, čak i van Sakai ili Schoology. Za diskusije na kursu gotovo sigurno želite da ograničite pregled samo na upisane studente.

Otvorite svoju <a href="https://fastcomments.com/auth/my-account/customize-widget" target="_blank">stranicu za prilagođavanje vidžeta</a> i napravite pravilo sa omogućenom opcijom **Require SSO To View Comments**, a zatim postavite bezbednosni nivo na **Secure SSO** kako bi niti mogle da se učitavaju samo putem potpisovanog LTI lansiranja.

Pogledajte [Zaštita niti komentara pomoću Single-Sign-On](/guide-customizations-and-configuration.html#sso-require-to-view-comments) za kompletan vodič, uključujući kako da ograničite pravilo na jedan domen ili stranicu.

#### Sakai

**1. Dodavanje FastComments na sajt**

Održavač sajta omogućava alat na nivou pojedinačnog sajta:

1. Otvorite sajt i kliknite **Site Info** u levoj navigaciji.
2. Kliknite **Manage Tools**.
3. Skrolujte do liste **External Tools** i uključite **FastComments**.
4. Kliknite **Continue**, pregledajte listu alata, a zatim kliknite **Finish**.

FastComments se sada pojavljuje kao stavka u levoj navigaciji sajta.

**2. Ređanje stavke u levoj navigaciji**

Idite na **Site Info** > **Tool Order**. Prevucite **FastComments** na željenu poziciju i kliknite **Save**. Sa ovog ekrana možete takođe preimenovati oznaku u navigaciji i sakriti je od studenata.

**3. Ugrađivanje unutar stranice Lessons**

Da biste postavili FastComments direktno unutar stranice Lessons, a ne kao samostalni alat u levoj navigaciji:

1. Otvorite alat **Lessons** na sajtu.
2. Kliknite **Add Content** > **Add External Tool**.
3. Izaberite **FastComments** sa liste.
4. Ako je FastComments najavio Deep Linking tokom registracije, Sakai otvara FastComments birač stila komentara: zadržite **Comments**, ili izaberite **Collab Chat** (ili **Collab Chat + Comments**) i nalepite tekst za čitanje, a zatim kliknite **Add**. Ako Deep Linking nije bio najavljen, Sakai ubacuje podrazumevani link za lansiranje sa komentarima.
5. Sačuvajte stavku Lessons.

Svaka ugrađena instanca dobija svoju nit, ograničenu na taj link resursa.

**4. Podešavanje dozvola za pristup studenata**

Sakai kontroliše lansiranja eksternih alata kroz Realms. Da biste potvrdili da studenti mogu da lansiraju FastComments:

1. Prijavite se kao Sakai admin i otvorite **Administration Workspace** > **Realms**.
2. Otvorite odgovarajući realm (na primer, `!site.template.course` ili realm konkretnog sajta).
3. Potvrdite da rola `access` ima omogućeno `lti.launch` i da su dozvole role u grupi **external.tools** dodeljene.
4. Sačuvajte realm.

Za izmene na nivou sajta, održavač može podesiti vidljivost alata po roli iz **Site Info** > **Tool Order** tako što će sakriti ili prikazati FastComments po roli.

**5. Šta studenti vide**

Studenti kliknu na stavku FastComments u levoj navigaciji (ili skroluju do ugrađenog bloka Lessons) i direktno dospevaju u pregled komentara po nitima. SSO je automatski: Sakai šalje identitet korisnika u LTI lansiranju i FastComments ih prijavljuje pod njihovim Sakai nalogom.

Mapiranje rola:

- Sakai `Instructor` -> FastComments moderator
- Sakai `Admin` (admin u Administration Workspace) -> FastComments admin
- Sakai `Student` / `access` -> FastComments komentator

**6. Sakai zamke**

- **Alat nije vidljiv u Manage Tools.** Ako se FastComments ne pojavljuje u listi External Tools, Sakai admin treba da otvori registar alata (**Administration Workspace** > **External Tools** > **FastComments**) i postavi **Stealthed** na `false`. Stealthed alati su skriveni iz birača Manage Tools na nivou sajta.
- **Lansiranja se prekidaju u pregledačima sa deljenom sesijom.** Sakai CSRF token portala je vezan za sesiju pregledača. Ako je student prijavljen na dva Sakai sajta u različitim tabovima ili ima zastarelu sesiju, lansiranje vraća 403. Rešenje: zatvorite ostale Sakai tabove, odjavite se, ponovo se prijavite i ponovo lansirajte. Admini takođe mogu povećati `sakai.csrf.token.cache.ttl` ako se ovo dešava na nivou klastera.
- **Ugrađivanje u frejm.** Potvrdite da je `lti.frameheight` u `sakai.properties` dovoljno velik (600 ili više) kako nit komentara ne bi bila odsečena unutar stranice Lessons.

#### Schoology

Schoology Enterprise ima dva scenarija instalacije. Potvrdite koji se odnosi na vas pre dodavanja alata u kurs.

**1. Dva scenarija instalacije**

- **(a) Instalacija na nivou Enterprise.** Schoology sistemski administrator je instalirao FastComments na nivou organizacije i dodelio ga svim kursevima ili određenim šablonima kurseva. Instruktori preskaču instalaciju i idu direktno na "Add Materials".
- **(b) Samostalna instalacija instruktora.** Instruktor instalira alat u jedan kurs iz **Course Options** > **External Tools** > **Install LTI Apps**. Samostalna instalacija zahteva da sistemski administrator prvo odobri FastComments aplikaciju na nivou organizacije.

**2. Dodavanje FastComments kao materijala kursa**

Unutar kursa:

1. Otvorite kurs i idite na **Materials**.
2. Kliknite **Add Materials** > **Add File/Link/External Tool**.
3. Izaberite **External Tool**.
4. Izaberite **FastComments** sa liste registrovanih alata.
5. Postavite **Name** (ovo studenti vide u listi materijala) i opciono **Description**.
6. Ostavite **Enable Grading** (prenošenje ocena) **ISKLJUČENO**. FastComments ne šalje ocene nazad u Schoology, pa omogućavanje prenosa ocena kreira praznu kolonu u evidenciji ocena.
7. Kliknite **Submit**.

Materijal se sada pojavljuje u listi materijala kursa i otvara FastComments nit kada se klikne.

**3. Ugrađivanje unutar Rich Text editora**

Ako je sistemski administrator omogućio Deep Linking plasman za FastComments tokom registracije, instruktori mogu ugraditi nit komentara unutar bilo kog Rich Text polja (uputstva za zadatke, tela stranica, teme diskusija):

1. Otvorite Rich Text editor na ciljnoj stranici.
2. Kliknite ikonicu **External Tool** (slagalice) u traci alata.
3. Izaberite **FastComments**.
4. U FastComments biraču stila komentara, zadržite **Comments** ili izaberite stil Collab Chat i nalepite tekst za čitanje, a zatim kliknite **Add**. Pogledajte [Stilovi komentara](#lti-commenting-styles).
5. Sačuvajte stranicu.

Ako se dugme External Tool ne pojavljuje u Rich Text editoru, Deep Linking je onemogućen za ovaj alat na ovom tenantu. Pogledajte zamke ispod.

**4. Vidljivost i dodele po sekcijama**

Schoology ograničava dostupnost alata po sekcijama kroz Course Options:

1. Iz kursa, kliknite **Course Options** > **External Tools**.
2. Za svaki instalirani LTI aplikaciju, kontrolišete da li je dostupna svim sekcijama kursa ili samo određenim sekcijama.
3. Da biste ograničili FastComments na određene sekcije, odčekirajte sekcije koje ne bi trebalo da vide alat.
4. Pristup na nivou sekcije takođe kontroliše koje sekcije vide stavku **Add Materials** > **External Tool** za FastComments.

**5. Šta studenti vide**

Studenti kliknu na FastComments materijal (ili skroluju do ugrađenog sadržaja) i dospevaju u diskusiju po nitima. SSO je automatski putem Schoology LTI lansiranja pod njihovim Schoology nalogom.

Mapiranje rola:

- Schoology `Administrator` -> FastComments admin
- Schoology `Instructor` -> FastComments moderator
- Schoology `Student` -> FastComments komentator

**6. Schoology zamke**

- **Samo Enterprise.** Personalni i besplatni Schoology nalozi ne mogu instalirati LTI 1.3 alate. Ako je vaš tenant na besplatnom nivou, opcija **External Tools** ne postoji u Course Options. Nadogradite na Schoology Enterprise da biste koristili FastComments.
- **Deep Linking onemogućen podrazumevano na nivou tenanta.** Neki Schoology tenant-i ograničavaju Deep Linking plasman na nivou organizacije. Kada je to slučaj, instruktori vide samo tok **Add Materials** > **External Tool**, a ne dugme External Tool u Rich Text editoru. Da bi omogućili ugrađivanje, sistemski administrator ide na **System Settings** > **Integration** > **LTI 1.3** > **FastComments** i omogućava plasman **Content Item / Deep Linking**, a zatim čuva.
- **Izmena dodele po sekciji.** Ako je FastComments dodeljen na nivou enterprise, ali ga instruktor ne vidi u **Add Materials**, sekcija kursa je isključena iz dodele na nivou organizacije. Zatražite od sistemskog administratora da doda sekciju u dodelu FastComments aplikacije.
- **Naziv materijala vs. identitet niti.** Preimenovanje materijala u Schoology ne pomera nit komentara. Niti su vezane za LTI resource link ID, pa preimenovanje zadržava istu nit; brisanje i ponovno kreiranje materijala kreira novu, praznu nit.