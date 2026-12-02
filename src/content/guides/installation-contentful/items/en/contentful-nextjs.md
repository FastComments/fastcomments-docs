This example uses the Next.js App Router and the [FastComments Next.js library](/guide-lib-nextjs.html), `fastcomments-nextjs`, which supports Next.js 13 to 16 with React 18 or 19.

[inline-code-attrs-start title = 'Install the FastComments Next.js Library'; type = 'bash'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
npm install fastcomments-nextjs
[inline-code-end]

The page below is a server component for the route `/blog/[slug]`. It fetches the entry with the `getPostBySlug` function from the previous step and renders the comment widget with the entry ID as the `urlId`:

[inline-code-attrs-start title = 'app/blog/[slug]/page.js'; type = 'jsx'; isFunctional = false; inline-code-attrs-end]
[inline-code-start]
import { notFound } from 'next/navigation';
import { FastComments } from 'fastcomments-nextjs';
import { getPostBySlug } from '@/lib/contentful';

export default async function BlogPostPage({ params }) {
    const { slug } = await params;
    const post = await getPostBySlug(slug);

    if (!post) {
        notFound();
    }

    return (
        <article>
            <h1>{post.fields.title}</h1>
            <FastComments
                key={post.sys.id}
                tenantId="demo"
                urlId={post.sys.id}
            />
        </article>
    );
}
[inline-code-end]

If you are logged in to FastComments, the snippet above contains your tenant ID. Otherwise, replace `demo` with your tenant ID.

Notes on the example:

- The `FastComments` component declares `'use client'` itself, so it can be rendered from a server component without a wrapper.
- The Contentful client runs only on the server in this page, so the access token is not sent to the browser and the environment variables do not need the `NEXT_PUBLIC_` prefix.
- The `key` prop makes React mount a new widget when the reader navigates from one entry to another.
- `params` is a promise in Next.js 15 and later. In Next.js 13 and 14 it is a plain object, and `await` on it returns the same object.
- For accounts in the EU region, add `region="eu"` to the component.

The comment widget uses the current page URL as the link for notification emails and the moderation page. To link comments to a different URL, pass a `url` prop. See [How Comments are Tied to Pages and Articles](/guide-customizations-and-configuration.html#url-id).

For React applications that do not use Next.js, the [React library](/guide-lib-react.html) provides the `FastCommentsCommentWidget` component, which takes the same `tenantId` and `urlId` props.
