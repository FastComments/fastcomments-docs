Dans le HTML du thème, recherchez la balise fermante `{/block:Posts}`. Tumblr affiche tout ce qui se trouve entre `{block:Posts}` et `{/block:Posts}` une fois pour chaque article. Collez le code suivant directement avant `{/block:Posts}` :

[inline-code-attrs-start title = 'Code FastComments pour Tumblr'; type = 'html'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{block:PermalinkPage}
<div id="fastcomments-widget"></div>
<script src="https://cdn.fastcomments.com/js/embed-v2.min.js"></script>
<script>
    window.FastCommentsUI(document.getElementById('fastcomments-widget'), {
        tenantId: 'demo',
        urlId: '{PostID}',
        url: {JSPermalink}
    });
</script>
{/block:PermalinkPage}
[inline-code-end]

Lorsque vous êtes connecté à FastComments, l'extrait contient votre ID de tenant à la place de `demo`. S'il affiche toujours `tenantId: 'demo'`, connectez-vous et rechargez cette page, ou remplacez `demo` par votre ID de tenant.

Pour vérifier le résultat, cliquez sur `Update Preview`. Une fois terminé, cliquez sur la flèche de retour, puis sur `Save`.

Le code fonctionne comme suit :

- `{block:PermalinkPage}` affiche son contenu uniquement sur les pages de permalien d'article, de sorte que le widget n'est pas ajouté aux pages qui listent plusieurs articles.
- `{PostID}` est l'ID numérique de l'article et est utilisé comme `urlId`. Le fil de commentaires reste attaché à l'article si son permalien change.
- `{JSPermalink}` génère le permalien de l'article sous forme de chaîne JavaScript, guillemets inclus. Il est stocké comme lien vers l'article dans les notifications et les outils de modération.

Pour positionner le widget ailleurs sur la page de permalien, déplacez le code vers un autre emplacement à l'intérieur du bloc `{block:Posts}`.