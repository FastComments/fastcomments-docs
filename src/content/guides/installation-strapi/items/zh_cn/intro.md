本指南将 FastComments 实时评论组件添加到一个内容由 Strapi 管理的网站。Strapi 是一个无头 CMS，不负责渲染页面，因此该组件需要添加到渲染 Strapi 条目的前端应用中。每个评论线程由条目的 `documentId` 标识，因此当条目的 slug 或 URL 发生变化时，评论线程仍会与该条目保持关联。

Strapi 本身不包含面向网站访客的评论系统。Strapi Marketplace 上列有一些用于此目的的第三方插件，例如 Comments（`strapi-plugin-comments`，由 Sensinum 维护），它将评论作为内容类型存储在 Strapi 数据库中。FastComments 则将评论存储在 FastComments 服务器上，无需任何 Strapi 插件。

本教程需要一个 FastComments 账户。[你可以在此处创建账户。](https://fastcomments.com/auth/tenant-signup?packageId=flex)