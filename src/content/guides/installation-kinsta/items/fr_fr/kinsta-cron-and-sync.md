Le plugin copie les commentaires de FastComments vers la base de données WordPress via un événement WP-Cron, `fastcomments_cron_hook`. La copie est conservée pour les sauvegardes et pour les plugins qui lisent les commentaires WordPress. Les commentaires sont affichés aux visiteurs depuis FastComments, la planification de la synchronisation n'a donc aucun effet sur ce que voient les visiteurs.

#### Intervalle de synchronisation

Choisissez la fréquence de la synchronisation avec le paramètre `Sync Interval` sur la page `Advanced Settings` du plugin :

- Toutes les 24 heures (par défaut)
- Toutes les heures
- Toutes les 15 minutes
- Toutes les 5 minutes

#### Fonctionnement de WP-Cron chez Kinsta

Kinsta exécute une tâche cron serveur sur chaque site qui exécute WP-Cron toutes les 15 minutes ([Kinsta : Comment désactiver WP-Cron](https://kinsta.com/blog/disable-wp-cron/)). WordPress exécute également WP-Cron lors des requêtes de page qui atteignent WordPress, sauf si `DISABLE_WP_CRON` est défini à `true` dans `wp-config.php`. Les pages servies depuis le cache de pages de Kinsta n'atteignent pas WordPress.

Avec la tâche cron serveur, les intervalles quotidien, horaire et de 15 minutes s'exécutent comme prévu sans configuration supplémentaire. L'intervalle de 5 minutes ne s'exécute qu'aussi souvent que WP-Cron. Le support Kinsta peut réduire l'intervalle de la tâche cron serveur pour un site, et l'intervalle minimal autorisé par Kinsta pour les tâches cron serveur est de 5 minutes ([Documentation Kinsta : Cron Jobs](https://kinsta.com/docs/wordpress-hosting/site-management/cron-jobs/)).

#### Téléversement initial des commentaires

Pendant la configuration, le plugin téléverse les commentaires WordPress existants vers FastComments tant que la page de configuration est ouverte. Si la page de configuration est fermée avant la fin du téléversement, celui-ci se poursuit via des événements WP-Cron ponctuels, progressant ainsi à chaque exécution de WP-Cron : toutes les 15 minutes via la tâche cron serveur de Kinsta, ou plus tôt lors des requêtes qui atteignent WordPress. Gardez la page de configuration ouverte jusqu'à la fin du téléversement.

#### Exécution manuelle de la synchronisation

La synchronisation peut être lancée à tout moment depuis le tableau de bord du plugin avec `Manually Sync`, comme décrit dans le [guide WordPress](/guide-installation-wordpress.html). Via SSH, WP-CLI peut exécuter l'événement directement :

[inline-code-attrs-start title = 'Exécuter la synchronisation FastComments avec WP-CLI'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wp cron event run fastcomments_cron_hook
[inline-code-end]