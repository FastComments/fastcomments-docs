在 WordPress 管理后台，进入 `Plugins > Add Plugin`，搜索 `FastComments`，点击 `Install Now`，然后点击 `Activate`。在管理菜单中点击 `FastComments` 并完成设置，这会将网站连接到您的 FastComments 账户，并可以上传网站现有的 WordPress 评论。设置、审核、通知和 SSO 在 [WordPress 指南](/guide-installation-wordpress.html) 中有详细说明。

设置完成后，插件会将 WordPress 评论模板的输出替换为 FastComments 组件。这适用于所有输出评论模板的地方，包括主题的文章模板和 Elementor 的 Post Comments 组件。Elementor 中不会添加任何 FastComments 代码。

每篇文章都有其自己的评论线程，由 WordPress 文章 ID 标识。在主题模板和 Elementor 模板之间切换，或更改文章的 URL，都不会改变该评论线程。