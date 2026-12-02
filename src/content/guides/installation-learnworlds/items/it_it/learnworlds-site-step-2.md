Copia lo snippet seguente. Se il `tenantId` è `demo`, accedi al tuo account FastComments e ricarica questa pagina affinché lo snippet contenga il tuo tenant ID.

[inline-code-attrs-start title = 'Snippet della pagina FastComments per LearnWorlds'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

Poi:

1. Incolla lo snippet nella casella `Embeddable script` nel sideform.
2. Fai clic su `Update`.
3. Fai clic su `Save` per salvare la pagina.

LearnWorlds visualizza gli embed solo dopo l'aggiornamento della pagina o durante l'anteprima, quindi l'area dei commenti potrebbe non apparire nell'editor fino ad allora.

Lo snippet utilizza il percorso della pagina come `urlId`, quindi lo stesso snippet può essere incollato su più pagine e ogni pagina avrà il proprio thread di commenti.