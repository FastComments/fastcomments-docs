Wanneer meerdere secties een layouttemplate delen, kan de widget één keer aan de layout worden toegevoegd in plaats van aan elke entrytemplate. De layout wordt ook gerenderd voor templates die niet bij een entry horen, dus wikkel de code in een controle op de variabele `entry`:

[inline-code-attrs-start title = 'Craft CMS Layout Fragment'; type = 'html'; isFunctional = false; inline-code-attrs-end]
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

Craft biedt de variabele `entry` aan wanneer het een verzoek voor de URL van een entry rendert. Dit omvat entries in single-secties, zoals een homepage die als single is gebouwd, dus die pagina's tonen de widget ook. Om reacties te beperken tot specifieke secties, voeg de widget in plaats daarvan toe aan de templates van die secties zoals beschreven in [De widget toevoegen aan de entrytemplate](#craft-cms-add-widget).

Een template die zijn eigen variabele genaamd `entry` toewijst met `{% set %}` komt ook door deze controle heen.

Gebruik óf deze methode óf de per-sectie methode, niet beide, zodat de widget niet twee keer op dezelfde pagina wordt weergegeven.