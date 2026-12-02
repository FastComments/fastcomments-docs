Copia il seguente snippet. Se il `tenantId` è `demo`, accedi al tuo account FastComments e ricarica questa pagina in modo che lo snippet contenga il tuo tenant ID.

[inline-code-attrs-start title = 'Snippet del corso FastComments per LearnWorlds'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    (function fcLoad() {
        // Modifica questo valore per ogni attività Embed. Ogni valore è un thread di commenti separato.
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

Prima di incollare, modifica il valore di `threadId`. Il valore di `threadId` viene passato al widget come `urlId`, che identifica il thread di commenti. Usa un valore diverso per ogni attività Embed, ad esempio `intro-course-lesson-1`. Due attività con lo stesso valore mostrano gli stessi commenti. Vedi [URL ID](/guide-customizations-and-configuration.html#url-id) per i dettagli.

Incolla lo snippet nel campo codice dell'attività di apprendimento Embed e clicca `Save`.

Lo snippet legge l'indirizzo e il titolo della pagina dalla finestra principale del browser quando possibile, e dalla propria finestra in caso contrario. Questi valori vengono memorizzati con ogni commento e utilizzati per i link nelle notifiche e nella dashboard di moderazione.