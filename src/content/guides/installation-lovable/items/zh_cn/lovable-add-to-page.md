显示记录的页面应导入该组件并传入记录的值。在此示例中，页面已将一篇博客文章加载到名为 `post` 的变量中：

[inline-code-attrs-start title = '博客文章页面上的评论'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { Comments } from '@/components/Comments';

// In the page's JSX, after the post content:
<Comments
    urlId={String(post.id)}
    url={`https://example.com/posts/${post.slug}`}
    pageTitle={post.title}
/>
[inline-code-end]

变量名、字段名和路径取决于你的项目。如果项目未定义 `@` 导入别名，请使用指向该组件的相对路径。

#### 值

- `urlId` 标识评论线程。使用不会变化的值，例如记录的数据库 ID。如果改用 slug，更改 slug 会开启一个新线程。参见 [urlId](/guide-customizations-and-configuration.html#url-id)。
- `url` 用于通知邮件和审核链接。使用已发布应用的地址，以便邮件中的链接不会指向 Lovable 预览。
- `pageTitle` 与线程一起存储，供审核工具使用。

在不显示记录的页面上，为 `urlId` 使用固定值，例如 `urlId="about"`。每个需要拥有自己线程的页面都需要一个不同的值。

当访问者在不进行完整页面加载的情况下从一篇文章切换到另一篇文章时，`urlId` 属性会变化，组件会加载新文章的线程。这需要 `fastcomments-react` 4.1.4 或更高版本。要更新旧版本，请在项目聊天中让 Lovable 将 `fastcomments-react` 更新到最新版本。

预览和已发布的应用使用相同的 `urlId` 值，因此在预览中发布的评论也会出现在已发布的应用中。