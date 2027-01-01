Kopiér følgende kode ind i `theme_overrides/article.html`:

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

Erstat `demo` med dit tenant-ID, som vises i [kodesnippet i din FastComments-konto](https://fastcomments.com/auth/my-account/get-acct-code).

Hvis din konto er i EU-regionen, skal du ændre script-adressen til `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` og tilføje `region: 'eu'` til konfigurationsobjektet.

Skabelonen fungerer som følger:

- `{% extends "!theme/article.html" %}` udvider den aktive temas artikelskabelon. `{{ super() }}` udsender temaets oprindelige artikel, og widgetten placeres efter den.
- `{% if %}`-betingelsen udelader kladder og artikler, der [slår kommentarer fra](#pelican-disable-per-article).
- `urlId` identificerer artikelns kommentartråd. Den er sat til artikelns slug. Se [Slugs og oversættelser](#pelican-slugs-and-translations).
- `url` er den fulde URL for artiklen, som FastComments bruger til links i notifikations-e-mails og på modereringssiden. Den inkluderes kun, når `SITEURL` er en fuld adresse.
- `tojson`-filteret udsender hver værdi som en citeret og escaped JavaScript-streng, så tilføj ikke anførselstegn omkring det.
- `body`-klassen giver widgetten samme bredde som indholdskolonnen i `notmyidea`-temaet.

#### Temaer med en anden struktur

Koden kræver, at temaets `article.html` definerer en blok ved navn `content`, som de inkluderede `notmyidea`- og `simple`-temaer gør. Hvis widgetten ikke vises, skal du åbne temaets `article.html` og bruge navnet på den blok, der indeholder artiklen.

Hvis temaet ikke har sin egen `article.html`, bruger Pelican den fra `simple`-temaet. I så fald skal du ændre den første linje til `{% extends "!simple/article.html" %}`.