此步骤使用 Next.js App Router 和 [FastComments Next.js 库](/guide-lib-nextjs.html) `fastcomments-nextjs`，该库支持 Next.js 13 至 16 以及 React 18 或 19。在 Next.js 项目中安装该库和 Sanity 客户端：

[inline-code-attrs-start title = '安装依赖包'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs @sanity/client
[inline-code-end]

#### 在文章页面渲染评论组件

该页面是一个 Server Component。它通过 slug 从 Sanity 查询文章，并将文章的 `_id` 作为 `urlId` 传递给评论组件。使用步骤 1 中的客户端创建 `app/posts/[slug]/page.tsx`：

[inline-code-attrs-start title = 'app/posts/[slug]/page.tsx'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { notFound } from 'next/navigation';
import { FastComments } from 'fastcomments-nextjs';
import { client } from '../../../sanity/client';

const POST_QUERY = '*[_type == "post" && slug.current == $slug][0]{_id, title}';

export default async function PostPage({ params }: { params: Promise<{ slug: string }> }) {
    const { slug } = await params;
    const post = await client.fetch(POST_QUERY, { slug });
    if (!post) {
        notFound();
    }

    return (
        <article>
            <h1>{post.title}</h1>
            <FastComments
                key={post._id}
                tenantId="demo"
                urlId={post._id}
                url={`https://example.com/posts/${slug}`}
            />
        </article>
    );
}
[inline-code-end]

如果您已登录 FastComments，上面的代码片段中已包含您的租户 ID。否则，请将 `demo` 替换为您的租户 ID。

该示例从项目根目录的 `sanity/client.ts` 导入客户端。请根据您的客户端文件位置调整导入路径。将 `https://example.com/posts/` 替换为您文章页面的公开 URL。

- `urlId` 标识评论线程。它被设置为文章的 `_id`。
- `url` 是指向页面的链接，FastComments 在通知中使用它。
- `key` 使 React 在读者从一篇文章导航到另一篇文章时挂载一个新的评论组件。
- `FastComments` 组件自身声明了 `'use client'`，因此可以直接从 Server Component 渲染，无需包装器。

在 Next.js 14 及更早版本中，`params` 是一个普通对象而不是 Promise，对其使用 `await` 会返回同一个对象。

#### EU 账户

如果您的 FastComments 账户位于 EU 区域，请在 `FastComments` 组件上添加 `region="eu"`。