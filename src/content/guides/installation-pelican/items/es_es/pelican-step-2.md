Copia el siguiente código en `theme_overrides/article.html`:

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

Reemplaza `demo` con tu ID de inquilino, que se muestra en el [fragmento de código de tu cuenta de FastComments](https://fastcomments.com/auth/my-account/get-acct-code).

Si tu cuenta está en la región de la UE, cambia la dirección del script a `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` y añade `region: 'eu'` al objeto de configuración.

La plantilla funciona de la siguiente manera:

- `{% extends "!theme/article.html" %}` extiende la plantilla de artículo del tema activo. `{{ super() }}` muestra el artículo original del tema, y el widget se coloca después de este.
- La condición `{% if %}` omite los borradores y los artículos que [desactivan los comentarios](#pelican-disable-per-article).
- `urlId` identifica el hilo de comentarios del artículo. Se establece con el slug del artículo. Consulta [Slugs y traducciones](#pelican-slugs-and-translations).
- `url` es la URL completa del artículo, que FastComments utiliza para los enlaces en los correos de notificación y en la página de moderación. Se incluye solo cuando `SITEURL` es una dirección completa.
- El filtro `tojson` muestra cada valor como una cadena de JavaScript entre comillas y escapada, por lo que no debes añadir comillas alrededor.
- La clase `body` le da al widget el ancho de la columna de contenido en el tema `notmyidea`.

#### Temas con una estructura diferente

El código requiere que el `article.html` del tema defina un bloque llamado `content`, como lo hacen los temas incluidos `notmyidea` y `simple`. Si el widget no aparece, abre el `article.html` del tema y usa el nombre del bloque que contiene el artículo.

Si el tema no tiene su propio `article.html`, Pelican usa el del tema `simple`. En ese caso, cambia la primera línea a `{% extends "!simple/article.html" %}`.