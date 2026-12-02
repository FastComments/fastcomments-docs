Kinsta caches full pages at the server level and, when Edge Caching is enabled, on Cloudflare's network. FastComments works with both caches without exclusions or cache rules.

#### Anonymous Visitors

The plugin outputs a `<div id="fastcomments-widget">` element and a script that loads from `cdn.fastcomments.com` and calls `FastCommentsUI`. Comments are loaded in the visitor's browser, not rendered into the HTML. For visitors who are not logged in to WordPress, the widget configuration in the page identifies only the post, so the same cached page can be served to all of them. New comments appear without clearing the cache.

#### Logged-In Users and SSO

When SSO is enabled in the plugin, the page HTML contains the SSO payload of the logged-in WordPress user. Kinsta does not serve cached pages to logged-in users:

- Kinsta's server cache detects the WordPress logged-in cookies and bypasses the cache for those requests ([Kinsta: WordPress cookies and PHP sessions](https://kinsta.com/blog/wordpress-cookies-php-sessions/)).
- Edge Caching bypasses the cache wherever a user is logged in ([Kinsta Docs: Edge Caching](https://kinsta.com/docs/wordpress-hosting/caching/edge-caching/)).

A user's SSO payload is therefore never stored in a cached page or served to another visitor. SSO setup is described in the [WordPress guide](/guide-installation-wordpress.html).

#### Clearing the Cache

Clear the cache after installing, configuring, or removing the plugin, so that cached pages pick up the change. Cached pages expire after 24 hours by default.

- In MyKinsta, go to `Sites > sitename > Caching > Server Caching` and click `Clear cache`. If Edge Caching is enabled, also clear it under `Caching > Edge Caching`, which clears only the edge cache.
- In the WordPress dashboard, click `Clear Caches` in the admin toolbar, or use the `Kinsta Cache` page in the left navigation. Both are provided by the Kinsta MU plugin, which Kinsta installs on its sites.
- With WP-CLI over SSH, run `wp kinsta cache purge --all`.

Widget customizations made in the FastComments dashboard do not require clearing the cache, because the widget loads them in the browser.
