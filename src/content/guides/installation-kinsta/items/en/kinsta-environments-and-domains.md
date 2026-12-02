#### Kinsta Domains

FastComments only loads on domains that are listed on the [domain configuration page](https://fastcomments.com/auth/my-account/configure-domains) of your account. Add each domain the site is served from:

- The site's custom domain, for example `example.com`.
- The temporary domain, `sitename.kinsta.cloud`, if visitors or testers use it. It is listed in MyKinsta under the site's `Domains` page.
- Staging environment domains, if you test FastComments on staging. Standard staging environments use `stg-sitename-environmentname.kinsta.cloud` and premium staging environments use `env-sitename-environmentname.kinsta.cloud`. Older staging environments may use `staging-sitename.kinsta.cloud`.

#### Staging Environments

A Kinsta staging environment is a copy of the live site. Kinsta's full-page cache is disabled on staging by default, and server cron jobs of the live environment are not active on staging ([Kinsta Docs: Staging Environments](https://kinsta.com/docs/wordpress-hosting/staging-environment/)).

When a staging environment is created from a live site that already runs FastComments, the copied database includes the plugin's settings and the token that connects it to your FastComments account.

The plugin identifies the comment thread of a post by its post ID, not by domain. A post on a staging copy of the site shows the same comment thread as the post on live, and comments posted on staging appear on live. Delete test comments in the FastComments moderation dashboard.

The copied token lets the staging site run its own comment sync with the same account. Deactivate the plugin on staging when it is not being tested. Deactivating it removes the token from the staging database and stops the sync there. It does not change the live site.

#### Pushing Staging to Live

Kinsta can push files, the database, or both from staging to live. Pushing the database replaces the live database, and comments and other changes made on the live site since the staging environment was created are lost.

To move the FastComments plugin from staging to live, push only `Files`, then activate the plugin and run the FastComments setup on the live site. Running the setup on live uploads the live site's current comments.
