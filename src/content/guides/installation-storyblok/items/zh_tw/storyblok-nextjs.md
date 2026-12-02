此範例使用 Next.js App Router 以及 [FastComments Next.js 函式庫](/guide-lib-nextjs.html) `fastcomments-nextjs`,該函式庫支援搭配 React 18 或 19 的 Next.js 13 至 16。

[inline-code-attrs-start title = '安裝 FastComments Next.js 函式庫'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs
[inline-code-end]

下方的頁面是路由 `/blog/[slug]` 的伺服器元件。它假設部落格文章是位於 slug 為 `blog` 的資料夾中的故事,因此文章的完整 slug 為 `blog/<slug>`。它使用 `StoryblokBlock` 渲染故事內容,然後渲染留言小工具,並以故事的 UUID 作為 `urlId`:

[inline-code-attrs-start title = 'src/app/blog/[slug]/page.js'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { notFound } from 'next/navigation';
import { FastComments } from 'fastcomments-nextjs';
import { apiClient, StoryblokBlock } from '@/lib/storyblok';

export default async function BlogPostPage({ params }) {
    const { slug } = await params;
    const { data, error } = await apiClient.stories.get(`blog/${slug}`, {
        query: { version: 'published' },
    });

    if (error?.response.status === 404) {
        notFound();
    }
    if (error) {
        throw error;
    }

    const story = data.story;

    return (
        <>
            <StoryblokBlock block={story.content} />
            <FastComments
                key={story.uuid}
                tenantId="demo"
                urlId={story.uuid}
            />
        </>
    );
}
[inline-code-end]

如果您已登入 FastComments,上方的程式碼片段會包含您的租戶 ID。否則,請將 `demo` 替換為您的租戶 ID。

關於此範例的注意事項:

- `FastComments` 元件自行宣告了 `'use client'`,因此可以直接從伺服器元件渲染,無需包裝器。
- Storyblok API 用戶端在此頁面中僅在伺服器端執行,因此存取權杖不會傳送到瀏覽器,且 `STORYBLOK_DELIVERY_API_TOKEN` 不需要 `NEXT_PUBLIC_` 前綴。
- `key` 屬性讓 React 在讀者從一個故事導覽到另一個故事時掛載新的小工具。
- 在 Next.js 15 及更新版本中,`params` 是一個 Promise。在 Next.js 13 和 14 中,它是一個普通物件,對它使用 `await` 會回傳相同的物件。
- 對於 EU 區域的帳戶,請在 `FastComments` 元件中加入 `region="eu"`。此設定與 Storyblok 空間的區域無關。

留言小工具使用目前的頁面 URL 作為通知電子郵件與審核頁面的連結。若要將留言連結到不同的 URL,請傳入 `url` 屬性。請參閱[留言如何與頁面和文章綁定](/guide-customizations-and-configuration.html#url-id)。

對於不使用 Next.js 的 React 應用程式,[React 函式庫](/guide-lib-react.html)提供了 `FastCommentsCommentWidget` 元件,它接受相同的 `tenantId` 和 `urlId` 屬性。

若要讓編輯者選擇哪些故事有留言以及小工具在故事中出現的位置,請改為從區塊渲染小工具,如[為編輯者新增 FastComments 區塊](#storyblok-fastcomments-block)中所述。