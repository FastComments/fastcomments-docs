Instead of rendering the widget on every story of a route, the frontend can render it from a block. Editors add the block to the stories that should have comments, at the position where the comments should appear. This replaces the `FastComments` component in the page from [Add the Widget in Next.js](#storyblok-nextjs).

#### Create the Block in Storyblok

1. In your Storyblok space, open the Block Library and select + New Block.
2. Choose the Nestable block type.
3. Enter `fastcomments` as the technical name. The block needs no fields.

Editors can then add the block to a story's blocks field, such as the `body` field of the `page` content type, in the Visual Editor. In the API response, the block appears in the field with `component: 'fastcomments'`.

#### Render the Block in the Frontend

A block component receives the block data, which does not include the story UUID. `StoryblokBlock` passes any props other than `block` to the registered component, so the page passes the story UUID down as a `storyUuid` prop.

Create the component for the block:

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

If you are logged in to FastComments, the snippet above contains your tenant ID. Otherwise, replace `demo` with your tenant ID.

Register it in `src/lib/storyblok.js`. The key must match the block's technical name:

[inline-code-attrs-start title = 'src/lib/storyblok.js'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { createApiClient } from '@storyblok/api-client';
import { defineStoryblokBlocks } from '@storyblok/react';

import Page from '@/components/Page';
import FastCommentsBlock from '@/components/FastCommentsBlock';

export const apiClient = createApiClient({
    accessToken: process.env.STORYBLOK_DELIVERY_API_TOKEN,
    region: 'eu', // The region of your Storyblok space: eu, us, ap, ca, or cn.
});

export const { StoryblokBlock } = defineStoryblokBlocks(() => ({
    components: {
        page: Page,
        fastcomments: FastCommentsBlock,
    },
}));
[inline-code-end]

Pass `storyUuid` from the `page` component to the blocks in its `body` field:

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

In the route, pass the story UUID to the top-level `StoryblokBlock`, and remove the `FastComments` component and its import:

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

The `page` component in Storyblok's Next.js guide already renders a `<main>` element, so the route returns `StoryblokBlock` without a wrapper.

If the FastComments block is placed inside another block, such as a grid, that block's component must also pass `storyUuid` to its nested `StoryblokBlock` elements. Otherwise the FastComments block receives no UUID and renders nothing.
