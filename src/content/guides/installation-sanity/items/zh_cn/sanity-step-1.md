每个 Sanity 文档都有一个 `_id`，且该 ID 在文档创建后无法修改。使用 `_id` 作为 FastComments 的线程 ID，可以在文档的 slug、标题或 URL 发生变化时，让评论始终与文档保持关联。

前端通常通过 slug 加载文档。本指南中的示例使用名为 `post` 的文档类型和一个 `slug` 字段。请将它们替换为您自己的文档类型和字段名称。

使用 `@sanity/client` 创建客户端，例如在 `sanity/client.ts` 中。请将项目 ID 和数据集替换为您的 Sanity 项目的值：

[inline-code-attrs-start title = 'sanity/client.ts'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { createClient } from '@sanity/client';

export const client = createClient({
    projectId: 'your-project-id',
    dataset: 'production',
    useCdn: true,
    apiVersion: '2025-02-19'
});
[inline-code-end]

通过 slug 查询文档，并使用 GROQ 选择其 `_id`：

[inline-code-attrs-start title = '通过 Slug 获取文章'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const post = await client.fetch(
    '*[_type == "post" && slug.current == $slug][0]{_id, title}',
    { slug: 'hello-world' }
);
// post._id is the thread ID, for example "ecfef291-60f0-4609-bbfc-263d11a48c43"
[inline-code-end]

#### 草稿与已发布的 `_id`

Sanity 将未发布的草稿存储为一个单独的文档，其 ID 是已发布文档的 ID 加上 `drafts.` 前缀，例如 `drafts.ecfef291-60f0-4609-bbfc-263d11a48c43`。已发布文档的 `_id` 没有前缀。前端必须使用已发布的 `_id`，以便草稿页面和已发布页面显示相同的线程。

- 使用 API 版本 `2025-02-19` 及更高版本时，查询默认使用 `published` 视角，仅返回已发布的文档，因此 `_id` 没有前缀。
- 使用 `drafts` 视角（用于预览）时，`_id` 是已发布文档的 ID，草稿 ID 位于 `_originalId` 中。
- 使用 `raw` 视角（`2025-02-19` 之前 API 版本的默认值）时，经过身份验证的查询可能会在返回已发布文档的同时返回草稿文档。请在 `createClient` 中设置 `perspective: 'published'`，或者在将 `_id` 传递给 FastComments 之前移除 `drafts.` 前缀。