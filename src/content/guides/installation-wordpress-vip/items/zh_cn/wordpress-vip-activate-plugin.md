WordPress VIP 建议通过代码激活插件。未通过代码激活的插件可以在 WordPress 管理后台的 `Plugins` 页面激活。

#### 通过代码激活

将以下代码行添加到 `/client-mu-plugins/plugin-loader.php`，并在与插件相同的分支上提交：

[inline-code-attrs-start title = '/client-mu-plugins/plugin-loader.php'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wpcom_vip_load_plugin( 'fastcomments/fastcomments-wordpress-plugin.php' );
[inline-code-end]

必须提供主文件的路径。`wpcom_vip_load_plugin( 'fastcomments' )` 会查找 `fastcomments/fastcomments.php` 或 `fastcomments/plugin.php`，而该插件没有这两个文件。

部署完成后，`Plugins` 页面会显示 FastComments 已通过代码启用，且没有 `Activate` 和 `Deactivate` 链接。

对于通过代码激活的插件，激活钩子不会运行（[通过代码激活插件](https://docs.wpvip.com/plugins/activate-plugins-through-code/)）。FastComments 插件不依赖其激活钩子。它在加载后的第一个 WordPress 请求中创建数据库表并安排同步事件，因此无需先在 `Plugins` 页面上激活。

#### 在 Plugins 页面激活

如果没有 `plugin-loader.php` 中的那行代码，请进入每个环境的 WordPress 管理后台的 `Plugins` 页面，并在 FastComments 下方点击 `Activate`。此激活信息存储在该环境的数据库中，因此从其他环境进行的数据同步会覆盖它。

#### 多站点

通过 `wpcom_vip_load_plugin()` 加载的插件在多站点网络中的每个站点上都是激活的。每个站点分别连接到 FastComments，且在管理员打开该站点的 FastComments 设置之前，站点不会联系 FastComments。未连接的站点将继续使用 WordPress 评论系统。

要仅在选定的站点上加载插件，请检查站点 ID：

[inline-code-attrs-start title = '在选定的网络站点上加载插件'; type = 'php'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
if ( in_array( get_current_blog_id(), array( 2, 5 ), true ) ) {
    wpcom_vip_load_plugin( 'fastcomments/fastcomments-wordpress-plugin.php' );
}
[inline-code-end]