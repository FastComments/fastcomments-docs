Le widget FastComments se charge uniquement sur les domaines listés sur la [page de configuration des domaines](https://fastcomments.com/auth/my-account/configure-domains) de votre compte. Ajoutez chaque domaine sur lequel le site est ouvert, y compris les noms d'hôte de production, de staging et de prévisualisation.

#### URLs de prévisualisation

Une application sans domaine principal est servie sur un sous-domaine `*.pressdns.com` en mode prévisualisation, et toute la mise en cache est désactivée sur les URLs de prévisualisation ([Comprendre le mode prévisualisation](https://support.pagely.com/hc/en-us/articles/360034968292-Understanding-Preview-Mode)). Pour tester FastComments sur une URL de prévisualisation, ajoutez ce nom d'hôte sur la page de configuration des domaines.

#### Sites de staging

Un site de staging Pagely est une application distincte avec son propre domaine principal, généralement un sous-domaine tel que `staging.example.com` ([Créer un environnement de staging](https://support.pagely.com/hc/en-us/articles/115001622571-Creating-a-Staging-Environment)). Ajoutez le domaine de staging sur la page de configuration des domaines.

[Pagely Sync](https://support.pagely.com/hc/en-us/articles/203115924-Cloning-WordPress-Sites-with-Pagely-Sync) copie à la fois les fichiers et la base de données, de sorte qu'un site de staging cloné depuis la production conserve les paramètres du plugin FastComments. Le site de staging utilise alors le même compte FastComments et charge les mêmes fils de commentaires que la production, car le plugin identifie chaque fil par l'ID de l'article WordPress. Les commentaires publiés sur le staging apparaissent sur le site de production. Supprimez les commentaires de test depuis la page de modération FastComments après les tests.

La base de données copiée contient également le jeton qui connecte le plugin à FastComments, de sorte que le site de staging exécute sa propre synchronisation des commentaires avec le même compte. Désactivez le plugin sur le staging lorsqu'il n'est pas en cours de test. Sa désactivation supprime le jeton de la base de données de staging et arrête la synchronisation à cet endroit. Cela ne modifie pas le site de production.

#### Alias de domaine

Si le site répond sur des domaines supplémentaires ajoutés dans Atomic sous l'onglet `Domains` de l'application ([Ajouter des alias de domaine dans Atomic](https://support.pagely.com/hc/en-us/articles/200237610-Adding-Domain-Aliases-in-Atomic)), tels que `www.example.com`, ajoutez également chaque alias sur la page de configuration des domaines.