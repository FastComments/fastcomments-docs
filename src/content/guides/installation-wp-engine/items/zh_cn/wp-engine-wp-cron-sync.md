该插件通过 WP-Cron 事件 `fastcomments_cron_hook` 将 FastComments 的新评论、编辑和删除操作复制到 WordPress 数据库中。同步间隔可在 FastComments 插件页面的 `Advanced Settings` 下的 `Sync Interval` 中设置：每 24 小时（默认）、每小时、每 15 分钟或每 5 分钟。大规模的初始评论导入也会通过一次性 WP-Cron 事件在后台继续进行。

#### 默认 WP-Cron 行为

默认情况下，WP-Cron 在页面加载时检查到期的事件，因此事件只在网站有流量时才会运行。WP Engine 文档指出低流量是事件错过计划时间的最常见原因（[Event Scheduling and wp-cron](https://wpengine.com/support/wp-cron-wordpress-scheduling/)）。从页面缓存提供的页面浏览量不会经过 PHP 处理，也不会触发 WP-Cron，因此在大多数匿名流量被缓存的网站上，FastComments 同步可能会晚于所选间隔运行。

#### 启用 Alternate Cron

WP Engine 的 Alternate Cron 是服务器上的一项服务，它每分钟请求一次 `wp-cron.php` 并运行到期的事件。请在插件处于活动状态的每个环境中启用它：

1. 在 WP Engine User Portal 中，进入 `Sites` 页面并选择环境。
2. 点击左侧菜单中的 `Utilities`。您可能需要展开 `Advanced` 下拉菜单。
3. 打开 `Alternate cron` 开关。

Alternate Cron 会在环境的 `wp-config.php` 中设置 `define( 'DISABLE_WP_CRON', true );`。手动添加该行并不会启用 Alternate Cron。

Alternate Cron 可与 WP Engine 的密码保护功能配合使用。它不适用于使用其他方法（如基本身份验证）保护的环境，因为 `wp-cron.php` 必须保持可公开访问。WP-Cron 在使用基本身份验证的网站上也无法工作。

#### 检查同步事件

通过 SSH，使用 WP-CLI 列出同步事件及其下次运行时间，或立即运行它：

[inline-code-attrs-start title = '检查 FastComments 同步事件'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wp cron event list --hook=fastcomments_cron_hook
wp cron event run fastcomments_cron_hook
[inline-code-end]

也可以在 FastComments 插件页面上通过 `Manually Sync` 启动同步。