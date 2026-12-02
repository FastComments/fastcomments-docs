La scheda `Templates` delle impostazioni del blog contiene le sezioni `Header HTML` e `Footer HTML`. HubSpot restituisce l'HTML del footer tramite la variabile HubL `standard_footer_includes`, che i template di pagina e di blog devono posizionare prima del tag di chiusura `</body>`. Il codice aggiunto lì viene eseguito su ogni articolo senza dover modificare il template degli articoli del blog.

1. Nel tuo account HubSpot, fai clic sull'icona delle impostazioni nella barra di navigazione in alto.
2. Nella barra laterale sinistra, vai su `Content` > `Blog`.
3. Se l'account ha più di un blog, seleziona il blog nel menu a discesa `Current view`.
4. Fai clic sulla scheda `Templates`.
5. Seleziona `Use custom header/footer HTML for blog posts`. Senza questa opzione, l'HTML del footer si applica anche alla pagina di elenco del blog, che mostrerebbe quindi un proprio thread di commenti.
6. Incolla lo snippet qui sotto nell'HTML del footer per gli articoli del blog.
7. Fai clic su `Save` in basso a sinistra.

[inline-code-attrs-start title = 'Snippet HTML del footer del blog HubSpot'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    (function () {
        // Il widget viene inserito dopo il primo elemento che corrisponde a questo selettore.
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

Sostituisci `demo` con il tuo tenant ID, visibile nello [snippet di codice nel tuo account FastComments](https://fastcomments.com/auth/my-account/get-acct-code).

Lo script posiziona il widget dopo il primo elemento `<article>` della pagina. Se il template degli articoli del tuo blog non racchiude l'articolo in un elemento `<article>`, imposta `afterSelector` su un selettore CSS che corrisponda all'elemento dopo il quale devono apparire i commenti, ad esempio il contenitore del corpo dell'articolo. Se nessun elemento corrisponde, il widget viene aggiunto alla fine dell'elemento `<main>`, oppure alla fine della pagina se non esiste un elemento `<main>`.

Se sulla pagina esiste già un elemento con ID `fastcomments-widget`, lo script renderizza il widget in quell'elemento.

`urlId` è impostato sul percorso della pagina, quindi ogni articolo ha il proprio thread di commenti, e i parametri di query o un dominio diverso non creano un thread separato. Modificare lo slug dell'URL di un articolo ne cambia il percorso, il che avvia un thread nuovo e vuoto per quell'articolo. Il metodo del [template di articolo del blog con codice](#hubspot-blog-post-template) identifica invece i thread tramite l'ID dell'articolo.