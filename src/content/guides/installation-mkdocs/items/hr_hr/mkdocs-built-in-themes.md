Teme `mkdocs` i `readthedocs` nemaju predložak za komentare. Widget se dodaje proširenjem bloka `content` u datoteci `main.html`.

U korijenskoj mapi vašeg projekta (mapa koja sadrži `mkdocs.yml`), stvorite mapu pod nazivom `overrides`. Postavite je kao `custom_dir` teme u `mkdocs.yml`:

[inline-code-attrs-start title = 'mkdocs.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
site_url: https://example.com/

theme:
  name: mkdocs
  custom_dir: overrides
[inline-code-end]

Za temu Read the Docs koristite `name: readthedocs`. Postavite `site_url` na adresu na kojoj je stranica objavljena, tako da FastComments prima puni URL svake stranice.

Stvorite `overrides/main.html` sa sljedećim sadržajem:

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

Zamijenite `demo` svojim ID-om klijenta (tenant ID), koji je prikazan u [isječku koda u vašem FastComments računu](https://fastcomments.com/auth/my-account/get-acct-code).

`{{ super() }}` ispisuje izvorni sadržaj stranice teme, a widget se postavlja nakon njega. Klase `col-md-9 offset-md-3` poravnavaju widget sa stupcem sadržaja teme `mkdocs`. U temi `readthedocs` nemaju učinka.

Ako `overrides/main.html` već postoji, dodajte blok `content` u postojeću datoteku.

#### Odabir stranica

Widget se pojavljuje na stranicama koje postave `comments: true` u svom front matteru:

[inline-code-attrs-start title = 'Front Matter stranice'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
---
comments: true
---

# Page title
[inline-code-end]

Da biste prikazali komentare na svakoj stranici osim onih koje postave `comments: false`, promijenite uvjet u `main.html`:

[inline-code-attrs-start title = 'Uvjet za sve stranice'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if page and page.meta.comments != false %}
[inline-code-end]

#### Tamni način rada

Widget otkriva tamnu pozadinu stranice prilikom učitavanja stranice. Ako je `user_color_mode_toggle` omogućen u temi `mkdocs` i posjetitelj promijeni način boja, widget se mijenja pri sljedećem učitavanju stranice. Da biste ga promijenili odmah, pozovite funkciju `update` widgeta kako je opisano u [Prebacivanje tamnog načina rada](/guide-customizations-and-configuration.html#has-dark-background-toggle).