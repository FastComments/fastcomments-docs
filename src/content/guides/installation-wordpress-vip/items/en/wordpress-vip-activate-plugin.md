WordPress VIP recommends activating plugins in code. A plugin that is not activated in code can be activated on the `Plugins` screen of the WordPress admin.

#### Activate in Code

Add the following line to `/client-mu-plugins/plugin-loader.php` and commit it on the same branch as the plugin:

[inline-code-attrs-start title = '/client-mu-plugins/plugin-loader.php'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wpcom_vip_load_plugin( 'fastcomments/fastcomments-wordpress-plugin.php' );
[inline-code-end]

The path to the main file is required. `wpcom_vip_load_plugin( 'fastcomments' )` looks for `fastcomments/fastcomments.php` or `fastcomments/plugin.php`, and the plugin has neither file.

After the deployment, the `Plugins` screen shows FastComments as enabled via code, without `Activate` and `Deactivate` links.

Activation hooks do not run for plugins activated in code ([Activate a plugin through code](https://docs.wpvip.com/plugins/activate-plugins-through-code/)). The FastComments plugin does not depend on its activation hook. It creates its database tables and schedules its sync event on the first WordPress request after it is loaded, so it does not have to be activated on the `Plugins` screen first.

#### Activate on the Plugins Screen

Without the line in `plugin-loader.php`, go to `Plugins` in the WordPress admin of each environment and click `Activate` under FastComments. This activation is stored in the environment's database, so a data sync from another environment overwrites it.

#### Multisite

A plugin loaded with `wpcom_vip_load_plugin()` is active on every site of a multisite network. Each site is connected to FastComments separately, and a site does not contact FastComments until an administrator opens the FastComments setup on it. Sites that are not connected keep the WordPress comment system.

To load the plugin on selected sites only, check the site ID:

[inline-code-attrs-start title = 'Load the Plugin on Selected Network Sites'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
if ( in_array( get_current_blog_id(), array( 2, 5 ), true ) ) {
    wpcom_vip_load_plugin( 'fastcomments/fastcomments-wordpress-plugin.php' );
}
[inline-code-end]
