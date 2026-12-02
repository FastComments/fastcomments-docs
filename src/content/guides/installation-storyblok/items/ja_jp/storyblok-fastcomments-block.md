ルートのすべてのストーリーでウィジェットをレンダリングする代わりに、フロントエンドはブロックからレンダリングできます。編集者は、コメントを表示すべきストーリーに、コメントを表示したい位置でブロックを追加します。これにより、[Add the Widget in Next.js](#storyblok-nextjs) のページにある `FastComments` コンポーネントが置き換えられます。

#### Storyblok でブロックを作成する

1. Storyblok スペースで Block Library を開き、+ New Block を選択します。
2. Nestable ブロックタイプを選択します。
3. 技術名として `fastcomments` を入力します。このブロックにはフィールドは不要です。

編集者は、Visual Editor で、`page` コンテンツタイプの `body` フィールドなど、ストーリーの blocks フィールドにブロックを追加できます。API レスポンスでは、ブロックは `component: 'fastcomments'` としてフィールド内に表示されます。

#### フロントエンドでブロックをレンダリングする

ブロックコンポーネントはブロックデータを受け取りますが、これにはストーリーの UUID は含まれません。`StoryblokBlock` は `block` 以外のすべての props を登録されたコンポーネントに渡すため、ページはストーリーの UUID を `storyUuid` prop として渡します。

ブロック用のコンポーネントを作成します:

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

FastComments にログインしている場合、上記のスニペットにはあなたのテナント ID が含まれています。そうでない場合は、`demo` をあなたのテナント ID に置き換えてください。

`src/lib/storyblok.js` に登録します。キーはブロックの技術名と一致している必要があります:

[inline-code-attrs-start title = 'src/lib/storyblok.js'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { createApiClient } from '@storyblok/api-client';
import { defineStoryblokBlocks } from '@storyblok/react';

import Page from '@/components/Page';
import FastCommentsBlock from '@/components/FastCommentsBlock';

export const apiClient = createApiClient({
    accessToken: process.env.STORYBLOK_DELIVERY_API_TOKEN,
    region: 'eu', // Storyblok スペースのリージョン: eu、us、ap、ca、cn のいずれか。
});

export const { StoryblokBlock } = defineStoryblokBlocks(() => ({
    components: {
        page: Page,
        fastcomments: FastCommentsBlock,
    },
}));
[inline-code-end]

`page` コンポーネントから `body` フィールド内のブロックに `storyUuid` を渡します:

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

ルートでは、トップレベルの `StoryblokBlock` にストーリーの UUID を渡し、`FastComments` コンポーネントとその import を削除します:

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

Storyblok の Next.js ガイドの `page` コンポーネントはすでに `<main>` 要素をレンダリングしているため、ルートはラッパーなしで `StoryblokBlock` を返します。

FastComments ブロックがグリッドなどの別のブロック内に配置されている場合、そのブロックのコンポーネントも、ネストされた `StoryblokBlock` 要素に `storyUuid` を渡す必要があります。そうしないと、FastComments ブロックは UUID を受け取らず、何もレンダリングされません。