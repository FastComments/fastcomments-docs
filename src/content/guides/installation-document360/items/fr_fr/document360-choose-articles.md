Le JavaScript personnalisé s'applique à l'ensemble du projet, y compris tous les workspaces et toutes les langues. Pour afficher les commentaires sur certains articles uniquement, remplacez la fonction `shouldShowComments` dans le code de l'[Étape 2](#document360-add-javascript). La fonction reçoit le chemin de l'article et renvoie `true` pour afficher les commentaires ou `false` pour les masquer.

Le slug d'un article est le dernier segment de son URL. Par exemple, le slug de `docs.example.com/docs/set-up-billing` est `set-up-billing`.

#### Exclure des articles

[inline-code-attrs-start title = 'Masquer les commentaires sur les articles sélectionnés'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
function shouldShowComments(path) {
    var excludedSlugs = ['terms-of-service', 'release-notes'];
    return excludedSlugs.indexOf(path.split('/').pop()) === -1;
}
[inline-code-end]

#### Inclure uniquement les articles sélectionnés

[inline-code-attrs-start title = 'Afficher les commentaires uniquement sur les articles sélectionnés'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
function shouldShowComments(path) {
    var includedSlugs = ['set-up-billing', 'troubleshooting'];
    return includedSlugs.indexOf(path.split('/').pop()) !== -1;
}
[inline-code-end]

#### Limiter les commentaires à un workspace

Dans un projet comportant plusieurs workspaces, l'URL de l'article peut contenir le slug du workspace, comme dans `docs.example.com/v1/docs/set-up-billing`. Remplacez `/v1/` par le segment de chemin de votre workspace :

[inline-code-attrs-start title = 'Afficher les commentaires dans un seul workspace'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
function shouldShowComments(path) {
    return path.indexOf('/v1/') !== -1;
}
[inline-code-end]

Les `Code inclusion/exclusion conditions` dans `Connections` > `Integrations` s'appliquent aux intégrations. Elles ne s'appliquent pas au code de l'onglet `JavaScript`.