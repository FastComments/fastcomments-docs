Ovaj vodič pokriva dodavanje FastComments-a u Moodle 4.x kurs nakon što je administrator sajta registrovao alat i podesio da se prikazuje u biraču aktivnosti. Ako FastComments još nije registrovan, prvo pogledajte vodič za registraciju na Moodle-u.

#### Otvorite kurs u režimu za uređivanje

1. Prijavite se na Moodle kao Editing Teacher (ili viša uloga) za dati kurs.
2. Otvorite kurs.
3. Uključite **Edit mode** pomoću prekidača u gornjem desnom uglu zaglavlja kursa.

Moodle 4.x je zamenio stari padajući meni "Add an activity or resource" koji je 3.x koristio dijalogom za biranje aktivnosti preko celog ekrana. Moodle 4.5 zadržava isti birač ali dodaje red sa ozvezdanim/favoritima na vrhu, tako da jednokratno zakačivanje FastComments-a omogućava brži pristup u kasnijim sekcijama.

#### Dodajte FastComments aktivnost

1. Skrolujte do sekcije kursa (tema ili nedelja) gde pripada diskusija.
2. Kliknite **Add an activity or resource** na dnu te sekcije.
3. U dijalogu birača, izaberite **FastComments**. Ako ga ne vidite, pređite na sekciju o zamkama ispod.

Otvara se forma sa podešavanjima aktivnosti. Bitna polja:

- **Activity name** (obavezno). Prikazuje se na stranici kursa i u evidenciji ocena. Primer: `Week 3 Discussion`.
- **Activity description**. Opcioni uvodni tekst koji se prikazuje iznad niti komentara.
- **Show description on course page**. Štiklirajte ovo ako želite da opis bude vidljiv bez klika na aktivnost.
- **Preconfigured tool**. Podesite na `FastComments` (automatski izabrano kada se pokreće iz birača). Ne menjajte.
- **Launch container**. Podesite na **New window**. Pogledajte sekciju o zamkama za objašnjenje zašto "Same window" ne radi u nekim Moodle implementacijama.
- **Tool URL**, **Public key**, **Shared secret**, **Custom parameters**. Ostavite prazno. Dynamic Registration je ovo obradio na nivou sajta.

Skrolujte na dno i kliknite **Save and return to course** (ili **Save and display** da odmah otvorite aktivnost).

Aktivnost se pojavljuje kao red u sekciji sa FastComments ikonom. Studenti klikću na red da otvore nit komentara.

#### Ugradite FastComments inline pomoću editora

Za nit unutar stranice (Page), poglavlja knjige (Book), lekcije (Lesson) ili bilo kog drugog resursa koji koristi Atto ili TinyMCE editor:

1. Otvorite resurs u režimu za uređivanje.
2. Postavite kursor na mesto gde bi nit trebalo da se pojavi.
3. U traci alata editora, kliknite dugme **LTI** / **External tool**. U Atto-u je označeno kao "Insert LTI Advantage content". U TinyMCE (podrazumevano u Moodle 4.3+) nalazi se pod menijem **More** kao **External tools**.
4. Izaberite **FastComments** sa liste alata.
5. FastComments traži stil komentara. Zadržite **Comments** za nit komentara, ili izaberite **Collab Chat** (ili **Collab Chat + Comments**) i nalepite tekst za čitanje koji studenti mogu da istaknu i diskutuju inline. Kliknite **Add**. Pogledajte [Commenting Styles](#lti-commenting-styles).
6. Editor ubacuje LTI placeholder blok. Sačuvajte resurs.

Svaka ugrađena instanca je posebna nit ključana na deep-link content item ID, tako da stranica sa tri FastComments ugradnje dobija tri nezavisne niti.

#### Ograničenje pristupa i podešavanja grupa

Standardna Moodle podešavanja aktivnosti primenjuju se na FastComments aktivnosti:

- **Common module settings** > **Group mode**. Podešavanje na **Separate groups** ili **Visible groups** samo po sebi ne deli FastComments na niti po grupama. Moodle-ov group mode filtrira samo evidenciju ocena i listu članova. Da biste vodili posebnu nit po grupi, dodajte jednu FastComments aktivnost po grupi i koristite **Restrict access** da ograničite svaku.
- **Restrict access** > **Add restriction**. Podržava standardne Moodle uslove: **Date**, **Grade**, **Group**, **Grouping**, **User profile** i ugnježdene skupove ograničenja. Koristite **Group** da zaključate FastComments aktivnost na jednu grupu.
- **Activity completion**. Podesite na **Students must view this activity to complete it** ako želite praćenje završetka. FastComments trenutno ne prijavljuje događaj završetka nazad u Moodle osim samog pokretanja.

#### Mapiranje uloga

FastComments čita LTI `roles` claim koji Moodle šalje pri svakom pokretanju i mapira ga na sledeći način:

- Moodle **Manager** ili **Site administrator** -> FastComments **admin**
- Moodle **Editing teacher** ili **Non-editing teacher** -> FastComments **moderator**
- Moodle **Student** -> FastComments **commenter**
- Moodle **Guest** -> samo za čitanje

Admini mogu da obrišu bilo koji komentar, da banuju korisnike i da uređuju podešavanja niti. Moderatori mogu da brišu i odobravaju komentare unutar niti u koju su pokrenuli. Prilagođene Moodle uloge nasleđuju mapiranje arhetipa iz koga su klonirane.

#### Šta studenti vide

Studenti klikću na FastComments aktivnost (ili skroluju do ugrađenog bloka unutar stranice ili knjige). Moodle šalje njihov identitet FastComments-u putem LTI pokretanja:

- Nema ekrana za prijavu. FastComments ih prijavljuje koristeći Moodle nalog.
- Njihovo ime za prikaz, email i avatar dolaze iz Moodle-a.
- Nit je opsegom ograničena na `(Moodle site, course, resource link ID)`, tako da ista aktivnost duplicirana u drugi kurs dobija svežu nit.
- Ugnježdeni odgovori, glasanje i notifikacije rade isto kao u samostalnoj FastComments niti.

#### Zaključajte javni pristup (preporučeno)

Podrazumevano, podaci o komentarima FastComments-a su javno čitljivi. Svako ko može da pogodi URL niti ili API endpoint može da vidi njene komentare, čak i van Moodle-a. Za diskusije na kursu gotovo sigurno želite da ograničite pregledanje samo na upisane studente.

Otvorite svoju <a href="https://fastcomments.com/auth/my-account/customize-widget" target="_blank">stranicu za prilagođavanje vidžeta</a> i napravite pravilo sa uključenim **Require SSO To View Comments**, zatim podesite bezbednosni nivo na **Secure SSO** tako da niti mogu da se učitaju samo kroz potpisano LTI pokretanje.

Pogledajte [Protecting Comment Threads With Single-Sign-On](/guide-customizations-and-configuration.html#sso-require-to-view-comments) za kompletan vodič, uključujući kako da ograničite pravilo na jedan domen ili stranicu.

#### Moodle zamke

**FastComments nedostaje u biraču aktivnosti.** Administrator sajta je registrovao alat ali nije podesio **Tool configuration usage** na **Show in activity chooser and as a preconfigured tool**. Ispravite ovo pod **Site administration** > **Plugins** > **Activity modules** > **External tool** > **Manage tools** > ikona zupčanika na FastComments pločici.

**Pokretanje ne uspeva ili prikazuje prazan okvir kada je podešeno na "Same window".** Moodle-ovi session kolačići koriste `SameSite=Lax` podrazumevano, i neki pregledači ih uklanjaju na cross-site POST zahtevu koji LTI 1.3 koristi za povratak sa FastComments-a. Podesite **Launch container** na **New window** za aktivnost. Ovo je obavezan zahtev za ugrađeni FastComments unutar stranice ili knjige, pošto put pokretanja ugrađen u editor uvek otvara novi prozor.

**`iss` claim je URL Moodle sajta, a ne tenant ID.** FastComments koristi URL Moodle sajta (vrednost `wwwroot` konfiguracije) kao LTI issuer. Ako se vaša Moodle instanca presele na novi domen ili promenite `wwwroot`, postojeće FastComments niti ostaju vezane za stari issuer i neće se poklapati sa novim pokretanjima. Ponovo registrujte alat na novi URL i migrirajte nite kroz FastComments admin ako je potrebno.

**Bekap i restore aktivnosti.** Bekapovanje kursa i njegov restore u novi kurs kreira nove resource link ID-jeve, tako da obnovljene FastComments aktivnosti počinju sa praznim nitima. Originalni kurs zadržava originalne niti. Ovo je namerno ponašanje, a ne greška.

**Moodle 4.5 TinyMCE podrazumevano.** Moodle 4.5 dolazi sa TinyMCE kao podrazumevanim editorom za nove instalacije. Dugme External tool nalazi se pod menijem **More** (`...`) umesto u glavnoj traci alata. Stariji sajtovi nadograđeni sa 4.1 zadržavaju Atto osim ako admin nije promenio podrazumevano.