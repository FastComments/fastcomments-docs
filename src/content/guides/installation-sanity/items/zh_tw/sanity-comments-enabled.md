文件類型上的布林值欄位可讓編輯者針對個別文件關閉留言功能。前端會讀取該欄位,並僅在留言功能啟用時渲染小工具。

#### 將欄位加入 Schema

在您的 Studio 專案中,於文件類型的 schema 加入 `commentsEnabled` 欄位:

[inline-code-attrs-start title = 'schemaTypes/post.ts'; type = 'typescript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { defineField, defineType } from 'sanity';

export const post = defineType({
    name: 'post',
    title: 'Post',
    type: 'document',
    fields: [
        // 現有欄位,例如 title 與 slug
        defineField({
            name: 'commentsEnabled',
            title: 'Comments enabled',
            type: 'boolean',
            initialValue: true
        })
    ]
});
[inline-code-end]

`initialValue` 會將在加入該欄位後於 Studio 中建立的文件之欄位設為 `true`。現有文件在編輯者設定該欄位之前不會包含 `commentsEnabled` 鍵,而 GROQ 對於缺失的鍵會回傳 `null`。

#### 在前端檢查該欄位

將該欄位加入 GROQ 投影:

[inline-code-attrs-start title = 'GROQ Query'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const POST_QUERY = '*[_type == "post" && slug.current == $slug][0]{_id, title, commentsEnabled}';
[inline-code-end]

在步驟 2 的 Next.js 頁面中,僅在該欄位不為 `false` 時渲染 `FastComments` 元件:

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

如果您已登入 FastComments,上述程式碼片段會包含您的租戶 ID。否則,請將 `demo` 替換為您的租戶 ID。

此檢查使用 `!== false`,因此沒有該欄位值的文件仍會顯示留言。若要改為在沒有該欄位值的文件上隱藏留言,請使用 `post.commentsEnabled === true`。

隱藏小工具並不會刪除文件既有的留言。當該欄位重新設為 `true` 時,留言會再次顯示。