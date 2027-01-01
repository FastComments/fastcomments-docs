Los temas `mkdocs` y `readthedocs` no tienen una plantilla para comentarios. El widget se añade extendiendo el bloque `content` en `main.html`.

En la carpeta raíz de tu proyecto (la carpeta que contiene `mkdocs.yml`), crea una carpeta llamada `overrides`. Establécela como el `custom_dir` del tema en `mkdocs.yml`:

[inline-code-attrs-start title = 'mkdocs.yml'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
site_url: https://example.com/

theme:
  name: mkdocs
  custom_dir: overrides
[inline-code-end]

Para el tema Read the Docs, usa `name: readthedocs`. Establece `site_url` en la dirección donde se publica el sitio, para que FastComments reciba la URL completa de cada página.

Crea `overrides/main.html` con el siguiente contenido:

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

Reemplaza `demo` con tu ID de tenant, que se muestra en el [fragmento de código de tu cuenta de FastComments](https://fastcomments.com/auth/my-account/get-acct-code).

`{{ super() }}` genera el contenido original de la página del tema, y el widget se coloca después de este. Las clases `col-md-9 offset-md-3` alinean el widget con la columna de contenido del tema `mkdocs`. No tienen ningún efecto en el tema `readthedocs`.

Si `overrides/main.html` ya existe, añade el bloque `content` al archivo existente.

#### Elegir las páginas

El widget aparece en las páginas que establecen `comments: true` en su front matter:

[inline-code-attrs-start title = 'Front Matter de la Página'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
---
comments: true
---

# Page title
[inline-code-end]

Para mostrar comentarios en todas las páginas excepto en las que establecen `comments: false`, cambia la condición en `main.html`:

[inline-code-attrs-start title = 'Condición para Todas las Páginas'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if page and page.meta.comments != false %}
[inline-code-end]

#### Modo Oscuro

El widget detecta un fondo de página oscuro cuando la página carga. Si `user_color_mode_toggle` está habilitado en el tema `mkdocs` y un visitante cambia el modo de color, el widget cambia en la siguiente carga de página. Para cambiarlo inmediatamente, llama a la función `update` del widget como se describe en [Alternar el Modo Oscuro](/guide-customizations-and-configuration.html#has-dark-background-toggle).