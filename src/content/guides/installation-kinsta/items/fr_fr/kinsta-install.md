Les sites Kinsta utilisent l'installateur de plugins WordPress standard. MyKinsta peut mettre à jour, activer et désactiver les plugins déjà installés, mais les nouveaux plugins sont installés depuis WordPress.

#### Installation depuis WordPress

1. Connectez-vous au tableau de bord WordPress du site.
2. Allez dans `Plugins > Add New` et recherchez `FastComments`.
3. Cliquez sur `Install Now`, puis sur `Activate`.

Le plugin peut également être téléchargé depuis [wordpress.org/plugins/fastcomments](https://wordpress.org/plugins/fastcomments/) et téléversé via `Plugins > Add New > Upload Plugin`.

FastComments ne figure pas sur la [liste des plugins interdits et incompatibles](https://kinsta.com/docs/wordpress-hosting/wordpress-plugins-themes/wordpress-banned-incompatible-plugins/) de Kinsta, donc Kinsta ne bloque pas son installation.

#### Exécuter la configuration

Cliquez sur `FastComments` dans la navigation gauche de WordPress et suivez les étapes de configuration. La configuration crée ou connecte votre compte FastComments, demande si le compte est hébergé dans l'UE et peut importer les commentaires WordPress existants. Les étapes sont décrites dans le [guide WordPress](/guide-installation-wordpress.html).

Exécutez la configuration sur l'environnement de production, qui contient les commentaires actuels du site. Consultez `Staging Environments and Domains` avant de tester sur un environnement de staging Kinsta.

#### Exigences réseau

Toutes les requêtes effectuées par le plugin sont des requêtes HTTPS sortantes du serveur Kinsta vers `fastcomments.com`, ou vers `eu.fastcomments.com` pour les comptes UE. Les routes REST du plugin sous `/wp-json/fastcomments/v1/api/` sont utilisées par les pages d'administration du plugin et nécessitent un administrateur. Aucune règle de pare-feu entrante ni aucune modification de configuration Kinsta n'est nécessaire.