Avec le SSO (single sign-on), les utilisateurs connectés à votre site Joomla commentent sous leur compte Joomla. Aucun compte séparé à créer et aucune synchronisation d'utilisateurs à exécuter. Les paramètres se trouvent dans l'onglet **Single Sign-On** du plugin.

<div class="screenshot white-bg">
    <div class="title">Paramètres Single Sign-On</div>
    <img class="screenshot-image" src="/images/installation-guides/joomla-sso-settings.webp" alt="Paramètres Single Sign-On" />
</div>

## Modes SSO

### None

Le mode par défaut. Les visiteurs commentent en tant qu'invités ou avec un compte FastComments.

### Secure

Signe l'identité de chaque utilisateur avec votre API Secret en utilisant [HMAC-SHA256](https://en.wikipedia.org/wiki/HMAC), afin que FastComments puisse la vérifier. C'est le seul mode qui empêche un visiteur de publier sous l'identité d'un autre utilisateur, et c'est le mode recommandé une fois l'API Secret défini. Tant qu'aucun API Secret n'est saisi, Secure fonctionne comme None, de sorte que le widget ne demande jamais aux utilisateurs connectés de se reconnecter.

### Simple

Transmet le nom, l'email et l'avatar de l'utilisateur à FastComments sans signature. Aucun API Secret n'est nécessaire.

## Autres paramètres

| Paramètre | Description |
|---|---|
| **Commenter Name** | Afficher le **Name** ou le **Username** Joomla sur les commentaires. |
| **Gravatar Avatars** | Utiliser le Gravatar de chaque utilisateur comme avatar. L'URL Gravatar contient un hash de l'adresse email de l'utilisateur. |

Les Super Users Joomla sont transmis à FastComments en tant qu'administrateurs, afin qu'ils puissent modérer depuis le widget de commentaires. Les liens de connexion et de déconnexion du widget pointent vers la page de connexion et la tâche de déconnexion de Joomla et ramènent l'utilisateur vers l'article.

<sup>(Optionnel)</sup> Ajoutez vos administrateurs à [Users & Administrators](https://fastcomments.com/auth/my-account/users) et vos modérateurs à [Comment Moderators](https://fastcomments.com/auth/my-account/moderate-comments/moderators) pour activer le suivi des statistiques pour eux.

## Modification des données utilisateur

Avant que les données utilisateur ne soient signées, le plugin déclenche l'événement `onFastCommentsUserData`. Un plugin peut modifier les données, par exemple pour ajouter un `displayLabel` ou définir `isModerator` pour un groupe d'utilisateurs. Les arguments de l'événement sont `subject` (l'utilisateur Joomla), `userData` et `mode` (`secure` ou `simple`). Le [README](https://github.com/FastComments/fastcomments-joomla#changing-the-sso-user-data) contient un exemple de plugin.

Pour comprendre le fonctionnement général du SSO, consultez la [section SSO](/guide-customizations-and-configuration.html#sso) de la documentation de personnalisation.