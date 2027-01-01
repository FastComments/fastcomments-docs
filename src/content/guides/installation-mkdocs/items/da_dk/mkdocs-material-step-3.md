Kopiér følgende kode ind i `docs/javascripts/fastcomments.js`:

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

Erstat `demo` med dit tenant-ID, som vises i [kodestykket i din FastComments-konto](https://fastcomments.com/auth/my-account/get-acct-code).

Hvis din konto er i EU-regionen, skal du ændre script-adressen til `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` og tilføje `region: 'eu'` til `config`-objektet.

#### Instant Loading

Når funktionen `navigation.instant` er aktiveret, erstatter Material for MkDocs sidens indhold uden at genindlæse siden og kører scriptsene i det erstattede indhold igen. FastComments-koden ligger i en separat fil, uden for det erstattede indhold, så instant navigation ikke kører den igen.

Material for MkDocs leverer den observerbare `document$`, som udsender efter den første sideindlæsning og efter hver instant navigation. Ved hver hændelse fjerner koden widgetten fra den forrige side og opretter en ny til den aktuelle side. `embed-v2.min.js` indlæses én gang, på den første side, hvor kommentarer er aktiveret. Hvis `document$` ikke er tilgængelig, køres koden, når siden er indlæst.

#### Dark Mode

Material for MkDocs gemmer det aktive farveskema i attributten `data-md-color-scheme` på `<body>`-elementet. Koden sætter `hasDarkBackground` ud fra denne attribut og opdaterer widgetten, når en besøgende bruger paletten til at skifte tema.

`slate` er temaets mørke farveskema. Hvis dit site bruger et brugerdefineret mørkt skema, skal du erstatte `slate` i `isDark`-funktionen med navnet på det skema.