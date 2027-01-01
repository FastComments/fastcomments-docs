Une application WordPress VIP dispose d'un environnement de production et peut avoir des environnements hors production. Chaque nouvel environnement possède un domaine de commodité, un sous-domaine de `go-vip.net` ou `go-vip.co`. Un environnement hors production peut conserver son domaine de commodité ou utiliser un domaine personnalisé. Un environnement de production doit avoir un domaine personnalisé pour être lancé ([Domaine de commodité](https://docs.wpvip.com/domains/convenience-domains/)).

#### Synchronisation des données

Une synchronisation de données copie la base de données complète d'un environnement vers un autre et remplace les domaines de l'environnement source par ceux de la destination ([Synchronisation de données entre environnements](https://docs.wpvip.com/databases/data-sync-between-environments/)). La base de données contient les réglages du plugin FastComments et le jeton qui connecte le plugin à votre compte FastComments. Un environnement synchronisé depuis la production charge les mêmes fils de commentaires que la production, car le plugin identifie chaque fil par l'ID de l'article WordPress.

Depuis la version 3.20.0, le plugin détecte que le site fonctionne à une adresse différente de celle à laquelle il était connecté. Cette détection n'est pas affectée par le remplacement des domaines. Le plugin cesse de synchroniser les commentaires et les utilisateurs dans cet environnement et affiche un avis dans l'administration WordPress avec trois choix :

- `This is a copy` : la synchronisation reste désactivée et les commentaires sont en lecture seule dans cet environnement. Utilisez ceci pour les environnements hors production.
- `The site moved` : la connexion est déplacée vers cette adresse et la synchronisation reprend ici. Le site à l'ancienne adresse cesse de se synchroniser.
- `This is a new site` : le site est déconnecté de FastComments et la configuration recommence. Les commentaires dans WordPress sont conservés.

Avant qu'un choix soit fait, les commentaires sont en lecture seule sur les environnements hors production. `wp_get_environment_type()` y renvoie `development`, `staging` ou `local`, et le plugin rend les commentaires en lecture seule à une adresse modifiée dans tout type d'environnement autre que `production`.

Le choix est stocké dans la base de données de l'environnement. La prochaine synchronisation de données depuis la production l'écrase, et l'avis réapparaît.

#### Garder les environnements hors production en lecture seule

Pour mettre FastComments en pause sur tous les environnements hors production sans avoir à choisir après chaque synchronisation de données, définissez `FASTCOMMENTS_SAFE_MODE` dans `/vip-config/vip-config.php` :

[inline-code-attrs-start title = '/vip-config/vip-config.php'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
if ( defined( 'VIP_GO_APP_ENVIRONMENT' ) && 'production' !== VIP_GO_APP_ENVIRONMENT ) {
    define( 'FASTCOMMENTS_SAFE_MODE', true );
}
[inline-code-end]

Avec cette constante définie à `true`, la synchronisation est désactivée, les commentaires existants sont affichés en lecture seule, et l'avis n'est pas nécessaire. La configuration de FastComments ne peut pas être terminée dans un environnement où la constante est `true`.

#### Tester la publication sur un environnement hors production

Pour tester la publication de commentaires, laissez `FASTCOMMENTS_SAFE_MODE` non défini dans cet environnement. Si sa base de données a été copiée depuis un environnement de production connecté, choisissez `This is a new site`. Exécutez ensuite la configuration et connectez l'environnement à un compte FastComments séparé, afin que les commentaires de test ne soient pas ajoutés aux fils de commentaires de production.

#### Lancement d'un site

Définir un domaine personnalisé comme domaine principal dans le VIP Dashboard remplace le domaine de commodité dans la base de données. Si le plugin était connecté alors que l'environnement de production utilisait son domaine de commodité, il s'agit d'un changement d'adresse. Les visiteurs peuvent toujours publier des commentaires sur l'environnement de production, mais la synchronisation est en pause. Choisissez `The site moved` dans l'administration WordPress pour la reprendre.