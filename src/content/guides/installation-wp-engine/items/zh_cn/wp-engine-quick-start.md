1. 在 WP Engine 环境的 WordPress 管理后台中，前往 `Plugins > Add Plugin`，搜索 `FastComments`，然后安装并激活该插件。
2. 在管理菜单中点击 `FastComments` 并完成设置。
3. 在[域名配置页面](https://fastcomments.com/auth/my-account/configure-domains)上添加站点的域名，以及你用于测试的任何环境的 `environmentname.wpenginepowered.com` 域名。
4. 在 WordPress 管理后台中通过 `WP Engine > Caching > Clear All Caches` 清除页面缓存，以便缓存页面加载评论组件。
5. 在[评论审核设置](https://fastcomments.com/auth/my-account/moderate-comments/settings)页面上选择评论的审核方式以及垃圾评论的处理方式。
6. 在[评论审核员](https://fastcomments.com/auth/my-account/moderate-comments/moderators)页面上添加负责审核评论的人员。
7. 在 WP Engine 用户门户中，在该环境的 `Utilities` 页面下开启 `Alternate cron`，以便评论同步按计划运行。