文档类型上的布尔字段允许编辑者为单个文档关闭评论。前端读取该字段，仅在评论启用时渲染组件。

#### 将字段添加到 Schema

在 Studio 项目中，向文档类型的 schema 添加一个 `commentsEnabled` 字段：

[inline-code-attrs-start title = 'schemaTypes/post.ts'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { defineField, defineType } from 'sanity';

export const post = defineType({
    name: 'post',
    title: 'Post',
    type: 'document',
    fields: [
        // 现有字段，例如 title 和 slug
        defineField({
            name: 'commentsEnabled',
            title: 'Comments enabled',
            type: 'boolean',
            initialValue: true
        })
    ]
});
[inline-code-end]

`initialValue` 将在添加该字段之后于 Studio 中创建的文档上把该字段设置为 `true`。现有文档在编辑者设置该字段之前不包含 `commentsEnabled` 键，GROQ 对缺失的键返回 `null`。

#### 在前端检查该字段

将该字段添加到 GROQ 投影中：

[inline-code-attrs-start title = 'GROQ Query'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const POST_QUERY = '*[_type == "post" && slug.current == $slug][0]{_id, title, commentsEnabled}';
[inline-code-end]

在第 2 步的 Next.js 页面中，仅当该字段不为 `false` 时渲染 `FastComments` 组件：

[inline-code-attrs-start title = 'Conditional Rendering'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{post.commentsEnabled !== false && (
    <FastComments
        key={post._id}
        tenantId="demo"
        urlId={post._id}
        url={`https://example.com/posts/${slug}`}
    />
)}
[inline-code-end]

如果您已登录 FastComments，上面的代码片段包含您的租户 ID。否则，请将 `demo` 替换为您的租户 ID。

该检查使用 `!== false`，因此没有该字段值的文档仍然显示评论。如果要在没有该字段值的文档上隐藏评论，请改用 `post.commentsEnabled === true`。

隐藏组件不会删除文档已有的评论。当该字段重新设置为 `true` 时，评论会再次显示。