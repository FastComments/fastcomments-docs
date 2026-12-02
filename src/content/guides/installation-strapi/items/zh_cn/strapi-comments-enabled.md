内容类型上的一个布尔字段允许编辑者为单个条目关闭评论。前端读取该字段，仅在启用评论时渲染评论组件。

#### 在内容类型构建器中添加字段

内容类型构建器仅在 Strapi 以开发模式运行时可用。

1. 打开内容类型构建器并选择集合类型，例如 Article。
2. 点击 Add another field 并选择 Boolean。
3. 输入 `commentsEnabled` 作为名称。在高级设置中，将默认值设置为 `true`。
4. 点击 Finish，然后点击 Save。

内容类型构建器会将该字段写入内容类型的 `schema.json` 文件，例如 `src/api/article/content-types/article/schema.json`。也可以直接将该属性添加到该文件中：

[inline-code-attrs-start title = 'schema.json 属性'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
"attributes": {
  "commentsEnabled": {
    "type": "boolean",
    "default": true
  }
}
[inline-code-end]

#### 在前端检查该字段

REST API 会将该字段与条目的其他字段一起返回。在第 2 步的 Next.js 页面中，仅当该字段不为 `false` 时才渲染 `FastComments` 组件：

[inline-code-attrs-start title = '条件渲染'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
{article.commentsEnabled !== false && (
    <FastComments
        key={article.documentId}
        tenantId="demo"
        urlId={article.documentId}
        url={`https://example.com/articles/${slug}`}
    />
)}
[inline-code-end]

如果您已登录 FastComments，上面的代码片段中已包含您的租户 ID。否则，请将 `demo` 替换为您的租户 ID。

该检查使用 `!== false`，因此没有该字段值的条目（例如在该字段添加之前创建的条目）仍然会显示评论。

隐藏评论组件不会删除该条目的现有评论。当该字段重新设置为 `true` 时，评论会再次显示。