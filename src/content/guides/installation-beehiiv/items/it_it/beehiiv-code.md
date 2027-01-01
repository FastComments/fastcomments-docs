Lo stesso codice viene utilizzato in entrambi i builder e su ogni pagina che deve contenere i commenti:

[inline-code-attrs-start title = 'Codice FastComments per beehiiv'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

Sostituisci `demo` con il tuo tenant ID, che è mostrato nella [pagina del codice account](https://fastcomments.com/auth/my-account/get-acct-code).

#### Thread di commenti

Il codice utilizza il percorso della pagina, ad esempio `/community`, come `urlId` che identifica il thread di commenti. I parametri di query non fanno parte del percorso. Un lettore che segue un link da un'email con parametri come `utm_source` vede lo stesso thread di un lettore che apre la pagina direttamente.

Se lo slug di una pagina cambia, il suo percorso cambia e viene utilizzato un nuovo thread.

Se un account FastComments viene utilizzato per più siti web beehiiv, aggiungi un prefisso diverso per ogni sito web, ad esempio `urlId: 'my-newsletter' + path`. Altrimenti, le pagine con lo stesso percorso su entrambi i siti web condividono un thread. Vedi [URL ID](/guide-customizations-and-configuration.html#url-id) per i dettagli.

#### Navigazione senza caricamento della pagina

La documentazione di beehiiv non indica se un sito web pubblicato carica un nuovo documento per ogni pagina, o se gli script vengono eseguiti nuovamente quando un visitatore si sposta tra le pagine. Il codice controlla il percorso della pagina due volte al secondo. Quando il percorso cambia, rimuove il widget e carica il thread per il nuovo percorso.