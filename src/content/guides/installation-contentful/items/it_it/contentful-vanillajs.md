I frontend che renderizzano HTML da un template, o che non utilizzano una libreria FastComments per framework, possono caricare il widget con lo script FastComments VanillaJS. Il template scrive il `sys.id` della voce in un attributo `data-entry-id` sul contenitore del widget, e lo script lo passa al widget come `urlId`.

Aggiungi quanto segue al template che renderizza una voce, nella posizione in cui i commenti devono apparire. Sostituisci `ENTRY_ID` con l'espressione del template che restituisce il `sys.id` della voce.

[inline-code-attrs-start title = 'Codice FastComments per Contentful'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<div id="fastcomments-widget" data-entry-id="ENTRY_ID"></div>
<script>
    (function () {
        var container = document.getElementById('fastcomments-widget');
        window.FastCommentsUI(container, {
            tenantId: 'demo',
            urlId: container.getAttribute('data-entry-id')
        });
    })();
</script>
[inline-code-end]

Se hai effettuato l'accesso a FastComments, lo snippet sopra contiene il tuo tenant ID. In caso contrario, sostituisci `demo` con il tuo tenant ID.

Per gli account nella regione EU, carica lo script da `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` e aggiungi `region: 'eu'` all'oggetto di configurazione.

In una single-page application che recupera le voci nel browser con la libreria `contentful`, passa `entry.sys.id` direttamente a `urlId` invece di leggerlo da un attributo.

FastComments dispone anche di librerie per altri framework frontend. Ognuna di esse accetta un'opzione `urlId` che riceve l'ID della voce allo stesso modo:

- [Astro](/guide-lib-astro.html)
- [Vue](/guide-lib-vue-next.html)
- [React](/guide-lib-react.html)