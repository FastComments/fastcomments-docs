此步骤使用 Next.js App Router 和 [FastComments Next.js 库](/guide-lib-nextjs.html) `fastcomments-nextjs`，它支持 Next.js 13 至 16 以及 React 18 或 19。在 Next.js 项目中安装该库：

[inline-code-attrs-start title = '安装 FastComments Next.js 库'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs
[inline-code-end]

#### 在文章页面渲染评论组件

该页面是一个 Server Component。它通过 slug 从 Strapi 获取文章，并将文章的 `documentId` 作为 `urlId` 传递给评论组件。创建 `app/articles/[slug]/page.tsx`：

[inline-code-attrs-start title = 'app/articles/[slug]/page.tsx'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { notFound } from 'next/navigation';
import { FastComments } from 'fastcomments-nextjs';

async function getArticle(slug: string) {
    const res = await fetch(
        `${process.env.STRAPI_URL}/api/articles?filters[slug][$eq]=${encodeURIComponent(slug)}`,
        { headers: { Authorization: `Bearer ${process.env.STRAPI_API_TOKEN}` } }
    );
    if (!res.ok) {
        throw new Error(`Strapi request failed with status ${res.status}`);
    }
    const json = await res.json();
    return json.data[0];
}

export default async function ArticlePage({ params }: { params: Promise<{ slug: string }> }) {
    const { slug } = await params;
    const article = await getArticle(slug);
    if (!article) {
        notFound();
    }

    return (
        <article>
            <h1>{article.title}</h1>
            <FastComments
                key={article.documentId}
                tenantId="demo"
                urlId={article.documentId}
                url={`https://example.com/articles/${slug}`}
            />
        </article>
    );
}
[inline-code-end]

如果您已登录 FastComments，上面的代码片段中已包含您的租户 ID。否则，请将 `demo` 替换为您的租户 ID。

在 Next.js 应用的环境中设置 `STRAPI_URL` 和 `STRAPI_API_TOKEN`，例如在 `.env.local` 中。如果 Public 角色拥有 `find` 权限，则可以移除 `headers` 选项。请将 `https://example.com/articles/` 替换为您文章页面的公开 URL。

- `urlId` 标识评论线程。它被设置为文章的 `documentId`。
- `url` 是指向页面的链接，FastComments 在通知中使用它。
- `key` 使 React 在读者从一篇文章导航到另一篇文章时挂载一个新的评论组件。
- `FastComments` 组件自身声明了 `'use client'`，因此可以直接从 Server Component 渲染，无需包装器。

在 Next.js 14 及更早版本中，`params` 是一个普通对象而不是 Promise，对其使用 `await` 会返回同一个对象。

#### EU 账户

如果您的 FastComments 账户位于 EU 区域，请在 `FastComments` 组件上添加 `region="eu"`。