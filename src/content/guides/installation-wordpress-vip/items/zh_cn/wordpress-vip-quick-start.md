1. 将 FastComments 插件添加到应用程序的 wpcomvip GitHub 仓库的 `/plugins` 目录中，具体方法见 [将插件添加到仓库](#wordpress-vip-add-plugin)。
2. 通过在 `/client-mu-plugins/plugin-loader.php` 中添加 `wpcom_vip_load_plugin( 'fastcomments/fastcomments-wordpress-plugin.php' );` 来激活它。
3. 为防止生产数据库的副本发布到生产评论线程，请在 `/vip-config/vip-config.php` 中为非生产环境定义 `FASTCOMMENTS_SAFE_MODE`，具体方法见 [环境与数据同步](#wordpress-vip-environments)。
4. 将更改合并到部署到非生产环境的分支，进行测试，然后再将其合并到部署到生产环境的分支。
5. 在生产环境的 WordPress 管理后台中，点击菜单中的 `FastComments` 并完成设置。
6. 在[域名配置页面](https://fastcomments.com/auth/my-account/configure-domains)上添加该站点的域名。
7. 清除应立即显示新评论区的文章的页面缓存。其他页面会在其缓存条目过期后更新，默认为 30 分钟。