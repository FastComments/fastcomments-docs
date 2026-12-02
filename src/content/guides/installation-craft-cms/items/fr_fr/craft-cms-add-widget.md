Ouvrez le template d'entrée et ajoutez le code suivant à l'endroit où les commentaires doivent apparaître, généralement après le corps de l'entrée.

[inline-code-attrs-start title = 'Extrait du template d\'entrée Craft CMS'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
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
[inline-code-end]

Remplacez `demo` par votre ID de tenant, qui est affiché dans le [snippet de code de votre compte FastComments](https://fastcomments.com/auth/my-account/get-acct-code).

Si le template étend un layout avec `{% extends %}`, placez le code à l'intérieur du `{% block %}` qui affiche le contenu de la page. Twig ne permet pas à un template qui en étend un autre d'afficher du contenu en dehors des blocs.

Le snippet utilise ces propriétés d'entrée :

- `entry.id` : l'ID d'élément de l'entrée. Il est utilisé comme [urlId](/guide-customizations-and-configuration.html#url-id), afin que le fil de discussion reste attaché à l'entrée lorsque son slug ou le `Entry URI Format` de la section change.
- `entry.url` : l'URL complète de l'entrée. FastComments l'utilise pour créer un lien vers l'entrée depuis les e-mails de notification et la page de modération.
- `entry.title` : le titre de l'entrée, stocké avec le fil de discussion pour une utilisation dans les outils de modération.

Le filtre `e('js')` échappe les valeurs afin que les guillemets dans un titre ou une URL ne cassent pas la chaîne JavaScript.

Enregistrez le template et chargez une entrée de la section. Le widget de commentaires apparaît à l'endroit où le code a été ajouté.