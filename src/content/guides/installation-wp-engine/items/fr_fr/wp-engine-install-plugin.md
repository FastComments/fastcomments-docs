Dans l'administration WordPress, allez dans `Plugins > Add Plugin`, recherchez `FastComments`, cliquez sur `Install Now`, puis sur `Activate`. Le plugin peut également être téléchargé depuis [wordpress.org](https://wordpress.org/plugins/fastcomments/) et importé via `Plugins > Add Plugin > Upload Plugin`.

Après l'activation, cliquez sur `FastComments` dans le menu d'administration. La configuration demande si votre compte est situé dans l'UE, connecte le site à un compte FastComments et peut importer les commentaires WordPress existants du site. Laissez la page de configuration ouverte jusqu'à la fin de l'importation. Chaque étape de la configuration, ainsi que la modération, les notifications et le SSO, sont décrits dans le [guide WordPress](/guide-installation-wordpress.html).

#### Politiques de plugins de WP Engine

FastComments ne figure pas sur la [liste des plugins interdits](https://wpengine.com/support/disallowed-plugins/) de WP Engine. WP Engine indique que cette liste est la seule source de vérité concernant les plugins interdits.

#### Exigences réseau

Toute communication entre le plugin et FastComments se fait en HTTPS sortant, du serveur WordPress vers `fastcomments.com`, ou `eu.fastcomments.com` pour les comptes de l'UE. Les commentaires sont synchronisés vers WordPress par le serveur WordPress qui interroge FastComments, de sorte que FastComments n'ouvre aucune connexion entrante vers le site.

La page de configuration du plugin appelle des routes d'API REST réservées aux administrateurs sur le site sous `/wp-json/fastcomments/v1/api/`, demandées sous la forme `/index.php?rest_route=/fastcomments/v1/api/...`. Ces routes n'acceptent que les requêtes des administrateurs connectés.