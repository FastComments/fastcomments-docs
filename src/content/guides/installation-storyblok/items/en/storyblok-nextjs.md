This example uses the Next.js App Router and the [FastComments Next.js library](/guide-lib-nextjs.html), `fastcomments-nextjs`, which supports Next.js 13 to 16 with React 18 or 19.

[inline-code-attrs-start title = 'Install the FastComments Next.js Library'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs
[inline-code-end]

The page below is a server component for the route `/blog/[slug]`. It assumes the blog posts are stories in a folder with the slug `blog`, so the full slug of a post is `blog/<slug>`. It renders the story content with `StoryblokBlock` and then the comment widget, with the story UUID as the `urlId`:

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

If you are logged in to FastComments, the snippet above contains your tenant ID. Otherwise, replace `demo` with your tenant ID.

Notes on the example:

- The `FastComments` component declares `'use client'` itself, so it can be rendered from a server component without a wrapper.
- The Storyblok API client runs only on the server in this page, so the access token is not sent to the browser and `STORYBLOK_DELIVERY_API_TOKEN` does not need the `NEXT_PUBLIC_` prefix.
- The `key` prop makes React mount a new widget when the reader navigates from one story to another.
- `params` is a promise in Next.js 15 and later. In Next.js 13 and 14 it is a plain object, and `await` on it returns the same object.
- For accounts in the EU region, add `region="eu"` to the `FastComments` component. This setting is independent of the region of the Storyblok space.

The comment widget uses the current page URL as the link for notification emails and the moderation page. To link comments to a different URL, pass a `url` prop. See [How Comments are Tied to Pages and Articles](/guide-customizations-and-configuration.html#url-id).

For React applications that do not use Next.js, the [React library](/guide-lib-react.html) provides the `FastCommentsCommentWidget` component, which takes the same `tenantId` and `urlId` props.

To let editors choose which stories have comments and where the widget appears in the story, render the widget from a block instead, as described in [Add a FastComments Block for Editors](#storyblok-fastcomments-block).
