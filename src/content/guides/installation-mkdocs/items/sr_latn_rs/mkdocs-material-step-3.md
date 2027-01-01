Kopirajte sledeći kod u `docs/javascripts/fastcomments.js`:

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

Zamenite `demo` svojim tenant ID-jem, koji je prikazan u [code snippet-u u vašem FastComments nalogu](https://fastcomments.com/auth/my-account/get-acct-code).

Ako je vaš nalog u EU regionu, promenite adresu skripte u `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` i dodajte `region: 'eu'` u `config` objekat.

#### Instant učitavanje

Kada je `navigation.instant` funkcija omogućena, Material for MkDocs zamenjuje sadržaj stranice bez ponovnog učitavanja stranice i ponovo pokreće skripte unutar zamenjenog sadržaja. FastComments kod se nalazi u posebnoj datoteci, van zamenjenog sadržaja, tako da instant navigacija ne pokreće njega ponovo.

Material for MkDocs obezbeđuje `document$` observable, koji se emituje nakon prvog učitavanja stranice i nakon svake instant navigacije. Pri svakom događaju, kod uklanja vidžet prethodne stranice i kreira jedan za novu stranicu. `embed-v2.min.js` se učitava jednom, na prvoj stranici koja ima omogućene komentare. Ako `document$` nije dostupan, kod se izvršava kada se stranica učitala.

#### Tamni režim

Material for MkDocs čuva aktivnu šemu boja u `data-md-color-scheme` atributu `<body>` elementa. Kod postavlja `hasDarkBackground` na osnovu ovog atributa i ažurira vidžet kada posetilac koristi prekidač palete.

`slate` je tamna šema boja teme. Ako vaš sajt koristi prilagođenu tamnu šemu, zamenite `slate` u `isDark` funkciji imenom te šeme.