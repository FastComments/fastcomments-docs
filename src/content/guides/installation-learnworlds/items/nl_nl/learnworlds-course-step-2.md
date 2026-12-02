Kopieer het volgende fragment. Als de `tenantId` `demo` is, log dan in op je FastComments-account en herlaad deze pagina zodat het fragment jouw tenant ID bevat.

[inline-code-attrs-start title = 'FastComments LearnWorlds Cursusfragment'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    (function fcLoad() {
        // Wijzig deze waarde voor elke Embed-activiteit. Elke waarde is een aparte commentaardraad.
        var threadId = 'my-course-activity-1';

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
                urlId: threadId,
                url: pageWindow.location.href,
                pageTitle: pageWindow.document.title
            });
            container.fastCommentsSetup = true;
        }

        tryLoad();
    })();
</script>
[inline-code-end]

Voordat je het plakt, wijzig je de `threadId` waarde. De `threadId` waarde wordt als `urlId` aan de widget doorgegeven, waarmee de commentaardraad wordt geïdentificeerd. Gebruik voor elke Embed-activiteit een andere waarde, bijvoorbeeld `intro-course-lesson-1`. Twee activiteiten met dezelfde waarde tonen dezelfde reacties. Zie [URL ID](/guide-customizations-and-configuration.html#url-id) voor details.

Plak het fragment in het codeveld van de Embed-leeractiviteit en klik op `Save`.

Het fragment leest het pagina-adres en de titel van het bovenste browservenster wanneer dat mogelijk is, en anders van zijn eigen venster. Deze waarden worden bij elke reactie opgeslagen en gebruikt voor links in meldingen en het moderatiedashboard.