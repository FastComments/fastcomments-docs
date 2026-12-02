本指南将 FastComments 实时评论组件添加到一个内容由 Sanity 管理的网站。Sanity 负责存储内容并通过其 API 提供内容，但不渲染公开的网站，因此该组件需要添加到渲染 Sanity 文档的前端应用中。每个评论线程由文档的 `_id` 标识，因此当文档的 slug 或 URL 发生变化时，评论线程仍会保持与该文档的关联。

Sanity 本身不为网站访客提供评论功能。Sanity Studio 包含一个 Comments 功能（Growth 计划可用），允许 Studio 用户在编辑内容时对字段和文本进行评论。这些评论面向内容团队，不会显示在公开网站上。

本教程需要一个 FastComments 账户。[你可以在此处创建账户。](https://fastcomments.com/auth/tenant-signup?packageId=flex)