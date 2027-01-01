1. I Knowledge base-portalen, gå til `Settings` > `Knowledge base site`.
2. I venstre navigationspanel, åbn `Site customization` og klik på `Custom CSS & JavaScript`.
3. Vælg fanen `JavaScript`.
4. Indsæt følgende kode. Hvis editoren allerede indeholder kode, indsæt den efter den eksisterende kode.

[inline-code-attrs-start title = 'Document360 FastComments JavaScript'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
(function () {
    var TENANT_ID = 'demo';
    // Sprogkoden for din vidensbasens standardsprog.
    var DEFAULT_LANGUAGE = 'en';

    var container = null;
    var instance = null;
    var currentPath = null;

    // Returner false for at skjule kommentarer på en artikel.
    function shouldShowComments(path) {
        return true;
    }

    function render() {
        var main = document.getElementById('main-content');
        // Kun artikelsider indeholder et d360-article-content-element.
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

5. Erstat `demo` med din tenant-ID, som vises i [kodestykket i din FastComments-konto](https://fastcomments.com/auth/my-account/get-acct-code).
6. Hvis din vidensbasens standardsprog ikke er engelsk, skal du erstatte `en` med dets sprogkode.
7. Klik på `Save`.

Fanen `JavaScript` accepterer kun JavaScript. Tilføj ikke `<script>`-tags omkring koden.

Hvis din FastComments-konto er i EU-regionen, skal du indlæse scriptet fra `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` og tilføje `region: 'eu'` til det objekt, der sendes til `window.FastCommentsUI`.

Koden fungerer som følger:

- FastComments-scriptet indlæses én gang. Document360 udløser `articleload`-eventet, hver gang artikelindholdet opdateres, og `render` køres ved hvert event.
- Når læseren åbner en anden artikel, fjernes den forrige widget med `destroy()`, og der oprettes en ny widget til den nye artikel.
- Widgetten placeres i slutningen af hovedindholdsområdet, under artiklen, feedback-prompten og de relaterede artikler.
- Forsiden indeholder ikke en artikel, så widgetten vises ikke der.

Element-ID'en `main-content` og elementnavnet `d360-article-content` kommer fra markuppen på Document360-sider og er ikke beskrevet i Document360s dokumentation. Hvis widgetten holder op med at blive vist efter en Document360-opdatering, skal du kontrollere, at begge stadig findes på en artikelside.