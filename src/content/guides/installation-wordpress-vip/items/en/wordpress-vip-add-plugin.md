On WordPress VIP, plugins cannot be installed, updated, or deleted from the WordPress admin. They are added by committing their files to the `/plugins` directory of the application's wpcomvip GitHub repository ([Add a plugin](https://docs.wpvip.com/plugins/installing-plugins/)). WordPress VIP asks for a separate pull request for each plugin.

Each environment deploys from one branch of the repository. The branch is shown in the VIP Dashboard under `Code > Repository Management` for the selected environment. In the following commands, replace `<repository>` with the repository name and `<non-production-branch>` with the branch that deploys to a non-production environment:

[inline-code-attrs-start title = 'Add the FastComments Plugin'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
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

The archive is the current release from [wordpress.org](https://wordpress.org/plugins/fastcomments/). It unpacks to `plugins/fastcomments`, and the plugin's main file is `plugins/fastcomments/fastcomments-wordpress-plugin.php`.

Open a pull request from `add/fastcomments` against the non-production branch. Merging it deploys the code to that environment. After testing, open a second pull request from `add/fastcomments` against the branch that deploys to production.

These steps apply to environments that use Default Deployment. An environment that uses Custom Deployment deploys code from another repository. In that case, add the plugin to the `/plugins` directory there.

#### Filesystem

Application containers on WordPress VIP are read-only, and plugins that write files to the local filesystem do not work without changes ([Plugin incompatibilities](https://docs.wpvip.com/plugins/incompatibilities/)). The FastComments plugin does not write files. It stores its settings as WordPress options and its sync state in two database tables, `fastcomments_comment_ids` and `fastcomments_event_ids`, with the site's table prefix.

#### Outbound Requests

All communication between the plugin and FastComments is outbound HTTPS from the WordPress server to `fastcomments.com`, or `eu.fastcomments.com` for EU accounts, through the WordPress HTTP API. FastComments does not open inbound connections to the site.

The plugin sends these requests during setup, when the sync runs, when an administrator uses the plugin's sync and SSO settings, and, with SSO enabled, when a WordPress user is created or changed. It does not send requests to FastComments while rendering a post. The visitor's browser loads the comments.
