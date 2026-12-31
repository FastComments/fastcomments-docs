Si apre l'editor di snippet. Sopra l'area del contenuto, seleziona `Code View`, quindi incolla il seguente codice nell'area del contenuto:

[inline-code-attrs-start title = 'Snippet intelligente FastComments di DropInBlog'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script async src="https://cdn.fastcomments.com/js/embed-v2-async.min.js"></script>
<div id="fastcomments-widget"></div>
<script>
    window.fcConfigs = [{
        target: '#fastcomments-widget',
        tenantId: 'demo'
    }];
</script>
[inline-code-end]

Quando sei connesso a FastComments, lo snippet contiene il tuo tenant ID al posto di `demo`. Se mostra ancora `tenantId: 'demo'`, effettua l'accesso e ricarica questa pagina, oppure sostituisci `demo` con il tuo tenant ID.

In `Snippet Name` a destra, inserisci un nome come `FastComments`. Il nome viene mostrato solo all'interno di DropInBlog. Lascia `Active` attivato.

<div class="screenshot white-bg">
    <div class="title">Codice FastComments nell'editor di snippet</div>
    <img class="screenshot-image" src="/images/installation-guides/dropinblog-step-2-paste-code.png" alt="Il codice FastComments incollato nella Code View dell'editor di snippet intelligente di DropInBlog" />
</div>

Quando lo snippet viene salvato, l'editor riformatta il codice e aggiunge un `<br>` all'interno del `<div>`. Questo non influisce sulla sezione dei commenti.