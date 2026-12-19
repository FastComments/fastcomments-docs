#### Kako se komentari prikazuju u vašim tečajevima

Nakon što je LTI integracija omogućena i vanjska aplikacija instalirana, FastComments radi automatski na temelju postavki koje ste konfigurirali:

#### Prikaz zadataka (Assignment View)

Ako je omogućen plasman **Assignment View**, komentari se automatski pojavljuju ispod svakog zadatka u tečaju. Studenti i nastavnici vide razdvojeni dio s komentarima kada pregledavaju zadatak. Nije potrebna dodatna postavka za svaki zadatak.

Svaki zadatak dobiva vlastitu, odvojenu nit komentara.

#### Gumb Rich Content Editor

Ako je omogućen plasman **Editor Button**, nastavnici mogu dodati FastComments u bilo koji sadržaj koji koristi Rich Content Editor:

1. Uredite **Stranicu**, **Kviz** ili **Obavijest**.
2. Na alatnoj traci Rich Content Editor kliknite gumb **FastComments**.
3. Odaberite stil komentiranja: **Comments**, **Collab Chat** ili **Collab Chat + Comments**. Za stilove Collab Chat, dodijelite čitanju naslov i zalijepite njegov tekst. Pogledajte [Stilovi komentiranja](#canvas-lms-commenting-styles).
4. Kliknite **Add**. FastComments je ugrađen u sadržaj.
5. Spremite stranicu.

Kada studenti pregledavaju stranicu, ugrađeni FastComments učitava se s niti jedinstvenom za tu stranicu.

**Vidite FastComments poveznicu umjesto toga?** Prije prosinca 2026. gumb u editoru umetnuo je poveznicu na raspravu umjesto da je ugradi. Te poveznice i dalje rade: studenti mogu otvoriti raspravu iz njih. Da biste je ugradili u stranicu, ponovno dodajte FastComments pomoću gumba u editoru. Ugrađena nit je nova, pa zadržite staru poveznicu ako već ima raspravu koju studenti trebaju i dalje moći pronaći.

#### Moduli

Nastavnici mogu dodati FastComments i kao stavku modula, što je uobičajeni način dodjele čitanja Collab Chat:

1. Otvorite stranicu **Modules** tečaja.
2. Kliknite **+** na modulu za dodavanje stavke i odaberite **External Tool**.
3. Kliknite **FastComments** na popisu.
4. Odaberite stil komentiranja, a za Collab Chat dodijelite čitanju naslov i zalijepite njegov tekst. Kliknite **Add**.
5. Kliknite **Add Item**. Objavite stavku kada budete spremni da je studenti vide.

Canvas prikazuje naslov stranice stavke modula iz naslova čitanja. Studenti otvaraju stavku i vide čitanje, s Collab Chat priloženim uz njega.

**FastComments nije naveden pod External Tool?** Plasman stavke modula dodan je u prosincu 2026. Canvas čita plasmane alata kada se Developer Key spremi, pa ključevi stvoreni prije toga nude samo plasmane Assignment View i Editor Button. Canvas administrator to može dodati otvaranjem **Admin > Developer Keys**, uređivanjem FastComments ključa i ponovnim spremanjem kako bi Canvas ponovno učitao konfiguraciju s vašeg Configuration URL-a. Ako je FastComments instaliran putem Dynamic Registration prije toga, <a href="https://fastcomments.com/auth/my-account/help" target="_blank">kontaktirajte nas</a> i pomoći ćemo vam dodati plasman. U međuvremenu Editor Button već nudi sve stilove komentiranja.

#### Automatski SSO

U svakom plasmanu studenti su automatski prijavljeni putem svog Canvas računa. Imena, e-pošta i avatari sinkroniziraju se kroz LTI pokretanje, nije potrebna zasebna prijava.

#### Ograničite javni pristup (preporučeno)

Prema zadanim postavkama, podaci o komentarima FastComments javno su čitljivi. Svatko tko može pogoditi URL niti ili API endpoint može vidjeti njene komentare, čak i izvan Canvasa. Za rasprave u tečajevima gotovo sigurno želite ograničiti pregledavanje samo na upisane studente.

Otvorite svoju <a href="https://fastcomments.com/auth/my-account/customize-widget" target="_blank">stranicu za prilagodbu widgeta</a> i stvorite pravilo s omogućenom opcijom **Require SSO To View Comments**, a zatim postavite sigurnosnu razinu na **Secure SSO** kako bi se niti mogle učitati samo kroz potpisano LTI pokretanje.

Pogledajte [Zaštita niti komentara jedinstvenom prijavom (Single-Sign-On)](/guide-customizations-and-configuration.html#sso-require-to-view-comments) za potpuno objašnjenje, uključujući kako ograničiti pravilo na jednu domenu ili stranicu.