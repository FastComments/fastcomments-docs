In the WordPress admin, go to `Plugins > Add Plugin`, search for `FastComments`, click `Install Now`, and then `Activate`. The plugin can also be downloaded from [wordpress.org](https://wordpress.org/plugins/fastcomments/) and uploaded with `Plugins > Add Plugin > Upload Plugin`.

After activation, click `FastComments` in the admin menu. The setup asks whether your account is in the EU, connects the site to a FastComments account, and can upload the site's existing WordPress comments. Keep the setup page open until the upload finishes. Each setup step, as well as moderation, notifications, and SSO, is described in the [WordPress guide](/guide-installation-wordpress.html).

#### WP Engine Plugin Policies

FastComments is not on WP Engine's [list of disallowed plugins](https://wpengine.com/support/disallowed-plugins/). WP Engine states that this list is the only source of truth for disallowed plugins.

#### Network Requirements

All communication between the plugin and FastComments is outbound HTTPS from the WordPress server to `fastcomments.com`, or `eu.fastcomments.com` for EU accounts. Comments are synced back to WordPress by the WordPress server polling FastComments, so FastComments does not open inbound connections to the site.

The plugin's setup page calls admin-only REST API routes on the site under `/wp-json/fastcomments/v1/api/`, requested as `/index.php?rest_route=/fastcomments/v1/api/...`. These routes only accept requests from logged-in administrators.
