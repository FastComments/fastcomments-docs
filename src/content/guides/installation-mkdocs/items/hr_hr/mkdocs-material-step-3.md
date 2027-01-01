Kopirajte sljedeći kod u `docs/javascripts/fastcomments.js`:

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

Zamijenite `demo` svojim ID-om stanara (tenant ID), koji je prikazan u [isječku koda u vašem FastComments računu](https://fastcomments.com/auth/my-account/get-acct-code).

Ako je vaš račun u EU regiji, promijenite adresu skripte u `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` i dodajte `region: 'eu'` u objekt `config`.

#### Trenutno učitavanje

Kada je omogućena značajka `navigation.instant`, Material for MkDocs zamjenjuje sadržaj stranice bez ponovnog učitavanja stranice i ponovno pokreće skripte unutar zamijenjenog sadržaja. FastComments kod je u zasebnoj datoteci, izvan zamijenjenog sadržaja, tako da trenutna navigacija ne pokreće ponovno.

Material for MkDocs pruža observable `document$`, koji se aktivira nakon prvog učitavanja stranice i nakon svake trenutne navigacije. Pri svakom događaju kod uklanja widget prethodne stranice i stvara novi za novu stranicu. `embed-v2.min.js` se učitava jednom, na prvoj stranici koja ima omogućene komentare. Ako `document$` nije dostupan, kod se pokreće kada se stranica učitala.

#### Tamni način rada

Material for MkDocs pohranjuje aktivnu shemu boja u atribut `data-md-color-scheme` elementa `<body>`. Kod postavlja `hasDarkBackground` iz ovog atributa i ažurira widget kada posjetitelj koristi prekidač palete.

`slate` je tamna shema boja teme. Ako vaša stranica koristi prilagođenu tamnu shemu, zamijenite `slate` u funkciji `isDark` nazivom te sheme.