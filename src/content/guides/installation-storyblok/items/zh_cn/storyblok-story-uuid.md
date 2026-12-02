Content Delivery API 为每个 story 返回两个标识符：

- `uuid`：story 在空间中的唯一标识符，例如 `a3b5c7d9-1234-4f56-8a90-bcdef1234567`。
- `id`：旧版的数字 story ID。Storyblok 会在 API 响应中保留它以支持现有集成，并建议新项目使用 `uuid`。

请使用 story 的 `uuid` 作为 FastComments 的 `urlId`。story 的 `full_slug` 包含其父文件夹的路径，因此当编辑者修改 slug 或将 story 移动到其他文件夹时，它会发生变化。而 `uuid` 不依赖于 slug 或文件夹，因此即使 story 的 URL 发生变化，评论线程仍会保持与该 story 的关联。

Storyblok 当前的 Next.js 设置使用 `@storyblok/api-client` 包来访问 Content Delivery API，并使用 `@storyblok/react` 来渲染区块：

[inline-code-attrs-start title = '安装 Storyblok 包'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install @storyblok/react @storyblok/api-client
[inline-code-end]

API 客户端在 `src/lib/storyblok.js` 中创建，与 Storyblok 的 Next.js 指南一致：

[inline-code-attrs-start title = 'src/lib/storyblok.js'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { createApiClient } from '@storyblok/api-client';
import { defineStoryblokBlocks } from '@storyblok/react';

import Page from '@/components/Page';

export const apiClient = createApiClient({
    accessToken: process.env.STORYBLOK_DELIVERY_API_TOKEN,
    region: 'eu', // 你的 Storyblok 空间所在区域：eu、us、ap、ca 或 cn。
});

export const { StoryblokBlock } = defineStoryblokBlocks(() => ({
    components: {
        page: Page,
    },
}));
[inline-code-end]

`apiClient.stories.get` 接受 story 的完整 slug、数字 ID 或 UUID，并返回一个包含 `data` 和 `error` 属性的对象。story 位于 `data.story` 中，其 UUID 为 `data.story.uuid`：

[inline-code-attrs-start title = '读取 Story UUID'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const { data, error } = await apiClient.stories.get('blog/my-first-post', {
    query: { version: 'published' },
});
if (error) {
    throw error;
}

const storyUuid = data.story.uuid;
[inline-code-end]

`version: 'published'` 返回 story 的已发布版本。请求 `version: 'draft'` 则需要预览访问令牌。

使用较旧的 `storyblok-js-client` 包的项目可以通过 `storyblok.get('cdn/stories/blog/my-first-post', { version: 'published' })` 获取相同的 story 对象，位于 `data.story` 中。