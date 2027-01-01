Le plugin copie les nouveaux commentaires, les modifications et les suppressions de FastComments vers la base de données WordPress via un événement WP-Cron, `fastcomments_cron_hook`. Cette copie est conservée pour les sauvegardes et pour les plugins qui lisent les commentaires WordPress. Les commentaires sont affichés aux visiteurs depuis FastComments, la planification de la synchronisation n'a donc aucun effet sur ce que voient les visiteurs.

#### Fonctionnement de Cron sur WordPress VIP

WordPress VIP exécute les événements WP-Cron avec le plugin Cron Control. Un runner vérifie les événements dus toutes les 30 secondes et les exécute dans des conteneurs distincts de ceux qui servent les requêtes web. Les vues de page ne déclenchent pas cron, et `wp-cron.php` est désactivé ([WP-Cron](https://docs.wpvip.com/wordpress-on-vip/cron-control/)).

La synchronisation FastComments utilise les fonctions WP-Cron standard et ne nécessite aucune configuration de Cron Control. Elle s'exécute selon la planification, indépendamment du trafic du site ou du cache de pages.

#### Intervalle de synchronisation

L'intervalle est défini avec `Sync Interval` sous `Advanced Settings` sur la page du plugin FastComments :

- Toutes les 24 heures (par défaut)
- Toutes les heures
- Toutes les 15 minutes
- Toutes les 5 minutes

La documentation de WordPress VIP indique que les événements cron qui s'exécutent plus souvent que toutes les 15 minutes [peuvent avoir un impact significatif sur les performances du site](https://docs.wpvip.com/technical-references/code-review/vip-warnings/). Utilisez un intervalle de 15 minutes ou plus.

#### Téléversement initial des commentaires

Si la page de configuration est fermée pendant le téléversement des commentaires existants, le téléversement se poursuit via des événements ponctuels sur le hook `fastcomments_send_comments_continue_hook`. Chaque événement envoie des commentaires pendant environ 15 secondes et planifie le suivant, jusqu'à ce que tous les commentaires soient téléversés.

#### Vérification de l'événement de synchronisation

Avec VIP-CLI, listez l'événement de synchronisation et sa prochaine exécution, ou exécutez-le immédiatement :

[inline-code-attrs-start title = 'Vérifier l\'événement de synchronisation FastComments'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
vip @<app>.<env> -- wp cron event list --hook=fastcomments_cron_hook
vip @<app>.<env> -- wp cron event run fastcomments_cron_hook
[inline-code-end]

Sur un réseau multisite, ajoutez `--url=<site-url>` pour sélectionner le site.

Une synchronisation peut également être lancée depuis la page du plugin FastComments avec `Manually Sync`. L'événement se termine sans synchroniser dans un environnement où FastComments est en pause, comme décrit dans [Environments and Data Sync](#wordpress-vip-environments).