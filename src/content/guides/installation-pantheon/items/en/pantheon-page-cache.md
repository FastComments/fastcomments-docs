Pantheon's Global CDN caches full pages. FastComments works with it without cache rules or exclusions, on both WordPress and Drupal.

#### Anonymous Visitors

The WordPress plugin and the Drupal module output a container element and a script that loads from `cdn.fastcomments.com` and calls `FastCommentsUI`. Comments are loaded in the visitor's browser, not rendered into the HTML. The widget configuration in the page is the same for every anonymous visitor of a page, so cached pages are correct for all anonymous visitors, and new comments appear without clearing the cache.

The Drupal module also adds the `user` cache context and the `config:fastcomments.settings` cache tag to its output, so Drupal's own render cache varies the widget per user and invalidates it when the module settings are saved.

#### Logged-In Users and SSO

With SSO enabled, the page HTML contains the SSO payload of the logged-in user. The Global CDN does not cache requests that carry a session cookie. Pantheon's list of cache-busting cookie patterns includes ([Pantheon Docs: Working with Cookies](https://docs.pantheon.io/cookies)):

- `S+ESS[a-z0-9]+`, which matches Drupal's `SESS` and `SSESS` session cookies.
- `wordpress[A-Za-z0-9_]*`, which matches WordPress's `wordpress_logged_in_` cookie.

Requests from logged-in users bypass the cache, so an SSO payload is never stored in a cached page or served to another visitor. The cookie list is set by Pantheon for the whole platform and cannot be changed per site.

#### Clearing the Cache

Clear the cache of an environment after enabling, configuring, or removing FastComments on it:

- In the Site Dashboard, open the environment and click `Clear Caches`. This clears the environment's caches and the Global CDN.
- With Terminus:

[inline-code-attrs-start title = 'Clear the Live Cache'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus env:clear-cache <site>.live
[inline-code-end]

When deploying to Live from the dashboard, the `Clear Caches` option clears the cache as part of the deploy. Widget customizations made in the FastComments dashboard do not require clearing the cache, because the widget loads them in the browser.
