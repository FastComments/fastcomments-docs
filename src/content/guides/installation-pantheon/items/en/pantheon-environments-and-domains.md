#### Platform Domains

Each Pantheon environment is served on a platform domain:

- Dev: `dev-<site>.pantheonsite.io`
- Test: `test-<site>.pantheonsite.io`
- Live: `live-<site>.pantheonsite.io`
- Multidev: `<env>-<site>.pantheonsite.io`

FastComments only loads on domains that are listed on the [domain configuration page](https://fastcomments.com/auth/my-account/configure-domains) of your account. Add the Live site's custom domain, and each platform domain on which you view the site with FastComments enabled.

#### Code and Content Between Environments

Code moves up from Dev to Test to Live through deploys. Content moves down: each environment has its own database and files, and Test and Dev can be refreshed with a copy of Live's database. The FastComments plugin or module therefore has to be activated or enabled on each environment, and its settings are stored per environment.

When Test or Dev receives a copy of Live's database, the copy includes the FastComments settings saved on Live.

#### Comment Threads on Dev and Test

The comment thread of a page is identified by content ID, not by domain. The WordPress plugin uses the post ID, and the Drupal module uses `drupal-<entity type>-<entity ID>` unless the field sets a custom identifier. When Dev or Test has a copy of Live's database and uses the same FastComments account, a post on Dev or Test shows the same comment thread as on Live, and comments posted there appear on Live. Delete test comments in the FastComments moderation dashboard.

On WordPress, the copied database also contains the token that connects the plugin to FastComments, so the Dev or Test site runs its own comment sync with the same account. Deactivate the plugin on Dev and Test when it is not being tested. Deactivating it removes the token from that environment's database and stops the sync there. It does not change Live.

#### Sleeping Environments

Pantheon Cron does not run on environments that are idle and have spun down. On WordPress, the plugin's sync does not run on an environment while it is spun down. The widget does not depend on cron.
