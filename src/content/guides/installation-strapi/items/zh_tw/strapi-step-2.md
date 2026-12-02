此步驟使用 Next.js App Router 以及 [FastComments Next.js 函式庫](/guide-lib-nextjs.html) `fastcomments-nextjs`,該函式庫支援 Next.js 13 至 16 搭配 React 18 或 19。在 Next.js 專案中安裝此函式庫:

[inline-code-attrs-start title = '安裝 FastComments Next.js 函式庫'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs
[inline-code-end]

#### 在文章頁面渲染小工具

此頁面是一個 Server Component。它透過 slug 從 Strapi 取得文章,並將文章的 `documentId` 作為 `urlId` 傳遞給留言小工具。建立 `app/articles/[slug]/page.tsx`:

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

如果您已登入 FastComments,上方的程式碼片段會包含您的租戶 ID。否則,請將 `demo` 替換為您的租戶 ID。

在 Next.js 應用程式的環境中設定 `STRAPI_URL` 和 `STRAPI_API_TOKEN`,例如在 `.env.local` 中。如果 Public 角色具有 `find` 權限,請移除 `headers` 選項。將 `https://example.com/articles/` 替換為您文章頁面的公開網址。

- `urlId` 用於識別留言串。它被設定為文章的 `documentId`。
- `url` 是頁面的連結,FastComments 會在通知中使用它。
- `key` 讓 React 在讀者從一篇文章導覽到另一篇時掛載新的小工具。
- `FastComments` 元件本身已宣告 `'use client'`,因此可以直接從 Server Component 渲染,無需包裝器。

在 Next.js 14 及更早版本中,`params` 是一個普通物件而非 Promise,對它使用 `await` 會回傳相同的物件。

#### EU 帳戶

如果您的 FastComments 帳戶位於 EU 區域,請在 `FastComments` 元件中加入 `region="eu"`。