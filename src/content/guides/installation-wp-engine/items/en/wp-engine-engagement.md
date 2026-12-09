The widget sends its requests to FastComments servers, so comment activity does not appear in the traffic statistics or access logs of the WP Engine site. It is reported in your FastComments account.

#### Measuring Comment Activity

The [Analytics page](https://fastcomments.com/auth/my-account/analytics) reports the following for the account:

- `Users Online`: the number of visitors currently viewing pages that contain the widget. This value is live.
- `Top Pages`: the pages with the most comments. `Sort by users online` orders the list by current visitors instead.
- `Page Loads`: the number of times a page containing the widget was opened, by day.
- `Comments Left`: all comments posted, by day, including unapproved comments and spam.
- `Votes Left`: votes on comments, by day.
- `Accounts Created`: commenters who commented on the site for the first time, and new SSO users, by day.

The daily metrics are delayed by up to one minute. See [Site Analytics](/guide-analytics.html#analytics-site).

Comparing `Comments Left` to `Page Loads` gives the share of post views that result in a comment.

The digest email sent to administrators and moderators also includes the number of new comments, approved comments, spam comments, and new users for the period.

#### Showing Activity on the Site

The plugin replaces the WordPress comment count shown next to each post in post lists with a count from FastComments. The counts are loaded with one request per page after the page loads, so a cached archive page shows current counts.

Three widgets list activity from across the site. Each is available as a shortcode and as a widget under `Appearance > Widgets`:

- `[fastcomments_recent_comments]` lists the most recent comments. See [Recent Comments Widget](/guide-installation-wordpress.html#wordpress-recent-comments-widget).
- `[fastcomments_recent_discussions]` lists the posts with the most recent comment activity. See [Recent Discussions Widget](/guide-installation-wordpress.html#wordpress-recent-discussions-widget).
- `[fastcomments_top_pages]` lists the most commented posts. See [Top Pages Widget](/guide-installation-wordpress.html#wordpress-top-pages-widget).

These widgets load their content in the browser, so they show current data on pages served from the WP Engine page cache.

#### Bringing Commenters Back

FastComments notifies commenters by email when someone replies to their comment or mentions them. Commenters can also subscribe to a post and receive new comments immediately, in an hourly digest, or in a daily digest. Logged-in commenters see notifications under the bell icon in the widget. See [Notifications](/guide-notifications.html).

Notification emails are sent by FastComments and do not use the email configuration of the WordPress site.

New comments, votes, and replies appear live for visitors who have the post open, without reloading the page.

#### Reducing the Steps to Comment

When the plugin's SSO option is enabled, visitors who are logged in to WordPress can comment with their WordPress account and do not create a separate account. SSO is enabled under `SSO Settings` on the FastComments plugin page. See [Membership-Only Sites (SSO)](/guide-installation-wordpress.html#wordpress-membership-sites) and the notes on logged-in users in the Page Cache section of this guide.

#### Polls

With `Enable Polls` turned on in the widget customization settings, a poll button is added to the comment toolbar. Results update live for everyone viewing the post. See the [Polls documentation](/guide-polls.html).
