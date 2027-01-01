Run the setup on the production environment, because its database contains the site's current comments.

In the WordPress admin, click `FastComments` in the menu. The setup requires a user with the `manage_options` capability, such as an administrator. It asks whether your account is in the EU, connects the site to a FastComments account, and can upload the site's existing WordPress comments. Keep the setup page open until the upload finishes. Each setup step is described in the [WordPress guide](/guide-installation-wordpress.html).

If the site has not been launched yet, set its custom domain as the primary domain before running the setup. The plugin records the address of the site when it is connected, and a later change of address pauses the sync until an administrator confirms it. See [Environments and Data Sync](#wordpress-vip-environments).

#### Native WordPress Comments

After the setup is complete, the FastComments widget is shown in place of the theme's comment section. Requests to `wp-comments-post.php` and comment creation through the WordPress REST API are rejected with a `403` response. Comments are moderated in FastComments, and the `Comments` item in the WordPress admin menu is replaced by `FastComments`.

Spam plugins that filter the native WordPress comment form, such as Akismet, do not check comments posted through FastComments. FastComments has its own [spam detection](/guide-moderation.html#spam-detection).

A post with `Allow comments` turned off in WordPress shows its existing comments as read-only if the theme outputs its comment template for that post.
