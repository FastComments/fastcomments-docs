Copiez le code suivant dans `theme_overrides/article.html` :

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

Remplacez `demo` par votre ID de tenant, qui est affiché dans le [code snippet de votre compte FastComments](https://fastcomments.com/auth/my-account/get-acct-code).

Si votre compte se trouve dans la région UE, remplacez l'adresse du script par `https://cdn-eu.fastcomments.com/js/embed-v2.min.js` et ajoutez `region: 'eu'` à l'objet de configuration.

Le template fonctionne comme suit :

- `{% extends "!theme/article.html" %}` étend le template d'article du thème actif. `{{ super() }}` affiche l'article original du thème, et le widget est placé après celui-ci.
- La condition `{% if %}` exclut les brouillons et les articles qui [désactivent les commentaires](#pelican-disable-per-article).
- `urlId` identifie le fil de commentaires de l'article. Il est défini sur le slug de l'article. Voir [Slugs et traductions](#pelican-slugs-and-translations).
- `url` est l'URL complète de l'article, que FastComments utilise pour les liens dans les e-mails de notification et sur la page de modération. Elle n'est incluse que lorsque `SITEURL` est une adresse complète.
- Le filtre `tojson` affiche chaque valeur sous forme de chaîne JavaScript entre guillemets et échappée, donc n'ajoutez pas de guillemets autour.
- La classe `body` donne au widget la largeur de la colonne de contenu dans le thème `notmyidea`.

#### Thèmes avec une structure différente

Le code nécessite que le `article.html` du thème définisse un bloc nommé `content`, comme c'est le cas pour les thèmes inclus `notmyidea` et `simple`. Si le widget n'apparaît pas, ouvrez le `article.html` du thème et utilisez le nom du bloc qui contient l'article.

Si le thème n'a pas son propre `article.html`, Pelican utilise celui du thème `simple`. Dans ce cas, remplacez la première ligne par `{% extends "!simple/article.html" %}`.