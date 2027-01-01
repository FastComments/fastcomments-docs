Widget može prikazati grešku autorizacije poput sljedeće:

<div class="screenshot white-bg">
    <div class="title">Nedostaje konfiguracija domene</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-webflow-step-5.png" alt="Nedostaje konfiguracija domene" />
</div>

Ova greška znači da domena stranice nije na popisu domena dopuštenih za vaš FastComments račun.

Dodajte domenu s koje se poslužuje vaša Wagtail stranica na [stranici za konfiguraciju domena](https://fastcomments.com/auth/my-account/configure-domains) vašeg računa. Ako projekt ima više stranica pod `Settings` → `Sites`, ili zasebnu staging domenu, dodajte svaku domenu koja treba učitavati komentare.

Widget radi na `localhost` bez dodavanja kao domena.