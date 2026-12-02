Zavihek `Templates` v nastavitvah bloga vsebuje razdelka `Header HTML` in `Footer HTML`. HubSpot izpiše Footer HTML prek HubL spremenljivke `standard_footer_includes`, ki jo morajo predloge strani in bloga umestiti pred zaključno oznako `</body>`. Koda, dodana tam, se izvede na vsaki objavi brez urejanja predloge bloga.

1. V svojem HubSpot računu kliknite ikono nastavitev v zgornji navigacijski vrstici.
2. V levi stranski vrstici pojdite na `Content` > `Blog`.
3. Če račun ima več kot en blog, izberite blog v spustnem meniju `Current view`.
4. Kliknite zavihek `Templates`.
5. Izberite `Use custom header/footer HTML for blog posts`. Brez te možnosti Footer HTML velja tudi za stran s seznamom blogov, ki bi nato prikazovala svojo lastno nit komentarjev.
6. Prilepite spodnji izrezek v footer HTML za objave bloga.
7. Kliknite `Save` v spodnjem levem kotu.

[inline-code-attrs-start title = 'Izrezek HubSpot Blog Footer HTML'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    (function () {
        // Pripomoček je vstavljen za prvim elementom, ki se ujema s tem selektorjem.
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

Zamenjajte `demo` s svojim ID-jem najemnika, ki je prikazan v [izrezku kode v vašem FastComments računu](https://fastcomments.com/auth/my-account/get-acct-code).

Skript postavi pripomoček za prvim elementom `<article>` na strani. Če vaša predloga bloga ne ovije objave v element `<article>`, nastavite `afterSelector` na CSS selektor, ki se ujema z elementom, za katerim naj sledijo komentarji, na primer vsebnik telesa objave. Če se noben element ne ujema, je pripomoček dodan na konec elementa `<main>` oz. na konec strani, če elementa `<main>` ni.

Če element z ID-jem `fastcomments-widget` že obstaja na strani, skript pripomoček izriše v ta element.

`urlId` je nastavljen na pot strani, tako da ima vsaka objava svojo nit komentarjev, parametri poizvedbe ali druga domena pa ne ustvarita ločene niti. Sprememba URL povezave objave spremeni njeno pot, kar začne novo, prazno nit za to objavo. Metoda s [kodirano predlogo bloga](#hubspot-blog-post-template) identificira niti po ID-ju objave.