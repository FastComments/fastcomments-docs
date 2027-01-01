1. Add the FastComments plugin to the `/plugins` directory of the application's wpcomvip GitHub repository, as described in [Add the Plugin to the Repository](#wordpress-vip-add-plugin).
2. Activate it by adding `wpcom_vip_load_plugin( 'fastcomments/fastcomments-wordpress-plugin.php' );` to `/client-mu-plugins/plugin-loader.php`.
3. To keep copies of the production database from posting to production comment threads, define `FASTCOMMENTS_SAFE_MODE` for non-production environments in `/vip-config/vip-config.php`, as described in [Environments and Data Sync](#wordpress-vip-environments).
4. Merge the changes to the branch that deploys to a non-production environment, test them, and then merge them to the branch that deploys to production.
5. In the WordPress admin of the production environment, click `FastComments` in the menu and complete the setup.
6. Add the site's domains on the [domain configuration page](https://fastcomments.com/auth/my-account/configure-domains).
7. Purge the page cache of posts that should show the new comment section immediately. Other pages update when their cache entry expires, after 30 minutes by default.
