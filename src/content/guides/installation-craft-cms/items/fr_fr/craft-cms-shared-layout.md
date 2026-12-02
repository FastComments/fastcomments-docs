Lorsque plusieurs sections partagent un modèle de mise en page, le widget peut être ajouté à la mise en page une seule fois au lieu de l'ajouter à chaque modèle d'entrée. La mise en page est également rendue pour les modèles qui n'appartiennent pas à une entrée, donc entourez le code d'une vérification de la variable `entry` :

[inline-code-attrs-start title = 'Extrait de mise en page Craft CMS'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if entry is defined %}
    <div id="fastcomments-widget"></div>
    <script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
    <script>
        window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
            tenantId: 'demo',
            urlId: '{{ entry.id }}',
            url: '{{ entry.url|e('js') }}',
            pageTitle: '{{ entry.title|e('js') }}'
        });
    </script>
{% endif %}
[inline-code-end]

Craft fournit la variable `entry` lorsqu'il rend une requête pour l'URL d'une entrée. Cela inclut les entrées des sections uniques, comme une page d'accueil construite comme une section unique, donc ces pages affichent également le widget. Pour limiter les commentaires à des sections spécifiques, ajoutez plutôt le widget aux modèles de ces sections comme décrit dans [Ajouter le widget au modèle d'entrée](#craft-cms-add-widget).

Un modèle qui assigne sa propre variable nommée `entry` avec `{% set %}` passe également cette vérification.

Utilisez soit cette méthode, soit la méthode par section, mais pas les deux, afin que le widget ne soit pas affiché deux fois sur la même page.