Kada administrator registruje FastComments kao LTI 1.3 Advantage alat i odobri politike institucije, nastavnici ga dodaju u kurseve kroz standardne Blackboard tačke plasmana. Tačni koraci se razlikuju između Ultra Course View i Original Course View, pa su oba pokrivena u nastavku.

#### Ultra Course View

Ultra Course View je podrazumevani u Blackboard Learn SaaS od 2026. godine.

1. Otvorite kurs i idite na stranicu **Course Content**.
2. Postavite kursor ili dodirnite mesto u strukturi gde želite da se nađe nit komentara i kliknite na ljubičasto dugme **+** (Add content).
3. Izaberite **Content Market**. Panel Content Market prikazuje sve odobrene LTI alate i plasmane Building Block za vašu instituciju.
4. Pronađite pločicu **FastComments** i kliknite na nju. Blackboard kreira stavku sadržaja na poziciji gde ste otvorili meni **+**.
5. Stavka se pojavljuje u strukturi kao unos "Visible to students" po defaultu za nastavnike koji imaju isključenu opciju **Hide from students** kao lični podrazumevani parametar. Ako je vaš podrazumevani parametar **Hidden**, stavka se kreira skrivena, a vi promenite selektor vidljivosti u redu stavke kada budete spremni.
6. Da biste preimenovali stavku, kliknite na naslov u strukturi i unesite novi naziv. Naslov koji studenti vide u strukturi je nezavisan od identifikatora FastComments niti, pa je preimenovanje bezbedno u svakom trenutku.

Ako ne vidite **Content Market** kao opciju, vaša institucija je sakrila taj plasman. Isti izbornik možete dostići i kroz **More tools** u istom meniju **+**, u grupi **LTI Tools**.

#### Original Course View

Original Course View je i dalje podržan u Learn SaaS i ostaje primarno iskustvo za samostalno hostovane Learn 9.1 sajtove na Q4 2024 CU liniji izdanja.

1. Otvorite kurs i uđite u **Content Area** (na primer, podrazumevanu **Information** ili **Content** oblast u meniju kursa).
2. Uključite **Edit Mode** prekidačem u gornjem desnom uglu stranice.
3. Kliknite **Build Content** u traci sa akcijama.
4. U podmeniju **Learning Tools** kliknite **FastComments**. Podmeni Learning Tools se popunjava iz plasmana LTI 1.3 alata nakon što administrator registruje alat. Ako ga ne vidite, pogledajte sekciju o zamkama u nastavku.
5. Na formi **Create FastComments** podesite:
   - **Name**: naziv koji studenti vide u oblasti sadržaja.
   - **Description**: opcion tekst prikazan iznad ugrađene niti.
   - **Permit Users to View this Content**: prekidač dostupnosti Da/Ne.
   - **Track Number of Views**: omogućite ako želite Blackboard statistiku pregleda po stavci. FastComments vodi sopstvenu analitiku nezavisno.
   - **Date and Time Restrictions**: opciono okviri **Display After** / **Display Until**.
6. Pošaljite. Alat se pojavljuje kao klikabilna stavka u oblasti sadržaja.

#### Ugrađivanje unutar stavke ili dokumenta

U oba prikaza kursa, nastavnici ugrađuju FastComments inline unutar tela stavke (Item), dokumenta (Document) ili bilo kog polja sa bogatim tekstom kroz LTI Advantage dugme Content Editor-a.

Ultra Course View:

1. Kreirajte ili izmenite **Document**.
2. Kliknite **Add content** unutar tela dokumenta na mestu gde želite da se nit pojavi.
3. U traci alata editora otvorite meni **Insert content** i kliknite **Content Market** (ulazna tačka za LTI Advantage / Deep Linking).
4. Izaberite **FastComments**. FastComments traži stil komentara: zadržite **Comments**, ili izaberite **Collab Chat** (ili **Collab Chat + Comments**) i nalepite tekst za čitanje. Kliknite **Add**, i Blackboard ubacuje ugrađeni blok u telo dokumenta na poziciji kursora. Vidite [Stilove komentara](#lti-commenting-styles).
5. Sačuvajte dokument. Studenti vide nit renderovanu inline dok skroluju pored nje.

Original Course View:

1. Izmenite bilo koju stavku sa telom bogatog teksta.
2. U traci alata Content Editor-a kliknite na plus ikonicu **Add Content** i izaberite **Content Market** (označeno kao **Add Content from External Tool** u starijim Q4 2024 CU verzijama).
3. Izaberite **FastComments**, odaberite stil komentara i kliknite **Add**. Editor ubacuje blok rezervisanog mesta koji referencira deep-linked resurs.
4. Pošaljite stavku.

Svaki deep-link ugrađeni blok proizvodi sopstvenu FastComments nit, tako da stavka sa dva ugrađena FastComments bloka ima dva nezavisna toka komentara.

#### Vidljivost, uslovi objavljivanja i ograničenja grupa

FastComments stavke sadržaja se ponašaju kao bilo koja druga Blackboard stavka sadržaja kada su u pitanju pravila kontrole pristupa složena preko njih.

- Ultra: kliknite na selektor vidljivosti u redu (**Visible to students**, **Hidden from students**, **Conditional availability**). Conditional availability podržava okvire datuma/vremena, pravila performansi nad stavkama u ocenjivanju i pravila članstva nad grupama kursa.
- Original: otvorite kontekstualni meni stavke i izaberite **Adaptive Release** ili **Adaptive Release: Advanced** da ograničite alat po datumu, članstvu, oceni ili statusu pregleda. Koristite **Set Group Availability** na stavci da ograničite na konkretne grupe kursa.

FastComments poštuje ono što Blackboard kapija odluči. Ako Blackboard sakrije stavku od studenta, LTI pokretanje se nikada ne dešava za tog studenta i on se ne pojavljuje u moderatorskom prikazu.

#### Ponašanje ocenjivanja (Gradebook)

FastComments ne šalje ocene nazad preko LTI Advantage Assignment and Grade Services. Nijedna kolona za ocene se ne kreira automatski za FastComments stavke sadržaja.

Ako je vaš Blackboard tenant konfigurisan da automatski kreira kolonu u ocenjivanju za svaku novu stavku sadržaja bez obzira na metapodatke ocenjivanja, prazna kolona se svejedno pojavljuje. Da je sakrijete:

- Ultra: otvorite **Gradebook**, kliknite na zaglavlje kolone, izaberite **Edit** i isključite **Show to students** i **Include in calculations**. Ili koristite **Delete** ako vaša institucija dozvoljava brisanje kolona za neocenjene stavke.
- Original: otvorite **Grade Center**, kliknite na strelicu kolone, izaberite **Hide from Users (on/off)** i opciono **Hide from Instructor View** pod **Column Organization**.

#### Šta studenti vide

Kada student otvori FastComments stavku ili skroluje do ugrađenog bloka:

1. Blackboard pokreće LTI 1.3 poruku ka FastComments. Student je prijavljen preko SSO koristeći svoj Blackboard identitet (ime, email, avatar, uloga) bez viđanja forme za prijavu.
2. Nit komentara se renderuje u iframe-u. Grupisanje, odgovori, pominjanja i reakcije su svi dostupni na osnovu podešavanja widget-a za komentare konfigurisanih u FastComments.
3. Njihovi komentari se pripisuju njihovom Blackboard nalogu. Ako student kasnije izmeni ime ili sliku u Blackboard-u, sledeće pokretanje ažurira FastComments profil.

Mapiranje uloga sa Blackboard na FastComments:

- **System Administrator** i **Course Builder** se mapiraju na FastComments **admin**.
- **Instructor** i **Teaching Assistant** se mapiraju na FastComments **moderator**.
- **Student**, **Guest** i **Observer** se mapiraju na FastComments **commenter**.

Moderatori vide kontrole za moderaciju (pin, hide, ban, delete) inline na svakom komentaru u niti.

#### Zaključavanje javnog pristupa (preporučeno)

Po defaultu, FastComments podaci o komentarima su javno čitljivi. Svako ko može da pogodi URL niti ili API endpoint može videti njene komentare, čak i van Blackboard-a. Za diskusije na kursu gotovo sigurno želite da ograničite pregledanje samo na upisane studente.

Otvorite svoju <a href="https://fastcomments.com/auth/my-account/customize-widget" target="_blank">stranicu za prilagođavanje widget-a</a> i kreirajte pravilo sa omogućenim **Require SSO To View Comments**, zatim postavite bezbednosni nivo na **Secure SSO** kako bi niti mogle da se učitavaju samo kroz potpisano LTI pokretanje.

Vidite [Zaštitu niti komentara jedinstvenom prijavom (SSO)](/guide-customizations-and-configuration.html#sso-require-to-view-comments) za kompletan vodič, uključujući kako da ograničite pravilo na jedan domen ili stranicu.

#### Opseg niti (Thread Scoping)

FastComments definiše opseg svake niti po **(Blackboard host, course ID, resource link ID)**. Dve FastComments stavke u istom kursu proizvode dve niti. Ista stavka kopirana u dva okvira kursa (na primer, kroz course copy) proizvodi dve niti, jer Blackboard izdaje novi resource link ID tokom kopiranja. Da zadržite deljenu nit kroz kopije kursa, koristite Deep Linking sa eksplicitnim thread URN konfigurisanim u FastComments pre pokretanja kopiranja.

#### Blackboard-specifične zamke

**FastComments pločica nedostaje u Build Content meniju (Original) ili Content Market (Ultra).** Administrator je odobrio alat, ali je ostavio politiku institucije koja blokira relevantan plasman. Idite na **Administrator Panel** > **Integrations** > **LTI Tool Providers**, izmenite FastComments unos i potvrdite da su i **Course Content Tool** (Original) i **Course Content Tool - allow students** / **Deep Linking content tool** (Ultra) plasmani omogućeni. Sačuvajte i osvežite stranicu kursa.

**Greška "Tool not configured for this context" ili "Tool is not deployed" pri pokretanju.** Opseg deployment-a registrovan tokom dinamičke registracije se ne poklapa sa kontekstom institucije kojoj kurs pripada. U Blackboard unosu dobavljača alata proverite da se **Deployment ID** poklapa sa onim što FastComments prikazuje na svojoj LTI 1.3 Configuration stranici za ovaj tenant. Ako se razlikuju, obrišite plasman i ponovo pokrenite dinamičku registraciju sa svežeg URL-a za registraciju (<a href="https://fastcomments.com/auth/my-account/lti-config" target="_blank">preuzmite ga ovde</a>).

**Visina iframe-a deluje fiksirana ili sadržaj biva odsečen.** Neki Blackboard tenant-i dolaze sa strogom Content Security Policy koja blokira podrazumevanu LTI iframe-resize postMessage poruku. FastComments emituje i Canvas-stil poruku `lti.frameResize` i IMS spec-formu `org.imsglobal.lti.frameResize` poruku radi maksimalne kompatibilnosti, ali tenant-nivo CSP override blokira listener na roditeljskoj strani. Zatražite od administratora da potvrdi da je `*.fastcomments.com` na LTI allowlist-i alata i da nijedan prilagođeni CSP header ne uklanja postMessage događaje. Promena veličine tada radi bez dalje konfiguracije.

**Kopija kursa duplira niti.** Blackboard course copy izdaje nove resource link ID-ove za LTI plasmane, pa kopirani kursevi počinju sa praznim nitima. Ovo je očekivano. Ako treba da kopirani kurs nasledi originalnu nit, podesite Deep Linking sa eksplicitnim thread URN pre kopiranja, ili kontaktirajte FastComments podršku za masovno remapiranje ID-ova niti.

**Student vidi generičku Blackboard grešku pri pokretanju.** Uzrok je nedostajući ili zastareli `email` claim. Potvrdite da politika institucije za FastComments ima **Role**, **Name** i **Email Address** omogućeno pod **User Fields to Send**. Sačuvajte, zatim pokrenite ponovo u svežoj sesiji pregledača.