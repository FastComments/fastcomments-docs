该插件通过 WP-Cron 事件 `fastcomments_cron_hook` 将评论从 FastComments 复制回 WordPress 数据库。此副本用于备份以及读取 WordPress 评论的插件。评论由 FastComments 向访客展示，因此同步计划不会影响访客看到的内容。

#### 同步间隔

在插件的 `Advanced Settings` 页面上，通过 `Sync Interval` 设置选择同步运行的频率：

- 每 24 小时（默认）
- 每小时
- 每 15 分钟
- 每 5 分钟

#### Kinsta 如何运行 WP-Cron

Kinsta 在每个站点上运行服务器 cron 任务，每 15 分钟运行一次 WP-Cron（[Kinsta：如何禁用 WP-Cron](https://kinsta.com/blog/disable-wp-cron/)）。WordPress 也会在到达 WordPress 的页面请求期间运行 WP-Cron，除非在 `wp-config.php` 中将 `DISABLE_WP_CRON` 设置为 `true`。从 Kinsta 页面缓存提供的页面不会到达 WordPress。

使用服务器 cron，每日、每小时和 15 分钟的间隔无需进一步配置即可按计划运行。5 分钟间隔的运行频率仅与 WP-Cron 的运行频率相同。Kinsta 支持可以为站点降低服务器 cron 间隔，Kinsta 允许的服务器 cron 任务的最小间隔为 5 分钟（[Kinsta 文档：Cron 任务](https://kinsta.com/docs/wordpress-hosting/site-management/cron-jobs/)）。

#### 初始评论上传

在设置过程中，当设置页面打开时，插件会将现有的 WordPress 评论上传到 FastComments。如果设置页面在上传完成前被关闭，上传将通过一次性 WP-Cron 事件继续进行，因此每次 WP-Cron 运行时都会推进：每 15 分钟一次（来自 Kinsta 的服务器 cron），或在到达 WordPress 的请求时更快。请保持设置页面打开，直到上传完成。

#### 手动运行同步

可以随时从插件仪表板通过 `Manually Sync` 启动同步，如 [WordPress 指南](/guide-installation-wordpress.html) 中所述。通过 SSH，WP-CLI 可以直接运行该事件：

[inline-code-attrs-start title = '使用 WP-CLI 运行 FastComments 同步'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wp cron event run fastcomments_cron_hook
[inline-code-end]