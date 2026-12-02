Un template di post del blog codificato (un file di template annotato con `templateType: blog_post`) può renderizzare il widget con HubL. Questo metodo imposta `urlId` sull'ID del post, che rimane invariato quando lo slug dell'URL del post cambia.

La creazione e la modifica di template nel design manager richiede il permesso Design tools in HubSpot.

1. Nel tuo account HubSpot, vai su `Content` > `Design Manager`. Se il tuo account mostra un menu `More`, vai su `More` > `Content` > `Design Manager`.
2. Nel finder, fai clic sul template di post del blog utilizzato dal tuo blog. Il template viene mostrato nell'editor di codice.
3. Trova il blocco che restituisce il modulo dei commenti di HubSpot. Nel tema boilerplate di HubSpot appare così:

[inline-code-attrs-start title = 'Modulo commenti HubSpot in un template di post del blog'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if group.allow_comments %}
  <div class="blog-comments">
    {% module "blog_comments"
      path="@hubspot/blog_comments",
      label="Blog comments"
    %}
  </div>
{% endif %}
[inline-code-end]

4. Sostituisci quel blocco con lo snippet qui sotto. Se il template non ha un blocco dei commenti, aggiungi lo snippet dopo l'elemento che restituisce `content.post_body`.

[inline-code-attrs-start title = 'Snippet per il template di post del blog HubSpot'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo',
        urlId: '{{ content.id }}',
        url: '{{ content.absolute_url|escape_js }}',
        pageTitle: '{{ content.name|escape_js }}'
    });
</script>
[inline-code-end]

5. Usa il menu a discesa `Preview` per controllare il template, poi fai clic su `Publish changes`.

Sostituisci `demo` con il tuo tenant ID, mostrato nello [snippet di codice nel tuo account FastComments](https://fastcomments.com/auth/my-account/get-acct-code).

Lo snippet utilizza queste variabili HubL:

- `content.id`: l'ID univoco del post del blog. Viene usato come [urlId](/guide-customizations-and-configuration.html#url-id), così ogni post ha il proprio thread.
- `content.absolute_url`: l'URL completo del post. FastComments lo usa per collegarsi al post dalle email di notifica e dalla pagina di moderazione.
- `content.name`: il titolo del post, memorizzato con il thread per l'uso negli strumenti di moderazione.

Il filtro `escape_js` effettua l'escape dei valori in modo che le virgolette in un titolo o in un URL non interrompano la stringa JavaScript.

Se il template del post del blog appartiene a un tema che non può essere modificato direttamente, come un tema installato dal marketplace di HubSpot, la [documentazione sui child themes](https://developers.hubspot.com/docs/cms/start-building/building-blocks/themes/child-themes) di HubSpot descrive come creare un child theme e sovrascrivere i template del tema padre. Il numero di child themes che un account può avere dipende dalla sottoscrizione HubSpot.