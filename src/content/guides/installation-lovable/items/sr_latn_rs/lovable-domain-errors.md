Vidžet može prikazati grešku autorizacije poput sledeće:

<div class="screenshot white-bg">
    <div class="title">Domain Configuration Missing</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-webflow-step-5.png" alt="Domain Configuration Missing" />
</div>

Ova greška znači da domen stranice nije na listi domena dozvoljenih za vaš FastComments nalog.

Dodajte svaki domen na kojem bi komentari trebalo da se učitavaju na [stranici za konfiguraciju domena](https://fastcomments.com/auth/my-account/configure-domains) vašeg naloga:

- Objavljena adresa, koja ima oblik `your-app.lovable.app`. Radni prostori na Business i Enterprise planovima mogu koristiti adrese oblika `app-name.workspace-subdomain.lovable.app`.
- Vaš prilagođeni domen, ako ga aplikacija ima. Lovable nudi prilagođene domene na plaćenim planovima. Kada je prilagođeni domen postavljen kao primarni domen, `lovable.app` adresa i ostali domeni aplikacije preusmeravaju na njega.
- Pregled, ako vidžet treba da se učitava i tamo. Pregled ima svoju adresu. Otvorite pregled u novom tabu i kopirajte ime hosta iz adresne trake pregledača.

Dodajte puno ime hosta, uključujući deo pre `lovable.app`. Ne dodavajte samo `lovable.app`, jer se aplikacije drugih Lovable korisnika objavljuju na istom domenu.

Ako promenite URL poddomen u podešavanjima Lovable projekta, objavljena aplikacija se premešta na novu `lovable.app` adresu. Dodajte novu adresu u vaš FastComments nalog.