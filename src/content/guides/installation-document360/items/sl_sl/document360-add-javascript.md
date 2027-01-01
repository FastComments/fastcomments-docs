1. V portalu baze znanja pojdite na `Settings` > `Knowledge base site`.
2. V levi navigacijski vrstici odprite `Site customization` in kliknite `Custom CSS & JavaScript`.
3. Izberite zavihek `JavaScript`.
4. Prilepite naslednjo kodo. Če urejevalnik že vsebuje kodo, jo prilepite za obstoječo kodo.

[inline-code-attrs-start title = 'Document360 FastComments JavaScript'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
(function () {
    var TENANT_ID = 'demo';
    // Jezikovna koda privzetega jezika vaše baze znanja.
    var DEFAULT_LANGUAGE = 'en';

    var container = null;
    var instance = null;
    var currentPath = null;

    // Vrnite false, da skrijete komentarje na članku.
    function shouldShowComments(path) {
        return true;
    }

    function render() {
        var main = document.getElementById('main-content');
        // Samo strani člankov vsebujejo element d360-article-content.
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

5. Zamenjajte `demo` z ID-jem svojega najemnika, ki je prikazan v [odlomku kode v vašem FastComments računu](https://fastcomments.com/auth/my-account/get-acct-code).
6. Če privzeti jezik vaše baze znanja ni angleščina, zamenjajte `en` z njegovo jezikovno kodo.
7. Kliknite `Save`.

Zavihek `JavaScript` sprejema samo JavaScript. Ne dodajajte oznak `<script>` okoli kode.

Če je vaš FastComments račun v regiji EU, naložite skript iz `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` in dodajte `region: 'eu'` v objekt, posredovan funkciji `window.FastCommentsUI`.

Koda deluje naslednje:

- Skript FastComments se naloži enkrat. Document360 sproži dogodek `articleload` vsakič, ko se vsebina članka posodobi, funkcija `render` pa se izvede ob vsakem dogodku.
- Ko bralec odpre drug članek, se prejšnja pripomočka odstrani z `destroy()` in ustvari nov pripomoček za nov članek.
- Pripomoček je postavljen na konec glavnega območja vsebine, pod članek, poziv za povratne informacije in povezane članke.
- Domača stran ne vsebuje članka, zato se pripomoček tam ne prikaže.

ID elementa `main-content` in ime elementa `d360-article-content` izhajata iz označbe spletnih mest Document360 in nista opisana v dokumentaciji Document360. Če pripomoček po posodobitvi Document360 preneha prikazovati, preverite, ali oba še vedno obstajata na strani članka.