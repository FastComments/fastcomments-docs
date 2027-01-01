在生产环境上运行设置，因为其数据库包含站点当前的评论。

在 WordPress 管理后台，点击菜单中的 `FastComments`。设置需要具有 `manage_options` 权限的用户，例如管理员。它会询问您的账户是否位于欧盟，将站点连接到 FastComments 账户，并可以上传站点现有的 WordPress 评论。请保持设置页面打开，直到上传完成。每个设置步骤都在 [WordPress 指南](/guide-installation-wordpress.html) 中有说明。

如果站点尚未上线，请在运行设置之前将其自定义域名设置为主域名。插件在连接时会记录站点的地址，之后更改地址会暂停同步，直到管理员确认。参见 [环境与数据同步](#wordpress-vip-environments)。

#### 原生 WordPress 评论

设置完成后，FastComments 组件将显示在主题评论区域的位置。对 `wp-comments-post.php` 的请求以及通过 WordPress REST API 创建评论的操作将被拒绝并返回 `403` 响应。评论在 FastComments 中进行审核，WordPress 管理菜单中的 `Comments` 项将被 `FastComments` 替换。

过滤原生 WordPress 评论表单的垃圾评论插件（如 Akismet）不会检查通过 FastComments 发布的评论。FastComments 有自己的[垃圾评论检测](/guide-moderation.html#spam-detection)。

在 WordPress 中关闭了 `Allow comments` 的文章，如果主题为该文章输出其评论模板，则会将现有评论显示为只读。