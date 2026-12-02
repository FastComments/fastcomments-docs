Sur Pantheon, le code ne peut être ajouté ou modifié que sur l'environnement Dev (et les environnements Multidev). Test et Live reçoivent le code via des déploiements, et leur code est en lecture seule. L'installation d'un plugin depuis le tableau de bord WordPress ne fonctionne que sur Dev en mode de connexion SFTP. Si WordPress demande des identifiants FTP, l'environnement ou le mode de connexion est incorrect.

#### Installer sur Dev

1. Dans le Site Dashboard Pantheon, ouvrez l'onglet `Dev`, sélectionnez `Code`, et définissez le mode de connexion sur `SFTP`.
2. Cliquez sur `Site Admin` pour ouvrir le tableau de bord WordPress de Dev.
3. Allez dans `Plugins > Add New`, recherchez `FastComments`, et cliquez sur `Install Now`.
4. Retournez au Site Dashboard, examinez les modifications en attente, saisissez un message de commit, et cliquez sur `Commit`.

Le plugin est également disponible sur [wordpress.org/plugins/fastcomments](https://wordpress.org/plugins/fastcomments/). Les sites basés sur l'upstream `wordpress-composer-managed` de Pantheon ajoutent les plugins avec Composer, depuis le miroir WordPress.org configuré dans le `composer.json` du site (WPackagist ou WP Packages).

#### Déployer vers Test et Live

1. Ouvrez l'onglet `Test`, sélectionnez `Deploys`, et cliquez sur `Deploy Code from Development to Test Environment`.
2. Ouvrez l'onglet `Live`, sélectionnez `Deploys`, et cliquez sur `Deploy Code from Test to Live Environment`.

L'activation du plugin est stockée dans la base de données, et chaque environnement possède sa propre base de données. Activez le plugin sur chaque environnement où vous souhaitez FastComments, depuis `Plugins` dans le tableau de bord WordPress de cet environnement.

Les mêmes étapes avec Terminus :

[inline-code-attrs-start title = 'Installation et déploiement avec Terminus'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus connection:set <site>.dev sftp
terminus wp <site>.dev -- plugin install fastcomments
terminus env:commit <site>.dev --message="Install FastComments"
terminus env:deploy <site>.test
terminus env:deploy <site>.live
terminus wp <site>.live -- plugin activate fastcomments
[inline-code-end]

#### Exécuter la configuration sur Live

Cliquez sur `FastComments` dans la navigation gauche de WordPress du site Live et suivez les étapes de configuration. La base de données Live contient les commentaires actuels du site, exécutez donc la configuration à cet endroit pour les téléverser vers FastComments. La configuration est décrite dans le [guide WordPress](/guide-installation-wordpress.html).

#### Exigences réseau

Toutes les requêtes effectuées par le plugin sont des requêtes HTTPS sortantes de Pantheon vers `fastcomments.com`, ou vers `eu.fastcomments.com` pour les comptes UE. Les routes REST du plugin sous `/wp-json/fastcomments/v1/api/` sont utilisées par les pages d'administration du plugin et nécessitent un administrateur.