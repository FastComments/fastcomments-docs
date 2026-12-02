Craft CMS 本身不包含评论系统。通过将实时评论小部件代码放置在渲染条目的 Twig 模板中，即可将 FastComments 添加到 Craft 网站，这样每个条目都会拥有自己的评论线程。

本指南中的模板代码使用 Craft 4 和 Craft 5 中可用的 Twig 和条目属性。编辑模板需要访问项目的 `templates/` 文件夹。

本指南需要一个 FastComments 账户。[您可以在此处创建账户。](https://fastcomments.com/auth/tenant-signup?packageId=flex)