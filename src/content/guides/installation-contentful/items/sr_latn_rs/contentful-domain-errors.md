Vidžet može prikazati grešku autorizacije kao što je sledeća:

<div class="screenshot white-bg">
    <div class="title">Domain Configuration Missing</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-webflow-step-5.png" alt="Domain Configuration Missing" />
</div>

Ova greška znači da domen stranice nije na listi domena dozvoljenih za vaš FastComments nalog.

Dodajte domen frontend-a koji prikazuje vaše Contentful unose na [stranici za konfiguraciju domena](https://fastcomments.com/auth/my-account/configure-domains) vašeg naloga. Nije potrebno dodavati Contentful-ove sopstvene domene, jer se vidžet izvršava na stranicama frontend-a. Ako se sajt servira i sa drugih domena, kao što su staging ili preview deployment-i, dodajte i te domene.