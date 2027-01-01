Motywy `mkdocs` i `readthedocs` nie mają szablonu dla komentarzy. Widget jest dodawany poprzez rozszerzenie bloku `content` w pliku `main.html`.

W folderze głównym projektu (folderze zawierającym `mkdocs.yml`) utwórz folder o nazwie `overrides`. Ustaw go jako `custom_dir` motywu w `mkdocs.yml`:

[inline-code-attrs-start title = 'mkdocs.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
site_url: https://example.com/

theme:
  name: mkdocs
  custom_dir: overrides
[inline-code-end]

Dla motywu Read the Docs użyj `name: readthedocs`. Ustaw `site_url` na adres, pod którym publikowana jest witryna, aby FastComments otrzymywał pełny adres URL każdej strony.

Utwórz plik `overrides/main.html` o następującej zawartości:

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

Zamień `demo` na swój identyfikator tenant, który jest widoczny we [fragmencie kodu na koncie FastComments](https://fastcomments.com/auth/my-account/get-acct-code).

`{{ super() }}` wyświetla oryginalną zawartość strony z motywu, a widget jest umieszczany po niej. Klasy `col-md-9 offset-md-3` wyrównują widget z kolumną zawartości motywu `mkdocs`. W motywie `readthedocs` nie mają one żadnego efektu.

Jeśli plik `overrides/main.html` już istnieje, dodaj blok `content` do istniejącego pliku.

#### Wybór stron

Widget pojawia się na stronach, które ustawiają `comments: true` w swoim front matter:

[inline-code-attrs-start title = 'Front Matter Strony'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
---
comments: true
---

# Page title
[inline-code-end]

Aby wyświetlać komentarze na każdej stronie z wyjątkiem tych, które ustawiają `comments: false`, zmień warunek w `main.html`:

[inline-code-attrs-start title = 'Warunek dla Wszystkich Stron'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if page and page.meta.comments != false %}
[inline-code-end]

#### Tryb ciemny

Widget wykrywa ciemne tło strony podczas jej ładowania. Jeśli opcja `user_color_mode_toggle` jest włączona w motywie `mkdocs` i odwiedzający zmieni tryb kolorów, widget zmieni się przy następnym załadowaniu strony. Aby zmienić go natychmiast, wywołaj funkcję `update` widgetu, jak opisano w [Przełączaniu trybu ciemnego](/guide-customizations-and-configuration.html#has-dark-background-toggle).