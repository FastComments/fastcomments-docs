The WordPress VIP page cache stores `200` responses for 30 minutes by default ([Default page cache responses](https://docs.wpvip.com/caching/page-cache/default-responses/)). The FastComments widget is rendered in the visitor's browser: the cached HTML contains a `<div id="fastcomments-widget">` element and a script that loads from `cdn.fastcomments.com` (`cdn-eu.fastcomments.com` for EU accounts). For visitors who are not logged in to WordPress, the widget configuration in the page identifies only the post, so the same cached page can be served to all of them. New comments appear without purging the cache.

#### Logged-In Users and SSO

When the plugin's SSO option is enabled, each page includes an SSO payload for the WordPress user who is logged in. Requests by logged-in WordPress users bypass the page cache, so a page that contains one user's SSO payload is not served to another visitor.

The same rule applies to the plugin's setup page and its REST API requests, which are sent with the administrator's login cookie.

#### Purging the Cache After Setup

Pages cached before the FastComments setup was completed contain the theme's previous comment section until their cache entry expires. To update specific pages immediately, use one of the [page cache purge tools](https://docs.wpvip.com/how-tos/flush-the-page-cache/):

- WordPress admin toolbar: open the post while logged in and click `Purge Page Cache`.
- WordPress admin: go to `VIP > Purge Cache`, select `Purge a specific URL`, and enter the full URL.
- VIP Dashboard: select the environment, go to `Performance > Cache`, enter up to 4,000 URLs, one per line, and select `Purge`.
- VIP-CLI: pass the URLs to `cache purge-url`:

[inline-code-attrs-start title = 'Purge Posts with VIP-CLI'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
vip @<app>.<env> cache purge-url https://example.com/first-post/ https://example.com/second-post/
[inline-code-end]

`VIP > Purge Cache` also has an option to purge the cache of the entire site. WordPress VIP warns that a full purge can cause temporary instability and performance issues. Cached pages are updated within 30 minutes without it.
