Ko je FastComments registriran na platformi, ga predavatelji dodajo vsebini tečaja s standardnimi tokovi zunanjih orodij platforme. Ta stran pokriva Sakai 23.x in Schoology Enterprise.

#### Zakleni javni dostop (priporočeno)

Privzeto so podatki komentarjev FastComments javno berljivi na obeh platformah. Vsak, ki ugane URL niti ali API končno točko, si lahko ogleda komentarje, tudi zunaj Sakai ali Schoology. Za diskusije v tečajih skoraj zagotovo želite omejiti ogled samo na vpisane študente.

Odprite svojo <a href="https://fastcomments.com/auth/my-account/customize-widget" target="_blank">stran za prilagoditve widgeta</a> in ustvarite pravilo z omogočeno možnostjo **Require SSO To View Comments**, nato nastavite varnostno raven na **Secure SSO**, da se niti lahko naložijo samo prek podpisanega LTI zagona.

Za celoten vodnik glejte [Zaščita niti komentarjev z enotno prijavo](/guide-customizations-and-configuration.html#sso-require-to-view-comments), vključno z omejitvijo pravila na eno domeno ali stran.

#### Sakai

**1. Dodajanje FastComments na spletno mesto**

Upravitelj mesta omogoči orodje za vsako mesto posebej:

1. Odprite mesto in kliknite **Site Info** v levi navigaciji.
2. Kliknite **Manage Tools**.
3. Pomaknite se na seznam **External Tools** in vklopite **FastComments**.
4. Kliknite **Continue**, preglejte seznam orodij in kliknite **Finish**.

FastComments se zdaj prikaže kot element leve navigacije na mestu.

**2. Prerazporeditev vnosa v levi navigaciji**

Pojdite na **Site Info** > **Tool Order**. Povlecite **FastComments** na želeno mesto in kliknite **Save**. Na tem zaslonu lahko tudi preimenujete oznako v navigaciji in jo skrijete pred študenti.

**3. Vgradnja v stran Lessons**

Če želite postaviti FastComments neposredno v stran Lessons namesto kot samostojno orodje v levi navigaciji:

1. Odprite orodje **Lessons** na mestu.
2. Kliknite **Add Content** > **Add External Tool**.
3. Izberite **FastComments** s seznama.
4. Če je FastComments med registracijo oglaševal Deep Linking, Sakai odpre izbirnik stila komentarjev FastComments: obdržite **Comments** ali izberite **Collab Chat** (ali **Collab Chat + Comments**) in prilepite branje, nato kliknite **Add**. Če Deep Linking ni bil oglaševan, Sakai vstavi privzeto povezavo zagona s komentarji.
5. Shranite element Lessons.

Vsaka vgrajena instanca dobi svojo nit, obseženo na to povezavo vira.

**4. Prilagoditve dovoljenj za dostop študentov**

Sakai nadzira zagona zunanjih orodij prek Realms. Da potrdite, da lahko študentje zaženejo FastComments:

1. Prijavite se kot skrbnik Sakai in odprite **Administration Workspace** > **Realms**.
2. Odprite ustrezen realm (na primer `!site.template.course` ali določen realm mesta).
3. Potrdite, da ima vloga `access` omogočen `lti.launch` in da so dovoljenja vloge v skupini **external.tools** podeljena.
4. Shranite realm.

Za preglasitve na ravni mesta lahko upravitelj prilagodi vidnost orodja po vlogah na **Site Info** > **Tool Order** tako, da skrije ali prikaže FastComments za posamezno vlogo.

**5. Kaj vidijo študentje**

Študentje kliknejo element FastComments v levi navigaciji (ali se pomaknejo do vgrajenega bloka Lessons) in pristanejo neposredno v nitenem pogledu komentarjev. SSO je samodejen: Sakai pošlje identiteto uporabnika v LTI zagonu in FastComments jih prijavi pod njihov račun Sakai.

Preslikava vlog:

- Sakai `Instructor` -> moderator FastComments
- Sakai `Admin` (skrbnik v Administration Workspace) -> skrbnik FastComments
- Sakai `Student` / `access` -> komentator FastComments

**6. Pasti pri Sakai**

- **Orodje ni vidno v Manage Tools.** Če se FastComments ne prikaže v seznamu External Tools, mora skrbnik Sakai odpreti register orodij (**Administration Workspace** > **External Tools** > **FastComments**) in nastaviti **Stealthed** na `false`. Skrita (stealthed) orodja so skrita v izbirniku Manage Tools za posamezno mesto.
- **Zagoni se pokvarijo v brskalnikih s skupno sejo.** CSRF žeton portala Sakai je vezan na sejo brskalnika. Če je študent prijavljen na dve Sakai mesti v različnih zavihkih ali ima zastarelo sejo, zagon vrne 403. Rešitev: zaprite druge zavihke Sakai, se odjavite, znova prijavite in ponovno zaženite. Skrbniki lahko tudi povečajo `sakai.csrf.token.cache.ttl`, če se to zgodi na celotnem grozdu.
- **Vgradnja v okvir.** Potrdite, da je `lti.frameheight` v `sakai.properties` dovolj velik (600 ali več), da nit komentarjev ni obrezana znotraj strani Lessons.

#### Schoology

Schoology Enterprise ima dva scenarija namestitve. Pred dodajanjem orodja v tečaj potrdite, kateri velja.

**1. Dva scenarija namestitve**

- **(a) Namestitev na ravni Enterprise.** Sistemski skrbnik Schoology je namestil FastComments na ravni organizacije in ga dodelil vsem tečajem ali določenim predlogam tečajev. Predavatelji preskočijo namestitev in gredo naravnost na "Add Materials".
- **(b) Samostojna namestitev predavatelja.** Predavatelj namesti orodje v posamezen tečaj prek **Course Options** > **External Tools** > **Install LTI Apps**. Samostojna namestitev zahteva, da je sistemski skrbnik najprej odobril aplikacijo FastComments na ravni organizacije.

**2. Dodajanje FastComments kot gradiva tečaja**

Znotraj tečaja:

1. Odprite tečaj in pojdite na **Materials**.
2. Kliknite **Add Materials** > **Add File/Link/External Tool**.
3. Izberite **External Tool**.
4. Izberite **FastComments** s seznama registriranih orodij.
5. Nastavite **Name** (to vidijo študentje v seznamu gradiv) in neobvezni **Description**.
6. Pustite **Enable Grading** (prenos ocen) **IZKLOPLJEN**. FastComments ne poroča ocen nazaj v Schoology, zato omogočanje prenosa ocen ustvari prazen stolpec v ocenjevalniku.
7. Kliknite **Submit**.

Gradivo se zdaj prikaže v seznamu gradiv tečaja in ob kliku odpre nit FastComments.

**3. Vgradnja v vrstico prek urejevalnika Rich Text**

Če je sistemski skrbnik med registracijo omogočil umestitev Deep Linking za FastComments, lahko predavatelji vgradijo nit komentarjev v katero koli polje Rich Text (navodila nalog, vsebine strani, pozive k diskusiji):

1. Odprite urejevalnik Rich Text na ciljni strani.
2. Kliknite ikono **External Tool** (sestavljanke) v orodni vrstici.
3. Izberite **FastComments**.
4. V izbirniku stila komentarjev FastComments obdržite **Comments** ali izberite stil Collab Chat in prilepite branje, nato kliknite **Add**. Glejte [Stili komentarjev](#lti-commenting-styles).
5. Shranite stran.

Če gumb External Tool ni prikazan v urejevalniku Rich Text, je Deep Linking za to orodje na tem najemniku onemogočen. Glejte pasti spodaj.

**4. Vidnost in dodelitve sekcij**

Schoology obsežuje razpoložljivost orodja na ravni sekcij prek Course Options:

1. Iz tečaja kliknite **Course Options** > **External Tools**.
2. Za vsako nameščeno LTI aplikacijo nadzorujete, ali je na voljo vsem sekcijam v tečaju ali samo določenim sekcijam.
3. Če želite omejiti FastComments na določene sekcije, odstranite kljukice pri sekcijah, ki naj orodja ne vidijo.
4. Dostop na ravni sekcije tudi nadzira, katere sekcije vidijo vnos **Add Materials** > **External Tool** za FastComments.

**5. Kaj vidijo študentje**

Študentje kliknejo gradivo FastComments (ali se pomaknejo do vgrajene vsebine) in pristanejo v niteni diskusiji. SSO je samodejen prek LTI zagona Schoology pod njihovim računom Schoology.

Preslikava vlog:

- Schoology `Administrator` -> skrbnik FastComments
- Schoology `Instructor` -> moderator FastComments
- Schoology `Student` -> komentator FastComments

**6. Pasti pri Schoology**

- **Samo Enterprise.** Osebni in brezplačni računi Schoology ne morejo namestiti orodij LTI 1.3. Če je vaš najemnik na brezplačni ravni, možnost **External Tools** ni na voljo v Course Options. Za uporabo FastComments nadgradite na Schoology Enterprise.
- **Deep Linking privzeto onemogočen na ravni najemnika.** Nekateri najemniki Schoology omejujejo umestitev Deep Linking na ravni organizacije. V tem primeru predavatelji vidijo samo tok **Add Materials** > **External Tool** in ne gumba External Tool v urejevalniku Rich Text. Za omogočanje vgradnje v vrstico sistemski skrbnik odpre **System Settings** > **Integration** > **LTI 1.3** > **FastComments** in omogoči umestitev **Content Item / Deep Linking**, nato shrani.
- **Preglasitev dodelitve na ravni sekcije.** Če je FastComments dodeljen na ravni enterprise, a ga predavatelj ne vidi v **Add Materials**, je sekcija tečaja izključena iz dodelitve na ravni organizacije. Prosite sistemskega skrbnika, da sekcijo doda v dodelitev aplikacije FastComments.
- **Ime gradiva v nasprotju z identiteto niti.** Preimenovanje gradiva v Schoology ne premakne niti komentarjev. Niti so ključane na ID povezave LTI vira, zato preimenovanje ohrani isto nit; brisanje in ponovno ustvarjanje gradiva ustvari novo, prazno nit.