Kopieren Sie den folgenden Code in `docs/javascripts/fastcomments.js`:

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

Ersetzen Sie `demo` durch Ihre Tenant-ID, die im [Code-Snippet in Ihrem FastComments-Konto](https://fastcomments.com/auth/my-account/get-acct-code) angezeigt wird.

Wenn sich Ihr Konto in der EU-Region befindet, ändern Sie die Skript-Adresse zu `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` und fügen Sie `region: 'eu'` zum `config`-Objekt hinzu.

#### Sofortiges Laden

Wenn die Funktion `navigation.instant` aktiviert ist, ersetzt Material for MkDocs den Seiteninhalt, ohne die Seite neu zu laden, und führt die Skripte innerhalb des ersetzten Inhalts erneut aus. Der FastComments-Code befindet sich in einer separaten Datei, außerhalb des ersetzten Inhalts, damit die sofortige Navigation ihn nicht erneut ausführt.

Material for MkDocs stellt das Observable `document$` bereit, das nach dem ersten Laden der Seite und nach jeder sofortigen Navigation auslöst. Bei jedem Ereignis entfernt der Code das Widget der vorherigen Seite und erstellt eines für die neue Seite. `embed-v2.min.js` wird einmalig auf der ersten Seite geladen, auf der Kommentare aktiviert sind. Wenn `document$` nicht verfügbar ist, wird der Code ausgeführt, sobald die Seite geladen wurde.

#### Dunkler Modus

Material for MkDocs speichert das aktive Farbschema im Attribut `data-md-color-scheme` des `<body>`-Elements. Der Code setzt `hasDarkBackground` aus diesem Attribut und aktualisiert das Widget, wenn ein Besucher den Farbschema-Umschalter verwendet.

`slate` ist das dunkle Farbschema des Themes. Wenn Ihre Website ein benutzerdefiniertes dunkles Farbschema verwendet, ersetzen Sie `slate` in der Funktion `isDark` durch den Namen dieses Farbschemas.