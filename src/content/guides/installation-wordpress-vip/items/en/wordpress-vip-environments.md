A WordPress VIP application has one production environment and can have non-production environments. Each new environment has a convenience domain, a subdomain of `go-vip.net` or `go-vip.co`. A non-production environment can keep its convenience domain or use a custom domain. A production environment must have a custom domain to be launched ([Convenience domain](https://docs.wpvip.com/domains/convenience-domains/)).

#### Data Sync

A data sync copies the full database of one environment to another and replaces the source environment's domains with those of the destination ([Data sync between environments](https://docs.wpvip.com/databases/data-sync-between-environments/)). The database contains the FastComments plugin settings and the token that connects the plugin to your FastComments account. An environment synced from production loads the same comment threads as production, because the plugin identifies each thread by the WordPress post ID.

Since version 3.20.0, the plugin detects that the site runs at a different address than the one it was connected at. This detection is not affected by the domain replacement. The plugin stops syncing comments and users in that environment and shows a notice in the WordPress admin with three choices:

- `This is a copy`: sync stays off and comments are read-only in this environment. Use this for non-production environments.
- `The site moved`: the connection moves to this address and sync resumes here. The site at the old address stops syncing.
- `This is a new site`: the site is disconnected from FastComments and setup starts again. Comments in WordPress are kept.

Before a choice is made, comments are read-only on non-production environments. `wp_get_environment_type()` returns `development`, `staging`, or `local` there, and the plugin makes comments read-only at a changed address in any environment type other than `production`.

The choice is stored in the environment's database. The next data sync from production overwrites it, and the notice appears again.

#### Keep Non-Production Environments Read-Only

To pause FastComments on all non-production environments without choosing after each data sync, define `FASTCOMMENTS_SAFE_MODE` in `/vip-config/vip-config.php`:

[inline-code-attrs-start title = '/vip-config/vip-config.php'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
if ( defined( 'VIP_GO_APP_ENVIRONMENT' ) && 'production' !== VIP_GO_APP_ENVIRONMENT ) {
    define( 'FASTCOMMENTS_SAFE_MODE', true );
}
[inline-code-end]

With this constant set to `true`, sync is off, existing comments are shown as read-only, and the notice is not needed. The FastComments setup cannot be completed in an environment where the constant is `true`.

#### Test Posting on a Non-Production Environment

To test posting comments, leave `FASTCOMMENTS_SAFE_MODE` undefined in that environment. If its database was copied from a connected production environment, choose `This is a new site`. Then run the setup and connect the environment to a separate FastComments account, so that test comments are not added to production comment threads.

#### Launching a Site

Setting a custom domain as the primary domain in the VIP Dashboard replaces the convenience domain in the database. If the plugin was connected while the production environment used its convenience domain, this is an address change. Visitors can still post comments on the production environment, but the sync is paused. Choose `The site moved` in the WordPress admin to resume it.
