Temata `mkdocs` in `readthedocs` nimata predloge za komentarje. Pripomoček (widget) je dodan z razširitvijo bloka `content` v datoteki `main.html`.

V korenski mapi vašega projekta (mapa, ki vsebuje `mkdocs.yml`) ustvarite mapo z imenom `overrides`. Nastavite jo kot `custom_dir` teme v `mkdocs.yml`:

[inline-code-attrs-start title = 'mkdocs.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
site_url: https://example.com/

theme:
  name: mkdocs
  custom_dir: overrides
[inline-code-end]

Za temo Read the Docs uporabite `name: readthedocs`. Nastavite `site_url` na naslov, kjer je spletna stran objavljena, tako da FastComments prejme celoten URL vsake strani.

Ustvarite `overrides/main.html` z naslednjo vsebino:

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

Zamenjajte `demo` z ID-jem vašega najemnika (tenant ID), ki je prikazan v [odlomku kode v vašem FastComments računu](https://fastcomments.com/auth/my-account/get-acct-code).

`{{ super() }}` izpiše izvirno vsebino strani teme, pripomoček pa je postavljen za njo. Razredi `col-md-9 offset-md-3` poravnajo pripomoček s stolpcem vsebine teme `mkdocs`. V temi `readthedocs` nimajo učinka.

Če datoteka `overrides/main.html` že obstaja, dodajte blok `content` obstoječi datoteki.

#### Izbira strani

Pripomoček se prikaže na straneh, ki v svoji front matter nastavijo `comments: true`:

[inline-code-attrs-start title = 'Page Front Matter'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
---
comments: true
---

# Page title
[inline-code-end]

Če želite prikazati komentarje na vseh straneh razen tistih, ki nastavijo `comments: false`, spremenite pogoj v `main.html`:

[inline-code-attrs-start title = 'Condition for All Pages'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if page and page.meta.comments != false %}
[inline-code-end]

#### Temni način

Pripomoček zazna temno ozadje strani, ko se stran naloži. Če je v temi `mkdocs` omogočena možnost `user_color_mode_toggle` in obiskovalec spremeni barvni način, se pripomoček spremeni ob naslednjem nalaganju strani. Če ga želite spremeniti takoj, pokličite funkcijo `update` pripomočka, kot je opisano v [Preklop temnega načina](/guide-customizations-and-configuration.html#has-dark-background-toggle).