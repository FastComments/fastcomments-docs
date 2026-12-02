Kinsta met en cache les pages complètes au niveau du serveur et, lorsque l'Edge Caching est activé, sur le réseau de Cloudflare. FastComments fonctionne avec les deux caches sans exclusions ni règles de cache.

#### Visiteurs anonymes

Le plugin génère un élément `<div id="fastcomments-widget">` et un script qui se charge depuis `cdn.fastcomments.com` et appelle `FastCommentsUI`. Les commentaires sont chargés dans le navigateur du visiteur, et non rendus dans le HTML. Pour les visiteurs qui ne sont pas connectés à WordPress, la configuration du widget dans la page identifie uniquement l'article, de sorte que la même page mise en cache peut être servie à tous. Les nouveaux commentaires apparaissent sans vider le cache.

#### Utilisateurs connectés et SSO

Lorsque le SSO est activé dans le plugin, le HTML de la page contient la charge utile SSO de l'utilisateur WordPress connecté. Kinsta ne sert pas de pages mises en cache aux utilisateurs connectés :

- Le cache serveur de Kinsta détecte les cookies de connexion WordPress et contourne le cache pour ces requêtes ([Kinsta : cookies WordPress et sessions PHP](https://kinsta.com/blog/wordpress-cookies-php-sessions/)).
- L'Edge Caching contourne le cache dès qu'un utilisateur est connecté ([Kinsta Docs : Edge Caching](https://kinsta.com/docs/wordpress-hosting/caching/edge-caching/)).

La charge utile SSO d'un utilisateur n'est donc jamais stockée dans une page mise en cache ni servie à un autre visiteur. La configuration du SSO est décrite dans le [guide WordPress](/guide-installation-wordpress.html).

#### Vider le cache

Videz le cache après l'installation, la configuration ou la suppression du plugin, afin que les pages mises en cache prennent en compte la modification. Par défaut, les pages mises en cache expirent après 24 heures.

- Dans MyKinsta, allez dans `Sites > sitename > Caching > Server Caching` et cliquez sur `Clear cache`. Si l'Edge Caching est activé, videz-le également sous `Caching > Edge Caching`, ce qui ne vide que le cache edge.
- Dans le tableau de bord WordPress, cliquez sur `Clear Caches` dans la barre d'administration, ou utilisez la page `Kinsta Cache` dans la navigation de gauche. Les deux sont fournis par le plugin MU de Kinsta, que Kinsta installe sur ses sites.
- Avec WP-CLI via SSH, exécutez `wp kinsta cache purge --all`.

Les personnalisations du widget effectuées dans le tableau de bord FastComments ne nécessitent pas de vider le cache, car le widget les charge dans le navigateur.