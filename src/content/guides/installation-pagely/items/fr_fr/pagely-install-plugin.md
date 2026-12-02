Dans l'administration WordPress, allez dans `Plugins > Add Plugin`, recherchez `FastComments`, cliquez sur `Install Now`, puis sur `Activate`. Le plugin peut également être téléchargé depuis [wordpress.org](https://wordpress.org/plugins/fastcomments/) et importé via `Plugins > Add Plugin > Upload Plugin`.

Après l'activation, cliquez sur `FastComments` dans le menu d'administration. La configuration demande si votre compte se trouve dans l'UE, connecte le site à un compte FastComments et peut importer les commentaires WordPress existants du site. Laissez la page de configuration ouverte jusqu'à la fin de l'importation. Chaque étape de configuration, ainsi que la modération, les notifications et le SSO, sont décrits dans le [guide WordPress](/guide-installation-wordpress.html).

#### Politiques de plugins de Pagely

FastComments ne figure pas sur la [liste des plugins interdits](https://support.pagely.com/hc/en-us/articles/201255990-Which-Plugins-and-Themes-Are-Allowed) de Pagely.

Pagely [met à jour automatiquement les plugins WordPress](https://support.pagely.com/hc/en-us/articles/200237360-How-Does-Pagely-Handle-WordPress-Core-Plugin-Updates), ainsi les nouvelles versions du plugin FastComments sont installées sans mise à jour manuelle.

#### Exigences réseau

Toute communication entre le plugin et FastComments se fait en HTTPS sortant, du serveur WordPress vers `fastcomments.com`, ou `eu.fastcomments.com` pour les comptes UE. Les commentaires sont synchronisés vers WordPress par le serveur WordPress qui interroge FastComments, ainsi FastComments n'ouvre aucune connexion entrante vers le site. Pagely exige un ticket de support et une entrée de liste blanche IP dans son WAF uniquement pour les [connexions entrantes provenant de systèmes externes](https://support.pagely.com/hc/en-us/articles/25637195445019-Does-Pagely-Support-Custom-Scripts-Using-API-Connections-to-Connect-to-Our-External-CRM), donc aucune demande au support Pagely n'est nécessaire pour FastComments.