Teme `mkdocs` i `readthedocs` nemaju šablon za komentare. Vidžet se dodaje proširenjem `content` bloka u `main.html`.

U korenskom folderu vašeg projekta (folder koji sadrži `mkdocs.yml`), napravite folder pod nazivom `overrides`. Podesite ga kao `custom_dir` teme u `mkdocs.yml`:

[inline-code-attrs-start title = 'mkdocs.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
site_url: https://example.com/

theme:
  name: mkdocs
  custom_dir: overrides
[inline-code-end]

Za Read the Docs temu, koristite `name: readthedocs`. Podesite `site_url` na adresu na kojoj je sajt objavljen, tako da FastComments prima pun URL svake stranice.

Napravite `overrides/main.html` sa sledećim sadržajem:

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

Zamenite `demo` svojim tenant ID-jem, koji je prikazan u [code snippet-u u vašem FastComments nalogu](https://fastcomments.com/auth/my-account/get-acct-code).

`{{ super() }}` prikazuje originalni sadržaj stranice teme, a vidžet je postavljen posle njega. Klase `col-md-9 offset-md-3` poravnavaju vidžet sa kolonom sadržaja `mkdocs` teme. Nemaju efekta u `readthedocs` temi.

Ako `overrides/main.html` već postoji, dodajte `content` blok u postojeći fajl.

#### Izbor stranica

Vidžet se pojavljuje na stranicama koje postavljaju `comments: true` u svom front matter-u:

[inline-code-attrs-start title = 'Front Matter stranice'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
---
comments: true
---

# Page title
[inline-code-end]

Da biste prikazali komentare na svakoj stranici osim onih koje postavljaju `comments: false`, promenite uslov u `main.html`:

[inline-code-attrs-start title = 'Uslov za sve stranice'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if page and page.meta.comments != false %}
[inline-code-end]

#### Tamni režim

Vidžet otkriva tamnu pozadinu stranice kada se stranica učita. Ako je `user_color_mode_toggle` omogućen u `mkdocs` temi i posetilac promeni režim boja, vidžet se menja pri sledećem učitavanju stranice. Da biste ga odmah promenili, pozovite `update` funkciju vidžeta kako je opisano u [Prebacivanje tamnog režima](/guide-customizations-and-configuration.html#has-dark-background-toggle).