Copiare il seguente codice in `docs/javascripts/fastcomments.js`:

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

Sostituire `demo` con il proprio tenant ID, mostrato nello [snippet di codice nel proprio account FastComments](https://fastcomments.com/auth/my-account/get-acct-code).

Se l'account si trova nella regione UE, modificare l'indirizzo dello script in `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` e aggiungere `region: 'eu'` all'oggetto `config`.

#### Caricamento istantaneo

Quando la funzionalità `navigation.instant` è abilitata, Material for MkDocs sostituisce il contenuto della pagina senza ricaricarla, ed esegue nuovamente gli script all'interno del contenuto sostituito. Il codice FastComments si trova in un file separato, fuori dal contenuto sostituito, in modo che la navigazione istantanea non lo esegua di nuovo.

Material for MkDocs fornisce l'observable `document$`, che emette dopo il primo caricamento della pagina e dopo ogni navigazione istantanea. A ogni evento, il codice rimuove il widget della pagina precedente e ne crea uno per la nuova pagina. `embed-v2.min.js` viene caricato una sola volta, nella prima pagina con i commenti abilitati. Se `document$` non è disponibile, il codice viene eseguito al caricamento della pagina.

#### Modalità scura

Material for MkDocs memorizza lo schema di colori attivo nell'attributo `data-md-color-scheme` dell'elemento `<body>`. Il codice imposta `hasDarkBackground` da questo attributo e aggiorna il widget quando un visitatore usa l'interruttore della palette.

`slate` è lo schema di colori scuro del tema. Se il sito usa uno schema scuro personalizzato, sostituire `slate` nella funzione `isDark` con il nome di quello schema.