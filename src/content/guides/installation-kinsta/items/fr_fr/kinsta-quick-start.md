1. Dans le tableau de bord WordPress du site en production, allez dans `Plugins > Add New`, recherchez `FastComments`, puis installez et activez le plugin.
2. Cliquez sur `FastComments` dans la navigation de gauche et terminez la configuration. Laissez la page ouverte jusqu'à la fin de la synchronisation des commentaires.
3. Ajoutez les domaines du site, y compris les domaines `kinsta.cloud` que vous utilisez, sur la [page de configuration des domaines](https://fastcomments.com/auth/my-account/configure-domains).
4. Pour synchroniser les commentaires vers WordPress plus souvent qu'une fois par jour, choisissez un `Sync Interval` plus court dans les `Advanced Settings` du plugin. Kinsta exécute WP-Cron toutes les 15 minutes.

Aucun paramètre de cache Kinsta ne doit être modifié. La configuration complète est décrite dans le [guide WordPress](/guide-installation-wordpress.html).