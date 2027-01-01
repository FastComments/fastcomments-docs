Kopirajte sljedeći kod u `theme_overrides/article.html`:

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

Zamijenite `demo` svojim ID-om klijenta (tenant ID), koji je prikazan u [isječku koda u vašem FastComments računu](https://fastcomments.com/auth/my-account/get-acct-code).

Ako je vaš račun u EU regiji, promijenite adresu skripte u `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` i dodajte `region: 'eu'` u konfiguracijski objekt.

Predložak radi na sljedeći način:

- `{% extends "!theme/article.html" %}` proširuje predložak članka aktivne teme. `{{ super() }}` ispisuje izvorni članak teme, a widget se postavlja nakon njega.
- Uvjet `{% if %}` izostavlja nacrte i članke koji imaju [isključene komentare](#pelican-disable-per-article).
- `urlId` identificira nit komentara članka. Postavlja se na slug članka. Pogledajte [Slugs and Translations](#pelican-slugs-and-translations).
- `url` je potpuni URL članka, koji FastComments koristi za poveznice u e-porukama s obavijestima i na stranici za moderaciju. Uključen je samo kada je `SITEURL` potpuna adresa.
- Filter `tojson` ispisuje svaku vrijednost kao navedeni i escapirani JavaScript niz, pa nemojte dodavati navodnike oko njega.
- Klasa `body` daje widgetu širinu stupca sadržaja u temi `notmyidea`.

#### Teme s drugačijom strukturom

Kod zahtijeva da `article.html` teme definira blok pod nazivom `content`, kao što to čine uključene teme `notmyidea` i `simple`. Ako se widget ne pojavi, otvorite `article.html` teme i upotrijebite naziv bloka koji sadrži članak.

Ako tema nema vlastitu datoteku `article.html`, Pelican koristi onu iz teme `simple`. U tom slučaju promijenite prvi redak u `{% extends "!simple/article.html" %}`.