Code is added on the Dev environment and deployed to Test and Live. Each environment has its own database, so the plugin or module is activated and configured on each environment.

#### WordPress

1. Set the Dev environment to SFTP connection mode, install the FastComments plugin from `Plugins > Add New` in the Dev site's WordPress dashboard, and commit the change in the Pantheon Site Dashboard.
2. Deploy the code to Test and Live, and activate the plugin on Live.
3. Run the FastComments setup on Live.
4. Optionally, choose `Every hour` as the `Sync Interval` in the plugin's `Advanced Settings`. Pantheon Cron runs WP-Cron once an hour.

#### Drupal

1. In a local clone of the site repository, run `composer require drupal/fcom`, commit `composer.json` and `composer.lock`, and push to Dev.
2. Enable the module with `terminus drush <site>.dev -- en fastcomments -y`, and configure it at `/admin/config/content/fastcomments`.
3. Deploy the code to Test and Live, then enable and configure the module on each environment.

#### Both

Add the site's custom domain and the `pantheonsite.io` domains you use on the [domain configuration page](https://fastcomments.com/auth/my-account/configure-domains). No Global CDN settings need to change.
