1. U Knowledge base portalu, idite na `Settings` > `Knowledge base site`.
2. U levoj navigacionoj ploči, otvorite `Site customization` i kliknite `Custom CSS & JavaScript`.
3. Izaberite tab `JavaScript`.
4. Nalepite sledeći kod. Ako editor već sadrži kod, nalepite ga nakon postojećeg koda.

[inline-code-attrs-start title = 'Document360 FastComments JavaScript'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
(function () {
    var TENANT_ID = 'demo';
    // The language code of the default language of your knowledge base.
    var DEFAULT_LANGUAGE = 'en';

    var container = null;
    var instance = null;
    var currentPath = null;

    // Return false to hide comments on an article.
    function shouldShowComments(path) {
        return true;
    }

    function render() {
        var main = document.getElementById('main-content');
        // Only article pages contain a d360-article-content element.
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

5. Zamenite `demo` svojim tenant ID-jem, koji je prikazan u [code snippet u vašem FastComments nalogu](https://fastcomments.com/auth/my-account/get-acct-code).
6. Ako podrazumevani jezik vaše knowledge base baze nije engleski, zamenite `en` njegovim jezičkim kodom.
7. Kliknite `Save`.

Tab `JavaScript` prihvata samo JavaScript. Ne dodajte `<script>` tagove oko koda.

Ako je vaš FastComments nalog u EU regionu, učitajte skriptu sa `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` i dodajte `region: 'eu'` u objekat koji se prosleđuje funkciji `window.FastCommentsUI`.

Kod se ponaša na sledeći način:

- FastComments skripta se učitava jednom. Document360 pokreće `articleload` događaj svaki put kada se sadržaj članka ažurira, a `render` se izvršava pri svakom događaju.
- Kada čitalac otvori drugi članak, prethodni widget se uklanja pomoću `destroy()` i kreira se novi widget za novi članak.
- Widget se postavlja na kraj glavne oblasti sadržaja, ispod članka, prompta za povratne informacije i srodnih članaka.
- Početna stranica ne sadrži članak, pa se widget tamo ne pojavljuje.

ID elementa `main-content` i naziv elementa `d360-article-content` potiču iz markup-a Document360 sajtova i nisu opisani u Document360 dokumentaciji. Ako widget prestane da se pojavljuje nakon Document360 ažuriranja, proverite da oba i dalje postoje na stranici članka.