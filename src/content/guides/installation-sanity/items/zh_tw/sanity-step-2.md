此步驟使用 Next.js App Router 以及 [FastComments Next.js 函式庫](/guide-lib-nextjs.html) `fastcomments-nextjs`,該函式庫支援搭配 React 18 或 19 的 Next.js 13 至 16。在 Next.js 專案中安裝此函式庫與 Sanity 用戶端:

[inline-code-attrs-start title = '安裝套件'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs @sanity/client
[inline-code-end]

#### 在文章頁面渲染小工具

該頁面是一個 Server Component。它透過 slug 從 Sanity 查詢文章,並將文章的 `_id` 作為 `urlId` 傳遞給留言小工具。使用步驟 1 的用戶端建立 `app/posts/[slug]/page.tsx`:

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

如果您已登入 FastComments,上述程式碼片段會包含您的租戶 ID。否則,請將 `demo` 替換為您的租戶 ID。

此範例從專案根目錄的 `sanity/client.ts` 匯入用戶端。請根據您的用戶端檔案位置調整匯入路徑。將 `https://example.com/posts/` 替換為您文章頁面的公開網址。

- `urlId` 用於識別留言串。它被設定為文章的 `_id`。
- `url` 是頁面的連結,FastComments 會在通知中使用它。
- `key` 讓 React 在讀者從一篇文章導覽到另一篇時掛載新的小工具。
- `FastComments` 元件自行宣告了 `'use client'`,因此可以直接從 Server Component 渲染,無需包裝器。

在 Next.js 14 及更早版本中,`params` 是一個普通物件而非 Promise,對它使用 `await` 會回傳相同的物件。

#### EU 帳戶

如果您的 FastComments 帳戶位於 EU 區域,請在 `FastComments` 元件中加入 `region="eu"`。