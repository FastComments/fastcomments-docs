De `mkdocs` en `readthedocs` thema's hebben geen template voor reacties. De widget wordt toegevoegd door het `content` blok in `main.html` uit te breiden.

Maak in de hoofdmap van je project (de map die `mkdocs.yml` bevat) een map aan met de naam `overrides`. Stel deze in als de `custom_dir` van het thema in `mkdocs.yml`:

[inline-code-attrs-start title = 'mkdocs.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
site_url: https://example.com/

theme:
  name: mkdocs
  custom_dir: overrides
[inline-code-end]

Gebruik voor het Read the Docs thema `name: readthedocs`. Stel `site_url` in op het adres waar de site wordt gepubliceerd, zodat FastComments de volledige URL van elke pagina ontvangt.

Maak `overrides/main.html` aan met de volgende inhoud:

[inline-code-attrs-start title = 'overrides/main.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% extends "base.html" %}

{% block content %}
{{ super() }}
{% if page and page.meta.comments %}
<div class="col-md-9 offset-md-3">
    <div id="fastcomments-widget"></div>
    <script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
    <script>
        window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
            tenantId: 'demo',
            urlId: {{ (page.meta.comments_id or "/" ~ page.url) | tojson }},
            {% if page.canonical_url %}
            url: {{ page.canonical_url | tojson }},
            {% endif %}
            pageTitle: {{ page.title | striptags | tojson }}
        });
    </script>
</div>
{% endif %}
{% endblock %}
[inline-code-end]

Vervang `demo` door je tenant ID, die wordt weergegeven in de [code snippet in je FastComments account](https://fastcomments.com/auth/my-account/get-acct-code).

`{{ super() }}` geeft de oorspronkelijke pagina-inhoud van het thema weer, en de widget wordt daarna geplaatst. De `col-md-9 offset-md-3` klassen lijnen de widget uit met de inhoudskolom van het `mkdocs` thema. Ze hebben geen effect in het `readthedocs` thema.

Als `overrides/main.html` al bestaat, voeg dan het `content` blok toe aan het bestaande bestand.

#### Kies de pagina's

De widget verschijnt op pagina's die `comments: true` instellen in hun front matter:

[inline-code-attrs-start title = 'Page Front Matter'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
---
comments: true
---

# Page title
[inline-code-end]

Om reacties op elke pagina te tonen, behalve op pagina's die `comments: false` instellen, wijzig je de voorwaarde in `main.html`:

[inline-code-attrs-start title = 'Condition for All Pages'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if page and page.meta.comments != false %}
[inline-code-end]

#### Donkere modus

De widget detecteert een donkere pagina-achtergrond wanneer de pagina laadt. Als `user_color_mode_toggle` is ingeschakeld in het `mkdocs` thema en een bezoeker de kleurmodus wijzigt, verandert de widget bij de volgende paginalading. Om dit onmiddellijk te wijzigen, roep je de `update` functie van de widget aan zoals beschreven in [Toggling Dark Mode](/guide-customizations-and-configuration.html#has-dark-background-toggle).