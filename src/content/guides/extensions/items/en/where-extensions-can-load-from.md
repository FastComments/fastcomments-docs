The comment widget only loads an extension when its script comes from a place your account allows. Otherwise the extension is skipped and the
rest of the widget loads normally.

An extension loads when its `path` is one of the following:

- On a domain configured for your account, on the <a href="https://fastcomments.com/auth/my-account/configure-domains" target="_blank">My Domains</a> page.
- A script you added to your allowed scripts.
- On a domain you added to your allowed domains, or a subdomain of it.
- On `localhost`, for development.

#### Allowing Scripts and Domains

If you host your extensions somewhere other than your own site, for example on a CDN, add that place on
the <a href="https://fastcomments.com/auth/my-account/extension-sources" target="_blank">Extension Sources</a> page. This page is not in the
dashboard menu. You can also find it by typing `extension` in the search box at the top of the dashboard. You must be an account administrator
to open it.

[app-screenshot-start url='/auth/my-account/extension-sources'; selector = '.content'; alt='Extension Sources page with a list of allowed scripts and a list of allowed domains, each with a field to add another'; title='Extension Sources' app-screenshot-end]

There are two lists:

- **Allowed Scripts** allows one script by its full `https` address, such as `https://cdn.jsdelivr.net/gh/my-company/my-extension@1.0.0/my-extension.min.js`.
  The query string is ignored, so you can still add something like `?v=2` to the `path` to get past caches.
- **Allowed Domains** allows every script on a domain and its subdomains, such as `static.example.com`.

Each list can have up to 100 entries. They are not billed as domains, and the comment widget can't be used on them unless they are also
configured under My Domains.

Changes can take up to a minute to take effect.

#### Public CDNs

Extensions can read and change everything in the comment widget, so only allow places you trust.

Public CDNs and file hosts such as `cdn.jsdelivr.net`, `unpkg.com` and `raw.githubusercontent.com` can't be added as a domain, because anyone
can publish a script there. Add the address of your script to Allowed Scripts instead, and include a version in it if the CDN supports that.

#### Using the API

Both lists are part of the `Tenant` object, as `allowedExtensionScripts` and `allowedExtensionDomains`. You can set them
when <a href="/guide-api.html#tenant-post">creating</a> or <a href="/guide-api.html#tenant-patch">updating</a> a tenant.

#### My Extension Does Not Load

Check that:

- The `path` starts with `https://`.
- The domain in the `path` is configured for your account, or the script or its domain is listed on the Extension Sources page.
- The `tenantId` in the widget configuration is the account you added it to.
- The address in Allowed Scripts has the same path as the one you use, including upper and lower case letters.
