#### Kako se komentari pojavljuju u vašim kursevima

Kada je LTI integracija omogućena i kada je spoljašnja aplikacija instalirana, FastComments radi automatski na osnovu plasmana koje ste konfigurisali:

#### Prikaz zadatka (Assignment View)

Ako je plasman **Assignment View** omogućen, komentari se automatski pojavljuju ispod svakog zadatka u kursu. Studenti i instruktori vide sekciju sa nitima komentara kada pregledaju zadatak. Nije potrebna dodatna podešavanja po zadatku.

Svaki zadatak dobija svoju odvojenu nit komentara.

#### Dugme Rich Content Editor

Ako je plasman **Editor Button** omogućen, instruktori mogu da dodaju FastComments na bilo koji sadržaj koji koristi Rich Content Editor:

1. Uredite **Page**, **Quiz** ili **Announcement**.
2. U traci sa alatkama Rich Content Editor kliknite na dugme **FastComments**.
3. Izaberite stil komentara: **Comments**, **Collab Chat** ili **Collab Chat + Comments**. Za stilove Collab Chat, dajte čitanju naslov i nalepite njegov tekst. Pogledajte [Stilovi komentara](#canvas-lms-commenting-styles).
4. Kliknite **Add**. FastComments je ugrađen u sadržaj.
5. Sačuvajte stranicu.

Kada studenti pregledaju stranicu, ugrađeni FastComments se učitava sa niti jedinstvenom za tu stranicu.

#### Moduli

Instruktori takođe mogu da dodaju FastComments kao stavku modula, što je uobičajen način za dodeljivanje Collab Chat čitanja:

1. Otvorite stranicu **Modules** kursa.
2. Kliknite **+** na modulu da dodate stavku i izaberite **External Tool**.
3. Kliknite **FastComments** u listi.
4. Izaberite stil komentara, a za Collab Chat dajte čitanju naslov i nalepite njegov tekst. Kliknite **Add**.
5. Kliknite **Add Item**. Objavite stavku kada budete spremni da je studenti vide.

Canvas prikazuje naslov stranice stavke modula iz naslova čitanja. Studenti otvaraju stavku i vide čitanje, sa Collab Chat-om priloženim na njega.

**FastComments nije naveden pod External Tool?** Plasman stavke modula je dodat u decembru 2026. Canvas čita plasmane alata kada se Developer Key sačuva, tako da ključevi kreirani pre tog datuma nude samo plasmane Assignment View i Editor Button. Canvas administrator može da ga doda otvaranjem **Admin > Developer Keys**, uređivanjem FastComments ključa i ponovnim čuvanjem, tako da Canvas ponovo učita konfiguraciju sa vašeg Configuration URL-a. Ako je FastComments instaliran preko Dynamic Registration pre tog datuma, <a href="https://fastcomments.com/auth/my-account/help" target="_blank">kontaktirajte nas</a> i pomоći ćemo vam da dodate plasman. Editor Button u međuvremenu već nudi svaki stil komentara.

#### Automatski SSO

U svakom plasmanu, studenti se automatski prijavljuju preko svog Canvas naloga. Imena, imejlovi i avatari se sinhronizuju kroz LTI launch, nije potreban odvojeni login.

#### Ograničite javni pristup (Preporučeno)

Podrazumevano, podaci o komentarima FastComments su javno čitljivi. Svako ko može da pogodi URL niti ili API endpoint može da vidi njene komentare, čak i van Canvas-a. Za diskusije u kursu gotovo sigurno želite da ograničite pregledanje samo na upisane studente.

Otvorite svoju <a href="https://fastcomments.com/auth/my-account/customize-widget" target="_blank">stranicu za prilagođavanje vidžeta</a> i kreirajte pravilo sa omogućenom opcijom **Require SSO To View Comments**, a zatim postavite bezbednosni nivo na **Secure SSO** tako da niti mogu da se učitaju samo kroz potpisani LTI launch.

Pogledajte [Zaštita niti komentara pomoću Single-Sign-On](/guide-customizations-and-configuration.html#sso-require-to-view-comments) za kompletan vodič, uključujući kako da ograničite pravilo na jedan domen ili stranicu.