Ta vodnik obravnava dodajanje FastComments v tečaj Moodle 4.x, potem ko je skrbnik spletnega mesta registriral orodje in nastavil, da se prikaže v izbirniku dejavnosti. Če FastComments še ni registriran, si najprej oglejte vodnik za registracijo v Moodle.

#### Odpiranje tečaja v načinu urejanja

1. Prijavite se v Moodle kot Urejevalni učitelj (ali višja vloga) za tečaj.
2. Odprite tečaj.
3. Vklopite **Način urejanja** s stikalom v zgornjem desnem kotu glave tečaja.

Moodle 4.x je zamenjal starejši spustni meni "Dodaj dejavnost ali vir", ki ga je uporabljal 3.x, z celozaslonskim pogovornim oknom izbirnika dejavnosti. Moodle 4.5 ohranja isti izbirnik, a dodaja vrstico z zvezdicami/priljubljenimi na vrhu, tako da enkratno pripinanje FastComments pospeši dostop v kasnejših razdelkih.

#### Dodajanje dejavnosti FastComments

1. Pomaknite se do razdelka tečaja (tema ali teden), kamor spada razprava.
2. Kliknite **Dodaj dejavnost ali vir** na dnu tega razdelka.
3. V pogovornem oknu izbirnika izberite **FastComments**. Če ga ne vidite, pojdite na razdelek s pastmi spodaj.

Odpre se obrazec nastavitev dejavnosti. Pomembna polja:

- **Ime dejavnosti** (obvezno). Prikazuje se na strani tečaja in v ocenjevalniku. Primer: `Week 3 Discussion`.
- **Opis dejavnosti**. Neobvezen uvodni besedilo, prikazano nad niti komentarjev.
- **Prikaži opis na strani tečaja**. Označite to, če želite, da je opis viden brez klikanja v dejavnost.
- **Prednastavljeno orodje**. Nastavite na `FastComments` (samodejno izbrano, ko se zažene iz izbirnika). Ne spreminjajte.
- **Vsebnik zagona**. Nastavite na **Novo okno**. Glejte razdelek s pastmi za razlog, zakaj "Isto okno" ne deluje v nekaterih namestitvah Moodle.
- **URL orodja**, **Javni ključ**, **Deljena skrivnost**, **Parametri po meri**. Pustite prazno. Dinamična registracija je to obravnavala na ravni spletnega mesta.

Pomaknite se na dno in kliknite **Shrani in vrni se na tečaj** (ali **Shrani in prikaži** za takojšnje odpiranje dejavnosti).

Dejavnost se prikaže kot vrstica v razdelku z ikono FastComments. Študenti kliknejo vrstico, da odprejo nit komentarjev.

#### Vdelava FastComments v urejevalnik

Za nit znotraj strani, poglavja knjige, lekcije ali katerega koli drugega vira, ki uporablja urejevalnik Atto ali TinyMCE:

1. Odprite vir v načinu urejanja.
2. Postavite kazalec na mesto, kjer naj se nit prikaže.
3. V orodni vrstici urejevalnika kliknite gumb **LTI** / **Zunanje orodje**. V Atto je označen kot "Vstavi LTI Advantage vsebino". V TinyMCE (privzeto v Moodle 4.3+) je pod menijem **Več** kot **Zunanja orodja**.
4. Izberite **FastComments** s seznama orodij.
5. FastComments vpraša za slog komentiranja. Obdržite **Comments** za nit komentarjev ali izberite **Collab Chat** (ali **Collab Chat + Comments**) in prilepite besedilo za branje, ki naj ga študenti označijo in komentirajo. Kliknite **Add**. Glejte [Slogi komentiranja](#lti-commenting-styles).
6. Urejevalnik vstavi nadomestni blok LTI. Shranite vir.

Vsaka vdelana instanca je ločena nit, ključana na ID-ju elementa globoke povezave, tako da stran s tremi vdelavami FastComments dobi tri neodvisne niti.

#### Omejevanje dostopa in nastavitve skupin

Standardne nastavitve dejavnosti Moodle veljajo za dejavnosti FastComments:

- **Splošne nastavitve modula** > **Način skupin**. Nastavitev na **Ločene skupine** ali **Vidne skupine** sama po sebi ne razdeli FastComments na niti po skupinah. Način skupin v Moodle filtrira le ocenjevalnik in seznam članov. Za ločeno nit na skupino dodajte eno dejavnost FastComments na skupino in uporabite **Omeji dostop** za obseg vsake.
- **Omeji dostop** > **Dodaj omejitev**. Podpira standardne pogoje Moodle: **Datum**, **Ocena**, **Skupina**, **Združevanje skupin**, **Profil uporabnika** in gnezdene nize omejitev. Uporabite **Skupina**, da zaklenete dejavnost FastComments na eno skupino.
- **Dokončanje dejavnosti**. Nastavite na **Študentje morajo videti to dejavnost, da jo dokončajo**, če želite sledenje dokončanju. FastComments trenutno ne poroča o dogodku dokončanja nazaj v Moodle poleg zagona.

#### Preslikava vlog

FastComments bere LTI trditev `roles`, ki jo Moodle pošlje ob vsakem zagonu, in jo preslika takole:

- Moodle **Upravitelj** ali **Skrbnik spletnega mesta** -> FastComments **admin**
- Moodle **Urejevalni učitelj** ali **Neurejevalni učitelj** -> FastComments **moderator**
- Moodle **Študent** -> FastComments **commenter**
- Moodle **Gost** -> samo branje

Skrbniki lahko izbrišejo kateri koli komentar, blokirajo uporabnike in urejajo nastavitve niti. Moderatorji lahko izbrišejo in odobrijo komentarje znotraj niti, v katero so se zagnali. Vloge po meri v Moodle podedujejo preslikavo arhetipa, iz katerega so bile klonirane.

#### Kaj vidijo študenti

Študenti kliknejo dejavnost FastComments (ali se pomaknejo do vdelanega bloka znotraj strani ali knjige). Moodle pošlje njihovo identiteto FastComments prek LTI zagona:

- Brez prijavnega zaslona. FastComments jih prijavi z uporabo računa Moodle.
- Njihovo prikazano ime, e-pošta in avatar prihajajo iz Moodle.
- Nit je obsegana na `(Moodle site, course, resource link ID)`, tako da ista dejavnost, podvojena v drug tečaj, dobi svežo nit.
- Nitni odgovori, glasovanje in obvestila delujejo enako kot v samostojni niti FastComments.

#### Zaklepanje javnega dostopa (priporočeno)

Privzeto so podatki komentarjev FastComments javno berljivi. Vsak, ki lahko ugane URL niti ali API končno točko, si lahko ogleda njene komentarje, tudi zunaj Moodle. Za razprave v tečajih si skoraj zagotovo želite omejiti ogled samo na vpisane študente.

Odprite svojo <a href="https://fastcomments.com/auth/my-account/customize-widget" target="_blank">stran za prilagoditev pripomočka</a> in ustvarite pravilo z omogočeno možnostjo **Require SSO To View Comments**, nato nastavite varnostno raven na **Secure SSO**, da se niti lahko naložijo samo prek podpisanega LTI zagona.

Glejte [Zaščita niti komentarjev z enotno prijavo](/guide-customizations-and-configuration.html#sso-require-to-view-comments) za celoten postopek, vključno s tem, kako obsegati pravilo na eno domeno ali stran.

#### Pasti v Moodle

**FastComments manjka v izbirniku dejavnosti.** Skrbnik spletnega mesta je registriral orodje, a ni nastavil **Uporaba konfiguracije orodja** na **Prikaži v izbirniku dejavnosti in kot prednastavljeno orodje**. Popravite to pod **Administracija spletnega mesta** > **Vtičniki** > **Moduli dejavnosti** > **Zunanje orodje** > **Upravljanje orodij** > ikona zobnika na ploščici FastComments.

**Zagon ne uspe ali prikaže praznega okvirja, ko je nastavljeno na "Isto okno".** Piškotki seje Moodle privzeto uporabljajo `SameSite=Lax`, nekateri brskalniki pa jih odstranijo pri med spletnih mestih POST zahtevi, ki jo LTI 1.3 uporablja za vrnitev iz FastComments. Nastavite **Vsebnik zagona** na **Novo okno** pri dejavnosti. To je trda zahteva za vdelane FastComments znotraj strani ali knjige, saj pot zagona, vdelan v urejevalnik, vedno odpre novo okno.

**Trditev `iss` je URL spletnega mesta Moodle, ne ID najemnika.** FastComments uporablja URL spletnega mesta Moodle (vrednost konfiguracije `wwwroot`) kot LTI izdajatelja. Če se vaša instanca Moodle preseli na novo domeno ali spremenite `wwwroot`, obstoječe niti FastComments ostanejo vezane na stari izdajatelj in se ne bodo ujemale z novimi zagoni. Ponovno registrirajte orodje na novem URL-ju in po potrebi preselite nite prek skrbniškega vmesnika FastComments.

**Varnostna kopija in obnovitev dejavnosti.** Varnostno kopiranje tečaja in njegova obnovitev v nov tečaj ustvari nove ID-je povezav virov, tako da obnovljene dejavnosti FastComments začnejo s praznimi nitmi. Izvirni tečaj ohrani izvirne niti. To je namerno vedenje, ne napaka.

**Privzeto TinyMCE v Moodle 4.5.** Moodle 4.5 prihaja s TinyMCE kot privzetim urejevalnikom za nove namestitve. Gumb Zunanje orodje je pod menijem **Več** (`...`) in ne v glavni orodni vrstici. Starejša mesta, nadgrajena iz 4.1, obdržijo Atto, razen če skrbnik ni spremenil privzetega.