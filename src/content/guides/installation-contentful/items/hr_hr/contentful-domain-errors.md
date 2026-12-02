Widget može prikazati grešku autorizacije poput sljedeće:

<div class="screenshot white-bg">
    <div class="title">Nedostaje konfiguracija domene</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-webflow-step-5.png" alt="Nedostaje konfiguracija domene" />
</div>

Ova greška znači da domena stranice nije na popisu domena dopuštenih za vaš FastComments račun.

Dodajte domenu frontend-a koji prikazuje vaše Contentful unose na [stranici za konfiguraciju domena](https://fastcomments.com/auth/my-account/configure-domains) vašeg računa. Contentful-ove vlastite domene nije potrebno dodavati, jer se widget izvršava na stranicama frontend-a. Ako se stranica poslužuje i s drugih domena, poput staging ili preview implementacija, dodajte i te domene.