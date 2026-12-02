Kinsta sites use the standard WordPress plugin installer. MyKinsta can update, activate, and deactivate plugins that are already installed, but new plugins are installed from WordPress.

#### Install from WordPress

1. Log in to the WordPress dashboard of the site.
2. Go to `Plugins > Add New` and search for `FastComments`.
3. Click `Install Now`, then `Activate`.

The plugin can also be downloaded from [wordpress.org/plugins/fastcomments](https://wordpress.org/plugins/fastcomments/) and uploaded with `Plugins > Add New > Upload Plugin`.

FastComments is not on Kinsta's [list of banned and incompatible plugins](https://kinsta.com/docs/wordpress-hosting/wordpress-plugins-themes/wordpress-banned-incompatible-plugins/), so Kinsta does not block the installation.

#### Run the Setup

Click `FastComments` in the WordPress left navigation and follow the setup steps. The setup creates or connects your FastComments account, asks whether the account is hosted in the EU, and can upload existing WordPress comments. The steps are described in the [WordPress guide](/guide-installation-wordpress.html).

Run the setup on the live environment, which holds the site's current comments. See `Staging Environments and Domains` before testing on a Kinsta staging environment.

#### Network Requirements

All requests made by the plugin are outbound HTTPS requests from the Kinsta server to `fastcomments.com`, or to `eu.fastcomments.com` for EU accounts. The plugin's REST routes under `/wp-json/fastcomments/v1/api/` are used by the plugin's admin pages and require an administrator. No inbound firewall rules or Kinsta configuration changes are needed.
