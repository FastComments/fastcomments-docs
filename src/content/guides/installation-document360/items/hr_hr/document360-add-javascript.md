1. U portalu baze znanja idite na `Settings` > `Knowledge base site`.
2. U lijevom navigacijskom oknu otvorite `Site customization` i kliknite `Custom CSS & JavaScript`.
3. Odaberite karticu `JavaScript`.
4. Zalijepite sljedeći kod. Ako uređivač već sadrži kod, zalijepite ga nakon postojećeg koda.

[inline-code-attrs-start title = 'Document360 FastComments JavaScript'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
(function () {
    var TENANT_ID = 'demo';
    // Jezični kod zadanog jezika vaše baze znanja.
    var DEFAULT_LANGUAGE = 'en';

    var container = null;
    var instance = null;
    var currentPath = null;

    // Vratite false kako biste sakrili komentare na članku.
    function shouldShowComments(path) {
        return true;
    }

    function render() {
        var main = document.getElementById('main-content');
        // Samo stranice članaka sadrže element d360-article-content.
        if (!window.FastCommentsUI || !main || !document.querySelector('d360-article-content')) {
            return;
        }

        var path = window.location.pathname
            .replace('/' + DEFAULT_LANGUAGE + '/', '/')
            .replace(/\/+$/, '');
        if (path === currentPath && container && container.isConnected) {
            return;
        }

        if (instance) {
            instance.destroy();
            instance = null;
        }
        if (container) {
            container.remove();
            container = null;
        }
        currentPath = path;

        if (!shouldShowComments(path)) {
            return;
        }

        container = document.createElement('div');
        main.appendChild(container);
        instance = window.FastCommentsUI(container, {
            tenantId: TENANT_ID,
            urlId: path,
            url: window.location.origin + window.location.pathname
        });
    }

    window.addEventListener('articleload', render);

    var script = document.createElement('script');
    script.src = 'https://cdn.fastcomments.com/js/embed-v2.min.js';
    script.onload = render;
    document.head.appendChild(script);
})();
[inline-code-end]

5. Zamijenite `demo` svojim ID-om klijenta (tenant ID), koji je prikazan u [isječku koda u vašem FastComments računu](https://fastcomments.com/auth/my-account/get-acct-code).
6. Ako zadani jezik vaše baze znanja nije engleski, zamijenite `en` njegovim jezičnim kodom.
7. Kliknite `Save`.

Kartica `JavaScript` prihvaća samo JavaScript. Nemojte dodavati `<script>` oznake oko koda.

Ako je vaš FastComments račun u EU regiji, učitajte skriptu s `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` i dodajte `region: 'eu'` u objekt koji se prosljeđuje funkciji `window.FastCommentsUI`.

Kod se ponaša na sljedeći način:

- FastComments skripta učitava se jednom. Document360 pokreće `articleload` događaj svaki put kada se sadržaj članka ažurira, a `render` se izvršava pri svakom događaju.
- Kada čitatelj otvori drugi članak, prethodni widget se uklanja pomoću `destroy()` i stvara se novi widget za novi članak.
- Widget se postavlja na kraj glavnog područja sadržaja, ispod članka, upita za povratne informacije i povezanih članaka.
- Početna stranica ne sadrži članak, pa se widget tamo ne pojavljuje.

ID elementa `main-content` i naziv elementa `d360-article-content` potječu iz oznaka (markup) Document360 stranica i nisu opisani u Document360 dokumentaciji. Ako widget prestane se pojavljivati nakon ažuriranja Document360-a, provjerite da oba još uvijek postoje na stranici članka.