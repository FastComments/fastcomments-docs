Temaerne `mkdocs` og `readthedocs` har ikke en skabelon til kommentarer. Widgetten tilføjes ved at udvide `content`-blokken i `main.html`.

I rodmappen af dit projekt (mappen, der indeholder `mkdocs.yml`), opret en mappe med navnet `overrides`. Sæt den som `custom_dir` for temaet i `mkdocs.yml`:

[inline-code-attrs-start title = 'mkdocs.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
site_url: https://example.com/

theme:
  name: mkdocs
  custom_dir: overrides
[inline-code-end]

For Read the Docs-temaet, brug `name: readthedocs`. Sæt `site_url` til den adresse, som sitet publiceres på, så FastComments modtager den fulde URL for hver side.

Opret `overrides/main.html` med følgende indhold:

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

Erstat `demo` med dit tenant-ID, som vises i [kodestykket i din FastComments-konto](https://fastcomments.com/auth/my-account/get-acct-code).

`{{ super() }}` udsender temaets oprindelige sideindhold, og widgetten placeres efter det. Klasserne `col-md-9 offset-md-3` justerer widgetten med indholdskolonnen i `mkdocs`-temaet. De har ingen effekt i `readthedocs`-temaet.

Hvis `overrides/main.html` allerede findes, skal du tilføje `content`-blokken til den eksisterende fil.

#### Vælg siderne

Widgetten vises på sider, der sætter `comments: true` i deres front matter:

[inline-code-attrs-start title = 'Page Front Matter'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
---
comments: true
---

# Page title
[inline-code-end]

For at vise kommentarer på alle sider undtagen dem, der sætter `comments: false`, skal du ændre betingelsen i `main.html`:

[inline-code-attrs-start title = 'Condition for All Pages'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if page and page.meta.comments != false %}
[inline-code-end]

#### Mørk tilstand

Widgetten registrerer en mørk sidebaggrund, når siden indlæses. Hvis `user_color_mode_toggle` er aktiveret i `mkdocs`-temaet, og en besøgende ændrer farvetilstanden, ændres widgetten ved næste sideindlæsning. For at ændre den med det samme, kald widgettens `update`-funktion som beskrevet i [Toggling Dark Mode](/guide-customizations-and-configuration.html#has-dark-background-toggle).