O template de comentários gera um `urlId` diferente para cada página. Se ele for incluído dentro de um fragmento de template em cache, a chave do cache deve identificar a página. Caso contrário, o fragmento armazenado em cache para uma página também é exibido em outras páginas, e essas páginas mostram os comentários da primeira página.

A tag `{% wagtailpagecache %}` do Wagtail inclui a página e o site na chave do cache:

[inline-code-attrs-start title = 'Fragmento em Cache Com Comentários'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% load wagtail_cache %}

{% wagtailpagecache 500 comments %}
    {% include "includes/fastcomments.html" %}
{% endwagtailpagecache %}
[inline-code-end]

Com `{% wagtailcache %}`, passe o ID da página como um argumento adicional, por exemplo `{% wagtailcache 500 comments page.pk %}`.

Ambas as tags do Wagtail ignoram o cache em pré-visualizações. A tag `{% cache %}` do próprio Django não o faz, então uma pré-visualização pode armazenar um fragmento sem o widget, que então é exibido na página publicada. Use uma das tags do Wagtail para fragmentos que contêm o template de comentários, ou coloque a linha `{% include %}` fora do fragmento em cache.

Os comentários são carregados pelo navegador a partir do FastComments, então páginas e fragmentos em cache mostram novos comentários sem precisar ser limpos.