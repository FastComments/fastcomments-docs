Vidžet može prikazati grešku autorizacije kao što je sledeća:

<div class="screenshot white-bg">
    <div class="title">Nedostaje konfiguracija domena</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-webflow-step-5.png" alt="Nedostaje konfiguracija domena" />
</div>

Ova greška znači da domen stranice nije na listi domena dozvoljenih za vaš FastComments nalog.

Dodajte domen sa koga se vaš Wagtail sajt servira na [stranici za konfiguraciju domena](https://fastcomments.com/auth/my-account/configure-domains) vašeg naloga. Ako projekat ima više sajtova pod `Settings` → `Sites`, ili odvojeni staging domen, dodajte svaki domen sa koga treba učitavati komentare.

Vidžet radi na `localhost` bez dodavanja kao domen.