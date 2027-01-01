本指南介绍如何将 FastComments 实时评论组件添加到 Wagtail 网站。组件代码放置在页面模板所包含的 Django 模板中，因此每个 Wagtail 页面都会拥有自己的评论线程。

Wagtail 自带的评论功能是供编辑人员在后台管理界面中使用的，并不会为公开网站添加评论。参见 [Wagtail Admin Comments](#wagtail-admin-comments)。

安装需要访问项目的模板。可选的每页设置还需要修改页面模型并进行数据库迁移。

本指南需要一个 FastComments 账户。[你可以在此处创建账户。](https://fastcomments.com/auth/tenant-signup?packageId=flex)