每个 Contentful 条目在其 `sys.id` 属性中都有一个唯一 ID。Contentful 的 `sys` 属性无法编辑，因此当编辑者更改条目的 slug、标题或任何其他字段时，该 ID 保持不变。将 `sys.id` 作为 `urlId` 传递给 FastComments，可以确保当条目的 slug 或网站的 URL 结构发生变化时，条目的评论线程仍然与该条目保持关联。

本指南中的示例使用 Contentful 的 JavaScript 库 `contentful`，它可以在 Node.js 和浏览器中运行：

[inline-code-attrs-start title = '安装 Contentful 库'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install contentful
[inline-code-end]

以下模块创建一个 Content Delivery API 客户端，并根据 slug 查找博客文章条目。它假设存在一个 ID 为 `blogPost` 的内容类型，该类型具有 `slug` 字段。空间 ID 和 Content Delivery API 访问令牌从环境变量中读取。

[inline-code-attrs-start title = 'lib/contentful.js'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import * as contentful from 'contentful';

const client = contentful.createClient({
    space: process.env.CONTENTFUL_SPACE_ID,
    accessToken: process.env.CONTENTFUL_ACCESS_TOKEN,
});

export async function getPostBySlug(slug) {
    const entries = await client.getEntries({
        content_type: 'blogPost',
        'fields.slug': slug,
        limit: 1,
    });
    return entries.items[0];
}
[inline-code-end]

`getEntries` 返回一个集合，其 `items` 数组包含匹配的条目。每个条目都有一个包含 ID 的 `sys` 对象，以及一个包含内容类型字段值的 `fields` 对象。对于上面返回的条目，评论线程 ID 为 `entry.sys.id`，例如 `5PeGS2SoZGSa4GuiQsigQu`。

适用于此查询的 Content Delivery API 要求：

- 只要查询基于 `fields` 进行筛选，就必须指定 `content_type`。
- 相等筛选器 `'fields.slug': slug` 不适用于长文本字段（API 类型 `Text`）。slug 字段必须是短文本字段（API 类型 `Symbol`）。