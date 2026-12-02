The FastComments widget loads only on domains listed on the [domain configuration page](https://fastcomments.com/auth/my-account/configure-domains) of your account. Add every domain the site is opened on, including production, staging, and preview hostnames.

#### Preview URLs

An app without a primary domain is served on a `*.pressdns.com` subdomain in preview mode, and all caching is disabled on preview URLs ([Understanding Preview Mode](https://support.pagely.com/hc/en-us/articles/360034968292-Understanding-Preview-Mode)). To test FastComments on a preview URL, add that hostname on the domain configuration page.

#### Staging Sites

A Pagely staging site is a separate app with its own primary domain, typically a subdomain such as `staging.example.com` ([Creating a Staging Environment](https://support.pagely.com/hc/en-us/articles/115001622571-Creating-a-Staging-Environment)). Add the staging domain on the domain configuration page.

[Pagely Sync](https://support.pagely.com/hc/en-us/articles/203115924-Cloning-WordPress-Sites-with-Pagely-Sync) copies both the files and the database, so a staging site cloned from production keeps the FastComments plugin settings. The staging site then uses the same FastComments account and loads the same comment threads as production, because the plugin identifies each thread by the WordPress post ID. Comments posted on staging appear on the production site. Remove test comments from the FastComments moderation page after testing.

The copied database also contains the token that connects the plugin to FastComments, so the staging site runs its own comment sync with the same account. Deactivate the plugin on staging when it is not being tested. Deactivating it removes the token from the staging database and stops the sync there. It does not change the production site.

#### Domain Aliases

If the site responds on additional domains added in Atomic under the app's `Domains` tab ([Adding Domain Aliases in Atomic](https://support.pagely.com/hc/en-us/articles/200237610-Adding-Domain-Aliases-in-Atomic)), such as `www.example.com`, add each alias on the domain configuration page as well.
