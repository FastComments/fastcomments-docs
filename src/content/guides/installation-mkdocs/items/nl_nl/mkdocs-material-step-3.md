Kopieer de volgende code naar `docs/javascripts/fastcomments.js`:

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

Vervang `demo` door je tenant-ID, die wordt weergegeven in het [codefragment in je FastComments-account](https://fastcomments.com/auth/my-account/get-acct-code).

Als je account in de EU-regio zit, wijzig dan het scriptadres naar `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` en voeg `region: 'eu'` toe aan het `config`-object.

#### Direct laden

Wanneer de functie `navigation.instant` is ingeschakeld, vervangt Material for MkDocs de pagina-inhoud zonder de pagina opnieuw te laden, en voert de scripts in de vervangen inhoud opnieuw uit. De FastComments-code staat in een apart bestand, buiten de vervangen inhoud, zodat instant navigation deze niet opnieuw uitvoert.

Material for MkDocs biedt de `document$`-observable, die wordt geactiveerd na de eerste paginalading en na elke instant navigation. Bij elke gebeurtenis verwijdert de code de widget van de vorige pagina en maakt er een aan voor de nieuwe pagina. `embed-v2.min.js` wordt één keer geladen, op de eerste pagina waarop reacties zijn ingeschakeld. Als `document$` niet beschikbaar is, wordt de code uitgevoerd zodra de pagina is geladen.

#### Donkere modus

Material for MkDocs slaat het actieve kleurenschema op in het attribuut `data-md-color-scheme` van het `<body>`-element. De code stelt `hasDarkBackground` in op basis van dit attribuut en werkt de widget bij wanneer een bezoeker de paletschakelaar gebruikt.

`slate` is het donkere kleurenschema van het thema. Als je site een aangepast donker schema gebruikt, vervang dan `slate` in de functie `isDark` door de naam van dat schema.