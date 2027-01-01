#### Updating

The plugin is updated by replacing its directory in the repository. In a new branch:

[inline-code-attrs-start title = 'Update the FastComments Plugin'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
curl -L -o /tmp/fastcomments.zip https://downloads.wordpress.org/plugin/fastcomments.zip
rm -r plugins/fastcomments
unzip /tmp/fastcomments.zip -d plugins/

git add -A plugins/fastcomments
git commit -m "Update FastComments plugin"
[inline-code-end]

Push the branch and open pull requests as for the first installation. The plugin detects the new version on the first WordPress request after the deployment and updates its database tables if needed. The connection to FastComments and the plugin settings are kept.

The `Plugins` panel of the VIP Dashboard lists available updates for deployed plugins ([Codebase Manager](https://docs.wpvip.com/codebase-manager/)).

#### Removing

Deactivating the plugin removes the connection token from the WordPress database and unschedules the sync event. This code runs only when the plugin is deactivated on the `Plugins` screen. Removing the line from `plugin-loader.php` does not run it, and the token and the scheduled event remain in the database.

To remove a plugin that was activated in code:

1. Remove the `wpcom_vip_load_plugin()` line from `/client-mu-plugins/plugin-loader.php` and deploy. Keep the `plugins/fastcomments` directory.
2. On the `Plugins` screen, click `Activate` under FastComments if the plugin is inactive, and then click `Deactivate`.
3. Delete the `plugins/fastcomments` directory from the repository and deploy.

Comments that were synced to WordPress remain in the WordPress database, and the theme's comment section is shown again. Comments in your FastComments account are not deleted. To copy recent comments to WordPress first, run `Manually Sync` before removing the plugin.
