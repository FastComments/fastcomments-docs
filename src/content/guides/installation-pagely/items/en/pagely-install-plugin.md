In the WordPress admin, go to `Plugins > Add Plugin`, search for `FastComments`, click `Install Now`, and then `Activate`. The plugin can also be downloaded from [wordpress.org](https://wordpress.org/plugins/fastcomments/) and uploaded with `Plugins > Add Plugin > Upload Plugin`.

After activation, click `FastComments` in the admin menu. The setup asks whether your account is in the EU, connects the site to a FastComments account, and can upload the site's existing WordPress comments. Keep the setup page open until the upload finishes. Each setup step, as well as moderation, notifications, and SSO, is described in the [WordPress guide](/guide-installation-wordpress.html).

#### Pagely Plugin Policies

FastComments is not on Pagely's [list of disallowed plugins](https://support.pagely.com/hc/en-us/articles/201255990-Which-Plugins-and-Themes-Are-Allowed).

Pagely [updates WordPress plugins automatically](https://support.pagely.com/hc/en-us/articles/200237360-How-Does-Pagely-Handle-WordPress-Core-Plugin-Updates), so new releases of the FastComments plugin are installed without manual updates.

#### Network Requirements

All communication between the plugin and FastComments is outbound HTTPS from the WordPress server to `fastcomments.com`, or `eu.fastcomments.com` for EU accounts. Comments are synced back to WordPress by the WordPress server polling FastComments, so FastComments does not open inbound connections to the site. Pagely requires a support ticket and an IP allowlist entry in its WAF only for [inbound connections from external systems](https://support.pagely.com/hc/en-us/articles/25637195445019-Does-Pagely-Support-Custom-Scripts-Using-API-Connections-to-Connect-to-Our-External-CRM), so no request to Pagely support is needed for FastComments.
