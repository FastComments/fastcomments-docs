前端无需在路由的每个 story 中渲染组件，而是可以通过 block 来渲染。编辑者将 block 添加到需要评论的 story 中，并放置在评论应出现的位置。这取代了 [Add the Widget in Next.js](#storyblok-nextjs) 中页面里的 `FastComments` 组件。

#### 在 Storyblok 中创建 Block

1. 在您的 Storyblok 空间中，打开 Block Library 并选择 + New Block。
2. 选择 Nestable block 类型。
3. 输入 `fastcomments` 作为技术名称。该 block 不需要任何字段。

然后，编辑者可以在 Visual Editor 中将该 block 添加到 story 的 blocks 字段，例如 `page` 内容类型的 `body` 字段。在 API 响应中，该 block 会以 `component: 'fastcomments'` 的形式出现在字段中。

#### 在前端渲染 Block

Block 组件接收 block 数据，其中不包含 story 的 UUID。`StoryblokBlock` 会将除 `block` 以外的所有 props 传递给注册的组件，因此页面需要将 story 的 UUID 作为 `storyUuid` prop 向下传递。

创建该 block 的组件：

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

如果您已登录 FastComments，上面的代码片段中已包含您的租户 ID。否则，请将 `demo` 替换为您的租户 ID。

在 `src/lib/storyblok.js` 中注册它。键名必须与 block 的技术名称一致：

[inline-code-attrs-start title = 'src/lib/storyblok.js'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { createApiClient } from '@storyblok/api-client';
import { defineStoryblokBlocks } from '@storyblok/react';

import Page from '@/components/Page';
import FastCommentsBlock from '@/components/FastCommentsBlock';

export const apiClient = createApiClient({
    accessToken: process.env.STORYBLOK_DELIVERY_API_TOKEN,
    region: 'eu', // 您的 Storyblok 空间所在区域：eu、us、ap、ca 或 cn。
});

export const { StoryblokBlock } = defineStoryblokBlocks(() => ({
    components: {
        page: Page,
        fastcomments: FastCommentsBlock,
    },
}));
[inline-code-end]

在 `page` 组件中，将 `storyUuid` 传递给其 `body` 字段中的各个 block：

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

在路由中，将 story 的 UUID 传递给顶层的 `StoryblokBlock`，并移除 `FastComments` 组件及其导入：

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

Storyblok 的 Next.js 指南中的 `page` 组件已经渲染了 `<main>` 元素，因此路由可以直接返回 `StoryblokBlock` 而无需包装器。

如果 FastComments block 被放置在另一个 block 内部（例如 grid），该 block 的组件也必须将 `storyUuid` 传递给其嵌套的 `StoryblokBlock` 元素。否则，FastComments block 将收不到 UUID，从而不会渲染任何内容。