The Visual Editor loads the frontend's preview URL, set under Settings > Visual Editor, in an iframe. Storyblok requires the preview to be served over HTTPS. The FastComments widget runs in that page like on the public site, so it is subject to the same domain check.

There are two ways to handle the widget in the Visual Editor.

#### Show the Widget in the Visual Editor

Add the domain of the preview URL to the [domain configuration page](https://fastcomments.com/auth/my-account/configure-domains) of your FastComments account. The widget in the preview loads the same thread as the public page, because the `urlId` is the story UUID in both places. Comments posted from the preview are real comments on that thread.

#### Hide the Widget in the Visual Editor

The Visual Editor appends query parameters to the preview URL, including `_storyblok`, which contains the numeric ID of the story being edited. The frontend can check for this parameter and skip the widget. In the route from [Add a FastComments Block for Editors](#storyblok-fastcomments-block), leaving out `storyUuid` makes the block render nothing:

[inline-code-attrs-start title = 'src/app/blog/[slug]/page.js'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { notFound } from 'next/navigation';
import { apiClient, StoryblokBlock } from '@/lib/storyblok';

export default async function BlogPostPage({ params, searchParams }) {
    const { slug } = await params;
    const { _storyblok } = await searchParams;
    const inVisualEditor = _storyblok !== undefined;

    const { data, error } = await apiClient.stories.get(`blog/${slug}`, {
        query: { version: 'published' },
    });

    if (error?.response.status === 404) {
        notFound();
    }
    if (error) {
        throw error;
    }

    return (
        <StoryblokBlock
            block={data.story.content}
            storyUuid={inVisualEditor ? undefined : data.story.uuid}
        />
    );
}
[inline-code-end]

Reading `searchParams` makes Next.js render the page at request time instead of at build time. If the preview runs as a separate deployment, an environment variable set only on that deployment can be checked instead, which keeps the public pages static.

This example only shows the comment handling. Loading draft content and live updates in the Visual Editor are covered in [Storyblok's Next.js visual preview guide](https://www.storyblok.com/docs/quickstarts/nextjs/visual-preview).
