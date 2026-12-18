Ko je skrbnik registriral FastComments kot orodje LTI 1.3 Advantage in odobril pravilnice institucije, ga predavatelji dodajajo v predmete prek standardnih mestih umestitve v Blackboardu. Natančni koraki se razlikujejo med Ultra Course View in Original Course View, zato sta spodaj opisana oba.

#### Ultra Course View

Ultra Course View je privzet v Blackboard Learn SaaS od leta 2026.

1. Odprite predmet in pojdite na stran **Course Content**.
2. Postavite kazalec ali se dotaknite mesta, kjer želite, da se v orisu pojavi nit komentarjev, in kliknite vijolični gumb **+** (Add content).
3. Izberite **Content Market**. Plošča Content Market navaja vsa odobrena orodja LTI in umestitve Building Block za vašo institucijo.
4. Poiščite ploščico **FastComments** in kliknite nanjo. Blackboard ustvari vsebinski element na mestu, kjer ste odprli meni **+**.
5. Element se v orisu privzeto prikaže kot vnos "Visible to students" za predavatelje, ki imajo možnost **Hide from students** izklopljeno kot osebno privzetost. Če je vaša privzetost **Hidden**, se element ustvari skrit in vidnost preklopite v vrstici elementa, ko ste pripravljeni.
6. Za preimenovanje elementa kliknite naslov v orisu in vpišite novo oznako. Naslov, ki ga študentje vidijo v orisu, je neodvisen od identifikatorja niti FastComments, zato je preimenovanje varno kadar koli.

Če možnost **Content Market** ne vidite, jo je institucija skrila. Do istega izbirnika lahko dostopate tudi prek **More tools** v istem meniju **+** pod skupino **LTI Tools**.

#### Original Course View

Original Course View je še vedno podprt v Learn SaaS in ostaja primarna izkušnja za samogostiteljska mesta Learn 9.1 na izdajah Q4 2024 CU.

1. Odprite predmet in vstopite v **Content Area** (na primer privzeto območje **Information** ali **Content** v meniju predmeta).
2. Vklopite **Edit Mode** s stikalom v zgornjem desnem kotu strani.
3. V akcijski vrstici kliknite **Build Content**.
4. Pod menijem **Learning Tools** kliknite **FastComments**. Meni Learning Tools se napolni z umestitvami orodij LTI 1.3, ko skrbnik registrira orodje. Če ga ne vidite, glejte spodnji razdelek o pasteh.
5. Na obrazcu **Create FastComments** nastavite:
   - **Name**: oznaka, ki jo študentje vidijo v vsebinskem območju.
   - **Description**: neobvezen besedilo, prikazano nad vgrajeno nitjo.
   - **Permit Users to View this Content**: stikalo razpoložljivosti Da/Ne.
   - **Track Number of Views**: omogočite, če želite statistiko ogledov po elementih v Blackboardu. FastComments vodi svojo analitiko neodvisno.
   - **Date and Time Restrictions**: neobvezna okna **Display After** / **Display Until**.
6. Oddajte. Orodje se prikaže kot klikaten element v vsebinskem območju.

#### Vgrajevanje znotraj elementa ali dokumenta

V obeh pogledih predmeta predavatelji vgradijo FastComments v besedilo elementa, dokumenta ali katerega koli polja z obogatenim besedilom prek gumba LTI Advantage v urejevalniku vsebine.

Ultra Course View:

1. Ustvarite ali uredite **Document**.
2. Kliknite **Add content** znotraj telesa dokumenta, kjer želite, da se nit prikaže.
3. V orodji vrstici urejevalnika odprite meni **Insert content** in kliknite **Content Market** (vhodna točka LTI Advantage / Deep Linking).
4. Izberite **FastComments**. FastComments vpraša za slog komentiranja: obdržite **Comments**, ali izberite **Collab Chat** (ali **Collab Chat + Comments**) in prilepite branje. Kliknite **Add**, in Blackboard vstavi vgrajen blok v telo dokumenta na položaju kazalca. Glejte [Commenting Styles](#lti-commenting-styles).
5. Shranite dokument. Študentje vidijo nit, upodobljeno v besedilu, ko se po njej pomikajo.

Original Course View:

1. Uredite kateri koli element z obogatenim besedilom.
2. V orodji vrstici urejevalnika vsebine kliknite ikono plus **Add Content** in izberite **Content Market** (v starejših Q4 2024 CU označeno kot **Add Content from External Tool**).
3. Izberite **FastComments**, določite slog komentiranja in kliknite **Add**. Urejevalnik vstavi nadomestni blok, ki se sklicuje na globoko povezano vsebino.
4. Oddajte element.

Vsak globoko povezan vgrajen blok ustvari svojo nit FastComments, tako da element z dvema vgrajenima blokoma FastComments ima dva neodvisna toka komentarjev.

#### Vidnost, pogoji objave in omejitve skupin

Vsebinski elementi FastComments se obnašajo kot kateri koli drug element vsebine Blackboard za pravila nadzora dostopa, ki so nanje naložena.

- Ultra: kliknite izbirnik vidnosti v vrstici (**Visible to students**, **Hidden from students**, **Conditional availability**). Pogojna razpoložljivost podpira okna datumov/časov, pravila uspešnosti glede na elemente ocenjevalnika in pravila članstva glede na skupine predmeta.
- Original: odprite kontekstni meni elementa in izberite **Adaptive Release** ali **Adaptive Release: Advanced**, da orodje omejite po datumu, članstvu, oceni ali statusu pregleda. Uporabite **Set Group Availability** na elementu za omejitev na določene skupine predmeta.

FastComments spoštuje, kar koli odloči Blackboardova vrata. Če Blackboard skrije element pred študentom, se zagon LTI za tega študenta sploh ne zgodi in ta se ne prikaže v moderatorskem pogledu.

#### Obnašanje ocenjevalnika

FastComments ne poroča ocen nazaj prek storitev LTI Advantage Assignment and Grade Services. Za vsebinske elemente FastComments ni samodejno ustvarjen stolpec ocen.

Če je vaš najemnik Blackboard nastavljen tako, da samodejno ustvari stolpec ocenjevalnika za vsak nov vsebinski element ne glede na metapodatke ocenjevanja, se vseeno prikaže prazen stolpec. Da ga skrijete:

- Ultra: odprite **Gradebook**, kliknite glavo stolpca, izberite **Edit** in izklopite **Show to students** ter **Include in calculations**. Ali uporabite **Delete**, če vaša institucija dovoljuje brisanje stolpcev za neocenjene elemente.
- Original: odprite **Grade Center**, kliknite puščico stolpca, izberite **Hide from Users (on/off)** in po želji **Hide from Instructor View** pod **Column Organization**.

#### Kaj vidijo študentje

Ko študent odpre element FastComments ali se pomika do vgrajenega bloka:

1. Blackboard zažene sporočilo LTI 1.3 do FastComments. Študent je prijavljen prek SSO z uporabo svoje Blackboard identitete (ime, e-pošta, avatar, vloga), ne da bi videl obrazec za prijavo.
2. Nit komentarjev se upodobi v iframe. Razvejanje, odgovori, omembe in reakcije so vse na voljo glede na nastavitve pripomočka za komentarje, nastavljene v FastComments.
3. Njihovi komentarji so pripisani njihovemu računu Blackboard. Če študent kasneje v Blackboardu uredi svoje ime ali fotografijo, naslednji zagon posodobi profil FastComments.

Preslikava vlog iz Blackboarda v FastComments:

- **System Administrator** in **Course Builder** se preslikata v FastComments **admin**.
- **Instructor** in **Teaching Assistant** se preslikata v FastComments **moderator**.
- **Student**, **Guest** in **Observer** se preslikajo v FastComments **commenter**.

Moderatorji vidijo kontrole moderiranja (pripni, skrij, prepovej, izbriši) v vrstici ob vsakem komentarju v niti.

#### Zakleni javni dostop (priporočeno)

Privzeto so podatki komentarjev FastComments javno berljivi. Vsakdo, ki lahko ugane URL niti ali API končno točko, si lahko ogleda njene komentarje, tudi zunaj Blackboarda. Za razprave v predmetih si skoraj zagotovo želite omejiti ogled samo na vpisane študente.

Odprite svojo <a href="https://fastcomments.com/auth/my-account/customize-widget" target="_blank">stran za prilagoditev pripomočka</a> in ustvarite pravilo z omogočeno možnostjo **Require SSO To View Comments**, nato nastavite varnostno raven na **Secure SSO**, da se niti lahko naložijo samo prek podpisanega zagona LTI.

Glejte [Protecting Comment Threads With Single-Sign-On](/guide-customizations-and-configuration.html#sso-require-to-view-comments) za popoten vodnik, vključno s tem, kako obseg pravila omejiti na eno domeno ali stran.

#### Obseg niti

FastComments določa obseg vsake niti z **(gostitelj Blackboard, ID predmeta, ID povezave vira)**. Dva elementa FastComments v istem predmetu ustvarita dve niti. Isti element, kopiran v dve lupini predmeta (na primer prek kopije predmeta), ustvari dve niti, ker Blackboard med kopiranjem izda nov ID povezave vira. Da ohranite skupno nit med kopijami predmeta, uporabite Deep Linking z izrecno nastavljenim URN niti v FastComments, preden zaženete kopiranje.

#### Pasti, specifične za Blackboard

**Ploščica FastComments manjka v meniju Build Content (Original) ali Content Market (Ultra).** Skrbnik je odobril orodje, a je pravilnica institucije blokirala ustrezno umestitev. Pojdite na **Administrator Panel** > **Integrations** > **LTI Tool Providers**, uredite vnos FastComments in potrdite, da sta omogočeni umestitvi **Course Content Tool** (Original) in **Course Content Tool - allow students** / **Deep Linking content tool** (Ultra). Shranite in osvežite stran predmeta.

**Napaka "Tool not configured for this context" ali "Tool is not deployed" ob zagonu.** Obseg uvedbe, registriran med dinamično registracijo, se ne ujema s kontekstom institucije, kateri pripada predmet. V vnosu ponudnika orodij v Blackboardu preverite, ali se **Deployment ID** ujema s tem, kar FastComments prikazuje na svoji strani LTI 1.3 Configuration za tega najemnika. Če se razlikujeta, izbrišite umestitev in ponovno izvedite dinamično registracijo iz svežega URL-ja registracije (<a href="https://fastcomments.com/auth/my-account/lti-config" target="_blank">pridobite ga tukaj</a>).

**Višina iframe je videti fiksna ali pa se vsebina odreže.** Nekateri najemniki Blackboarda imajo strogo Content Security Policy, ki blokira privzeto sporočilo postMessage za spreminjanje velikosti LTI iframe. FastComments odda tako sporočilo v stilu Canvas `lti.frameResize` kot sporočilo po specifikaciji IMS `org.imsglobal.lti.frameResize` za največjo združljivost, a preglasitev CSP na ravni najemnika blokira poslušalca na starševski strani. Prosite skrbnika, naj potrdi, da je `*.fastcomments.com` na dovolilnem seznamu orodij LTI in da nobena prilagojena glava CSP ne odstranjuje dogodkov postMessage. Spreminjanje velikosti potem deluje brez dodatne nastavitve.

**Kopija predmeta podvoji niti.** Kopija predmeta v Blackboardu izda nove ID-je povezav virov za umestitve LTI, zato kopirani predmeti začnejo s praznimi nitmi. To je pričakovano. Če želite, da kopirani predmet podeduje izvirno nit, nastavite Deep Linking z izrecnim URN niti pred kopiranjem, ali pa se obrnite na podporo FastComments za množično preslikavo ID-jev niti.

**Študent ob zagonu vidi splošno napako Blackboarda.** Vzrok je manjkajoča ali zastarela trditev `email`. Potrdite, da ima pravilnica institucije za FastComments pod **User Fields to Send** omogočene **Role**, **Name** in **Email Address**. Shranite, nato znova zaženite v sveži seji brskalnika.