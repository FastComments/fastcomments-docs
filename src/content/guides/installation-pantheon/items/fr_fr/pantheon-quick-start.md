Le code est ajouté sur l'environnement Dev puis déployé vers Test et Live. Chaque environnement possède sa propre base de données, le plugin ou module doit donc être activé et configuré sur chaque environnement.

#### WordPress

1. Passez l'environnement Dev en mode de connexion SFTP, installez le plugin FastComments depuis `Plugins > Add New` dans le tableau de bord WordPress du site Dev, puis validez la modification dans le Pantheon Site Dashboard.
2. Déployez le code vers Test et Live, puis activez le plugin sur Live.
3. Exécutez la configuration FastComments sur Live.
4. Optionnellement, choisissez `Every hour` comme `Sync Interval` dans les `Advanced Settings` du plugin. Pantheon Cron exécute WP-Cron une fois par heure.

#### Drupal

1. Dans un clone local du dépôt du site, exécutez `composer require drupal/fcom`, validez `composer.json` et `composer.lock`, puis poussez vers Dev.
2. Activez le module avec `terminus drush <site>.dev -- en fastcomments -y`, puis configurez-le à l'adresse `/admin/config/content/fastcomments`.
3. Déployez le code vers Test et Live, puis activez et configurez le module sur chaque environnement.

#### Les deux

Ajoutez le domaine personnalisé du site ainsi que les domaines `pantheonsite.io` que vous utilisez sur la [page de configuration des domaines](https://fastcomments.com/auth/my-account/configure-domains). Aucun paramètre Global CDN ne doit être modifié.