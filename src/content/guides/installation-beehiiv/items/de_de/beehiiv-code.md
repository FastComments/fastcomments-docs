Derselbe Code wird in beiden Buildern und auf jeder Seite verwendet, die Kommentare haben soll:

[inline-code-attrs-start title = 'FastComments beehiiv Code'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div class="fastcomments-container">
    <div id="fastcomments-widget"></div>
    <script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
    <script>
        (function () {
            if (window.fastCommentsTimer) {
                return;
            }

            var instance, renderedContainer, renderedPath;

            function render() {
                var container = document.getElementById('fastcomments-widget');
                var path = window.location.pathname;

                if (!container || !window.FastCommentsUI) {
                    return;
                }
                if (container === renderedContainer && path === renderedPath) {
                    return;
                }
                if (instance) {
                    instance.destroy();
                }

                renderedContainer = container;
                renderedPath = path;
                instance = window.FastCommentsUI(container, {
                    tenantId: 'demo',
                    urlId: path,
                    url: window.location.origin + path,
                    pageTitle: document.title
                });
            }

            window.fastCommentsTimer = setInterval(render, 500);
            render();
        })();
    </script>
</div>
[inline-code-end]

Ersetzen Sie `demo` durch Ihre Tenant-ID, die auf der [Account-Code-Seite](https://fastcomments.com/auth/my-account/get-acct-code) angezeigt wird.

#### Kommentar-Threads

Der Code verwendet den Seitenpfad, zum Beispiel `/community`, als `urlId`, der den Kommentar-Thread identifiziert. Query-Parameter sind nicht Teil des Pfads. Ein Leser, der einem Link aus einer E-Mail mit Parametern wie `utm_source` folgt, sieht denselben Thread wie ein Leser, der die Seite direkt öffnet.

Wenn sich der Slug einer Seite ändert, ändert sich ihr Pfad und ein neuer Thread wird verwendet.

Wenn ein FastComments-Konto für mehrere beehiiv-Websites verwendet wird, fügen Sie ein Präfix hinzu, das für jede Website unterschiedlich ist, zum Beispiel `urlId: 'my-newsletter' + path`. Andernfalls teilen sich Seiten mit demselben Pfad auf beiden Websites einen Thread. Details finden Sie unter [URL ID](/guide-customizations-and-configuration.html#url-id).

#### Navigation ohne Seitenneuladung

Die Dokumentation von beehiiv gibt nicht an, ob eine veröffentlichte Website für jede Seite ein neues Dokument lädt oder ob Skripte erneut ausgeführt werden, wenn ein Besucher zwischen Seiten wechselt. Der Code prüft den Seitenpfad zweimal pro Sekunde. Wenn sich der Pfad ändert, entfernt er das Widget und lädt den Thread für den neuen Pfad.