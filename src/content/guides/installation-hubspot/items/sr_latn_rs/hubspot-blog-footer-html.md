Tab `Templates` u podešavanjima bloga sadrži odeljke `Header HTML` i `Footer HTML`. HubSpot ispisuje Footer HTML kroz HubL promenljivu `standard_footer_includes`, koju su šabloni stranica i blogova dužni da postave pre zatvarajućeg `</body>` taga. Kod dodat tamo izvršava se na svakom postu bez izmene šablona blog posta.

1. U svom HubSpot nalogu kliknite na ikonu podešavanja u gornjoj navigacionoj traci.
2. U levoj bočnoj traci idite na `Content` > `Blog`.
3. Ako nalog ima više od jednog bloga, izaberite blog u padajućem meniju `Current view`.
4. Kliknite na tab `Templates`.
5. Izaberite `Use custom header/footer HTML for blog posts`. Bez ove opcije, Footer HTML primenjuje se i na stranicu sa listom blogova, koja bi tada prikazivala sopstveni niz komentara.
6. Nalepite ispod prikazani isječak u footer HTML za blog postove.
7. Kliknite na `Save` u donjem levom uglu.

[inline-code-attrs-start title = 'HubSpot Blog Footer HTML Isječak'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    (function () {
        // Vidžet se ubacuje nakon prvog elementa koji odgovara ovom selektoru.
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

Zamenite `demo` svojim tenant ID-jem, koji je prikazan u [code isječku u vašem FastComments nalogu](https://fastcomments.com/auth/my-account/get-acct-code).

Skript postavlja vidžet nakon prvog `<article>` elementa na stranici. Ako vaš šablon blog posta ne obuhvata post `<article>` elementom, postavite `afterSelector` na CSS selektor koji odgovara elementu za kojim komentari treba da slede, na primer kontejner tela posta. Ako nijedan element ne odgovara, vidžet se dodaje na kraj `<main>` elementa, odnosno na kraj stranice kada nema `<main>` elementa.

Ako element sa ID-jem `fastcomments-widget` već postoji na stranici, skript renderuje vidžet u taj element umesto toga.

`urlId` je postavljen na putanju stranice, tako da svaki post ima svoj niz komentara, a parametri upita ili drugi domen ne stvaraju odvojeni niz. Promena URL sluga posta menja njegovu putanju, čime počinje novi, prazan niz komentara za taj post. Metod sa [kodiranim šablonom blog posta](#hubspot-blog-post-template) identifikuje nizove po ID-u posta umesto toga.