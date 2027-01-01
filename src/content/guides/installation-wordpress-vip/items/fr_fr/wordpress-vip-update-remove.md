#### Mise à jour

Le plugin est mis à jour en remplaçant son répertoire dans le dépôt. Dans une nouvelle branche :

[inline-code-attrs-start title = 'Mettre à jour le plugin FastComments'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl -L -o /tmp/fastcomments.zip https://downloads.wordpress.org/plugin/fastcomments.zip
rm -r plugins/fastcomments
unzip /tmp/fastcomments.zip -d plugins/

git add -A plugins/fastcomments
git commit -m "Update FastComments plugin"
[inline-code-end]

Poussez la branche et ouvrez des pull requests comme pour la première installation. Le plugin détecte la nouvelle version lors de la première requête WordPress après le déploiement et met à jour ses tables de base de données si nécessaire. La connexion à FastComments et les paramètres du plugin sont conservés.

Le panneau `Plugins` du VIP Dashboard liste les mises à jour disponibles pour les plugins déployés ([Codebase Manager](https://docs.wpvip.com/codebase-manager/)).

#### Suppression

La désactivation du plugin supprime le jeton de connexion de la base de données WordPress et annule la planification de l'événement de synchronisation. Ce code ne s'exécute que lorsque le plugin est désactivé sur l'écran `Plugins`. Supprimer la ligne de `plugin-loader.php` ne l'exécute pas, et le jeton ainsi que l'événement planifié restent dans la base de données.

Pour supprimer un plugin qui a été activé dans le code :

1. Supprimez la ligne `wpcom_vip_load_plugin()` de `/client-mu-plugins/plugin-loader.php` et déployez. Conservez le répertoire `plugins/fastcomments`.
2. Sur l'écran `Plugins`, cliquez sur `Activate` sous FastComments si le plugin est inactif, puis cliquez sur `Deactivate`.
3. Supprimez le répertoire `plugins/fastcomments` du dépôt et déployez.

Les commentaires qui ont été synchronisés vers WordPress restent dans la base de données WordPress, et la section des commentaires du thème est affichée à nouveau. Les commentaires de votre compte FastComments ne sont pas supprimés. Pour copier d'abord les commentaires récents vers WordPress, exécutez `Manually Sync` avant de supprimer le plugin.