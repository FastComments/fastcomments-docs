Najlakši način da dodate FastComments u Framer je FastComments code komponenta. Ne zahteva kod, i sama se dimenzionira prema thread-u komentara, tako da nema fiksnih visina koje treba podesiti.

1. Otvorite [FastComments na Framer Marketplace-u](https://www.framer.com/marketplace/components/fastcomments/) i dodajte je u svoj projekat.
2. Prevucite komponentu na stranicu. Da biste svakom blog postu ili drugom CMS stavci dali sopstveni thread, prevucite je na CMS collection page template umesto toga.
3. Sa izabranom komponentom, podesite **Tenant ID** u panelu sa svojstvima desno. Svoj Tenant ID možete pronaći na [fastcomments.com/auth/my-account/api-secret](https://fastcomments.com/auth/my-account/api-secret).
4. [Dodajte domen svog sajta u svoj FastComments nalog](https://fastcomments.com/auth/my-account/configure-domains), uključujući i `framer.website` ili `framer.app` domen ako ga koristite, a zatim objavite sajt.

<div class="screenshot white-bg">
    <div class="title">Svojstva FastComments komponente</div>
    <img class="screenshot-image" src="/images/installation-guides/framer-component-properties.png" alt="Svojstva FastComments komponente" />
</div>

Framer canvas prikazuje placeholder za komponentu. Live widget se pokreće u Preview-u i na vašem objavljenom sajtu.

Izvorni kod komponente se nalazi na [GitHub-u](https://github.com/FastComments/fastcomments-framer) ako biste radije sami nalepili kod u novi code fajl.