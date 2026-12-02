#### Domaines de plateforme

Chaque environnement Pantheon est servi sur un domaine de plateforme :

- Dev : `dev-<site>.pantheonsite.io`
- Test : `test-<site>.pantheonsite.io`
- Live : `live-<site>.pantheonsite.io`
- Multidev : `<env>-<site>.pantheonsite.io`

FastComments ne se charge que sur les domaines listés sur la [page de configuration des domaines](https://fastcomments.com/auth/my-account/configure-domains) de votre compte. Ajoutez le domaine personnalisé du site Live, ainsi que chaque domaine de plateforme sur lequel vous consultez le site avec FastComments activé.

#### Code et contenu entre les environnements

Le code monte de Dev vers Test puis Live via les déploiements. Le contenu descend : chaque environnement possède sa propre base de données et ses propres fichiers, et Test et Dev peuvent être actualisés avec une copie de la base de données de Live. Le plugin ou le module FastComments doit donc être activé ou activé sur chaque environnement, et ses paramètres sont stockés par environnement.

Lorsque Test ou Dev reçoit une copie de la base de données de Live, la copie inclut les paramètres FastComments enregistrés sur Live.

#### Fils de commentaires sur Dev et Test

Le fil de commentaires d'une page est identifié par l'ID de contenu, et non par domaine. Le plugin WordPress utilise l'ID de l'article, et le module Drupal utilise `drupal-<entity type>-<entity ID>` sauf si le champ définit un identifiant personnalisé. Lorsque Dev ou Test dispose d'une copie de la base de données de Live et utilise le même compte FastComments, un article sur Dev ou Test affiche le même fil de commentaires que sur Live, et les commentaires publiés à cet endroit apparaissent sur Live. Supprimez les commentaires de test dans le tableau de bord de modération FastComments.

Sur WordPress, la base de données copiée contient également le jeton qui connecte le plugin à FastComments, de sorte que le site Dev ou Test effectue sa propre synchronisation des commentaires avec le même compte. Désactivez le plugin sur Dev et Test lorsqu'il n'est pas en cours de test. Sa désactivation supprime le jeton de la base de données de cet environnement et arrête la synchronisation à cet endroit. Cela ne modifie pas Live.

#### Environnements en veille

Pantheon Cron ne s'exécute pas sur les environnements inactifs qui ont été mis en veille. Sur WordPress, la synchronisation du plugin ne s'exécute pas sur un environnement tant que celui-ci est en veille. Le widget ne dépend pas de cron.