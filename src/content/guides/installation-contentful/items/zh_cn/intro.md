本指南介绍如何将 FastComments 实时评论组件添加到内容存储在 Contentful 中的网站或应用。

Contentful 是一个无头 CMS，不负责渲染页面。该组件被添加到从 Content Delivery API 获取条目并进行渲染的前端中，每个评论线程都与条目的 ID 绑定，而不是与其 slug 或 URL 绑定。Contentful 自带的评论功能（位于条目编辑器的 Comments 选项卡中）是供空间成员在编辑条目时进行讨论用的，不会显示给网站的访客。

本教程需要一个 FastComments 账户。[你可以在此处创建账户。](https://fastcomments.com/auth/tenant-signup?packageId=flex)