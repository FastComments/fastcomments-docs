1. Ga in de Knowledge base portal naar `Settings` > `Knowledge base site`.
2. Open in het linkernavigatievenster `Site customization` en klik op `Custom CSS & JavaScript`.
3. Selecteer het tabblad `JavaScript`.
4. Plak de volgende code. Als de editor al code bevat, plak deze dan na de bestaande code.

[inline-code-attrs-start title = 'Document360 FastComments JavaScript'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
(function () {
    var TENANT_ID = 'demo';
    // De taalcode van de standaardtaal van je knowledge base.
    var DEFAULT_LANGUAGE = 'en';

    var container = null;
    var instance = null;
    var currentPath = null;

    // Geef false terug om reacties op een artikel te verbergen.
    function shouldShowComments(path) {
        return true;
    }

    function render() {
        var main = document.getElementById('main-content');
        // Alleen artikelpagina's bevatten een d360-article-content element.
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

5. Vervang `demo` door je tenant ID, die wordt weergegeven in het [codefragment in je FastComments account](https://fastcomments.com/auth/my-account/get-acct-code).
6. Als de standaardtaal van je knowledge base niet Engels is, vervang dan `en` door de bijbehorende taalcode.
7. Klik op `Save`.

Het tabblad `JavaScript` accepteert alleen JavaScript. Voeg geen `<script>`-tags toe rond de code.

Als je FastComments account zich in de EU-regio bevindt, laad het script dan vanaf `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` en voeg `region: 'eu'` toe aan het object dat wordt doorgegeven aan `window.FastCommentsUI`.

De code gedraagt zich als volgt:

- Het FastComments-script wordt één keer geladen. Document365 vuurt de `articleload`-gebeurtenis af telkens wanneer artikelinhoud wordt bijgewerkt, en `render` wordt bij elke gebeurtenis uitgevoerd.
- Wanneer de lezer een ander artikel opent, wordt de vorige widget verwijderd met `destroy()` en wordt er een nieuwe widget gemaakt voor het nieuwe artikel.
- De widget wordt onderaan het hoofdinhoutsgebied geplaatst, onder het artikel, de feedbackprompt en de gerelateerde artikelen.
- De startpagina bevat geen artikel, dus de widget verschijnt daar niet.

De element-ID `main-content` en de elementnaam `d360-article-content` komen uit de opmaak van Document360-sites en worden niet beschreven in de documentatie van Document360. Als de widget na een Document360-update niet meer verschijnt, controleer dan of beide nog steeds bestaan op een artikelpagina.