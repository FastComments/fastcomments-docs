Kopirajte naslednjo kodo v `docs/javascripts/fastcomments.js`:

[inline-code-attrs-start title = 'docs/javascripts/fastcomments.js'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
(function () {
    var element = null;
    var config = null;
    var instance = null;
    var scriptAdded = false;

    function isDark() {
        return document.body.getAttribute('data-md-color-scheme') === 'slate';
    }

    function render() {
        var nextElement = document.getElementById('fastcomments-widget');
        if (nextElement === element) {
            return;
        }
        if (instance) {
            instance.destroy();
            instance = null;
        }
        element = nextElement;
        if (!element) {
            return;
        }
        var page = JSON.parse(element.getAttribute('data-page'));
        config = {
            tenantId: 'demo',
            urlId: page.urlId,
            pageTitle: page.pageTitle,
            hasDarkBackground: isDark()
        };
        if (page.url) {
            config.url = page.url;
        }
        instance = window.FastCommentsUI(element, config);
    }

    function onPageReady() {
        if (window.FastCommentsUI) {
            render();
            return;
        }
        if (scriptAdded || !document.getElementById('fastcomments-widget')) {
            return;
        }
        scriptAdded = true;
        var script = document.createElement('script');
        script.src = 'https://cdn.fastcomments.com/js/embed-v2.min.js';
        script.onload = render;
        document.body.appendChild(script);
    }

    new MutationObserver(function () {
        if (!instance || config.hasDarkBackground === isDark()) {
            return;
        }
        config.hasDarkBackground = isDark();
        instance = instance.update(config);
    }).observe(document.body, {
        attributes: true,
        attributeFilter: ['data-md-color-scheme']
    });

    if (window.document$) {
        window.document$.subscribe(onPageReady);
    } else if (document.readyState === 'loading') {
        document.addEventListener('DOMContentLoaded', onPageReady);
    } else {
        onPageReady();
    }
})();
[inline-code-end]

Zamenjajte `demo` z ID-jem svojega najemnika, ki je prikazan v [odrezku kode v vašem FastComments računu](https://fastcomments.com/auth/my-account/get-acct-code).

Če je vaš račun v regiji EU, spremenite naslov skripte v `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` in v objekt `config` dodajte `region: 'eu'`.

#### Takojšnje nalaganje

Ko je omogočena funkcija `navigation.instant`, Material for MkDocs zamenja vsebino strani brez ponovnega nalaganja strani in znova zažene skripte v zamenjani vsebini. Koda FastComments je v ločeni datoteki, izven zamenjane vsebine, tako da takojšnja navigacija je ne zažene znova.

Material for MkDocs ponuja opazovani objekt `document$`, ki se sproži po prvem nalaganju strani in po vsaki takojšnji navigaciji. Ob vsakem dogodku koda odstrani pripomoček prejšnje strani in ustvari novega za novo stran. `embed-v2.min.js` se naloži enkrat, na prvi strani, ki ima omogočene komentarje. Če `document$` ni na voljo, se koda izvede, ko se stran naloži.

#### Temni način

Material for MkDocs shrani aktivno barvno shemo v atribut `data-md-color-scheme` elementa `<body>`. Koda nastavi `hasDarkBackground` iz tega atributa in posodobi pripomoček, ko obiskovalec uporabi preklop palete.

`slate` je temna barvna shema teme. Če vaše spletno mesto uporablja prilagojeno temno shemo, zamenjajte `slate` v funkciji `isDark` z imenom te sheme.