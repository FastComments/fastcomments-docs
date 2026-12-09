1. In the WordPress admin of the WP Engine environment, go to `Plugins > Add Plugin`, search for `FastComments`, then install and activate the plugin.
2. Click `FastComments` in the admin menu and complete the setup.
3. Add the site's domain, and the `environmentname.wpenginepowered.com` domain of any environment you test on, on the [domain configuration page](https://fastcomments.com/auth/my-account/configure-domains).
4. Clear the page cache from `WP Engine > Caching > Clear All Caches` in the WordPress admin so that cached pages load the widget.
5. Choose how comments are approved and how spam is handled on the [Comment Moderation Settings](https://fastcomments.com/auth/my-account/moderate-comments/settings) page.
6. Add the people who review comments on the [Comment Moderators](https://fastcomments.com/auth/my-account/moderate-comments/moderators) page.
7. In the WP Engine User Portal, turn on `Alternate cron` under the environment's `Utilities` page so that comment sync runs on schedule.
