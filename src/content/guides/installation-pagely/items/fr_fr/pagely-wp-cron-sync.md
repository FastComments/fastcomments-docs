Le plugin copie les nouveaux commentaires, les modifications et les suppressions de FastComments vers la base de données WordPress via un événement WP-Cron, `fastcomments_cron_hook`. L'intervalle est défini avec `Sync Interval` sous `Advanced Settings` sur la page du plugin FastComments : toutes les 24 heures (par défaut), toutes les heures, toutes les 15 minutes ou toutes les 5 minutes. Une importation initiale importante de commentaires se poursuit également en arrière-plan via des événements WP-Cron ponctuels.

#### Fonctionnement de WP-Cron sur Pagely

Sur Pagely, WP-Cron ne s'exécute pas lors des chargements de pages. Un cron au niveau du serveur exécute les tâches planifiées de WordPress toutes les trois minutes par défaut sur les plans VPS, et l'intervalle peut être ajusté ([Does Pagely Have Any Cron Mechanisms](https://support.pagely.com/hc/en-us/articles/25607838359707-Does-Pagely-Have-Any-Cron-Mechanisms)). La synchronisation FastComments s'exécute comme prévu, que les pages soient servies depuis le cache ou non, avec un retard d'environ trois minutes maximum. Aucune modification de configuration n'est nécessaire.

Le tableau de bord WordPress peut afficher un avis indiquant que `DISABLE_WP_CRON` est défini sur true et que les tâches planifiées ne s'exécutent pas. Pagely documente cet avis comme un comportement attendu : les tâches planifiées sont exécutées par le cron du serveur à la place ([WordPress Cron Disabled Warnings](https://support.pagely.com/hc/en-us/articles/4404438680603-WordPress-Cron-Disabled-Warnings)).

#### Vérification de l'événement de synchronisation

Via SSH, listez l'événement de synchronisation et sa prochaine exécution avec WP-CLI, ou exécutez-le immédiatement :

[inline-code-attrs-start title = 'Vérifier l\'événement de synchronisation FastComments'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wp cron event list --hook=fastcomments_cron_hook
wp cron event run fastcomments_cron_hook
[inline-code-end]

Une synchronisation peut également être lancée depuis la page du plugin FastComments avec `Manually Sync`.