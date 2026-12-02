本示例使用 Next.js App Router 和 [FastComments Next.js 库](/guide-lib-nextjs.html) `fastcomments-nextjs`，它支持 Next.js 13 到 16，配合 React 18 或 19。

[inline-code-attrs-start title = '安装 FastComments Next.js 库'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs
[inline-code-end]

下面的页面是路由 `/blog/[slug]` 的服务器组件。它使用上一步中的 `getPostBySlug` 函数获取文章条目，并以条目 ID 作为 `urlId` 渲染评论组件：

[inline-code-attrs-start title = 'app/blog/[slug]/page.js'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { notFound } from 'next/navigation';
import { FastComments } from 'fastcomments-nextjs';
import { getPostBySlug } from '@/lib/contentful';

export default async function BlogPostPage({ params }) {
    const { slug } = await params;
    const post = await getPostBySlug(slug);

    if (!post) {
        notFound();
    }

    return (
        <article>
            <h1>{post.fields.title}</h1>
            <FastComments
                key={post.sys.id}
                tenantId="demo"
                urlId={post.sys.id}
            />
        </article>
    );
}
[inline-code-end]

如果您已登录 FastComments，上面的代码片段中已包含您的租户 ID。否则，请将 `demo` 替换为您的租户 ID。

关于本示例的说明：

- `FastComments` 组件自身声明了 `'use client'`，因此可以直接从服务器组件渲染，无需包装器。
- 在此页面中，Contentful 客户端仅在服务器端运行，因此访问令牌不会发送到浏览器，环境变量也不需要 `NEXT_PUBLIC_` 前缀。
- `key` 属性使 React 在读者从一篇文章导航到另一篇时挂载一个新的评论组件。
- 在 Next.js 15 及更高版本中，`params` 是一个 Promise。在 Next.js 13 和 14 中它是普通对象，对其使用 `await` 会返回相同的对象。
- 对于欧盟区域的账户，请为组件添加 `region="eu"`。

评论组件使用当前页面的 URL 作为通知邮件和审核页面的链接。要将评论关联到其他 URL，请传入 `url` 属性。参见[评论如何与页面和文章关联](/guide-customizations-and-configuration.html#url-id)。

对于不使用 Next.js 的 React 应用程序，[React 库](/guide-lib-react.html)提供了 `FastCommentsCommentWidget` 组件，它接受相同的 `tenantId` 和 `urlId` 属性。