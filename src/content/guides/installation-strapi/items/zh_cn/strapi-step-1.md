在 Strapi 5 中，文档将每个语言环境的条目的草稿版本和已发布版本组合在一起，REST API 通过 `documentId` 来标识文档。使用 `documentId` 作为 FastComments 的评论线程 ID，可以在条目的 slug、标题或 URL 发生变化时保持评论与条目的关联。

前端通常通过 slug 加载条目。本指南中的示例使用复数 API ID 为 `articles` 的集合类型和一个 `slug` 字段。请将它们替换为您自己的内容类型和字段名称。

[inline-code-attrs-start title = '通过 Slug 查找条目'; type = 'text'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
GET /api/articles?filters[slug][$eq]=hello-world
[inline-code-end]

响应在 `data` 数组中包含匹配的条目。每个条目都包含其 `documentId`：

[inline-code-attrs-start title = '响应'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{
  "data": [
    {
      "id": 12,
      "documentId": "znrlzntu9ei5onjvwfaalu2v",
      "title": "Hello World",
      "slug": "hello-world"
    }
  ],
  "meta": {
    "pagination": { "page": 1, "pageSize": 25, "pageCount": 1, "total": 1 }
  }
}
[inline-code-end]

使用 `data[0].documentId` 作为评论线程 ID。不要使用数字类型的 `id`：在 Strapi 5 中，同一文档的不同语言环境之间该值是不同的。

#### 访问 REST API

内容类型默认是私有的。要允许前端读取条目，请执行以下操作之一：

- 在管理面板中，打开 Users & Permissions 插件 > Roles，编辑 Public 角色，为该内容类型启用 `find` 操作，然后点击 Save。
- 在 Settings > Global settings > API Tokens 中创建一个只读令牌，并通过 `Authorization: Bearer <token>` 请求头发送它。请仅在服务器端代码中发送该令牌，以免暴露给浏览器。

#### 已发布内容和语言环境

除非请求设置了 `status=draft`，否则 REST API 会返回文档的已发布版本。草稿版本和已发布版本的 `documentId` 是相同的。

文档的所有语言环境共享同一个 `documentId`，因此条目的每个语言环境都会显示相同的评论线程。若要为每个语言环境保留单独的评论线程，可以将两个值组合起来，例如 `documentId + '-' + locale`。

#### Strapi 4

在 Strapi 4 中，REST API 响应不包含 `documentId`。每个条目都有一个数字类型的 `id`，其字段嵌套在 `attributes` 下。使用 `data[0].id` 作为评论线程 ID，并从 `data[0].attributes` 中读取字段。