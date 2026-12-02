该插件通过 WP-Cron 事件 `fastcomments_cron_hook` 将 FastComments 中的新评论、编辑和删除同步到 WordPress 数据库。同步间隔可在 FastComments 插件页面的 `Advanced Settings` 下的 `Sync Interval` 中设置：每 24 小时（默认）、每小时、每 15 分钟或每 5 分钟。大规模的初始评论导入也会通过一次性的 WP-Cron 事件在后台继续进行。

#### Pagely 如何运行 WP-Cron

在 Pagely 上，WP-Cron 不会在页面加载时运行。在 VPS 套餐上，服务器级别的 cron 默认每三分钟运行一次 WordPress 计划任务，且该间隔可以调整（[Does Pagely Have Any Cron Mechanisms](https://support.pagely.com/hc/en-us/articles/25607838359707-Does-Pagely-Have-Any-Cron-Mechanisms)）。无论页面是否从缓存提供，FastComments 同步都会按计划运行，最多在到期后约三分钟内执行。无需进行任何配置更改。

WordPress 仪表板可能会显示一条通知，说明 `DISABLE_WP_CRON` 已设置为 true 且计划任务未运行。Pagely 将此通知记录为预期行为：计划任务由服务器 cron 代替运行（[WordPress Cron Disabled Warnings](https://support.pagely.com/hc/en-us/articles/4404438680603-WordPress-Cron-Disabled-Warnings)）。

#### 检查同步事件

通过 SSH，使用 WP-CLI 列出同步事件及其下次运行时间，或立即运行它：

[inline-code-attrs-start title = '检查 FastComments 同步事件'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
wp cron event list --hook=fastcomments_cron_hook
wp cron event run fastcomments_cron_hook
[inline-code-end]

也可以在 FastComments 插件页面上通过 `Manually Sync` 启动同步。