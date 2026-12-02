Kartica `Templates` u postavkama bloga sadrži odjeljke `Header HTML` i `Footer HTML`. HubSpot ispisuje Footer HTML kroz HubL varijablu `standard_footer_includes`, koju predlošci stranica i blogova moraju smjestiti prije zatvarajuće `</body>` oznake. Kod dodan tamo izvršava se na svakom postu bez uređivanja predloška blog posta.

1. U svom HubSpot računu kliknite ikonu postavki u gornjoj navigacijskoj traci.
2. U lijevoj bočnoj traci idite na `Content` > `Blog`.
3. Ako račun ima više od jednog bloga, odaberite blog u padajućem izborniku `Current view`.
4. Kliknite karticu `Templates`.
5. Odaberite `Use custom header/footer HTML for blog posts`. Bez ove opcije Footer HTML primjenjuje se i na stranicu s popisom blogova, koja bi tada prikazivala vlastitu nit komentara.
6. Zalijepite donji isječak u footer HTML za blog postove.
7. Kliknite `Save` u donjem lijevom kutu.

[inline-code-attrs-start title = 'Isječak HubSpot Blog Footer HTML-a'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    (function () {
        // Widget se umeće nakon prvog elementa koji odgovara ovom selektoru.
        var afterSelector = 'article';

        var container = document.getElementById('fastcomments-widget');
        if (!container) {
            container = document.createElement('div');
            container.id = 'fastcomments-widget';
            var anchor = document.querySelector(afterSelector);
            if (anchor) {
                anchor.insertAdjacentElement('afterend', container);
            } else {
                (document.querySelector('main') || document.body).appendChild(container);
            }
        }

        window.FastCommentsUI(container, {
            tenantId: 'demo',
            urlId: window.location.pathname
        });
    })();
</script>
[inline-code-end]

Zamijenite `demo` svojim ID-om klijenta (tenant ID), koji je prikazan u [isječku koda u vašem FastComments računu](https://fastcomments.com/auth/my-account/get-acct-code).

Skripta smješta widget nakon prvog elementa `<article>` na stranici. Ako vaš predložak blog posta ne omata post elementom `<article>`, postavite `afterSelector` na CSS selektor koji odgovara elementu iza kojeg komentari trebaju slijediti, npr. spremnik tijela posta. Ako nijedan element ne odgovara, widget se dodaje na kraj elementa `<main>`, odnosno na kraj stranice kada nema elementa `<main>`.

Ako element s ID-om `fastcomments-widget` već postoji na stranici, skripta renderira widget u taj element.

`urlId` postavlja se na putanju stranice, tako da svaki post ima svoju nit komentara, a parametri upita ili druga domena ne stvaraju zasebnu nit. Promjena URL sluga posta mijenja njegovu putanju, što pokreće novu, praznu nit za taj post. Metoda s [kodiranim predloškom blog posta](#hubspot-blog-post-template) identificira niti prema ID-u posta umjesto toga.