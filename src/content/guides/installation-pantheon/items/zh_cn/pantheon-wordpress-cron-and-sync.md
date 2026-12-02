该插件通过 WP-Cron 事件 `fastcomments_cron_hook` 将 FastComments 中的评论复制回 WordPress 数据库。此副本用于备份以及供读取 WordPress 评论的插件使用。评论由 FastComments 向访客展示，因此同步计划不会影响访客看到的内容。

#### 同步间隔

在插件的 `Advanced Settings` 页面上，通过 `Sync Interval` 设置选择同步运行的频率：

- 每 24 小时（默认）
- 每小时
- 每 15 分钟
- 每 5 分钟

#### Pantheon 如何运行 WP-Cron

Pantheon 的 WordPress upstream 在页面请求时禁用了 WP-Cron。Pantheon Cron 改为在每个环境上每小时运行一次 `wp cron event run --due-now`。它不会在处于空闲状态且已停止运行的环境上运行，且每次 cron 运行最多持续 180 秒（[Pantheon 文档：WordPress 的 Cron](https://docs.pantheon.io/guides/wordpress-developer/wordpress-cron)）。

`Every 24 hours` 和 `Every hour` 间隔会按计划通过 Pantheon Cron 运行。`Every 15 minutes` 和 `Every 5 minutes` 间隔最多每小时运行一次，除非有外部服务调用该站点的 cron。要更频繁地运行 cron，Pantheon 的文档描述了在 `wp-config-pantheon.php` 的 `require_once` 之前的 `wp-config.php` 中禁用 WP-Cron，并从外部 cron 服务调用 `https://example.com/wp-cron.php?doing_wp_cron`，例如每 15 分钟一次。

在 WordPress Multisite 上，Pantheon Cron 默认被禁用，标准 WP-Cron 会在页面请求时运行。

#### 初始评论上传

在设置过程中，只要设置页面处于打开状态，插件就会将现有的 WordPress 评论上传到 FastComments。如果上传完成之前关闭了设置页面，上传将通过一次性 WP-Cron 事件继续进行，而在 Pantheon 上这些事件会通过 Pantheon Cron 每小时运行一次。请保持设置页面打开，直到上传完成。

#### 手动运行同步

可以随时从插件仪表板通过 `Manually Sync` 启动同步，如 [WordPress 指南](/guide-installation-wordpress.html) 中所述。使用 Terminus，可以运行某个环境的到期 WP-Cron 事件：

[inline-code-attrs-start title = '使用 Terminus 运行到期的 Cron 事件'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
terminus wp <site>.live -- cron event run --due-now
[inline-code-end]