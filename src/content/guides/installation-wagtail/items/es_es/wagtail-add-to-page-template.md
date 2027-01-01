Wagtail renderiza cada tipo de página con una plantilla nombrada según el modelo de página. Un modelo `BlogPage` en una app llamada `blog` usa `blog/templates/blog/blog_page.html`, a menos que el modelo defina una `template` diferente.

Abre la plantilla del tipo de página que debe tener comentarios e incluye la plantilla de comentarios donde deban aparecer:

[inline-code-attrs-start title = 'blog/templates/blog/blog_page.html'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% extends "base.html" %}
{% load wagtailcore_tags %}

{% block content %}
    <h1>{{ page.title }}</h1>

    {{ page.body|richtext }}

    {% include "includes/fastcomments.html" %}
{% endblock %}
[inline-code-end]

El resto de esta plantilla es un ejemplo. Mantén tu propio marcado y añade solo la línea `{% include %}`. La línea debe estar dentro de un `{% block %}`, porque Django no muestra el contenido que está fuera de un bloque en una plantilla que extiende otra plantilla.

Repite este paso para cada tipo de página que deba tener comentarios. Incluye la plantilla una vez por página.

La plantilla incluida lee las variables `page` y `request` de la plantilla de la página. Wagtail proporciona `page` en todas las plantillas de página. La variable `request` requiere el procesador de contexto `django.template.context_processors.request`, que está habilitado en los proyectos creados con `wagtail start`.

Despliega los cambios de la plantilla y abre una página publicada. El widget de comentarios aparece donde se incluyó la plantilla.