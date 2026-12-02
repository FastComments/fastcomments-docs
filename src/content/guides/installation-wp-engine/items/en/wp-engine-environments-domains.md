The FastComments widget loads only on domains listed on the [domain configuration page](https://fastcomments.com/auth/my-account/configure-domains) of your account. Add every domain the site is opened on.

#### Environment Domains

A WP Engine site can have Production, Staging, and Development environments. Each environment has a default domain in the format `environmentname.wpenginepowered.com` ([Manage Sites and Environments](https://wpengine.com/support/environments/)). Add the following on the domain configuration page:

- The custom domains of the production environment, such as `example.com` and `www.example.com`.
- The `environmentname.wpenginepowered.com` domain of each staging or development environment where the plugin is active.
- The `environmentname.wpenginepowered.com` domain of production, if the site is opened on that domain before a custom domain is pointed to it.

#### Copying Environments

A copy made with `Push to` or `Pull from` in the User Portal includes the database when you choose `Full`, or `Custom` with database tables selected ([Copy an Environment](https://wpengine.com/support/copy-site/)). The database contains the FastComments plugin settings, so a staging environment copied from production uses the same FastComments account and loads the same comment threads as production, because the plugin identifies each thread by the WordPress post ID. Comments posted on staging appear on the production site. Remove test comments from the FastComments moderation page after testing.

The copied database also contains the token that connects the plugin to FastComments, so the copy runs its own comment sync with the same account. Deactivate the plugin on staging and development environments when it is not being tested. Deactivating it removes the token from that environment's database and stops the sync there. It does not change the production site.

WP Engine configurations such as cache exclusions are not copied between environments. Check the `Alternate cron` toggle on each environment separately.
