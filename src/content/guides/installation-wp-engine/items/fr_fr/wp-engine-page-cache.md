WP Engine met en cache les pages pendant 600 secondes (10 minutes) par défaut ([Manage Server and Browser Caching](https://wpengine.com/support/cache/)). Le widget FastComments est rendu dans le navigateur du visiteur : le HTML mis en cache contient un élément `<div id="fastcomments-widget">` et un script qui se charge depuis `cdn.fastcomments.com` (`cdn-eu.fastcomments.com` pour les comptes UE). Pour les visiteurs qui ne sont pas connectés à WordPress, la configuration du widget dans la page identifie uniquement l'article, de sorte que la même page mise en cache peut être servie à tous. Les nouveaux commentaires apparaissent sans qu'il soit nécessaire de vider le cache.

#### Vider le cache après l'activation

Les pages mises en cache avant l'activation du plugin contiennent encore l'ancienne section de commentaires du thème jusqu'à l'expiration de leur entrée de cache. Pour les mettre à jour immédiatement, videz le cache une fois après la fin de la configuration de FastComments, en utilisant l'une des méthodes décrites dans [Manage Server and Browser Caching](https://wpengine.com/support/cache/) :

- Administration WordPress : cliquez sur l'onglet `WP Engine` dans le menu principal, sélectionnez `Caching`, puis cliquez sur `Clear All Caches`.
- User Portal : sur la page `Sites`, cliquez sur le nom de l'environnement, sélectionnez `Cache` dans le menu de gauche (sous `Manage`), puis choisissez `Clear all caches`.

`Clear All Caches` purge également le Edge Full Page Cache lorsqu'il est activé.

#### Utilisateurs connectés et SSO

Lorsque l'option SSO du plugin est activée, chaque page inclut une charge utile SSO pour l'utilisateur WordPress connecté. Les exclusions de cache par défaut de WP Engine incluent toute requête avec un cookie dont le nom contient `wordpress_` et dont la valeur est définie, ce qui couvre le cookie `wordpress_logged_in_`, et WP Engine indique que [les sessions des utilisateurs connectés contournent le cache de page](https://wpengine.com/support/cookies-and-php-sessions/). Une page contenant la charge utile SSO d'un utilisateur n'est donc pas servie à un autre visiteur.

La même exclusion s'applique aux requêtes REST API du plugin envoyées depuis la page de configuration, qui sont transmises avec le cookie de connexion de l'administrateur.

#### Edge Full Page Cache et le CDN

Le Edge Full Page Cache (EFPC) met en cache le HTML des pages sur le réseau de WP Engine pour les domaines sur Global Edge Security ou le réseau Advanced Network. La documentation de WP Engine indique que l'EFPC ne respecte pas les exclusions de cookies personnalisées, et que les pages générant du contenu personnalisé en PHP, comme les pages des plugins d'adhésion et de LMS, peuvent ne pas fonctionner correctement avec celui-ci. Si l'EFPC est activé pour le domaine et que le SSO FastComments est activé, vérifiez que les pages des utilisateurs connectés ne sont pas partagées : connectez-vous à WordPress et ouvrez un article, puis ouvrez le même article dans une fenêtre de navigation privée. Le widget dans la fenêtre privée ne doit pas vous montrer comme connecté.

Le CDN de WP Engine sert les ressources statiques du site. Le script FastComments et les requêtes API du widget vont vers les serveurs FastComments, et non vers le domaine du site, de sorte que le CDN de WP Engine ne les met pas en cache.