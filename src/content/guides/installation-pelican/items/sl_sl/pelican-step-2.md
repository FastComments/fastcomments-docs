Kopirajte naslednjo kodo v `theme_overrides/article.html`:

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

Zamenjajte `demo` s svojim ID-jem najemnika, ki je prikazan v [odlomku kode v vašem FastComments računu](https://fastcomments.com/auth/my-account/get-acct-code).

Če je vaš račun v regiji EU, spremenite naslov skripte v `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` in v konfiguracijski objekt dodajte `region: 'eu'`.

Predloga deluje takole:

- `{% extends "!theme/article.html" %}` razširi predlogo članka aktivne teme. `{{ super() }}` izpiše izvirni članek teme, pripomoček pa je postavljen za njim.
- Pogoj `{% if %}` izpusti osnutke in članke, ki imajo [izklopljene komentarje](#pelican-disable-per-article).
- `urlId` identificira nit komentarjev članka. Nastavljen je na slug članka. Glejte [Slugs and Translations](#pelican-slugs-and-translations).
- `url` je polni URL članka, ki ga FastComments uporablja za povezave v e-poštnih obvestilih in na strani za moderiranje. Vključen je le, kadar je `SITEURL` polni naslov.
- Filter `tojson` izpiše vsako vrednost kot naveden in ubežan JavaScript niz, zato ne dodajajte navedic okoli njega.
- Razred `body` pripomočku da širino stolpca vsebine v temi `notmyidea`.

#### Teme z drugačno strukturo

Koda zahteva, da `article.html` teme definira blok z imenom `content`, kot to počneta vključeni temi `notmyidea` in `simple`. Če se pripomoček ne prikaže, odprite `article.html` teme in uporabite ime bloka, ki vsebuje članek.

Če tema nima svoje datoteke `article.html`, Pelican uporabi tisto iz teme `simple`. V tem primeru spremenite prvo vrstico v `{% extends "!simple/article.html" %}`.