本指南介绍如何将 FastComments 实时评论组件添加到内容存储在 Storyblok 中的网站或应用。

Storyblok 是一个无头 CMS，不负责渲染公开站点。该组件被添加到从 Content Delivery API 获取故事并进行渲染的前端中，每个评论线程都与故事的 UUID 绑定，而不是与其 slug 或 URL 绑定。Storyblok 自带的评论功能（从 Visual Editor 中每个字段上的评论按钮打开）是空间成员之间关于故事内容的讨论，不会向站点访客展示。

本教程需要一个 FastComments 账户。[你可以在此创建账户。](https://fastcomments.com/auth/tenant-signup?packageId=flex)