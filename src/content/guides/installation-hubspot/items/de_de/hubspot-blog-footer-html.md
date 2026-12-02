Der Tab `Templates` in den Blog-Einstellungen enthält die Abschnitte `Header HTML` und `Footer HTML`. HubSpot gibt das Footer HTML über die HubL-Variable `standard_footer_includes` aus, die Seiten- und Blog-Templates vor dem schließenden `</body>`-Tag platzieren müssen. Dort hinzugefügter Code wird auf jedem Beitrag ausgeführt, ohne das Blog-Beitrag-Template bearbeiten zu müssen.

1. Klicken Sie in Ihrem HubSpot-Konto in der oberen Navigationsleiste auf das Einstellungssymbol.
2. Gehen Sie in der linken Seitenleiste zu `Content` > `Blog`.
3. Wenn das Konto mehr als einen Blog hat, wählen Sie den Blog im Dropdown-Menü `Current view` aus.
4. Klicken Sie auf den Tab `Templates`.
5. Wählen Sie `Use custom header/footer HTML for blog posts` aus. Ohne diese Option gilt das Footer HTML auch für die Blog-Listing-Seite, die dann einen eigenen Kommentar-Thread anzeigen würde.
6. Fügen Sie den folgenden Snippet in das Footer HTML für Blog-Beiträge ein.
7. Klicken Sie unten links auf `Save`.

[inline-code-attrs-start title = 'HubSpot Blog Footer HTML Snippet'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    (function () {
        // Das Widget wird nach dem ersten Element eingefügt, das diesem Selektor entspricht.
        var afterSelector = 'article';

        var container = document.getElementById('fastcomments-widget');
        if (!container) {
            container = document.createElement('div');
            container.id = 'fastcomments-widget';
            var anchor = document.querySelector(afterSelector);
            if (anchor) {
                anchor.insertAdjacentElement('afterend', container);
            } else {
                (document.querySelector('main') || document.body).appendChild(container);
            }
        }

        window.FastCommentsUI(container, {
            tenantId: 'demo',
            urlId: window.location.pathname
        });
    })();
</script>
[inline-code-end]

Ersetzen Sie `demo` durch Ihre Tenant-ID, die im [Code-Snippet in Ihrem FastComments-Konto](https://fastcomments.com/auth/my-account/get-acct-code) angezeigt wird.

Das Skript platziert das Widget nach dem ersten `<article>`-Element auf der Seite. Wenn Ihr Blog-Beitrag-Template den Beitrag nicht in ein `<article>`-Element einschließt, setzen Sie `afterSelector` auf einen CSS-Selektor, der dem Element entspricht, dem die Kommentare folgen sollen, z. B. den Container des Beitragsinhalts. Wenn kein Element übereinstimmt, wird das Widget ans Ende des `<main>`-Elements angehängt oder ans Ende der Seite, wenn es kein `<main>`-Element gibt.

Wenn bereits ein Element mit der ID `fastcomments-widget` auf der Seite vorhanden ist, rendert das Skript das Widget stattdessen in dieses Element.

`urlId` wird auf den Seitenpfad gesetzt, sodass jeder Beitrag einen eigenen Kommentar-Thread hat und Query-Parameter oder eine andere Domain keinen separaten Thread erzeugen. Eine Änderung des URL-Slugs eines Beitrags ändert dessen Pfad, wodurch ein neuer, leerer Thread für diesen Beitrag entsteht. Die Methode mit dem [codierten Blog-Beitrag-Template](#hubspot-blog-post-template) identifiziert Threads stattdessen über die Beitrags-ID.