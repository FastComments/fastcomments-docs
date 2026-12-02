Un modèle d'article de blog codé (un fichier de modèle annoté avec `templateType: blog_post`) peut afficher le widget avec HubL. Cette méthode définit `urlId` sur l'ID de l'article, qui reste identique lorsque le slug de l'URL de l'article change.

La création et la modification de modèles dans le gestionnaire de conception nécessitent l'autorisation Design tools dans HubSpot.

1. Dans votre compte HubSpot, allez dans `Content` > `Design Manager`. Si votre compte affiche un menu `More`, allez dans `More` > `Content` > `Design Manager`.
2. Dans le finder, cliquez sur le modèle d'article de blog utilisé par votre blog. Le modèle s'affiche dans l'éditeur de code.
3. Trouvez le bloc qui affiche le module de commentaires HubSpot. Dans le thème boilerplate de HubSpot, il ressemble à ceci :

[inline-code-attrs-start title = 'Module de commentaires HubSpot dans un modèle d\'article de blog'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{% if group.allow_comments %}
  <div class="blog-comments">
    {% module "blog_comments"
      path="@hubspot/blog_comments",
      label="Blog comments"
    %}
  </div>
{% endif %}
[inline-code-end]

4. Remplacez ce bloc par l'extrait ci-dessous. Si le modèle n'a pas de bloc de commentaires, ajoutez l'extrait après l'élément qui affiche `content.post_body`.

[inline-code-attrs-start title = 'Extrait de modèle d\'article de blog HubSpot'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo',
        urlId: '{{ content.id }}',
        url: '{{ content.absolute_url|escape_js }}',
        pageTitle: '{{ content.name|escape_js }}'
    });
</script>
[inline-code-end]

5. Utilisez le menu déroulant `Preview` pour vérifier le modèle, puis cliquez sur `Publish changes`.

Remplacez `demo` par votre ID de tenant, qui est affiché dans [l'extrait de code de votre compte FastComments](https://fastcomments.com/auth/my-account/get-acct-code).

L'extrait utilise ces variables HubL :

- `content.id` : l'ID unique de l'article de blog. Il est utilisé comme [urlId](/guide-customizations-and-configuration.html#url-id), afin que chaque article ait son propre fil de discussion.
- `content.absolute_url` : l'URL complète de l'article. FastComments l'utilise pour créer un lien vers l'article depuis les e-mails de notification et la page de modération.
- `content.name` : le titre de l'article, stocké avec le fil de discussion pour une utilisation dans les outils de modération.

Le filtre `escape_js` échappe les valeurs afin que les guillemets dans un titre ou une URL ne cassent pas la chaîne JavaScript.

Si le modèle d'article de blog appartient à un thème qui ne peut pas être modifié directement, comme un thème installé depuis le marketplace HubSpot, la [documentation des thèmes enfants de HubSpot](https://developers.hubspot.com/docs/cms/start-building/building-blocks/themes/child-themes) décrit comment créer un thème enfant et remplacer les modèles du thème parent. Le nombre de thèmes enfants qu'un compte peut avoir dépend de son abonnement HubSpot.