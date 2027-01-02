Widget za komentare učitava ekstenziju samo kada njen skripta dolazi sa mesta koje vaš nalog dozvoljava. U suprotnom, ekstenzija se preskače i
ostatak widgeta se učitava normalno.

Ekstenzija se učitava kada je njen `path` jedno od sledećeg:

- Na domenu konfigurisanom za vaš nalog, na stranici <a href="https://fastcomments.com/auth/my-account/configure-domains" target="_blank">My Domains</a>.
- Skripta koju ste dodali u svoje dozvoljene skripte.
- Na domenu koji ste dodali u svoje dozvoljene domene, ili na njegov poddomen.
- Na `localhost`, za razvoj.

#### Dozvoljavanje skripti i domena

Ako hostujete svoje ekstenzije negde drugde osim na svom sajtu, na primer na CDN-u, dodajte to mesto na
stranici <a href="https://fastcomments.com/auth/my-account/extension-sources" target="_blank">Extension Sources</a>. Ova stranica nije u
meniju kontrolne table. Možete je pronaći i tako što ćete ukucati `extension` u polje za pretragu na vrhu kontrolne table. Morate biti
administrator naloga da biste je otvorili.

[app-screenshot-start url='/auth/my-account/extension-sources'; selector = '.content'; alt='Stranica Extension Sources sa listom dozvoljenih skripti i listom dozvoljenih domena, svaka sa poljem za dodavanje novog'; title='Extension Sources' app-screenshot-end]

Postoje dve liste:

- **Allowed Scripts** dozvoljava jednu skriptu po njenoj punoj `https` adresi, na primer `https://cdn.jsdelivr.net/gh/my-company/my-extension@1.0.0/my-extension.min.js`.
  Query string se ignoriše, tako da i dalje možete dodati nešto poput `?v=2` u `path` da biste zaobišli keš.
- **Allowed Domains** dozvoljava svaku skriptu na domenu i njegovim poddomenima, na primer `static.example.com`.

Svaka lista može imati do 100 unosa. Oni se ne naplaćuju kao domeni, i widget za komentare se ne može koristiti na njima osim ako nisu takođe
konfigurisani pod My Domains.

Promene mogu da trebaju do minut da stupe na snagu.

#### Javni CDN-ovi

Ekstenzije mogu da čitaju i menjaju sve u widgetu za komentare, pa dozvolite samo mesta kojima verujete.

Javni CDN-ovi i hostovi fajlova kao što su `cdn.jsdelivr.net`, `unpkg.com` i `raw.githubusercontent.com` ne mogu se dodati kao domen, jer bilo ko
može tamo objaviti skriptu. Umesto toga dodajte adresu svoje skripte u Allowed Scripts, i uključite verziju u nju ako CDN to podržava.

#### Korišćenje API-ja

Obe liste su deo `Tenant` objekta, kao `allowedExtensionScripts` i `allowedExtensionDomains`. Možete ih postaviti prilikom
<a href="/guide-api.html#tenant-post">kreiranja</a> ili <a href="/guide-api.html#tenant-patch">ažuriranja</a> tenanta.

#### Moja ekstenzija se ne učitava

Proverite da li:

- `path` počinje sa `https://`.
- Domen u `path` je konfigurisan za vaš nalog, ili je skripta ili njen domen naveden na stranici Extension Sources.
- `tenantId` u konfiguraciji widgeta je nalog na koji ste je dodali.
- Adresa u Allowed Scripts ima isti put kao ona koju koristite, uključujući velika i mala slova.