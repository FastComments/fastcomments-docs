Quando più sezioni condividono un template di layout, il widget può essere aggiunto al layout una sola volta invece che al template di ogni voce. Il layout viene renderizzato anche per template che non appartengono a una voce, quindi racchiudi il codice in un controllo sulla variabile `entry`:

[inline-code-attrs-start title = 'Snippet di layout Craft CMS'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if entry is defined %}
    <div id="fastcomments-widget"></div>
    <script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
    <script>
        window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
            tenantId: 'demo',
            urlId: '{{ entry.id }}',
            url: '{{ entry.url|e('js') }}',
            pageTitle: '{{ entry.title|e('js') }}'
        });
    </script>
{% endif %}
[inline-code-end]

Craft fornisce la variabile `entry` quando renderizza una richiesta per l'URL di una voce. Questo include le voci nelle sezioni singole, come una homepage costruita come single, quindi anche quelle pagine mostrano il widget. Per limitare i commenti a sezioni specifiche, aggiungi invece il widget ai template di quelle sezioni come descritto in [Aggiungere il Widget al Template della Voce](#craft-cms-add-widget).

Un template che assegna la propria variabile denominata `entry` con `{% set %}` supera anch'esso questo controllo.

Usa oppure questo metodo oppure il metodo per sezione, non entrambi, così il widget non viene visualizzato due volte sulla stessa pagina.