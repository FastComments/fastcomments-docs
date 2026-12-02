本指南介绍如何将 FastComments 实时评论组件添加到使用 Hexo 构建的网站的文章中。

Hexo 本身不包含评论系统。主题通过各自的模板和配置来添加评论。本指南中的方法使用 Hexo 的 injector API，通过网站 `scripts` 文件夹中的脚本来实现，因此无需编辑主题文件，并且适用于任何主题。

本教程需要一个 FastComments 账户。[你可以在此处创建账户。](https://fastcomments.com/auth/tenant-signup?packageId=flex)