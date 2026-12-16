Incolla il seguente codice nel file nella posizione in cui deve trovarsi la sezione dei commenti, ad esempio direttamente prima del tag di chiusura `</body>`:

[inline-code-attrs-start title = 'Codice FastComments per Neocities'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo'
    });
</script>
[inline-code-end]

Quando sei connesso a FastComments, lo snippet contiene il tuo tenant ID al posto di `demo`. Se mostra ancora `tenantId: 'demo'`, effettua l'accesso e ricarica questa pagina, oppure sostituisci `demo` con il tuo tenant ID.

Il `<div>` è il contenitore in cui viene renderizzato il widget. Per posizionare la sezione dei commenti in un altro punto della pagina, sposta il `<div>` e mantieni i due tag `<script>` dopo di esso.