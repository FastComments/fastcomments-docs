The plugin copies new comments, edits, and deletions from FastComments into the WordPress database with a WP-Cron event, `fastcomments_cron_hook`. The interval is set with `Sync Interval` under `Advanced Settings` on the FastComments plugin page: every 24 hours (the default), every hour, every 15 minutes, or every 5 minutes. A large initial comment import also continues in the background through one-off WP-Cron events.

#### How Pagely Runs WP-Cron

On Pagely, WP-Cron does not run on page loads. A server-level cron runs due WordPress scheduled tasks every three minutes by default on VPS plans, and the interval can be adjusted ([Does Pagely Have Any Cron Mechanisms](https://support.pagely.com/hc/en-us/articles/25607838359707-Does-Pagely-Have-Any-Cron-Mechanisms)). The FastComments sync runs on schedule whether or not pages are served from the cache, up to about three minutes after it is due. No configuration change is needed.

The WordPress dashboard may show a notice that `DISABLE_WP_CRON` is set to true and that scheduled tasks are not running. Pagely documents this notice as expected behavior: scheduled tasks are run by the server cron instead ([WordPress Cron Disabled Warnings](https://support.pagely.com/hc/en-us/articles/4404438680603-WordPress-Cron-Disabled-Warnings)).

#### Checking the Sync Event

Over SSH, list the sync event and its next run time with WP-CLI, or run it immediately:

[inline-code-attrs-start title = 'Check the FastComments Sync Event'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wp cron event list --hook=fastcomments_cron_hook
wp cron event run fastcomments_cron_hook
[inline-code-end]

A sync can also be started from the FastComments plugin page with `Manually Sync`.
