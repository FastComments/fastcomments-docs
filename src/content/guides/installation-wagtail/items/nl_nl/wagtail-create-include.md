Maak een template aan die alleen de widgetcode bevat, zodat meerdere paginatypes deze kunnen gebruiken. In een project dat is aangemaakt met `wagtail start mysite` staan de projectbrede templates in `mysite/templates/`. Maak `mysite/templates/includes/fastcomments.html` aan met de volgende inhoud:

[inline-code-attrs-start title = 'includes/fastcomments.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% load wagtailcore_tags %}
{% if not request.is_preview %}
    {% fullpageurl page as page_url %}
    <div id="fastcomments-widget"></div>
    <script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
    <script>
        window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
            tenantId: 'demo',
            urlId: '{{ page.pk|stringformat:"s" }}',
            {% if page_url %}url: '{{ page_url|escapejs }}',{% endif %}
            pageTitle: '{{ page.title|escapejs }}'
        });
    </script>
{% endif %}
[inline-code-end]

Vervang `demo` door je tenant ID, die wordt weergegeven in de [code snippet in je FastComments account](https://fastcomments.com/auth/my-account/get-acct-code).

Als je FastComments account in de EU-regio staat, laad dan het script vanaf `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` en voeg `region: 'eu'` toe aan het configuratieobject.

#### Waarden in de Template

- `page.pk` is de ID van de pagina. Deze wordt gebruikt als [urlId](/guide-customizations-and-configuration.html#url-id), die de commentaardraad identificeert. De draad blijft aan de pagina gekoppeld wanneer de slug verandert.
- `fullpageurl` geeft de absolute URL van de pagina weer. FastComments gebruikt deze in notificatie-e-mails en moderatielinks.
- `page.title` wordt opgeslagen bij de draad voor gebruik in moderatietools.

Het filter `stringformat:"s"` geeft de ID weer zonder getalopmaak. Met Django's `USE_THOUSAND_SEPARATOR`-instelling ingeschakeld kan `{{ page.pk }}` worden weergegeven als `1,234`, wat de identiteit van de draad zou veranderen. Het `escapejs`-filter escapet aanhalingstekens en andere tekens, zodat een titel of URL de JavaScript-string niet kan breken.

#### Hostname van de Site

Wagtail bouwt de absolute URL op basis van de `Hostname` en `Port` van de site-record, die wordt bewerkt in de Wagtail-admin onder `Settings` → `Sites`. Een nieuw Wagtail-project heeft een site-record met de hostname `localhost`. Stel de hostname in op je domein en stel de poort in op `443` als de site HTTPS gebruikt. Bij elke andere poort genereert Wagtail URL's die beginnen met `http://`.

Wagtail geeft geen URL terug voor een pagina die niet bij een site-record hoort. De template laat `url` in dat geval weg.

#### Previews

Wagtail zet `request.is_preview` op true wanneer een redacteur een pagina bekijkt in preview, en de template geeft de widget niet weer in previews. Een nieuwe pagina die nog niet is opgeslagen heeft nog geen ID, dus de preview heeft geen draad om te laden. Gebruik de gepubliceerde pagina om de widget te controleren.