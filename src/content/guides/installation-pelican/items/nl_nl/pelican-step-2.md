Kopieer de volgende code naar `theme_overrides/article.html`:

[inline-code-attrs-start title = 'theme_overrides/article.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% extends "!theme/article.html" %}

{% block content %}
{{ super() }}
{% if article.status != "draft" and article.comments|default("true")|lower != "false" %}
<div id="fastcomments-widget" class="body"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo',
        urlId: {{ article.slug|tojson }},
        {% if SITEURL.startswith("http") %}
        url: {{ (SITEURL ~ "/" ~ article.url)|tojson }},
        {% endif %}
        pageTitle: {{ article.title|striptags|tojson }}
    });
</script>
{% endif %}
{% endblock %}
[inline-code-end]

Vervang `demo` door je tenant-ID, die wordt weergegeven in de [code snippet in je FastComments account](https://fastcomments.com/auth/my-account/get-acct-code).

Als je account in de EU-regio zit, wijzig dan het scriptadres naar `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` en voeg `region: 'eu'` toe aan het configuratieobject.

De template werkt als volgt:

- `{% extends "!theme/article.html" %}` breidt het artikeltemplate van het actieve thema uit. `{{ super() }}` geeft het originele artikel van het thema weer, en de widget wordt erachter geplaatst.
- De `{% if %}`-voorwaarde laat concepten en artikelen waarop [reacties zijn uitgeschakeld](#pelican-disable-per-article) weg.
- `urlId` identificeert de commentardraad van het artikel. Deze wordt ingesteld op de slug van het artikel. Zie [Slugs en vertalingen](#pelican-slugs-and-translations).
- `url` is de volledige URL van het artikel, die FastComments gebruikt voor links in notificatie-e-mails en op de moderatiepagina. Deze wordt alleen opgenomen wanneer `SITEURL` een volledig adres is.
- Het `tojson`-filter geeft elke waarde weer als een geciteerde en geëscapete JavaScript-string, dus voeg geen aanhalingstekens toe.
- De `body`-klasse geeft de widget de breedte van de inhoudskolom in het `notmyidea`-thema.

#### Thema's met een andere structuur

De code vereist dat het `article.html` van het thema een blok definieert met de naam `content`, zoals de meegeleverde thema's `notmyidea` en `simple` doen. Als de widget niet verschijnt, open dan het `article.html` van het thema en gebruik de naam van het blok dat het artikel bevat.

Als het thema geen eigen `article.html` heeft, gebruikt Pelican die van het `simple`-thema. Wijzig in dat geval de eerste regel naar `{% extends "!simple/article.html" %}`.