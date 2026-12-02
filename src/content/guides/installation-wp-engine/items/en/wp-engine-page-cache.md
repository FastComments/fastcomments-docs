WP Engine caches pages for 600 seconds (10 minutes) by default ([Manage Server and Browser Caching](https://wpengine.com/support/cache/)). The FastComments widget is rendered in the visitor's browser: the cached HTML contains a `<div id="fastcomments-widget">` element and a script that loads from `cdn.fastcomments.com` (`cdn-eu.fastcomments.com` for EU accounts). For visitors who are not logged in to WordPress, the widget configuration in the page identifies only the post, so the same cached page can be served to all of them. New comments appear without clearing the cache.

#### Clearing the Cache After Activation

Pages cached before the plugin was activated still contain the theme's previous comment section until their cache entry expires. To update them immediately, clear the cache once after the FastComments setup finishes, using either method from [Manage Server and Browser Caching](https://wpengine.com/support/cache/):

- WordPress admin: click the `WP Engine` tab in the main menu, select `Caching`, and click `Clear All Caches`.
- User Portal: on the `Sites` page, click the environment name, select `Cache` in the left menu (under `Manage`), and choose `Clear all caches`.

`Clear All Caches` also purges Edge Full Page Cache when it is enabled.

#### Logged-In Users and SSO

When the plugin's SSO option is enabled, each page includes an SSO payload for the WordPress user who is logged in. WP Engine's default cache exclusions include any request with a cookie whose name contains `wordpress_` and has a value set, which covers the `wordpress_logged_in_` cookie, and WP Engine states that [logged-in user sessions bypass the page cache](https://wpengine.com/support/cookies-and-php-sessions/). A page that contains one user's SSO payload is therefore not served to another visitor.

The same exclusion applies to the plugin's REST API requests from the setup page, which are sent with the administrator's login cookie.

#### Edge Full Page Cache and the CDN

Edge Full Page Cache (EFPC) caches page HTML on WP Engine's network for domains on Global Edge Security or the Advanced Network. WP Engine's documentation states that EFPC does not respect custom cookie exclusions, and that pages generating personalized content in PHP, such as pages from membership and LMS plugins, may not work correctly with it. If EFPC is enabled for the domain and FastComments SSO is turned on, check that logged-in pages are not shared: log in to WordPress and open a post, then open the same post in a private browser window. The widget in the private window must not show you as logged in.

The WP Engine CDN serves the site's static assets. The FastComments script and the widget's API requests go to FastComments servers, not to the site's domain, so the WP Engine CDN does not cache them.
