The plugin copies new comments, edits, and deletions from FastComments into the WordPress database with a WP-Cron event, `fastcomments_cron_hook`. The copy is kept for backups and for plugins that read WordPress comments. Comments are shown to visitors from FastComments, so the sync schedule does not affect what visitors see.

#### How WordPress VIP Runs Cron

WordPress VIP runs WP-Cron events with the Cron Control plugin. A runner checks for due events every 30 seconds and runs them in containers separate from those that serve web requests. Page views do not trigger cron, and `wp-cron.php` is disabled ([WP-Cron](https://docs.wpvip.com/wordpress-on-vip/cron-control/)).

The FastComments sync uses the standard WP-Cron functions and requires no Cron Control configuration. It runs on schedule regardless of site traffic or page caching.

#### Sync Interval

The interval is set with `Sync Interval` under `Advanced Settings` on the FastComments plugin page:

- Every 24 hours (default)
- Every hour
- Every 15 minutes
- Every 5 minutes

WordPress VIP's documentation states that cron events that run more often than every 15 minutes [can significantly impact the site's performance](https://docs.wpvip.com/technical-references/code-review/vip-warnings/). Use an interval of 15 minutes or longer.

#### Initial Comment Upload

If the setup page is closed while existing comments are being uploaded, the upload continues through one-off events on the `fastcomments_send_comments_continue_hook` hook. Each event sends comments for about 15 seconds and schedules the next one, until all comments are uploaded.

#### Checking the Sync Event

With VIP-CLI, list the sync event and its next run time, or run it immediately:

[inline-code-attrs-start title = 'Check the FastComments Sync Event'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
vip @<app>.<env> -- wp cron event list --hook=fastcomments_cron_hook
vip @<app>.<env> -- wp cron event run fastcomments_cron_hook
[inline-code-end]

On a multisite network, add `--url=<site-url>` to select the site.

A sync can also be started from the FastComments plugin page with `Manually Sync`. The event exits without syncing in an environment where FastComments is paused, as described in [Environments and Data Sync](#wordpress-vip-environments).
