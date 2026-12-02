內容交付 API 為每個故事返回兩個識別碼：

- `uuid`：故事在空間中的唯一識別碼，例如 `a3b5c7d9-1234-4f56-8a90-bcdef1234567`。
- `id`：舊版的數字故事 ID。Storyblok 為了現有的整合在 API 回應中保留了它，並建議新專案使用 `uuid`。

請使用故事的 `uuid` 作為 FastComments 的 `urlId`。故事的 `full_slug` 包含其上層資料夾的路徑，因此當編輯者修改 slug 或將故事移動到另一個資料夾時，它會改變。`uuid` 不依賴於 slug 或資料夾，因此當故事的 URL 改變時，留言串仍會保持附加在該故事上。

Storyblok 目前的 Next.js 設定使用 `@storyblok/api-client` 套件來存取內容交付 API，並使用 `@storyblok/react` 來渲染區塊：

[inline-code-attrs-start title = '安裝 Storyblok 套件'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install @storyblok/react @storyblok/api-client
[inline-code-end]

API 客戶端建立於 `src/lib/storyblok.js`，如同 Storyblok 的 Next.js 指南所示：

[inline-code-attrs-start title = 'src/lib/storyblok.js'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { createApiClient } from '@storyblok/api-client';
import { defineStoryblokBlocks } from '@storyblok/react';

import Page from '@/components/Page';

export const apiClient = createApiClient({
    accessToken: process.env.STORYBLOK_DELIVERY_API_TOKEN,
    region: 'eu', // 你的 Storyblok 空間所在區域：eu、us、ap、ca 或 cn。
});

export const { StoryblokBlock } = defineStoryblokBlocks(() => ({
    components: {
        page: Page,
    },
}));
[inline-code-end]

`apiClient.stories.get` 接受故事的完整 slug、數字 ID 或 UUID，並返回一個包含 `data` 和 `error` 屬性的物件。故事位於 `data.story`，其 UUID 為 `data.story.uuid`：

[inline-code-attrs-start title = '讀取故事 UUID'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const { data, error } = await apiClient.stories.get('blog/my-first-post', {
    query: { version: 'published' },
});
if (error) {
    throw error;
}

const storyUuid = data.story.uuid;
[inline-code-end]

`version: 'published'` 返回故事的已發布版本。請求 `version: 'draft'` 則需要預覽存取權杖。

使用較舊的 `storyblok-js-client` 套件的專案，可以透過 `storyblok.get('cdn/stories/blog/my-first-post', { version: 'published' })` 取得相同的物件，位於 `data.story` 中。