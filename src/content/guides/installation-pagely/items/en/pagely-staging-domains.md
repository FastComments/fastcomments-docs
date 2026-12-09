The FastComments widget loads only on domains listed on the [domain configuration page](https://fastcomments.com/auth/my-account/configure-domains) of your account. Add every domain the site is opened on, including production, staging, and preview hostnames.

#### Preview URLs

An app without a primary domain is served on a `*.pressdns.com` subdomain in preview mode, and all caching is disabled on preview URLs ([Understanding Preview Mode](https://support.pagely.com/hc/en-us/articles/360034968292-Understanding-Preview-Mode)). To test FastComments on a preview URL, add that hostname on the domain configuration page.

#### Staging Sites

A Pagely staging site is a separate app with its own primary domain, typically a subdomain such as `staging.example.com` ([Creating a Staging Environment](https://support.pagely.com/hc/en-us/articles/115001622571-Creating-a-Staging-Environment)). Add the staging domain on the domain configuration page.

[Pagely Sync](https://support.pagely.com/hc/en-us/articles/203115924-Cloning-WordPress-Sites-with-Pagely-Sync) copies both the files and the database, so a staging site cloned from production keeps the FastComments plugin settings and the token that connects the plugin to your FastComments account. The staging site loads the same comment threads as production, because the plugin identifies each thread by the WordPress post ID.

Since version 3.20.0, the plugin detects that the site runs at a different address than the one it was connected at. It stops syncing comments and users on that site and shows a notice in the WordPress admin with three choices:

- `This is a copy`: sync stays off and comments are read-only on this site. Use this for a staging site.
- `The site moved`: the connection moves to this address and sync resumes here. The site at the old address stops syncing.
- `This is a new site`: the site is disconnected from FastComments and setup starts again. Comments in WordPress are kept.

Until an administrator chooses, visitors to the staging site can still post comments, and those comments appear on the production site. The exception is a site where WordPress reports an environment type other than `production`. Comments are read-only there before a choice is made. Choose `This is a copy` after each clone to a new staging address.

To keep a site paused regardless of its address, add `define('FASTCOMMENTS_SAFE_MODE', true);` to its `wp-config.php`. Sync stays off and comments are read-only until the line is removed.

#### Domain Aliases

If the site responds on additional domains added in Atomic under the app's `Domains` tab ([Adding Domain Aliases in Atomic](https://support.pagely.com/hc/en-us/articles/200237610-Adding-Domain-Aliases-in-Atomic)), such as `www.example.com`, add each alias on the domain configuration page as well.
