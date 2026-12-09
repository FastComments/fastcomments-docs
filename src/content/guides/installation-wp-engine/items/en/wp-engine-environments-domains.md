The FastComments widget loads only on domains listed on the [domain configuration page](https://fastcomments.com/auth/my-account/configure-domains) of your account. Add every domain the site is opened on.

#### Environment Domains

A WP Engine site can have Production, Staging, and Development environments. Each environment has a default domain in the format `environmentname.wpenginepowered.com` ([Manage Sites and Environments](https://wpengine.com/support/environments/)). Add the following on the domain configuration page:

- The custom domains of the production environment, such as `example.com` and `www.example.com`.
- The `environmentname.wpenginepowered.com` domain of each staging or development environment where the plugin is active.
- The `environmentname.wpenginepowered.com` domain of production, if the site is opened on that domain before a custom domain is pointed to it.

#### Copying Environments

A copy made with `Push to` or `Pull from` in the User Portal includes the database when you choose `Full`, or `Custom` with database tables selected ([Copy an Environment](https://wpengine.com/support/copy-site/)). The database contains the FastComments plugin settings and the token that connects the plugin to your FastComments account. A staging environment copied from production loads the same comment threads as production, because the plugin identifies each thread by the WordPress post ID.

Since version 3.20.0, the plugin detects that the site runs at a different address than the one it was connected at. It stops syncing comments and users in that environment and shows a notice in the WordPress admin with three choices:

- `This is a copy`: sync stays off and comments are read-only in this environment. Use this for staging and development environments.
- `The site moved`: the connection moves to this address and sync resumes here. The site at the old address stops syncing.
- `This is a new site`: the site is disconnected from FastComments and setup starts again. Comments in WordPress are kept.

Until an administrator chooses, visitors to the copy can still post comments, and those comments appear on the production site. The exception is an environment where WordPress reports an environment type other than `production`. Comments are read-only there before a choice is made. Choose `This is a copy` after copying production to an environment for the first time.

Changing the WordPress address of the production environment from its `environmentname.wpenginepowered.com` domain to a custom domain after the plugin was connected is also an address change. Comments keep working on a production environment in the meantime. Choose `The site moved` to resume the sync.

To keep an environment paused regardless of its address, add `define('FASTCOMMENTS_SAFE_MODE', true);` to its `wp-config.php`. Sync stays off and comments are read-only until the line is removed.

WP Engine configurations such as cache exclusions are not copied between environments. Check the `Alternate cron` toggle on each environment separately.
