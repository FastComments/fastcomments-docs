PressCACHE is Pagely's NGINX-based page cache. The FastComments widget is rendered in the visitor's browser: the cached HTML contains a `<div id="fastcomments-widget">` element and a script that loads from `cdn.fastcomments.com` (`cdn-eu.fastcomments.com` for EU accounts). For visitors who are not logged in to WordPress, the widget configuration in the page identifies only the post, so the same cached page can be served to all of them. New comments appear without a cache purge.

#### Purging the Cache After Activation

Pages cached before the plugin was activated still contain the theme's previous comment section. PressCACHE [purges relevant pages automatically](https://support.pagely.com/hc/en-us/articles/212827958-What-Is-PressCACHE-and-How-Does-It-Work) when a post is modified or published, but activating a plugin does not modify any post. Purge all cached pages once after the FastComments setup finishes, using one of the methods in Pagely's [purge instructions](https://support.pagely.com/hc/en-us/articles/200236950-How-Do-I-Purge-All-the-Cached-Pages-Assets-for-My-Site):

- WordPress admin: click `Pagely`, then `App Dashboard`, and press `Purge All Caches + CDN`.
- Atomic control panel: click `Apps` in the left menu, select the app, click the CDN icon below the app's name, and click `Purge Cache`. The `Last Purged` date updates to the current time.
- WP-CLI over SSH, from the site's home directory ([Clearing Your WordPress Site's Cache with WP-CLI](https://support.pagely.com/hc/en-us/articles/360030638852-Clearing-Your-WordPress-Site-s-Cache-with-WP-CLI)):

[inline-code-attrs-start title = 'Purge the Pagely Page Cache and CDN'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wp pagely purge-nginx '*'
wp pagely purge-cdn
[inline-code-end]

#### Logged-In Users and SSO

When the plugin's SSO option is enabled, each page includes an SSO payload for the WordPress user who is logged in. PressCACHE does not serve cached pages to visitors who are logged in to WordPress ([What Is PressCACHE and How Does It Work](https://support.pagely.com/hc/en-us/articles/212827958-What-Is-PressCACHE-and-How-Does-It-Work)), so a page that contains one user's SSO payload is not served to another visitor.

Pagely can set up [custom cache keys](https://support.pagely.com/hc/en-us/articles/26510177053339-Does-Pagely-Allow-Custom-Caching-Rules), including a key that serves cached pages to logged-in users. Do not use a rule that caches pages for logged-in users while FastComments SSO is enabled.

#### PressCDN

[PressCDN](https://support.pagely.com/hc/en-us/articles/360006614192-PressCDN) delivers the site's static assets, such as CSS, JavaScript, images, and fonts. The FastComments script and the widget's API requests go to FastComments servers, not to the site's domain, so PressCDN does not cache them.
