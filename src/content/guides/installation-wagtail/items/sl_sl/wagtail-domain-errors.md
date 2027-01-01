Pripomoček lahko prikaže napako avtorizacije, kot je ta:

<div class="screenshot white-bg">
    <div class="title">Manjka konfiguracija domene</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-webflow-step-5.png" alt="Manjka konfiguracija domene" />
</div>

Ta napaka pomeni, da domena strani ni na seznamu domen, dovoljenih za vaš FastComments račun.

Dodajte domeno, iz katere je serviran vaš Wagtail spletni site, na [strani za konfiguracijo domen](https://fastcomments.com/auth/my-account/configure-domains) vašega računa. Če ima projekt več spletnih mest pod `Settings` → `Sites`, ali ločeno staging domeno, dodajte vsako domeno, ki naj nalaga komentarje.

Pripomoček deluje na `localhost` brez dodajanja kot domena.