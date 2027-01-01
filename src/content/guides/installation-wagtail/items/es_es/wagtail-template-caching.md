La plantilla de comentarios genera un `urlId` diferente para cada página. Si se incluye dentro de un fragmento de plantilla en caché, la clave de caché debe identificar la página. De lo contrario, el fragmento almacenado en caché para una página también se muestra en otras páginas, y esas páginas muestran los comentarios de la primera página.

La etiqueta `{% wagtailpagecache %}` de Wagtail incluye la página y el sitio en la clave de caché:

[inline-code-attrs-start title = 'Fragmento en caché con comentarios'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% load wagtail_cache %}

{% wagtailpagecache 500 comments %}
    {% include "includes/fastcomments.html" %}
{% endwagtailpagecache %}
[inline-code-end]

Con `{% wagtailcache %}`, pase el ID de la página como argumento adicional, por ejemplo `{% wagtailcache 500 comments page.pk %}`.

Ambas etiquetas de Wagtail omiten la caché en las vistas previas. La etiqueta `{% cache %}` de Django no lo hace, por lo que una vista previa puede almacenar un fragmento sin el widget, que luego se muestra en la página publicada. Use una de las etiquetas de Wagtail para fragmentos que contengan la plantilla de comentarios, o coloque la línea `{% include %}` fuera del fragmento en caché.

Los comentarios se cargan en el navegador desde FastComments, por lo que las páginas y fragmentos en caché muestran los comentarios nuevos sin necesidad de limpiar la caché.