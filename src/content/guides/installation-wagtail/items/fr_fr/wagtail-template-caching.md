Le template de commentaires génère un `urlId` différent pour chaque page. S'il est inclus dans un fragment de template mis en cache, la clé de cache doit identifier la page. Sinon, le fragment mis en cache pour une page est également affiché sur les autres pages, et ces pages affichent les commentaires de la première page.

La balise `{% wagtailpagecache %}` de Wagtail inclut la page et le site dans la clé de cache :

[inline-code-attrs-start title = 'Fragment mis en cache avec commentaires'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% load wagtail_cache %}

{% wagtailpagecache 500 comments %}
    {% include "includes/fastcomments.html" %}
{% endwagtailpagecache %}
[inline-code-end]

Avec `{% wagtailcache %}`, passez l'ID de la page comme argument supplémentaire, par exemple `{% wagtailcache 500 comments page.pk %}`.

Les deux balises Wagtail ignorent le cache dans les aperçus. La balise `{% cache %}` native de Django ne le fait pas, donc un aperçu peut stocker un fragment sans le widget, qui est ensuite affiché sur la page publiée. Utilisez l'une des balises Wagtail pour les fragments contenant le template de commentaires, ou placez la ligne `{% include %}` en dehors du fragment mis en cache.

Les commentaires sont chargés par le navigateur depuis FastComments, ainsi les pages et fragments mis en cache affichent les nouveaux commentaires sans être vidés.