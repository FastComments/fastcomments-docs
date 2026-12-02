此範例使用 Next.js App Router 以及 [FastComments Next.js 函式庫](/guide-lib-nextjs.html) `fastcomments-nextjs`,它支援 Next.js 13 至 16,搭配 React 18 或 19。

[inline-code-attrs-start title = '安裝 FastComments Next.js 函式庫'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs
[inline-code-end]

下面的頁面是路由 `/blog/[slug]` 的伺服器元件。它使用上一步驟的 `getPostBySlug` 函式取得文章,並以文章 ID 作為 `urlId` 來渲染留言小工具:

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

如果您已登入 FastComments,上方的程式碼片段會包含您的租戶 ID。否則,請將 `demo` 替換為您的租戶 ID。

關於此範例的注意事項:

- `FastComments` 元件自行宣告了 `'use client'`,因此可以直接從伺服器元件渲染,無需包裝器。
- 此頁面中的 Contentful 用戶端僅在伺服器端執行,因此存取權杖不會傳送到瀏覽器,環境變數也不需要 `NEXT_PUBLIC_` 前綴。
- `key` 屬性讓 React 在讀者從一篇文章導覽到另一篇時掛載新的小工具。
- 在 Next.js 15 及之後的版本中,`params` 是一個 Promise。在 Next.js 13 和 14 中它是普通物件,對它使用 `await` 會回傳相同的物件。
- 對於 EU 區域的帳戶,請在元件中加入 `region="eu"`。

留言小工具會使用目前的頁面 URL 作為通知電子郵件與審核頁面的連結。若要將留言連結到不同的 URL,請傳入 `url` 屬性。請參閱[留言如何與頁面和文章綁定](/guide-customizations-and-configuration.html#url-id)。

對於不使用 Next.js 的 React 應用程式,[React 函式庫](/guide-lib-react.html)提供了 `FastCommentsCommentWidget` 元件,它接受相同的 `tenantId` 和 `urlId` 屬性。