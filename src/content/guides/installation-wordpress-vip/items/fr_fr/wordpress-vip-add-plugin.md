Sur WordPress VIP, les plugins ne peuvent pas être installés, mis à jour ou supprimés depuis l'administration WordPress. Ils sont ajoutés en committant leurs fichiers dans le répertoire `/plugins` du dépôt GitHub wpcomvip de l'application ([Add a plugin](https://docs.wpvip.com/plugins/installing-plugins/)). WordPress VIP demande une pull request séparée pour chaque plugin.

Chaque environnement est déployé à partir d'une branche du dépôt. La branche est affichée dans le VIP Dashboard sous `Code > Repository Management` pour l'environnement sélectionné. Dans les commandes suivantes, remplacez `<repository>` par le nom du dépôt et `<non-production-branch>` par la branche qui déploie vers un environnement de non-production :

[inline-code-attrs-start title = 'Ajouter le plugin FastComments'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
git clone git@github.com:wpcomvip/<repository>.git
cd <repository>
git checkout <non-production-branch>
git checkout -b add/fastcomments

curl -L -o /tmp/fastcomments.zip https://downloads.wordpress.org/plugin/fastcomments.zip
unzip /tmp/fastcomments.zip -d plugins/

git add plugins/fastcomments
git commit -m "Add FastComments plugin"
git push -u origin add/fastcomments
[inline-code-end]

L'archive est la version actuelle provenant de [wordpress.org](https://wordpress.org/plugins/fastcomments/). Elle se décompresse dans `plugins/fastcomments`, et le fichier principal du plugin est `plugins/fastcomments/fastcomments-wordpress-plugin.php`.

Ouvrez une pull request depuis `add/fastcomments` vers la branche de non-production. Sa fusion déploie le code vers cet environnement. Après les tests, ouvrez une seconde pull request depuis `add/fastcomments` vers la branche qui déploie vers la production.

Ces étapes s'appliquent aux environnements qui utilisent le Default Deployment. Un environnement qui utilise le Custom Deployment déploie le code depuis un autre dépôt. Dans ce cas, ajoutez le plugin au répertoire `/plugins` de ce dépôt.

#### Filesystem

Les conteneurs d'application sur WordPress VIP sont en lecture seule, et les plugins qui écrivent des fichiers sur le système de fichiers local ne fonctionnent pas sans modifications ([Plugin incompatibilities](https://docs.wpvip.com/plugins/incompatibilities/)). Le plugin FastComments n'écrit pas de fichiers. Il stocke ses paramètres en tant qu'options WordPress et son état de synchronisation dans deux tables de base de données, `fastcomments_comment_ids` et `fastcomments_event_ids`, avec le préfixe de tables du site.

#### Outbound Requests

Toute communication entre le plugin et FastComments est une requête HTTPS sortante depuis le serveur WordPress vers `fastcomments.com`, ou `eu.fastcomments.com` pour les comptes UE, via l'API HTTP de WordPress. FastComments n'ouvre pas de connexions entrantes vers le site.

Le plugin envoie ces requêtes lors de la configuration, lors de l'exécution de la synchronisation, lorsqu'un administrateur utilise les paramètres de synchronisation et de SSO du plugin, et, avec le SSO activé, lorsqu'un utilisateur WordPress est créé ou modifié. Il n'envoie pas de requêtes à FastComments lors du rendu d'un article. Le navigateur du visiteur charge les commentaires.