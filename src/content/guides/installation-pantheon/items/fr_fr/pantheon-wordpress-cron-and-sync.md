Le plugin copie les commentaires de FastComments vers la base de données WordPress via un événement WP-Cron, `fastcomments_cron_hook`. La copie est conservée pour les sauvegardes et pour les plugins qui lisent les commentaires WordPress. Les commentaires sont affichés aux visiteurs depuis FastComments, la planification de la synchronisation n'a donc aucun effet sur ce que voient les visiteurs.

#### Intervalle de synchronisation

Choisissez la fréquence d'exécution de la synchronisation avec le paramètre `Sync Interval` sur la page `Advanced Settings` du plugin :

- Toutes les 24 heures (par défaut)
- Toutes les heures
- Toutes les 15 minutes
- Toutes les 5 minutes

#### Fonctionnement de WP-Cron sur Pantheon

L'upstream WordPress de Pantheon désactive WP-Cron lors des requêtes de pages. À la place, Pantheon Cron exécute `wp cron event run --due-now` une fois par heure sur chaque environnement. Il ne s'exécute pas sur les environnements inactifs qui ont été arrêtés, et une exécution de cron peut durer au maximum 180 secondes ([Documentation Pantheon : Cron pour WordPress](https://docs.pantheon.io/guides/wordpress-developer/wordpress-cron)).

Les intervalles `Every 24 hours` et `Every hour` s'exécutent comme prévu avec Pantheon Cron. Les intervalles `Every 15 minutes` et `Every 5 minutes` s'exécutent au maximum une fois par heure, sauf si un service externe appelle le cron du site. Pour exécuter le cron plus souvent, la documentation de Pantheon décrit comment désactiver WP-Cron dans `wp-config.php` au-dessus du `require_once` de `wp-config-pantheon.php`, et appeler `https://example.com/wp-cron.php?doing_wp_cron` depuis un service de cron externe, par exemple toutes les 15 minutes.

Sur WordPress Multisite, Pantheon Cron est désactivé par défaut et le WP-Cron standard s'exécute lors des requêtes de pages.

#### Téléversement initial des commentaires

Lors de la configuration, le plugin téléverse les commentaires WordPress existants vers FastComments tant que la page de configuration est ouverte. Si la page de configuration est fermée avant la fin du téléversement, celui-ci se poursuit via des événements WP-Cron ponctuels, qui sur Pantheon s'exécutent avec Pantheon Cron une fois par heure. Gardez la page de configuration ouverte jusqu'à la fin du téléversement.

#### Exécution manuelle de la synchronisation

La synchronisation peut être lancée à tout moment depuis le tableau de bord du plugin avec `Manually Sync`, comme décrit dans le [guide WordPress](/guide-installation-wordpress.html). Avec Terminus, exécutez les événements WP-Cron dus d'un environnement :

[inline-code-attrs-start title = 'Exécuter les événements de cron dus avec Terminus'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus wp <site>.live -- cron event run --due-now
[inline-code-end]