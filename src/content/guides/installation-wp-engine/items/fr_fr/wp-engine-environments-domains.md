Le widget FastComments se charge uniquement sur les domaines listés sur la [page de configuration des domaines](https://fastcomments.com/auth/my-account/configure-domains) de votre compte. Ajoutez chaque domaine sur lequel le site est ouvert.

#### Domaines d'environnement

Un site WP Engine peut avoir des environnements Production, Staging et Development. Chaque environnement possède un domaine par défaut au format `environmentname.wpenginepowered.com` ([Manage Sites and Environments](https://wpengine.com/support/environments/)). Ajoutez les éléments suivants sur la page de configuration des domaines :

- Les domaines personnalisés de l'environnement de production, tels que `example.com` et `www.example.com`.
- Le domaine `environmentname.wpenginepowered.com` de chaque environnement de staging ou de développement où le plugin est actif.
- Le domaine `environmentname.wpenginepowered.com` de la production, si le site est ouvert sur ce domaine avant qu'un domaine personnalisé ne lui soit associé.

#### Copie d'environnements

Une copie effectuée avec `Push to` ou `Pull from` dans le User Portal inclut la base de données lorsque vous choisissez `Full`, ou `Custom` avec les tables de la base de données sélectionnées ([Copy an Environment](https://wpengine.com/support/copy-site/)). La base de données contient les paramètres du plugin FastComments, de sorte qu'un environnement de staging copié depuis la production utilise le même compte FastComments et charge les mêmes fils de commentaires que la production, car le plugin identifie chaque fil par l'ID de l'article WordPress. Les commentaires publiés sur le staging apparaissent sur le site de production. Supprimez les commentaires de test de la page de modération FastComments après les tests.

La base de données copiée contient également le jeton qui connecte le plugin à FastComments, de sorte que la copie effectue sa propre synchronisation des commentaires avec le même compte. Désactivez le plugin sur les environnements de staging et de développement lorsqu'il n'est pas en cours de test. Sa désactivation supprime le jeton de la base de données de cet environnement et arrête la synchronisation à cet endroit. Cela ne modifie pas le site de production.

Les configurations WP Engine telles que les exclusions de cache ne sont pas copiées entre les environnements. Vérifiez le commutateur `Alternate cron` sur chaque environnement séparément.