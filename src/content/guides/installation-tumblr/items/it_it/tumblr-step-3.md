Nell'HTML del tema, trova il tag di chiusura `{/block:Posts}`. Tumblr renderizza tutto ciò che si trova tra `{block:Posts}` e `{/block:Posts}` una volta per ogni post. Incolla il seguente codice direttamente prima di `{/block:Posts}`:

[inline-code-attrs-start title = 'Codice FastComments per Tumblr'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{block:PermalinkPage}
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo',
        urlId: '{PostID}',
        url: {JSPermalink}
    });
</script>
{/block:PermalinkPage}
[inline-code-end]

Quando sei connesso a FastComments, lo snippet contiene il tuo tenant ID al posto di `demo`. Se mostra ancora `tenantId: 'demo'`, effettua il login e ricarica questa pagina, oppure sostituisci `demo` con il tuo tenant ID.

Per verificare il risultato, clicca su `Update Preview`. Al termine, clicca sulla freccia indietro, poi clicca su `Save`.

Il codice funziona come segue:

- `{block:PermalinkPage}` renderizza il suo contenuto solo nelle pagine permalink dei post, quindi il widget non viene aggiunto alle pagine che elencano più post.
- `{PostID}` è l'ID numerico del post e viene usato come `urlId`. Il thread dei commenti resta collegato al post anche se il suo permalink cambia.
- `{JSPermalink}` restituisce il permalink del post come stringa JavaScript, virgolette incluse. Viene memorizzato come link al post nelle notifiche e negli strumenti di moderazione.

Per posizionare il widget in un altro punto della pagina permalink, sposta il codice in un'altra posizione all'interno del blocco `{block:Posts}`.