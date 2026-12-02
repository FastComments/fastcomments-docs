Le plugin copie les nouveaux commentaires, les modifications et les suppressions de FastComments vers la base de données WordPress via un événement WP-Cron, `fastcomments_cron_hook`. L'intervalle est défini avec `Sync Interval` sous `Advanced Settings` sur la page du plugin FastComments : toutes les 24 heures (par défaut), toutes les heures, toutes les 15 minutes ou toutes les 5 minutes. Une importation initiale importante de commentaires se poursuit également en arrière-plan via des événements WP-Cron ponctuels.

#### Comportement par défaut de WP-Cron

Par défaut, WP-Cron vérifie les événements arrivés à échéance au chargement d'une page, de sorte que les événements ne s'exécutent que lorsque le site reçoit du trafic. WP Engine documente le faible trafic comme la raison la plus courante pour laquelle un événement manque son horaire prévu ([Event Scheduling and wp-cron](https://wpengine.com/support/wp-cron-wordpress-scheduling/)). Les pages vues servies depuis le cache de pages ne sont pas traitées par PHP et ne déclenchent pas WP-Cron ; ainsi, sur un site où la majorité du trafic anonyme est mis en cache, la synchronisation FastComments peut s'exécuter plus tard que l'intervalle sélectionné.

#### Activation de Alternate Cron

Alternate Cron de WP Engine est un service sur le serveur qui demande `wp-cron.php` chaque minute et exécute les événements arrivés à échéance. Activez-le pour chaque environnement où le plugin est actif :

1. Dans le WP Engine User Portal, accédez à la page `Sites` et sélectionnez l'environnement.
2. Cliquez sur `Utilities` dans le menu de gauche. Vous devrez peut-être dérouler le menu `Advanced`.
3. Activez l'interrupteur `Alternate cron`.

Alternate Cron définit `define( 'DISABLE_WP_CRON', true );` dans le fichier `wp-config.php` de l'environnement. Ajouter cette ligne manuellement n'active pas Alternate Cron.

Alternate Cron fonctionne avec la protection par mot de passe de WP Engine. Il ne fonctionne pas sur les environnements protégés par d'autres méthodes, telles que l'authentification basique, car `wp-cron.php` doit rester accessible publiquement. WP-Cron ne fonctionne pas non plus sur les sites derrière une authentification basique.

#### Vérification de l'événement de synchronisation

Via SSH, listez l'événement de synchronisation et sa prochaine exécution avec WP-CLI, ou exécutez-le immédiatement :

[inline-code-attrs-start title = 'Vérifier l\'événement de synchronisation FastComments'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wp cron event list --hook=fastcomments_cron_hook
wp cron event run fastcomments_cron_hook
[inline-code-end]

Une synchronisation peut également être lancée depuis la page du plugin FastComments avec `Manually Sync`.