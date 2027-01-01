该插件通过 WP-Cron 事件 `fastcomments_cron_hook` 将 FastComments 中的新评论、编辑和删除操作复制到 WordPress 数据库中。此副本用于备份以及供读取 WordPress 评论的插件使用。评论通过 FastComments 向访客展示，因此同步计划不会影响访客看到的内容。

#### WordPress VIP 如何运行 Cron

WordPress VIP 使用 Cron Control 插件运行 WP-Cron 事件。一个运行器每 30 秒检查一次到期的事件，并在独立于处理 Web 请求的容器中运行它们。页面浏览不会触发 cron，且 `wp-cron.php` 已被禁用（[WP-Cron](https://docs.wpvip.com/wordpress-on-vip/cron-control/)）。

FastComments 同步使用标准的 WP-Cron 函数，无需任何 Cron Control 配置。无论站点流量或页面缓存如何，它都会按计划运行。

#### 同步间隔

间隔可在 FastComments 插件页面的 `Advanced Settings` 下的 `Sync Interval` 中设置：

- 每 24 小时（默认）
- 每小时
- 每 15 分钟
- 每 5 分钟

WordPress VIP 的文档指出，运行频率高于每 15 分钟一次的 cron 事件[可能会显著影响站点性能](https://docs.wpvip.com/technical-references/code-review/vip-warnings/)。请使用 15 分钟或更长的间隔。

#### 初始评论上传

如果在上传现有评论期间关闭了设置页面，上传将通过 `fastcomments_send_comments_continue_hook` 钩子上的一次性事件继续进行。每个事件发送评论约 15 秒，然后调度下一个事件，直到所有评论上传完毕。

#### 检查同步事件

使用 VIP-CLI，可以列出同步事件及其下次运行时间，或立即运行它：

[inline-code-attrs-start title = '检查 FastComments 同步事件'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
vip @<app>.<env> -- wp cron event list --hook=fastcomments_cron_hook
vip @<app>.<env> -- wp cron event run fastcomments_cron_hook
[inline-code-end]

在多站点网络中，添加 `--url=<site-url>` 以选择站点。

也可以从 FastComments 插件页面通过 `Manually Sync` 启动同步。在 FastComments 被暂停的环境中，该事件将退出而不进行同步，如[环境与数据同步](#wordpress-vip-environments)中所述。