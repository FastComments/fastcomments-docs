本指南介绍如何将 FastComments 实时评论组件添加到使用 Pelican 构建的网站的文章中。

Pelican 生成静态页面，不存储评论。其默认主题 `notmyidea` 内置了对 Disqus 的支持。如果您的网站使用该主题，请参阅[移除 Disqus 评论](#pelican-remove-disqus)。

本指南中的方法使用 Pelican 的 `THEME_TEMPLATES_OVERRIDES` 设置，通过项目中的一个文件夹来扩展主题的文章模板。不会直接编辑已安装的主题，因此在主题更新时更改仍然保留。

本指南需要一个 FastComments 账户。[您可以在此处创建账户。](https://fastcomments.com/auth/tenant-signup?packageId=flex)