Widget može prikazati autorizacijsku pogrešku poput sljedeće:

<div class="screenshot white-bg">
    <div class="title">Nedostaje konfiguracija domene</div>
    <img class="screenshot-image" src="/images/installation-guides/installation-guide-webflow-step-5.png" alt="Nedostaje konfiguracija domene" />
</div>

Ova pogreška znači da domena stranice nije na popisu domena dopuštenih za vaš FastComments račun.

Dodajte svaku domenu koja bi trebala učitavati komentare na [stranici za konfiguraciju domena](https://fastcomments.com/auth/my-account/configure-domains) vašeg računa:

- Objavljena adresa, koja ima oblik `your-app.lovable.app`. Radni prostori na Business i Enterprise planovima mogu koristiti adrese oblika `app-name.workspace-subdomain.lovable.app`.
- Vaša prilagođena domena, ako je aplikacija ima. Lovable nudi prilagođene domene na plaćenim planovima. Kada je prilagođena domena postavljena kao primarna domena, `lovable.app` adresa i ostale domene aplikacije preusmjeravaju se na nju.
- Pregled, ako widget treba učitavati i tamo. Pregled ima vlastitu adresu. Otvorite pregled u novoj kartici i kopirajte naziv hosta iz adresne trake preglednika.

Dodajte puni naziv hosta, uključujući dio prije `lovable.app`. Nemojte dodavati samo `lovable.app`, jer su na istoj domeni objavljene aplikacije drugih Lovable korisnika.

Ako promijenite URL poddomenu u postavkama Lovable projekta, objavljena aplikacija prelazi na novu `lovable.app` adresu. Dodajte novu adresu u svoj FastComments račun.