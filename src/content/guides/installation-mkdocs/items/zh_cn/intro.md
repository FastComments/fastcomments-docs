本指南介绍如何将 FastComments 实时评论组件添加到使用 MkDocs 构建的文档站点中。

MkDocs 本身不包含评论系统。该组件通过 `theme.custom_dir` 设置添加，此设置会用项目中的一个文件夹来覆盖主题的各个模板。已安装的主题本身不会被修改。

具体操作步骤取决于 `mkdocs.yml` 中设置的主题：

- 对于 Material for MkDocs（`name: material`），请从 [步骤 1：配置覆盖文件夹](#mkdocs-material-step-1) 开始。
- 对于 MkDocs 自带的主题（`name: mkdocs` 和 `name: readthedocs`），请参阅 [为 mkdocs 和 readthedocs 主题添加评论](#mkdocs-built-in-themes)。

Material for MkDocs 的维护者已宣布该主题将于 2027 年 5 月 5 日停止维护（[即将发生的变更](https://zensical.org/upcoming-changes/#material-for-mkdocs)）。本指南中的步骤适用于版本 9。

使用本指南需要一个 FastComments 账户。[你可以在此处创建账户。](https://fastcomments.com/auth/tenant-signup?packageId=flex)