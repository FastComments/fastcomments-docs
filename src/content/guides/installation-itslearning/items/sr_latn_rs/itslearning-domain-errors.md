Vidžet može da prikaže grešku autorizacije kao što je sledeća:

<div class="screenshot white-bg">
    <div class="title">Nedostaje konfiguracija domena</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-webflow-step-5.png" alt="Nedostaje konfiguracija domena" />
</div>

Ova greška znači da domen stranice nije na listi domena dozvoljenih za vaš FastComments nalog.

LTI pokretanje iz itslearning učitava nit komentara na stranici koju servira `fastcomments.com`, tako da itslearning domen ne treba dodavati za LTI pokretanja.

Ako takođe ugrađujete FastComments vidžet kod direktno na drugim stranicama, dodajte domen tih stranica na [stranici za konfiguraciju domena](https://fastcomments.com/auth/my-account/configure-domains) svog naloga.