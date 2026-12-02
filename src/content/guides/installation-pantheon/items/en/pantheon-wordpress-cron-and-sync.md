The plugin copies comments from FastComments back into the WordPress database with a WP-Cron event, `fastcomments_cron_hook`. The copy is kept for backups and for plugins that read WordPress comments. Comments are shown to visitors from FastComments, so the sync schedule does not affect what visitors see.

#### Sync Interval

Choose how often the sync runs with the `Sync Interval` setting on the plugin's `Advanced Settings` page:

- Every 24 hours (default)
- Every hour
- Every 15 minutes
- Every 5 minutes

#### How Pantheon Runs WP-Cron

Pantheon's WordPress upstream disables WP-Cron on page requests. Pantheon Cron runs `wp cron event run --due-now` once an hour on each environment instead. It does not run on environments that are idle and have spun down, and a cron run can take at most 180 seconds ([Pantheon Docs: Cron for WordPress](https://docs.pantheon.io/guides/wordpress-developer/wordpress-cron)).

The `Every 24 hours` and `Every hour` intervals run on schedule with Pantheon Cron. The `Every 15 minutes` and `Every 5 minutes` intervals run at most once an hour, unless an external service calls the site's cron. To run cron more often, Pantheon's documentation describes disabling WP-Cron in `wp-config.php` above the `require_once` for `wp-config-pantheon.php`, and calling `https://example.com/wp-cron.php?doing_wp_cron` from an external cron service, for example every 15 minutes.

On WordPress Multisite, Pantheon Cron is disabled by default and standard WP-Cron runs on page requests.

#### Initial Comment Upload

During setup, the plugin uploads existing WordPress comments to FastComments while the setup page is open. If the setup page is closed before the upload finishes, the upload continues through one-off WP-Cron events, which on Pantheon run with Pantheon Cron once an hour. Keep the setup page open until the upload completes.

#### Running the Sync Manually

The sync can be started at any time from the plugin dashboard with `Manually Sync`, as described in the [WordPress guide](/guide-installation-wordpress.html). With Terminus, run the due WP-Cron events of an environment:

[inline-code-attrs-start title = 'Run Due Cron Events with Terminus'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus wp <site>.live -- cron event run --due-now
[inline-code-end]
