Het comments-template geeft voor elke pagina een andere `urlId` weer. Als het wordt opgenomen in een gecachet template-fragment, moet de cache key de pagina identificeren. Anders wordt het fragment dat voor één pagina is gecachet ook op andere pagina's weergegeven, en tonen die pagina's de reacties van de eerste pagina.

De tag `{% wagtailpagecache %}` van Wagtail neemt de pagina en site op in de cache key:

[inline-code-attrs-start title = 'Gecachet fragment met reacties'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% load wagtail_cache %}

{% wagtailpagecache 500 comments %}
    {% include "includes/fastcomments.html" %}
{% endwagtailpagecache %}
[inline-code-end]

Met `{% wagtailcache %}` geef je de pagina-ID door als extra argument, bijvoorbeeld `{% wagtailcache 500 comments page.pk %}`.

Beide Wagtail-tags slaan de cache over in previews. Django's eigen tag `{% cache %}` doet dat niet, dus een preview kan een fragment zonder de widget opslaan, dat vervolgens op de gepubliceerde pagina wordt weergegeven. Gebruik een van de Wagtail-tags voor fragmenten die het comments-template bevatten, of plaats de regel `{% include %}` buiten het gecachete fragment.

De reacties worden door de browser vanuit FastComments geladen, dus gecachete pagina's en fragmenten tonen nieuwe reacties zonder dat ze gewist hoeven te worden.