Widget za komentare učitava proširenje samo kada njegova skripta dolazi s mjesta koje vaš račun dopušta. U suprotnom se proširenje preskače, a
ostatak widgeta se učitava normalno.

Proširenje se učitava kada je njegov `path` jedno od sljedećeg:

- Na domeni konfiguriranoj za vaš račun, na stranici <a href="https://fastcomments.com/auth/my-account/configure-domains" target="_blank">My Domains</a>.
- Skripta koju ste dodali u svoje dopuštene skripte.
- Na domeni koju ste dodali u svoje dopuštene domene, ili na njezinoj poddomeni.
- Na `localhost`, za razvoj.

#### Dopuštanje skripti i domena

Ako svoja proširenja hostirate negdje drugdje osim na vlastitoj stranici, na primjer na CDN-u, dodajte to mjesto na
stranici <a href="https://fastcomments.com/auth/my-account/extension-sources" target="_blank">Extension Sources</a>. Ova stranica nije u
izborniku nadzorne ploče. Možete je pronaći i upisivanjem `extension` u okvir za pretraživanje na vrhu nadzorne ploče. Morate biti administrator
računa da biste je otvorili.

[app-screenshot-start url='/auth/my-account/extension-sources'; selector = '.content'; alt='Stranica Extension Sources s popisom dopuštenih skripti i popisom dopuštenih domena, svaka s poljem za dodavanje novog'; title='Extension Sources' app-screenshot-end]

Postoje dva popisa:

- **Allowed Scripts** dopušta jednu skriptu prema njezinoj punoj `https` adresi, na primjer `https://cdn.jsdelivr.net/gh/my-company/my-extension@1.0.0/my-extension.min.js`.
  Query string se ignorira, tako da i dalje možete dodati nešto poput `?v=2` u `path` kako biste zaobišli predmemoriju.
- **Allowed Domains** dopušta svaku skriptu na domeni i njezinim poddomenama, na primjer `static.example.com`.

Svaki popis može imati do 100 unosa. Ne naplaćuju se kao domene, i widget za komentare se ne može koristiti na njima osim ako nisu također
konfigurirane pod My Domains.

Promjene mogu trebati do minutu da stupe na snagu.

#### Javni CDN-ovi

Proširenja mogu čitati i mijenjati sve u widgetu za komentare, pa dopuštajte samo mjesta kojima vjerujete.

Javni CDN-ovi i hostovi datoteka poput `cdn.jsdelivr.net`, `unpkg.com` i `raw.githubusercontent.com` ne mogu se dodati kao domena, jer tko god
može tamo objaviti skriptu. Umjesto toga dodajte adresu svoje skripte u Allowed Scripts, i uključite verziju u nju ako CDN to podržava.

#### Korištenje API-ja

Oba popisa dio su objekta `Tenant`, kao `allowedExtensionScripts` i `allowedExtensionDomains`. Možete ih postaviti
prilikom <a href="/guide-api.html#tenant-post">stvaranja</a> ili <a href="/guide-api.html#tenant-patch">ažuriranja</a> tenanta.

#### Moje proširenje se ne učitava

Provjerite:

- Da `path` počinje s `https://`.
- Da je domena u `path` konfigurirana za vaš račun, ili da je skripta ili njezina domena navedena na stranici Extension Sources.
- Da je `tenantId` u konfiguraciji widgeta račun na koji ste ga dodali.
- Da adresa u Allowed Scripts ima isti put kao ona koju koristite, uključujući velika i mala slova.