Wagtail rend chaque type de page avec un template nommé d'après le modèle de page. Un modèle `BlogPage` dans une application nommée `blog` utilise `blog/templates/blog/blog_page.html`, sauf si le modèle définit un autre `template`.

Ouvrez le template du type de page qui doit avoir des commentaires, et incluez le template de commentaires à l'endroit où les commentaires doivent apparaître :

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

Le reste de ce template est un exemple. Conservez votre propre balisage et ajoutez uniquement la ligne `{% include %}`. La ligne doit être à l'intérieur d'un `{% block %}`, car Django n'affiche pas le contenu situé en dehors d'un bloc dans un template qui étend un autre template.

Répétez cette étape pour chaque type de page qui doit avoir des commentaires. Incluez le template une fois par page.

Le template inclus lit les variables `page` et `request` du template de page. Wagtail fournit `page` dans chaque template de page. La variable `request` nécessite le processeur de contexte `django.template.context_processors.request`, qui est activé dans les projets créés avec `wagtail start`.

Déployez les modifications du template et ouvrez une page publiée. Le widget de commentaires apparaît à l'endroit où le template a été inclus.