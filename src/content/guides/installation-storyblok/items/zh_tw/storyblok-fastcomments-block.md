前端可以改為從區塊渲染小工具，而不是在路由的每個 story 上渲染。編輯者將該區塊新增到需要留言的 story 中，並放在留言應出現的位置。這取代了 [Add the Widget in Next.js](#storyblok-nextjs) 頁面中的 `FastComments` 元件。

#### 在 Storyblok 中建立區塊

1. 在您的 Storyblok 空間中，開啟 Block Library 並選擇 + New Block。
2. 選擇 Nestable 區塊類型。
3. 輸入 `fastcomments` 作為技術名稱。此區塊不需要任何欄位。

編輯者接著可以在 Visual Editor 中將該區塊新增到 story 的 blocks 欄位，例如 `page` 內容類型的 `body` 欄位。在 API 回應中，該區塊會以 `component: 'fastcomments'` 出現在欄位中。

#### 在前端渲染區塊

區塊元件會接收區塊資料，其中不包含 story UUID。`StoryblokBlock` 會將 `block` 以外的任何 props 傳遞給已註冊的元件，因此頁面會將 story UUID 以 `storyUuid` prop 向下傳遞。

建立該區塊的元件：

[inline-code-attrs-start title = 'src/components/FastCommentsBlock.jsx'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { FastComments } from 'fastcomments-nextjs';

export default function FastCommentsBlock({ storyUuid }) {
    if (!storyUuid) {
        return null;
    }

    return (
        <FastComments
            key={storyUuid}
            tenantId="demo"
            urlId={storyUuid}
        />
    );
}
[inline-code-end]

如果您已登入 FastComments，上述程式碼片段會包含您的租戶 ID。否則，請將 `demo` 替換為您的租戶 ID。

在 `src/lib/storyblok.js` 中註冊它。鍵值必須與區塊的技術名稱一致：

[inline-code-attrs-start title = 'src/lib/storyblok.js'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { createApiClient } from '@storyblok/api-client';
import { defineStoryblokBlocks } from '@storyblok/react';

import Page from '@/components/Page';
import FastCommentsBlock from '@/components/FastCommentsBlock';

export const apiClient = createApiClient({
    accessToken: process.env.STORYBLOK_DELIVERY_API_TOKEN,
    region: 'eu', // 您的 Storyblok 空間所在區域：eu、us、ap、ca 或 cn。
});

export const { StoryblokBlock } = defineStoryblokBlocks(() => ({
    components: {
        page: Page,
        fastcomments: FastCommentsBlock,
    },
}));
[inline-code-end]

從 `page` 元件將 `storyUuid` 傳遞給其 `body` 欄位中的區塊：

[inline-code-attrs-start title = 'src/components/Page.jsx'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { StoryblokBlock } from '@/lib/storyblok';

export default function Page({ block, storyUuid }) {
    return (
        <main>
            {block.body?.map((nestedBlock) => (
                <StoryblokBlock
                    block={nestedBlock}
                    key={nestedBlock._uid}
                    storyUuid={storyUuid}
                />
            ))}
        </main>
    );
}
[inline-code-end]

在路由中，將 story UUID 傳遞給頂層的 `StoryblokBlock`，並移除 `FastComments` 元件及其 import：

[inline-code-attrs-start title = 'src/app/blog/[slug]/page.js'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { notFound } from 'next/navigation';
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

    return <StoryblokBlock block={data.story.content} storyUuid={data.story.uuid} />;
}
[inline-code-end]

Storyblok 的 Next.js 指南中的 `page` 元件已經渲染了 `<main>` 元素，因此路由可以直接回傳 `StoryblokBlock` 而不需要包裝元素。

如果 FastComments 區塊被放置在另一個區塊內，例如網格，該區塊的元件也必須將 `storyUuid` 傳遞給其巢狀的 `StoryblokBlock` 元素。否則 FastComments 區塊將收不到 UUID，也就不會渲染任何內容。