Pripomoček lahko prikaže napako avtorizacije, kot je naslednja:

<div class="screenshot white-bg">
    <div class="title">Manjka konfiguracija domene</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-webflow-step-5.png" alt="Manjka konfiguracija domene" />
</div>

Ta napaka pomeni, da domena strani ni na seznamu domen, dovoljenih za vaš FastComments račun.

Dodajte vsako domeno, na kateri naj se nalagajo komentarji, na [strani za konfiguracijo domen](https://fastcomments.com/auth/my-account/configure-domains) vašega računa:

- Objavljeni naslov, ki ima obliko `your-app.lovable.app`. Delovni prostori na paketih Business in Enterprise lahko uporabljajo naslove oblike `app-name.workspace-subdomain.lovable.app`.
- Vaša lastna domena, če jo aplikacija ima. Lovable ponuja lastne domene na plačljivih paketih. Ko je lastna domena nastavljena kot primarna domena, se naslov `lovable.app` in druge domene aplikacije preusmerijo nanjo.
- Predogled, če naj se pripomoček nalaga tudi tam. Predogled ima svoj naslov. Odprite predogled v novem zavihku in kopirajte ime gostitelja iz naslovne vrstice brskalnika.

Dodajte celotno ime gostitelja, vključno z delom pred `lovable.app`. Ne dodajte samega `lovable.app`, ker so na isti domeni objavljene aplikacije drugih uporabnikov Lovable.

Če spremenite poddomeno URL v nastavitvah projekta Lovable, se objavljena aplikacija preseli na nov naslov `lovable.app`. Dodajte nov naslov v svoj FastComments račun.