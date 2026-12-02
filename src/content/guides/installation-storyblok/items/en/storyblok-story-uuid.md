The Content Delivery API returns two identifiers for each story:

- `uuid`: the unique identifier of the story in the space, for example `a3b5c7d9-1234-4f56-8a90-bcdef1234567`.
- `id`: the legacy numeric story ID. Storyblok keeps it in API responses for existing integrations and recommends `uuid` for new projects.

Use the story's `uuid` as the FastComments `urlId`. A story's `full_slug` includes the path of its parent folder, so it changes when an editor edits the slug or moves the story to another folder. The `uuid` does not depend on the slug or the folder, so the comment thread stays attached to the story when its URL changes.

Storyblok's current Next.js setup uses the `@storyblok/api-client` package for the Content Delivery API and `@storyblok/react` to render blocks:

[inline-code-attrs-start title = 'Install the Storyblok Packages'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install @storyblok/react @storyblok/api-client
[inline-code-end]

The API client is created in `src/lib/storyblok.js`, as in Storyblok's Next.js guide:

[inline-code-attrs-start title = 'src/lib/storyblok.js'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { createApiClient } from '@storyblok/api-client';
import { defineStoryblokBlocks } from '@storyblok/react';

import Page from '@/components/Page';

export const apiClient = createApiClient({
    accessToken: process.env.STORYBLOK_DELIVERY_API_TOKEN,
    region: 'eu', // The region of your Storyblok space: eu, us, ap, ca, or cn.
});

export const { StoryblokBlock } = defineStoryblokBlocks(() => ({
    components: {
        page: Page,
    },
}));
[inline-code-end]

`apiClient.stories.get` takes a story's full slug, numeric ID, or UUID, and returns an object with `data` and `error` properties. The story is in `data.story`, and its UUID is `data.story.uuid`:

[inline-code-attrs-start title = 'Read the Story UUID'; type = 'javascript'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
const { data, error } = await apiClient.stories.get('blog/my-first-post', {
    query: { version: 'published' },
});
if (error) {
    throw error;
}

const storyUuid = data.story.uuid;
[inline-code-end]

`version: 'published'` returns the published version of the story. Requesting `version: 'draft'` requires a preview access token.

Projects that use the older `storyblok-js-client` package get the same story object from `storyblok.get('cdn/stories/blog/my-first-post', { version: 'published' })`, in `data.story`.
