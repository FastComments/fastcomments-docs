The plugin copies comments from FastComments back into the WordPress database with a WP-Cron event, `fastcomments_cron_hook`. The copy is kept for backups and for plugins that read WordPress comments. Comments are shown to visitors from FastComments, so the sync schedule does not affect what visitors see.

#### Sync Interval

Choose how often the sync runs with the `Sync Interval` setting on the plugin's `Advanced Settings` page:

- Every 24 hours (default)
- Every hour
- Every 15 minutes
- Every 5 minutes

#### How Kinsta Runs WP-Cron

Kinsta runs a server cron job on every site that runs WP-Cron every 15 minutes ([Kinsta: How to Disable WP-Cron](https://kinsta.com/blog/disable-wp-cron/)). WordPress also runs WP-Cron during page requests that reach WordPress, unless `DISABLE_WP_CRON` is set to `true` in `wp-config.php`. Pages served from Kinsta's page cache do not reach WordPress.

With the server cron, the daily, hourly, and 15 minute intervals run on schedule without further configuration. The 5 minute interval runs only as often as WP-Cron does. Kinsta support can lower the server cron interval for a site, and the minimum interval Kinsta allows for server cron jobs is 5 minutes ([Kinsta Docs: Cron Jobs](https://kinsta.com/docs/wordpress-hosting/site-management/cron-jobs/)).

#### Initial Comment Upload

During setup, the plugin uploads existing WordPress comments to FastComments while the setup page is open. If the setup page is closed before the upload finishes, the upload continues through one-off WP-Cron events, so it advances each time WP-Cron runs: every 15 minutes from Kinsta's server cron, or sooner on requests that reach WordPress. Keep the setup page open until the upload completes.

#### Running the Sync Manually

The sync can be started at any time from the plugin dashboard with `Manually Sync`, as described in the [WordPress guide](/guide-installation-wordpress.html). Over SSH, WP-CLI can run the event directly:

[inline-code-attrs-start title = 'Run the FastComments Sync with WP-CLI'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wp cron event run fastcomments_cron_hook
[inline-code-end]
