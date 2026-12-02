Kopieren Sie den folgenden Snippet. Wenn die `tenantId` `demo` ist, melden Sie sich bei Ihrem FastComments-Konto an und laden Sie diese Seite neu, damit der Snippet Ihre Tenant-ID enthält.

[inline-code-attrs-start title = 'FastComments LearnWorlds Seiten-Snippet'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    (function fcLoad() {
        function getPageWindow() {
            try {
                if (window.top.location.href) {
                    return window.top;
                }
            } catch (e) {}
            return window;
        }

        function tryLoad() {
            var container = document.getElementById('fastcomments-widget');
            if (!container || !window.FastCommentsUI) {
                return setTimeout(tryLoad, 500);
            }
            if (container.fastCommentsSetup) {
                return;
            }
            var pageWindow = getPageWindow();
            window.FastCommentsUI(container, {
                tenantId: 'demo',
                urlId: pageWindow.location.pathname,
                url: pageWindow.location.href,
                pageTitle: pageWindow.document.title
            });
            container.fastCommentsSetup = true;
        }

        tryLoad();
    })();
</script>
[inline-code-end]

Dann:

1. Fügen Sie den Snippet in das Feld `Embeddable script` in der Seitenleiste ein.
2. Klicken Sie auf `Update`.
3. Klicken Sie auf `Save`, um die Seite zu speichern.

LearnWorlds rendert Einbettungen erst, nachdem die Seite aktualisiert wurde oder bei der Vorschau, sodass der Kommentarbereich im Editor bis dahin möglicherweise nicht angezeigt wird.

Der Snippet verwendet den Seitenpfad als `urlId`, sodass derselbe Snippet auf mehreren Seiten eingefügt werden kann und jede Seite ihren eigenen Kommentar-Thread erhält.