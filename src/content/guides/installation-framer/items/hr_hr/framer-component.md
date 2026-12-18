Najlakši način za dodavanje FastComments u Framer je FastComments kodna komponenta. Ne zahtijeva kod, a veličinu prilagođava niti komentara, tako da nema fiksiranih visina koje treba upravljati.

1. Otvorite [FastComments na Framer Marketplaceu](https://www.framer.com/marketplace/components/fastcomments/) i dodajte ga u svoj projekt.
2. Postavite komponentu na stranicu. Da bi svaki blog post ili druga CMS stavka imala vlastitu nit, postavite je na predložak stranice CMS zbirke umjesto toga.
3. Uz odabranu komponentu, postavite **Tenant ID** u panelu svojstava desno. Svoj Tenant ID možete pronaći na [fastcomments.com/auth/my-account/api-secret](https://fastcomments.com/auth/my-account/api-secret).
4. [Dodajte domenu svoje stranice u svoj FastComments račun](https://fastcomments.com/auth/my-account/configure-domains), uključujući vašu `framer.website` ili `framer.app` domenu ako je koristite, a zatim objavite svoju stranicu.

<div class="screenshot white-bg">
    <div class="title">Svojstva FastComments komponente</div>
    <img class="screenshot-image" src="/images/installation-guides/framer-component-properties.png" alt="Svojstva FastComments komponente" />
</div>

Framer platno prikazuje mjesto rezervirano za komponentu. Živi widget radi u Pregledu i na vašoj objavljenoj stranici.

Izvorni kod komponente nalazi se na [GitHubu](https://github.com/FastComments/fastcomments-framer) ako biste radije ručno zalijepili kod u novu datoteku.