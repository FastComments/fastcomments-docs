I frontend che renderizzano HTML da un template, o che non utilizzano una libreria framework di FastComments, possono caricare il widget con lo script FastComments VanillaJS. Il template scrive l'`uuid` della storia in un attributo `data-story-uuid` sul contenitore del widget, e lo script lo passa al widget come `urlId`.

Aggiungi quanto segue al template che renderizza una storia, nella posizione in cui i commenti devono apparire. Sostituisci `STORY_UUID` con l'espressione del template che restituisce l'`uuid` della storia.

[inline-code-attrs-start title = 'Codice FastComments per Storyblok'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<div id="fastcomments-widget" data-story-uuid="STORY_UUID"></div>
<script>
    (function () {
        var container = document.getElementById('fastcomments-widget');
        window.FastCommentsUI(container, {
            tenantId: 'demo',
            urlId: container.getAttribute('data-story-uuid')
        });
    })();
</script>
[inline-code-end]

Se hai effettuato l'accesso a FastComments, lo snippet sopra contiene il tuo tenant ID. In caso contrario, sostituisci `demo` con il tuo tenant ID.

Per gli account nella regione EU, carica lo script da `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` e aggiungi `region: 'eu'` all'oggetto di configurazione.

In una single-page application che recupera le storie nel browser, passa `story.uuid` direttamente a `urlId` invece di leggerlo da un attributo. `@storyblok/api-client` supporta le versioni correnti di Chrome, Edge, Firefox e Safari.

FastComments dispone anche di librerie per altri framework frontend. Ognuna di esse accetta un'opzione `urlId` che riceve l'UUID della storia allo stesso modo:

- [Astro](/guide-lib-astro.html)
- [Vue](/guide-lib-vue-next.html)
- [React](/guide-lib-react.html)