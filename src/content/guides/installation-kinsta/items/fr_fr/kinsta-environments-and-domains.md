#### Domaines Kinsta

FastComments ne se charge que sur les domaines listés sur la [page de configuration des domaines](https://fastcomments.com/auth/my-account/configure-domains) de votre compte. Ajoutez chaque domaine depuis lequel le site est servi :

- Le domaine personnalisé du site, par exemple `example.com`.
- Le domaine temporaire, `sitename.kinsta.cloud`, si des visiteurs ou des testeurs l'utilisent. Il est listé dans MyKinsta sous la page `Domains` du site.
- Les domaines des environnements de staging, si vous testez FastComments sur le staging. Les environnements de staging standard utilisent `stg-sitename-environmentname.kinsta.cloud` et les environnements de staging premium utilisent `env-sitename-environmentname.kinsta.cloud`. Les environnements de staging plus anciens peuvent utiliser `staging-sitename.kinsta.cloud`.

#### Environnements de Staging

Un environnement de staging Kinsta est une copie du site en production. Le cache de page complète de Kinsta est désactivé sur le staging par défaut, et les tâches cron du serveur de l'environnement de production ne sont pas actives sur le staging ([Documentation Kinsta : Environnements de Staging](https://kinsta.com/docs/wordpress-hosting/staging-environment/)).

Lorsqu'un environnement de staging est créé à partir d'un site en production qui utilise déjà FastComments, la base de données copiée inclut les paramètres du plugin et le jeton qui le connecte à votre compte FastComments.

Le plugin identifie le fil de commentaires d'un article par son ID d'article, et non par domaine. Un article sur une copie de staging du site affiche le même fil de commentaires que l'article en production, et les commentaires postés sur le staging apparaissent en production. Supprimez les commentaires de test dans le tableau de bord de modération FastComments.

Le jeton copié permet au site de staging d'exécuter sa propre synchronisation des commentaires avec le même compte. Désactivez le plugin sur le staging lorsqu'il n'est pas en cours de test. Sa désactivation supprime le jeton de la base de données de staging et arrête la synchronisation à cet endroit. Cela ne modifie pas le site en production.

#### Pousser le Staging vers la Production

Kinsta peut pousser les fichiers, la base de données, ou les deux, du staging vers la production. Pousser la base de données remplace la base de données de production, et les commentaires ainsi que les autres modifications effectuées sur le site en production depuis la création de l'environnement de staging sont perdus.

Pour déplacer le plugin FastComments du staging vers la production, poussez uniquement `Files`, puis activez le plugin et exécutez la configuration FastComments sur le site en production. L'exécution de la configuration en production téléverse les commentaires actuels du site en production.