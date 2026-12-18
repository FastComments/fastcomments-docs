#### Kako se komentari prikazuju u vašim tečajevima

Nakon što je LTI integracija omogućena i vanjska aplikacija instalirana, FastComments radi automatski na temelju postavljanja koja ste konfigurirali:

#### Prikaz zadatka (Assignment View)

Ako je omogućeno postavljanje **Assignment View**, komentari se automatski pojavljuju ispod svakog zadatka u tečaju. Studenti i nastavnici vide razgranatu sekciju komentara kada pregledavaju zadatak. Nije potrebna dodatna postavka za svaki zadatak.

Svaki zadatak dobiva vlastitu, odvojenu nit komentara.

#### Gumb u Rich Content Editoru

Ako je omogućeno postavljanje **Editor Button**, nastavnici mogu dodati FastComments u bilo koji sadržaj koji koristi Rich Content Editor:

1. Uredite **Stranicu**, **Kviz** ili **Obavijest**.
2. Na alatnoj traci Rich Content Editora kliknite gumb **FastComments**.
3. Odaberite stil komentiranja: **Comments**, **Collab Chat** ili **Collab Chat + Comments**. Za stilove Collab Chat, dajte lektiji naslov i zalijepite njezin tekst. Pogledajte [Stilovi komentiranja](#canvas-lms-commenting-styles).
4. Kliknite **Add**. FastComments je ugrađen u sadržaj.
5. Spremite stranicu.

Kada studenti pregledavaju stranicu, ugrađeni FastComments se učitava s niti jedinstvenom za tu stranicu.

#### Moduli

Nastavnici mogu dodati FastComments i kao stavku modula, što je uobičajeni način dodjele lektije Collab Chat:

1. Otvorite stranicu **Modules** tečaja.
2. Kliknite **+** na modulu za dodavanje stavke i odaberite **External Tool**.
3. Kliknite **FastComments** na popisu.
4. Odaberite stil komentiranja, a za Collab Chat dajte lektiji naslov i zalijepite njezin tekst. Kliknite **Add**.
5. Kliknite **Add Item**. Objavite stavku kada budete spremni da je studenti vide.

Canvas prikazuje naslov stranice stavke modula iz naslova lektije. Studenti otvaraju stavku i vide lektiju, s Collab Chatom priloženim uz nju.

**FastComments nije naveden pod External Tool?** Postavljanje stavke modula dodano je u prosincu 2026. Canvas čita postavljanja alata kada se Developer Key spremi, pa ključevi stvoreni prije toga nude samo postavljanja Assignment View i Editor Button. Canvas administrator to može dodati otvaranjem **Admin > Developer Keys**, uređivanjem FastComments ključa i ponovnim spremanjem kako bi Canvas ponovno učitao konfiguraciju s vašeg Configuration URL-a. Ako je FastComments bio instaliran putem Dynamic Registration prije toga, <a href="https://fastcomments.com/auth/my-account/help" target="_blank">kontaktirajte nas</a> i pomoći ćemo vam dodati postavljanje. U međuvremenu, Editor Button već nudi sve stilove komentiranja.

#### Automatski SSO

U svakom postavljanju, studenti su automatski prijavljeni putem svog Canvas računa. Imena, e-pošta i avatari sinkroniziraju se kroz LTI pokretanje, nije potreban zasebna prijava.

#### Ograničite javni pristup (preporučeno)

Prema zadanim postavkama, podaci komentara FastComments su javno čitljivi. Svatko tko može pogoditi URL niti ili API endpoint može vidjeti njezine komentare, čak i izvan Canvasa. Za diskusije u tečajevima gotovo sigurno želite ograničiti pregledavanje samo na upisane studente.

Otvorite svoju <a href="https://fastcomments.com/auth/my-account/customize-widget" target="_blank">stranicu za prilagodbu widgeta</a> i stvorite pravilo s omogućenom opcijom **Require SSO To View Comments**, a zatim postavite sigurnosnu razinu na **Secure SSO** kako bi se niti mogle učitati samo kroz potpisano LTI pokretanje.

Pogledajte [Zaštita niti komentara jedinstvenom prijavom (Single-Sign-On)](/guide-customizations-and-configuration.html#sso-require-to-view-comments) za potpuni vodič, uključujući kako ograničiti pravilo na jednu domenu ili stranicu.