Widget za komentarje naloži razširitev le, če njen skript prihaja iz mesta, ki ga vaš račun dovoljuje. V nasprotnem primeru je razširitev preskočena in
preostanek widgeta se naloži normalno.

Razširitev se naloži, kadar je njen `path` eno od naslednjega:

- Na domeni, konfigurirani za vaš račun, na strani <a href="https://fastcomments.com/auth/my-account/configure-domains" target="_blank">My Domains</a>.
- Skript, ki ste ga dodali med dovoljenimi skripti.
- Na domeni, ki ste jo dodali med dovoljene domene, ali na njeni poddomeni.
- Na `localhost`, za razvoj.

#### Dovoljevanje skriptov in domen

Če svoje razširitve gostite drugje kot na svojem spletnem mestu, na primer na CDN-ju, dodajte to mesto na
strani <a href="https://fastcomments.com/auth/my-account/extension-sources" target="_blank">Extension Sources</a>. Ta stran ni v
meniju nadzorne plošče. Najdete jo lahko tudi tako, da v iskalno polje na vrhu nadzorne plošče vpišete `extension`. Za odpiranje morate biti
skrbnik računa.

[app-screenshot-start url='/auth/my-account/extension-sources'; selector = '.content'; alt='Stran Extension Sources s seznamom dovoljenih skriptov in seznamom dovoljenih domen, vsaka s poljem za dodajanje novega'; title='Extension Sources' app-screenshot-end]

Obstajata dva seznama:

- **Allowed Scripts** dovoljuje en skript po njegovem polnem naslovu `https`, na primer `https://cdn.jsdelivr.net/gh/my-company/my-extension@1.0.0/my-extension.min.js`.
  Niz poizvedbe je ignoriran, zato lahko v `path` dodate npr. `?v=2`, da obidete predpomnilnike.
- **Allowed Domains** dovoljuje vsak skript na domeni in njenih poddomenah, na primer `static.example.com`.

Vsak seznam ima lahko do 100 vnosov. Niso obračunani kot domene, widget za komentarje pa se na njih ne more uporabljati, razen če so
konfigurirani tudi pod My Domains.

Spremembe lahko začnejo veljati do minuto kasneje.

#### Javni CDN-ji

Razširitve lahko berejo in spreminjajo vse v widgetu za komentarje, zato dovolite le mesta, ki jim zaupate.

Javnih CDN-jev in gostiteljev datotek, kot so `cdn.jsdelivr.net`, `unpkg.com` in `raw.githubusercontent.com`, ni mogoče dodati kot domeno, ker lahko
kdorkoli tam objavi skript. Namesto tega dodajte naslov svojega skripta med Allowed Scripts in vključite različico, če jo CDN podpira.

#### Uporaba API-ja

Oba seznama sta del objekta `Tenant`, kot `allowedExtensionScripts` in `allowedExtensionDomains`. Nastavite ju lahko
ob <a href="/guide-api.html#tenant-post">ustvarjanju</a> ali <a href="/guide-api.html#tenant-patch">posodabljanju</a> najemnika (tenant).

#### Moja razširitev se ne naloži

Preverite, ali:

- `path` se začne z `https://`.
- Domena v `path` je konfigurirana za vaš račun, ali pa je skript ali njegova domena naveden na strani Extension Sources.
- `tenantId` v konfiguraciji widgeta je račun, na katerega ste jo dodali.
- Naslov v Allowed Scripts ima enako pot kot tisti, ki ga uporabljate, vključno z velikimi in malimi črkami.