#### Kako se komentarji prikažejo v vaših tečajih

Ko je integracija LTI omogočena in je zunanja aplikacija nameščena, FastComments deluje samodejno glede na postavitve, ki ste jih nastavili:

#### Pogled naloge

Če je postavitev **Assignment View** omogočena, se komentarji samodejno prikažejo pod vsako nalogo v tečaju. Študentje in izvajalci vidijo razdeljen odsek komentarjev, ko si ogledajo nalogo. Dodatna nastavitev za posamezno nalogo ni potrebna.

Vsaka naloga dobi svojo ločeno nit komentarjev.

#### Gumb v urejevalniku obogatenih vsebin

Če je postavitev **Editor Button** omogočena, lahko izvajalci dodajo FastComments k vsebini, ki uporablja urejevalnik obogatenih vsebin (Rich Content Editor):

1. Uredite **stran**, **kviz** ali **objavo**.
2. V orodni vrstici urejevalnika obogatenih vsebin kliknite gumb **FastComments**.
3. Izberite slog komentiranja: **Comments**, **Collab Chat** ali **Collab Chat + Comments**. Pri slogih Collab Chat vnesite naslov branja in prilepite njegovo besedilo. Glejte [Slogi komentiranja](#canvas-lms-commenting-styles).
4. Kliknite **Add**. FastComments je vgrajen v vsebino.
5. Shranite stran.

Ko študentje odprejo stran, se vgrajeni FastComments naloži z nito, ki je edinstvena za to stran.

#### Moduli

Izvajalci lahko FastComments dodajo tudi kot element modula, kar je običajen način za dodelitev branja Collab Chat:

1. Odprite stran **Modules** tečaja.
2. Kliknite **+** na modulu za dodajanje elementa in izberite **External Tool**.
3. Na seznamu kliknite **FastComments**.
4. Izberite slog komentiranja, pri Collab Chat pa vnesite naslov branja in prilepite njegovo besedilo. Kliknite **Add**.
5. Kliknite **Add Item**. Objavite element, ko ste pripravljeni, da ga študentje vidijo.

Canvas prikaže naslov strani elementa modula iz naslova branja. Študentje odprejo element in vidijo branje, kateremu je pritrjen Collab Chat.

**FastComments ni naveden pod External Tool?** Postavitev elementa modula je bila dodana decembra 2026. Canvas prebere postavitve orodja, ko je shranjen Developer Key, zato ključi, ustvarjeni pred tem datumom, ponujajo le postavitvi Assignment View in Editor Button. Canvas skrbnik jo lahko doda tako, da odpre **Admin > Developer Keys**, uredi ključ FastComments in ga znova shrani, da Canvas ponovno naloži konfiguracijo iz vašega Configuration URL. Če je bil FastComments nameščen prek Dynamic Registration pred tem datumom, nas <a href="https://fastcomments.com/auth/my-account/help" target="_blank">kontaktirajte</a> in vam bomo pomagali dodati postavitev. V tem času gumb Editor Button že ponuja vse sloge komentiranja.

#### Samodejni SSO

V vsaki postavitvi so študentje samodejno prijavljeni prek svojega računa Canvas. Imena, e-poštni naslovi in avatarji so sinhronizirani prek zagona LTI, ločena prijava ni potrebna.

#### Omejitev javnega dostopa (priporočeno)

Privzeto so podatki komentarjev FastComments javno berljivi. Vsak, ki lahko ugotovi URL niti ali API končno točko, si lahko ogleda njene komentarje, tudi zunaj Canvas. Za razprave v tečajih si skoraj zagotovo želite omejiti ogled le na vpisane študente.

Odprite svojo <a href="https://fastcomments.com/auth/my-account/customize-widget" target="_blank">stran za prilagoditev pripomočka</a> in ustvarite pravilo z omogočeno možnostjo **Require SSO To View Comments**, nato pa nastavite varnostno raven na **Secure SSO**, da bodo niti mogoče naložiti le prek podpisanega zagona LTI.

Glejte [Zaščita niti komentarjev z enotno prijavo](/guide-customizations-and-configuration.html#sso-require-to-view-comments) za celoten postopek, vključno s tem, kako pravilo omejiti na eno domeno ali stran.