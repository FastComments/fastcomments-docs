Le widget FastComments se charge uniquement sur les domaines listés sur la [page de configuration des domaines](https://fastcomments.com/auth/my-account/configure-domains) de votre compte. Ajoutez chaque domaine sur lequel le site est ouvert.

#### Domaines d'environnement

Un site WP Engine peut avoir des environnements Production, Staging et Development. Chaque environnement possède un domaine par défaut au format `environmentname.wpenginepowered.com` ([Gérer les sites et environnements](https://wpengine.com/support/environments/)). Ajoutez les éléments suivants sur la page de configuration des domaines :

- Les domaines personnalisés de l'environnement de production, tels que `example.com` et `www.example.com`.
- Le domaine `environmentname.wpenginepowered.com` de chaque environnement de staging ou de développement où le plugin est actif.
- Le domaine `environmentname.wpenginepowered.com` de la production, si le site est ouvert sur ce domaine avant qu'un domaine personnalisé ne lui soit associé.

#### Copie d'environnements

Une copie effectuée avec `Push to` ou `Pull from` dans le User Portal inclut la base de données lorsque vous choisissez `Full`, ou `Custom` avec les tables de la base de données sélectionnées ([Copier un environnement](https://wpengine.com/support/copy-site/)). La base de données contient les réglages du plugin FastComments et le jeton qui connecte le plugin à votre compte FastComments. Un environnement de staging copié depuis la production charge les mêmes fils de commentaires que la production, car le plugin identifie chaque fil par l'ID de l'article WordPress.

Depuis la version 3.20.0, le plugin détecte que le site fonctionne à une adresse différente de celle à laquelle il était connecté. Il arrête la synchronisation des commentaires et des utilisateurs dans cet environnement et affiche un avis dans l'administration WordPress avec trois choix :

- `This is a copy` : la synchronisation reste désactivée et les commentaires sont en lecture seule dans cet environnement. Utilisez ceci pour les environnements de staging et de développement.
- `The site moved` : la connexion est déplacée vers cette adresse et la synchronisation reprend ici. Le site à l'ancienne adresse cesse de se synchroniser.
- `This is a new site` : le site est déconnecté de FastComments et la configuration recommence. Les commentaires dans WordPress sont conservés.

Tant qu'un administrateur n'a pas choisi, les visiteurs de la copie peuvent toujours publier des commentaires, et ces commentaires apparaissent sur le site de production. L'exception est un environnement où WordPress signale un type d'environnement autre que `production`. Les commentaires y sont en lecture seule avant qu'un choix ne soit fait. Choisissez `This is a copy` après avoir copié la production vers un environnement pour la première fois.

Le changement de l'adresse WordPress de l'environnement de production depuis son domaine `environmentname.wpenginepowered.com` vers un domaine personnalisé après la connexion du plugin constitue également un changement d'adresse. Les commentaires continuent de fonctionner sur un environnement de production entre-temps. Choisissez `The site moved` pour reprendre la synchronisation.

Pour garder un environnement en pause quelle que soit son adresse, ajoutez `define('FASTCOMMENTS_SAFE_MODE', true);` à son `wp-config.php`. La synchronisation reste désactivée et les commentaires sont en lecture seule jusqu'à la suppression de cette ligne.

Les configurations WP Engine telles que les exclusions de cache ne sont pas copiées entre les environnements. Vérifiez l'option `Alternate cron` sur chaque environnement séparément.