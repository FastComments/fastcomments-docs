#### Kako se komentarji prikažejo v vaših tečajih

Ko je integracija LTI omogočena in je zunanja aplikacija nameščena, FastComments deluje samodejno glede na umestitve, ki ste jih nastavili:

#### Pogled naloge

Če je omogočena umestitev **Assignment View**, se komentarji samodejno prikažejo pod vsako nalogo v tečaju. Študentje in izvajalci vidijo razvejani odsek za komentarje, ko si ogledajo nalogo. Dodatna nastavitev za posamezno nalogo ni potrebna.

Vsaka naloga dobi svojo ločeno nit komentarjev.

#### Gumb v urejevalniku obogatenih vsebin

Če je omogočena umestitev **Editor Button**, lahko izvajalci dodajo FastComments k vsaki vsebini, ki uporablja urejevalnik obogatenih vsebin (Rich Content Editor):

1. Uredite **Stran**, **Kviz** ali **Obvestilo**.
2. V orodni vrstici urejevalnika obogatenih vsebin kliknite gumb **FastComments**.
3. Izberite slog komentiranja: **Comments**, **Collab Chat** ali **Collab Chat + Comments**. Za sloge Collab Chat vnesite naslov branja in prilepite njegovo besedilo. Glejte [Slogi komentiranja](#canvas-lms-commenting-styles).
4. Kliknite **Add**. FastComments je vgrajen v vsebino.
5. Shranite stran.

Ko študentje ogledajo stran, se vgrajeni FastComments naloži z nito, ki je edinstvena za to stran.

**Vidite povezavo FastComments namesto tega?** Pred decembrom 2026 je gumb v urejevalniku vstavil povezavo do diskusije namesto da bi jo vgrajil. Te povezave še vedno delujejo: študentje lahko iz njih odprejo diskusijo. Če jo želite vgraditi v stran, dodajte FastComments znova z gumbom v urejevalniku. Vgrajena nit je nova, zato obdržite staro povezavo, če že ima diskusijo, ki bi jo študentje še morali najti.

#### Moduli

Izvajalci lahko dodajo FastComments tudi kot element modula, kar je običajen način za dodelitev branja Collab Chat:

1. Odprite stran **Modules** tečaja.
2. Kliknite **+** na modulu za dodajanje elementa in izberite **External Tool**.
3. Na seznamu kliknite **FastComments**.
4. Izberite slog komentiranja, za Collab Chat pa vnesite naslov branja in prilepite njegovo besedilo. Kliknite **Add**.
5. Kliknite **Add Item**. Element objavite, ko ste pripravljeni, da ga študentje vidijo.

Canvas prikaže naslov strani elementa modula iz naslova branja. Študentje odprejo element in vidijo branje, k njemu pa je pritrjen Collab Chat.

**FastComments ni naveden pod External Tool?** Umestitev elementa modula je bila dodana decembra 2026. Canvas prebere umestitve orodja, ko se shrani Developer Key, zato ključi, ustvarjeni pred tem časom, ponujajo le umestitvi Assignment View in Editor Button. Canvas skrbnik jo lahko doda tako, da odpre **Admin > Developer Keys**, uredi ključ FastComments in ga znova shrani, da Canvas ponovno naloži konfiguracijo iz vašega Configuration URL. Če je bil FastComments nameščen prek Dynamic Registration pred tem časom, <a href="https://fastcomments.com/auth/my-account/help" target="_blank">stopite v stik z nami</a> in vam bomo pomagali dodati umestitev. Gumb v urejevalniku v tem času že ponuja vse sloge komentiranja.

#### Samodejni SSO

V vsaki umestitvi so študentje samodejno prijavljeni prek svojega računa Canvas. Imena, e-poštni naslovi in avatarji se sinhronizirajo prek zagona LTI, ločena prijava ni potrebna.

#### Omejitev javnega dostopa (priporočeno)

Privzeto so podatki komentarjev FastComments javno berljivi. Vsak, ki lahko ugane URL niti ali API končno točko, si lahko ogleda njene komentarje, tudi zunaj Canvas. Za diskusije v tečajih si skoraj zagotovo želite omejiti ogled le na vpisane študente.

Odprite svojo <a href="https://fastcomments.com/auth/my-account/customize-widget" target="_blank">stran za prilagoditev pripomočka</a> in ustvarite pravilo z omogočeno možnostjo **Require SSO To View Comments**, nato pa nastavite varnostno raven na **Secure SSO**, da se niti lahko naložijo le prek podpisanega zagona LTI.

Glejte [Zaščita niti komentarjev z enotno prijavo](/guide-customizations-and-configuration.html#sso-require-to-view-comments) za celoten postopek, vključno s tem, kako pravilo obsegati na eno domeno ali stran.