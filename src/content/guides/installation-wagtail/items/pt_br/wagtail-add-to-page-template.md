O Wagtail renderiza cada tipo de página com um template nomeado de acordo com o modelo da página. Um modelo `BlogPage` em um app chamado `blog` usa `blog/templates/blog/blog_page.html`, a menos que o modelo defina um `template` diferente.

Abra o template do tipo de página que deve ter comentários e inclua o template de comentários onde os comentários devem aparecer:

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

O restante deste template é apenas um exemplo. Mantenha sua própria marcação e adicione apenas a linha `{% include %}`. A linha deve estar dentro de um `{% block %}`, porque o Django não exibe conteúdo que está fora de um bloco em um template que estende outro template.

Repita esta etapa para cada tipo de página que deve ter comentários. Inclua o template uma vez por página.

O template incluído lê as variáveis `page` e `request` do template da página. O Wagtail fornece `page` em todos os templates de página. A variável `request` requer o processador de contexto `django.template.context_processors.request`, que é habilitado em projetos criados com `wagtail start`.

Implante as alterações de template e abra uma página publicada. O widget de comentários aparecerá onde o template foi incluído.