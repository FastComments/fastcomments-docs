Le widget FastComments se charge uniquement sur les domaines listés sur la [page de configuration des domaines](https://fastcomments.com/auth/my-account/configure-domains) de votre compte. Ajoutez chaque domaine sur lequel le site est ouvert, y compris les noms d'hôtes de production, de staging et de prévisualisation.

#### URL de prévisualisation

Une application sans domaine principal est servie sur un sous-domaine `*.pressdns.com` en mode prévisualisation, et toute la mise en cache est désactivée sur les URL de prévisualisation ([Comprendre le mode prévisualisation](https://support.pagely.com/hc/en-us/articles/360034968292-Understanding-Preview-Mode)). Pour tester FastComments sur une URL de prévisualisation, ajoutez ce nom d'hôte sur la page de configuration des domaines.

#### Sites de staging

Un site de staging Pagely est une application distincte avec son propre domaine principal, généralement un sous-domaine tel que `staging.example.com` ([Créer un environnement de staging](https://support.pagely.com/hc/en-us/articles/115001622571-Creating-a-Staging-Environment)). Ajoutez le domaine de staging sur la page de configuration des domaines.

[Pagely Sync](https://support.pagely.com/hc/en-us/articles/203115924-Cloning-WordPress-Sites-with-Pagely-Sync) copie à la fois les fichiers et la base de données, de sorte qu'un site de staging cloné depuis la production conserve les paramètres du plugin FastComments et le jeton qui relie le plugin à votre compte FastComments. Le site de staging charge les mêmes fils de commentaires que la production, car le plugin identifie chaque fil par l'ID de l'article WordPress.

Depuis la version 3.20.0, le plugin détecte que le site fonctionne à une adresse différente de celle à laquelle il était connecté. Il arrête la synchronisation des commentaires et des utilisateurs sur ce site et affiche un avis dans l'administration WordPress avec trois choix :

- `This is a copy` : la synchronisation reste désactivée et les commentaires sont en lecture seule sur ce site. Utilisez ceci pour un site de staging.
- `The site moved` : la connexion est déplacée vers cette adresse et la synchronisation reprend ici. Le site à l'ancienne adresse cesse de se synchroniser.
- `This is a new site` : le site est déconnecté de FastComments et la configuration recommence. Les commentaires dans WordPress sont conservés.

Tant qu'un administrateur n'a pas choisi, les visiteurs du site de staging peuvent toujours publier des commentaires, et ces commentaires apparaissent sur le site de production. L'exception est un site où WordPress signale un type d'environnement autre que `production`. Les commentaires y sont en lecture seule avant qu'un choix ne soit fait. Choisissez `This is a copy` après chaque clonage vers une nouvelle adresse de staging.

Pour garder un site en pause quelle que soit son adresse, ajoutez `define('FASTCOMMENTS_SAFE_MODE', true);` dans son `wp-config.php`. La synchronisation reste désactivée et les commentaires sont en lecture seule jusqu'à ce que la ligne soit supprimée.

#### Alias de domaine

Si le site répond sur des domaines supplémentaires ajoutés dans Atomic sous l'onglet `Domains` de l'application ([Ajouter des alias de domaine dans Atomic](https://support.pagely.com/hc/en-us/articles/200237610-Adding-Domain-Aliases-in-Atomic)), tels que `www.example.com`, ajoutez également chaque alias sur la page de configuration des domaines.