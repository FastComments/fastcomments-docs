Kopirajte sledeći kod u `theme_overrides/article.html`:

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

Zamenite `demo` svojim tenant ID-jem, koji je prikazan u [code snippet-u u vašem FastComments nalogu](https://fastcomments.com/auth/my-account/get-acct-code).

Ako je vaš nalog u EU regionu, promenite adresu skripte u `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` i dodajte `region: 'eu'` u konfiguracioni objekat.

Šablon funkcioniše na sledeći način:

- `{% extends "!theme/article.html" %}` proširuje šablon članka aktivne teme. `{{ super() }}` prikazuje originalni članak teme, a vidžet se postavlja nakon njega.
- Uslov `{% if %}` izostavlja nacrte i članke kod kojih su [komentari isključeni](#pelican-disable-per-article).
- `urlId` identifikuje nit komentara članka. Postavlja se na slug članka. Vidite [Slugs and Translations](#pelican-slugs-and-translations).
- `url` je pun URL članka, koji FastComments koristi za linkove u e-porukama sa obaveštenjima i na stranici za moderaciju. Uključen je samo kada je `SITEURL` puna adresa.
- Filter `tojson` prikazuje svaku vrednost kao citiran i escapovan JavaScript string, pa nemojte dodavati navodnike oko nje.
- Klasa `body` daje vidžetu širinu kolone sa sadržajem u temi `notmyidea`.

#### Teme sa drugačijom strukturom

Kod zahteva da `article.html` teme definiše blok pod nazivom `content`, kao što to čine uključene teme `notmyidea` i `simple`. Ako se vidžet ne pojavi, otvorite `article.html` teme i koristite naziv bloka koji sadrži članak.

Ako tema nema svoj `article.html`, Pelican koristi onaj iz teme `simple`. U tom slučaju promenite prvi red u `{% extends "!simple/article.html" %}`.