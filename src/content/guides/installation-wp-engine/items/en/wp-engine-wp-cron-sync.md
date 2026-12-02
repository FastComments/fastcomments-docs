The plugin copies new comments, edits, and deletions from FastComments into the WordPress database with a WP-Cron event, `fastcomments_cron_hook`. The interval is set with `Sync Interval` under `Advanced Settings` on the FastComments plugin page: every 24 hours (the default), every hour, every 15 minutes, or every 5 minutes. A large initial comment import also continues in the background through one-off WP-Cron events.

#### Default WP-Cron Behavior

By default, WP-Cron checks for due events when a page loads, so events run only when the site receives traffic. WP Engine documents low traffic as the most common reason an event misses its scheduled time ([Event Scheduling and wp-cron](https://wpengine.com/support/wp-cron-wordpress-scheduling/)). Page views served from the page cache are not processed by PHP and do not trigger WP-Cron, so on a site where most anonymous traffic is cached, the FastComments sync can run later than the selected interval.

#### Enabling Alternate Cron

WP Engine's Alternate Cron is a service on the server that requests `wp-cron.php` every minute and runs events that are due. Enable it for each environment where the plugin is active:

1. In the WP Engine User Portal, go to the `Sites` page and select the environment.
2. Click `Utilities` in the left menu. You may need to expand the `Advanced` dropdown.
3. Turn on the `Alternate cron` toggle.

Alternate Cron sets `define( 'DISABLE_WP_CRON', true );` in the environment's `wp-config.php`. Adding that line manually does not enable Alternate Cron.

Alternate Cron works with WP Engine's password protection. It does not work on environments protected with other methods, such as basic authentication, because `wp-cron.php` must remain publicly accessible. WP-Cron also does not work on sites behind basic authentication.

#### Checking the Sync Event

Over SSH, list the sync event and its next run time with WP-CLI, or run it immediately:

[inline-code-attrs-start title = 'Check the FastComments Sync Event'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wp cron event list --hook=fastcomments_cron_hook
wp cron event run fastcomments_cron_hook
[inline-code-end]

A sync can also be started from the FastComments plugin page with `Manually Sync`.
