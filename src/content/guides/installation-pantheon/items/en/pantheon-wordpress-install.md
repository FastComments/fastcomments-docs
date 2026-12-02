On Pantheon, code can only be added or changed on the Dev environment (and Multidev environments). Test and Live receive code through deploys, and their code is read-only. Installing a plugin from the WordPress dashboard works only on Dev in SFTP connection mode. If WordPress asks for FTP credentials, the environment or the connection mode is wrong.

#### Install on Dev

1. In the Pantheon Site Dashboard, open the `Dev` tab, select `Code`, and set the connection mode to `SFTP`.
2. Click `Site Admin` to open the WordPress dashboard of Dev.
3. Go to `Plugins > Add New`, search for `FastComments`, and click `Install Now`.
4. Return to the Site Dashboard, review the pending changes, enter a commit message, and click `Commit`.

The plugin is also available from [wordpress.org/plugins/fastcomments](https://wordpress.org/plugins/fastcomments/). Sites based on Pantheon's `wordpress-composer-managed` upstream add plugins with Composer instead, from the WordPress.org mirror configured in the site's `composer.json` (WPackagist or WP Packages).

#### Deploy to Test and Live

1. Open the `Test` tab, select `Deploys`, and click `Deploy Code from Development to Test Environment`.
2. Open the `Live` tab, select `Deploys`, and click `Deploy Code from Test to Live Environment`.

Plugin activation is stored in the database, and each environment has its own database. Activate the plugin on each environment where you want FastComments, from `Plugins` in that environment's WordPress dashboard.

The same steps with Terminus:

[inline-code-attrs-start title = 'Install and Deploy with Terminus'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus connection:set <site>.dev sftp
terminus wp <site>.dev -- plugin install fastcomments
terminus env:commit <site>.dev --message="Install FastComments"
terminus env:deploy <site>.test
terminus env:deploy <site>.live
terminus wp <site>.live -- plugin activate fastcomments
[inline-code-end]

#### Run the Setup on Live

Click `FastComments` in the WordPress left navigation of the Live site and follow the setup steps. The Live database holds the site's current comments, so run the setup there to upload them to FastComments. The setup is described in the [WordPress guide](/guide-installation-wordpress.html).

#### Network Requirements

All requests made by the plugin are outbound HTTPS requests from Pantheon to `fastcomments.com`, or to `eu.fastcomments.com` for EU accounts. The plugin's REST routes under `/wp-json/fastcomments/v1/api/` are used by the plugin's admin pages and require an administrator.
