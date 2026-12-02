Content Delivery APIは、各ストーリーに対して2つの識別子を返します:

- `uuid`: スペース内のストーリーの一意な識別子。例: `a3b5c7d9-1234-4f56-8a90-bcdef1234567`。
- `id`: 旧式の数値ストーリーID。Storyblokは既存の統合のためにAPIレスポンスにこれを残しており、新しいプロジェクトでは`uuid`の使用を推奨しています。

FastCommentsの`urlId`には、ストーリーの`uuid`を使用してください。ストーリーの`full_slug`には親フォルダーのパスが含まれるため、エディターがスラッグを編集したり、ストーリーを別のフォルダーに移動したりすると変更されます。`uuid`はスラッグやフォルダーに依存しないため、URLが変わってもコメントスレッドはストーリーに紐付いたままになります。

Storyblokの現在のNext.jsセットアップでは、Content Delivery APIに`@storyblok/api-client`パッケージを、ブロックのレンダリングに`@storyblok/react`を使用します:

[inline-code-attrs-start title = 'Storyblokパッケージのインストール'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install @storyblok/react @storyblok/api-client
[inline-code-end]

APIクライアントは、StoryblokのNext.jsガイドと同様に、`src/lib/storyblok.js`で作成されます:

[inline-code-attrs-start title = 'src/lib/storyblok.js'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { createApiClient } from '@storyblok/api-client';
import { defineStoryblokBlocks } from '@storyblok/react';

import Page from '@/components/Page';

export const apiClient = createApiClient({
    accessToken: process.env.STORYBLOK_DELIVERY_API_TOKEN,
    region: 'eu', // Storyblokスペースのリージョン: eu、us、ap、ca、または cn。
});

export const { StoryblokBlock } = defineStoryblokBlocks(() => ({
    components: {
        page: Page,
    },
}));
[inline-code-end]

`apiClient.stories.get`は、ストーリーのフルスラッグ、数値ID、またはUUIDを受け取り、`data`と`error`プロパティを持つオブジェクトを返します。ストーリーは`data.story`にあり、そのUUIDは`data.story.uuid`です:

[inline-code-attrs-start title = 'ストーリーUUIDの読み取り'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const { data, error } = await apiClient.stories.get('blog/my-first-post', {
    query: { version: 'published' },
});
if (error) {
    throw error;
}

const storyUuid = data.story.uuid;
[inline-code-end]

`version: 'published'`はストーリーの公開済みバージョンを返します。`version: 'draft'`をリクエストするには、プレビューアクセストークンが必要です。

古い`storyblok-js-client`パッケージを使用するプロジェクトでは、`storyblok.get('cdn/stories/blog/my-first-post', { version: 'published' })`から同じストーリーオブジェクトを`data.story`として取得できます。